# SnowRunner (0100FBD013AB6000)

Saber Interactive's Swarm engine, SDK 10.4.1, NVN 53.313. Main build `53531030a4199b74e82b9c30a808ad9c`: a dump with update v2228224 merged into
`base/` (the dump folder has no `updates/`, so the pack reports it as version 0).

## Status

- **Boots and plays** on a Xiaomi 2510DPC44G (Snapdragon 8 Elite, Adreno 830), Turnip Gen8 V39: in game, driving, a steady 30 fps (1% low 25),
  GPU 4.5 ms a frame.
- **4 lighting pixel shaders over 64 bindings:** the 4 of `shadercachenx.sdc` that need more than 64 set-0 bindings (`88efb0735aa88701`,
  `88fbe3b453dbfc79`, `d1c80d4bec06881a`, `36c1b3274e71ea88`; the largest 67) were missing from the library and their draws skipped. With
  `DMSH_VK_STAGE_BINDINGS` 128 all 4,957 are in the library and none is reported missing; headlights at night look better.
- **Open: dithered foliage, blocks of dots on the sky, flickering shadows in motion, headlights lit in pieces far away.** The engine's dither
  patterns stay on screen even with the camera still for 5 s (only some of them change from frame to frame), so the temporal pass that should
  blend them over frames seems to get no history (or rejects it). Not changed by `DM_VK_FB_LOOP=0`, `DM_VK_DLOOP_KEEP=1`, `DM_VK_EVENT_WAIT=0`,
  `DM_VK_PUSH_DEDUP=0`, `DM_VK_DRV_MEMO=0` or Qualcomm's driver; `DM_RES_SCALE=2` makes the dots half the size (GPU 23 ms a frame against about 9).
- **Dual-source blending:** `dual_want.tsv` lists `4dd661976407a6dd`, the one pixel shader the host named (`DM_NVN_DUAL_WANT`) in a run of
  menu, garage and driving; before it the log said `[RED] vk: a SRC1 blend factor with no dual-source module`.
- **Open: DLC.** The dump's DLC have title IDs `01003310159F9xxx`, outside this game's range (`0100FBD013AB7xxx`): not linked.

## Shaders

All 4,957 come from `paks/shader.pak`. Saber's `.pak` is a ZIP whose members are stored (method 0) with 1-15 bytes of padding after the data
(`shader_split.py` `padded_zip_member`). Its `.sdc` shader caches (`[project]/prebuild/shaders_cache/prebuild/nx64/common_nx64_*.sdc`,
`[project]/prebuild/shaders_cache_mr/shadercachenx.sdc`) are a header and table, then zlib streams that hold plain NVN control sections and
code areas (`saber_sdc_shaders`). No shader is compiled at run time (no GLSLC module).

## Host fix it needed

The first frame crashed reading address 0 at `main+0x1a77048`: the engine adds control memory only from the command buffer's memory callback
(`main+0x1a42900`, which keeps each chunk in a list) and re-adds the list's first chunk at each frame's start (`main+0x1a76fd0`). The host never
called the callback with `NVN_COMMAND_BUFFER_MEMORY_EVENT_OUT_OF_CONTROL_MEMORY`; `nvnCommandBufferBeginRecording` now does, once, when no
control memory was added (`hle_nvn.c`).

## Profile

`game.tsv` is the survey's provisional profile (`profile_guess.py`) with the name set; the display version `1.0.0` is a placeholder. The shader
tables are generated on the build machine (`shader_split.py`).
