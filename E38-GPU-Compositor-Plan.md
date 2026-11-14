# E38: GPU-composited WindowServer — plan

Epic: [nextbsd/nextbsd#642](https://github.com/nextbsd/nextbsd/issues/642).

**Status: design, 2026-11-13. Phase 0 (does the hardware path work at all) is done on a Pi 500+; everything after it is open.**

## Goal

WindowServer composites on the GPU wherever a GPU is present. The CPU stops touching every pixel on every frame.

- **4K at 60 Hz on a Raspberry Pi 500+.** Ordinary desktop use (moving a window, typing, menus, the overview) holds 60 fps at 3840×2160, with WindowServer well under one core.
- **The same code drives every GPU Mesa drives.** That means v3d (Pi 5), virtio-gpu with virgl (UTM/QEMU), and amd64 GPUs. Nothing in WindowServer is Pi-specific.
- **pixman stays.** It is the fallback whenever EGL is missing or broken, and it remains the headless renderer the tests use. A bad GPU must never mean a black screen.
- **Apps don't change for phases 1–2.** Zero-copy app buffers (phase 3) and GPU drawing in apps (phase 4) come after.

## Why

Measured on a Pi 500+ (BCM2712) driving a 32" 4K panel at "looks like 1920×1080" (2×). The backing store and the panel are both 3840×2160, 8.3 M pixels and 33 MB per frame.

| | CPU path today | Measured GPU path |
|---|---|---|
| InnerSpace desktop, every frame | ~11 fps; WindowServer 43% + InnerSpace 99% of a core | — |
| Offscreen, 5 alpha-blended full-screen layers | — | 56 fps, 2.3 Gpix/s, ~0% CPU |
| On-screen clear + page flip (GBM → vc4) | — | **60 fps, 0 late frames**, ~1.6% CPU |
| 6 windows, full recomposite every frame | — | 30 fps, 1% CPU |
| 6 windows, one 1600×1200 window animating, **damage-only repaint** | — | **56 fps** |
| Full-screen window redrawn every frame (shm upload) | — | 15 fps, upload 14.4 ms/frame |

On the UTM VM the same CPU path feels fast, but only because it composites 1280×800 at 1×, eight times fewer pixels, on an M-series core. The CPU path doesn't scale to 4K on a Pi; the GPU path does.

The phase 0 probes live in `/root/src/gpu-probe` on the test Pi (`probe.c`, `kmsgl.c`, `wscomp.c`). Ticket T11 moves them into `apps-windowserver/tests/bench`.

### What the numbers decide

1. **The hardware path works.** v3d renders (`GL_RENDERER: V3D 7.1.10.2`, OpenGL ES 3.1, Mesa 26.2.5), GBM allocates on the vc4 node through kmsro, and vc4 scans out and page-flips at 4K/60.
2. **Damage-limited repaint is required, not optional.** A full 4K recomposite of a realistic stack costs more than one 16.7 ms frame on v3d; repainting only the damage reaches 56 fps.
3. **Occlusion culling matters more on the GPU than it does today.** Most of the GPU time in the static test went to the full-screen desktop window, which is hidden under the other windows.
4. **CPU texture upload is the next ceiling.** `glTexSubImage2D` runs at about 2.5 GB/s on the A76, because Mesa detiles linear into UIF on the CPU. A 1600×1200 window costs 3 ms; a full-screen one costs 14 ms. Windows that redraw entirely every frame need zero-copy (phase 3).
5. **The scanout write is a fixed cost.** Even a bare clear costs 7.7 ms of GPU time at 4K into a linear (`modifier 0x0`) scanout buffer. T17 investigates scanning out tiled buffers.

## Driver requirements: none beyond what Wayland compositors need

WindowServer GL uses only the standard interfaces every GL Wayland compositor uses (Weston, wlroots/Sway, Mutter, KWin):

- DRM/KMS mode setting and page flips;
- GBM + EGL + GLES2;
- later, dmabuf import and atomic KMS.

**No GPU driver is modified for E38.** Any GPU and driver combination that runs a GL Wayland compositor runs the GL renderer unchanged:
- amdgpu, i915/xe, nouveau, v3d/vc4 and virgl through Mesa;
- NVIDIA's proprietary driver where it provides GBM (`nvidia-drm` modeset).

Anything else falls back to pixman through `Renderer auto`.

The `nextbsd-kernel-extensions-graphics` tickets below (T13, T17, T18) are **optional and not blocking**. T13 is a generic DMABuf-layer optimization, T17 is a Pi-only vc4 performance improvement, and T18 gives the UTM VM accelerated GL for development.

## How WindowServer renders today

Facts from the code at apps-windowserver `0ad78e7`:

- **Damage.** One `pixman_region32_t srv->damage`, in points (`server.h:635`). Clients send per-rect damage, up to 16 rects per message (`WSProtocol.h:148`).
- **Frame loop.** Each main-loop pass runs `compositor_repaint()` (`main.c:315-332`). The repaint is gated on `present_pending` (`compositor.c:476`), so damage piles up while a flip is outstanding. The flip event (`drm.c:253-276`) clears the gate and sends FRAME_DONE.
- **Draw list.** `repaint_region` → `composite_region` (`compositor.c`) draws, in order:
  1. a background fill;
  2. the window stack bottom-up (`stack_bottom→above`), or the overview;
  3. drag;
  4. the capture indicator;
  5. the software cursor.

  Everything goes into the x8r8g8b8 `srv->shadow` image. There is no occlusion: that is the TODO at `compositor.c:415`.
- **Operators.** SRC for `WS_WINDOW_OPAQUE` or XRGB buffers, otherwise OVER on premultiplied ARGB, with an a8 mask when opacity < 1 (`compositor.c:338-382`). libs-back never sets `WS_WINDOW_OPAQUE`, so every window is blended.
- **Scaling.** Buffers whose scale differs from the server's are scaled at draw time (`shadow_scaled`). A backing store that isn't panel-sized ("looks like" modes) is resampled into `srv->panel` (`compositor.c:231-267`).
- **Output.** `struct ws_output_ops` {present, cursor_*, shutdown} (`server.h:561-572`), with DRM (`drm.c:420`) and headless (`compositor.c:629`) backends. DRM uses two dumb buffers and copies only the damage into the back one (`fb_copy`), then calls `drmModePageFlip`, falling back to SetCrtc.
- **Client buffers.**
  - Clients send a sealed memfd, ARGB8888 premultiplied, stride w×4 (`wsclient.c:932-1000`). The server maps it read-only for the buffer's lifetime (`client.c:465-535`).
  - Commit swaps the attached buffer in and releases the old one (`window.c:852-899`).
  - libs-back double-buffers and makes each committed buffer complete (stale rects are copied in), so the **latest committed buffer always holds the window's full current content**.
- **Readback.** `snapshot_*` and screen capture read `srv->out` on the CPU (`compositor.c:559-594`, `capture.c:563`). Window capture reads the client buffer directly.
- **pixman outside the compositor.** The overview, tiles, drag, tiling borders and cursor all build pixman images of their own.

## Design

### 1. A renderer interface beside the output interface

`ws_output_ops` keeps mode-setting, flips and the hardware cursor. A new `struct ws_renderer_ops` takes everything that touches pixels:

```c
struct ws_renderer_ops {
	const char *name;                         /* "pixman", "gles2" */
	bool (*init)(struct server *, struct ws_output *);
	void (*fini)(struct server *);
	void (*resize)(struct server *);          /* backing / panel size changed */

	/* Frame: damage in backing pixels in; the region actually repainted out
	 * (grown by buffer age on GL). */
	void (*begin)(struct server *, const pixman_region32_t *damage,
	              pixman_region32_t *repaint);
	void (*fill)(struct server *, const pixman_region32_t *, uint32_t argb);
	void (*draw_window)(struct server *, struct window *,
	                    const pixman_region32_t *visible, float opacity);
	void (*draw_image)(struct server *, struct ws_image *,   /* server-side images */
	                   int x, int y, int w, int h, float opacity,
	                   const pixman_region32_t *clip);
	bool (*end)(struct server *, const pixman_region32_t *repaint); /* true: flip pending */

	/* Client buffers: the commit hands over this commit's damage. */
	void (*buffer_commit)(struct server *, struct window *,
	                      struct ws_buffer *, const pixman_region32_t *damage);
	void (*window_destroy)(struct server *, struct window *);

	/* Readback for snapshot and capture. */
	bool (*read_pixels)(struct server *, const pixman_region32_t *,
	                    void *dst, int stride);
};
```

- **The pixman renderer is today's code moved behind the table, with no behaviour change.** That is T1, and it lands and ships before any GL code.
- **`struct ws_image` wraps the server's own pixman images:** tiles, overview previews, drag images, tiling borders, the software cursor and the capture indicator. Each carries a dirty region. On GL it is backed by a texture, uploaded only where dirty. These images stay CPU-drawn; there are few of them, they are small, and they rarely change.
- **`composite_region` stops calling pixman.** It walks the stack and calls the renderer, so the draw order and the policy (levels, overview, drag, tiling) stay in one place, shared by both renderers.

### 2. Occlusion in the compositor, for both renderers

Before drawing, `composite_region` walks the stack **top-down** and builds each window's visible region: its frame ∩ damage − (the union of opaque regions above it).

- A window counts as opaque when its buffer is XRGB, the window is `WS_WINDOW_OPAQUE`, or (later) the client declares an opaque region. In all cases its opacity must be 1.
- Fully hidden windows aren't drawn at all.
- The background fill covers only what no opaque window covers.
- Opaque windows draw with blending **off**: SRC on pixman, `glDisable(GL_BLEND)` on GL.

This closes the `compositor.c:415` TODO and speeds up the pixman path today. To be useful it needs **libs-back to set `WS_WINDOW_OPAQUE`** (or allocate XRGB) for windows with no alpha (T2b). The desktop window, every normal document window and most panels qualify.

### 3. The GLES2 renderer

**Setup** (T3). On the DRM backend:
- Create `gbm_create_device()` on WindowServer's existing DRM fd. On a Pi that is vc4; Mesa's kmsro renders on v3d.
- Create a `gbm_surface` at the panel size, `XRGB8888`, `SCANOUT | RENDERING`. Pass a modifier list from the plane's `IN_FORMATS` when the driver has one (T17).
- Bring up EGL with `EGL_PLATFORM_GBM_KHR` and a GLES2 context (GLES3 if available, for later PBO readback).

**Selection.** The new setting `Renderer` takes `auto` (the default), `gles2` or `pixman`. It's start-only and goes in `config.c`'s key table like `HardwareCursor`.

`auto` picks GLES2 when all of these hold:
- EGL initializes;
- `GL_RENDERER` is not a software rasterizer (`llvmpipe`, `softpipe`, `swrast`); pixman beats them;
- the required extensions are present: `GL_EXT_texture_format_BGRA8888` or a swizzle shader, and `EGL_KHR_image_base` for phase 3.

On any failure it falls back to pixman, logging one `info:` line with the reason. Headless defaults to pixman.

**Build.** `egl gbm glesv2` are probed with pkgconf. `WS_HAVE_GLES` gates the renderer, and a build without them is today's server.

**Present.**
1. `eglSwapBuffersWithDamageKHR` (or `EXT`) with the repaint region.
2. `gbm_surface_lock_front_buffer`.
3. A DRM fb cached per BO in GBM user data (`drmModeAddFB2WithModifiers`, then `AddFB2`).
4. `drmModePageFlip` with `DRM_MODE_PAGE_FLIP_EVENT`.

The existing flip handler releases the previous BO and calls `compositor_present_done`. The current `present_pending` gate stays as it is: it is already the right frame pacing. The dumb buffers and `fb_copy` are not used on GL.

**Partial repaint** (T5).
- `EGL_EXT_buffer_age` gives the age of the back buffer. The repaint region is this frame's damage ∪ the damage of the last `age-1` frames, from a ring of the last 4 frames' damage. Age 0 or unknown means a full repaint.
- The repaint region is applied as a scissor per rect: up to N rects, past that the bounding box.
- Without buffer age, it falls back to `EGL_BUFFER_PRESERVED` when the config supports it, and otherwise to full repaints.

**Window textures** (T4).
- **One texture per window, not per buffer.** Every committed buffer is complete, so on commit the renderer only needs this commit's damage, read from the newly committed buffer. That is correct across libs-back's double buffering, and across several commits landing while a flip is pending: the damage is unioned and read from the latest buffer, which is valid until the next commit replaces it.
- **Upload timing.** The upload happens at repaint, not at commit, so a burst of commits costs one upload.
- **What gets uploaded.** A new buffer with empty damage, a resize or a scale change means a full upload.
- **Format.**
  - ARGB8888 is premultiplied and native-endian, so it is BGRA in memory. It is uploaded as `GL_BGRA_EXT` where supported, otherwise as RGBA with a `.bgra` swizzle in the shader.
  - Blending is `GL_ONE, GL_ONE_MINUS_SRC_ALPHA`, matching pixman OVER on premultiplied data.
  - XRGB and opaque windows draw with blending off and alpha forced to 1.
- **Stride.** `GL_UNPACK_ROW_LENGTH_EXT` (or GLES3) handles stride ≠ w×4. Without it, rows are uploaded one at a time.
- **Opacity < 1** (the overview fade) is a uniform multiplier, so there's no mask image.
- **Scaling** (T7).
  - A buffer scale that differs from the server scale is handled by sampling: `GL_NEAREST` for integer upscales, `GL_LINEAR` otherwise, matching `shadow_scaled`.
  - "Looks like" modes, where the backing store isn't panel-sized, render the backing into an FBO, then draw it to the panel with linear filtering. Downscales over 1.5× need a box or 2-tap filter shader to match pixman's separable convolution.

**Shaders.** Two programs: textured (with opacity, swizzle and force-opaque variants) and solid fill. Window quads go in one VBO per frame. There are no per-pixel effects; blur and shadows from apps-windowserver#19 come later on top of this.

**Readback** (T8).
- `read_pixels` uses `glReadPixels` from the back buffer **before** the swap, limited to the requested region.
- `capture_screen_damage` already runs before present, so ordering is right. The capture-overlay re-render (`compositor_capture_overlays`) becomes "repaint these rects without overlays, read, repaint with them".
- `snapshot_*` forces a repaint the same way it does now.
- GLES3 PBOs make readback asynchronous later, if capture throughput needs it.

**Robustness** (T10).
- Use `EGL_EXT_create_context_robustness` where available.
- After a `GL_*_CONTEXT_RESET`, a failed swap, or a failed BO lock or `AddFB`, WindowServer logs, tears down GL, switches to pixman at runtime, re-creates the dumb buffers and calls `damage_all`.
- It never retries GL in the same server lifetime; launchd's KeepAlive restart gets a clean attempt.

**Hardware cursor.** Unchanged (`drmModeSetCursor2`). The software cursor becomes a `ws_image`.

### 4. Zero-copy client buffers (phase 3)

The upload ceiling (14 ms per 4K frame) is CPU detiling. There are two ways out, and they can be combined:

- **(a) dmabuf buffers from clients** (T12, T14).
  - A new `WS_SOCK_BUFFER_CREATE_DMABUF` carries fourcc, modifier and per-plane fd/offset/stride.
  - The server imports it with `EGL_EXT_image_dma_buf_import(_modifiers)` and `glEGLImageTargetTexture2DOES`, with no copy.
  - On the client side, libs-back allocates the BO with GBM on the render node, for windows that redraw entirely every frame (or for all of them, once phase 4 exists). Clients draw with cairo into a CPU mapping of a linear BO; v3d then samples it or converts it with the TFU.
  - Release semantics stay as they are (BUFFER_RELEASE), with implicit fencing through dma-resv.
- **(b) The server wraps a client memfd as a dmabuf** (T13, investigation): a `udmabuf`-style ioctl in DMABuf.kext. Then **unchanged** shm clients get the GPU-side import too. This has to be measured: whether v3d samples linear dmabufs directly, converts them with the TFU on the GPU, or still falls back to a CPU blit in Mesa.

Both need the window's buffer to be stable while the GPU reads it. The commit/release protocol already guarantees that for well-behaved clients; the server must keep the buffer until the GPU is done, using a fence or the next flip.

### 5. GPU drawing in apps (phase 4, decision first)

cairo 1.18 **removed** its GL backend, so the obvious route is gone. T15 is a written decision between:
- Opal/CoreGraphics on GLES, the NeXT/Darwin-shaped option;
- a GPU vector library;
- staying with CPU drawing into zero-copy buffers (phase 3), which may be enough for most apps.

### 6. Planes and direct scanout (phase 5)

T16 covers:
- atomic KMS;
- scanning out a full-screen opaque window's dmabuf directly, so InnerSpace or video needs no composite;
- an overlay plane for the drag image.

It needs phase 3's dmabuf buffers, and it adds the per-plane format and modifier negotiation (T17).

## Phases and tickets

| Phase | Ticket | Repo | What | Depends on |
|---|---|---|---|---|
| 0 | — | — | Hardware path proven on Pi 500+ (this page's numbers); nextbsd-kernel-extensions-graphics#66 closed with them | — |
| 1 | [T1](https://github.com/nextbsd/apps-windowserver/issues/54) | apps-windowserver | Renderer interface; pixman moved behind it, no behaviour change; `ws_image` for server-side images | — |
| 1 | [T2](https://github.com/nextbsd/apps-windowserver/issues/55) | apps-windowserver | Occlusion culling in `composite_region` (both renderers); closes the `compositor.c:415` TODO | T1 |
| 1 | [T2b](https://github.com/nextbsd/libs-back/issues/32) | libs-back | Set `WS_WINDOW_OPAQUE` / use XRGB for windows without alpha | — |
| 1 | [T3](https://github.com/nextbsd/apps-windowserver/issues/56) | apps-windowserver | GLES2 renderer core: GBM/EGL on the DRM fd, scanout + page flip, `Renderer` setting with auto fallback, optional build | T1 |
| 1 | [T4](https://github.com/nextbsd/apps-windowserver/issues/57) | apps-windowserver | Window textures: per-window texture, damage-only upload, BGRA/premultiplied/opaque, stride | T3 |
| 1 | [T5](https://github.com/nextbsd/apps-windowserver/issues/58) | apps-windowserver | Buffer-age partial repaint + swap-with-damage | T3 |
| 1 | [T6](https://github.com/nextbsd/apps-windowserver/issues/59) | apps-windowserver | Server-side images on GL: tiles, overview, drag, tiling borders, capture indicator, software cursor | T3 |
| 1 | [T7](https://github.com/nextbsd/apps-windowserver/issues/60) | apps-windowserver | HiDPI on GL: buffer-scale sampling and the "looks like" panel resample | T4 |
| 1 | [T8](https://github.com/nextbsd/apps-windowserver/issues/61) | apps-windowserver | Readback on GL: snapshot, screen capture, capture-overlay re-render | T3 |
| 1 | [T9](https://github.com/nextbsd/apps-windowserver/issues/62) | apps-windowserver | Headless GL tests (surfaceless EGL, llvmpipe) with pixel parity against pixman | T3 |
| 1 | [T10](https://github.com/nextbsd/apps-windowserver/issues/63) | apps-windowserver | GPU failure → runtime fallback to pixman | T3 |
| 1 | [T11](https://github.com/nextbsd/apps-windowserver/issues/64) | apps-windowserver | Benchmarks in-tree (`tests/bench`) and the 4K acceptance run on the Pi | T4, T5 |
| 3 | [T12](https://github.com/nextbsd/apps-windowserver/issues/65) | apps-windowserver | dmabuf buffer protocol + EGL import | T4 |
| 3 | [T13](https://github.com/nextbsd/nextbsd-kernel-extensions-graphics/issues/120) | nextbsd-kernel-extensions-graphics | *Optional.* Investigate memfd → dmabuf (udmabuf) and v3d linear/TFU import cost | — |
| 3 | [T14](https://github.com/nextbsd/libs-back/issues/33) | libs-back | Allocate GBM/dmabuf window buffers | T12 |
| 4 | [T15](https://github.com/nextbsd/libs-back/issues/34) | libs-back | Decision: GPU drawing in apps after cairo-gl's removal | T12 |
| 4 | [T19](https://github.com/nextbsd/apps-innerspace/issues/7) | apps-innerspace | InnerSpace draws its modules with GLES into dmabuf buffers, Kaleidoscope first. This takes InnerSpace off the CPU, since a GPU compositor alone doesn't | T12 |
| 5 | [T16](https://github.com/nextbsd/apps-windowserver/issues/66) | apps-windowserver | Atomic KMS, direct scanout and overlay planes | T12 |
| — | [T17](https://github.com/nextbsd/nextbsd-kernel-extensions-graphics/issues/121) | nextbsd-kernel-extensions-graphics | *Optional, Pi perf.* vc4 scanout of v3d-tiled (UIF) buffers: modifiers in `IN_FORMATS`, drop the linear store | — |
| — | [T18](https://github.com/nextbsd/nextbsd-kernel-extensions-graphics/issues/122) | nextbsd-kernel-extensions-graphics | *Optional, dev VM.* virtio-gpu virgl (`+virgl`) under UTM, so the VM exercises the GL renderer | — |

Phase 2 from the first draft (window contents as textures with no app changes) is T4. It's part of phase 1 here, because the renderer is useless without it.

### Critical path for the Pi 500+

The fastest route to "the desktop runs well at 4K and InnerSpace doesn't use a whole core" is T1 → T3 → T4 → T5 → T6, with T2/T2b alongside, then T12 → T19.

WindowServer GL removes WindowServer's own CPU cost. InnerSpace's CPU cost is its own drawing, so it only goes away with T19.

## Acceptance (Pi 500+, 3840×2160, "looks like 1920×1080")

- **Idle:** no repaint and no flips. That's already true today and must stay true.
- **Moving a window:** dragging a 1600×1200 opaque window over the desktop holds ≥ 55 fps, with WindowServer < 25% of one core.
- **Typing:** typing in a document window holds 60 fps, with WindowServer < 5%.
- **Overview:** the overview animation is ≥ 50 fps.
- **Full-screen InnerSpace:** after phase 3, ≥ 30 fps with WindowServer < 20%. In phase 1 it's bounded by the upload: about 15 fps at 4K, still above today's ~11.
- **Fallback:** `Renderer pixman`, or a broken EGL, gives today's behaviour, byte-identical in the headless tests.

## Out of scope

- X11 and glamor (E30, E37).
- Blur, shadows and animation effects (apps-windowserver#19), which build on this renderer.
- Vulkan (nextbsd-mesa#2): GLES2 covers v3d, virgl and amd64 Mesa today.
- Multi-output and hotplug (the `drm.c:434` TODO), which are orthogonal. The renderer design keeps one GBM surface per output so this extends naturally.
