# DLSS 5 Neural Rendering on CNF-KittyGasm

This port adds optional [DLSS 5 Neural Rendering 1.4.1](https://github.com/RedDukeDev/dlss5-nr-amd-custom/releases/tag/1.4.1) before or after AMD FSR upscaling. Neural Rendering is off by default. It uses the same runtime and settings as the [VIctory Bogdy port](https://github.com/tjisse/victory-bogdy/blob/feature/optional-dlss5-nr-1.4.1/docs/dlss5-neural-rendering.md).

## Build and enable

1. Build `target\release\larp.exe` with `tools\build-release.ps1`. Use `tools\package-release.ps1` with the [CNF-KittyGasm v1.0.9 FULL package](https://github.com/hawttawtyprincess/CNF-KittyGasm/releases/tag/v1.0.9) as `-BaseFull` and that package's `CnfLauncher.exe` as `-LauncherExe`. The output includes an updated `bin\launch.ps1` that preserves inherited `LARP_DLSS5` and `LARP_DLSS5_*` settings.
2. Install the HIP SDK required by the runtime. Copy the complete `OptiScaler/dlss5nr` folder from the 1.4.1 runtime package to `bin\dlss5nr` beside `larp.exe`. The engine also checks `bin\OptiScaler\dlss5nr` or the explicit `LARP_DLSS5_DIR` path. Keep the DLLs, kernels, ZLUDA files and cache together.
3. Choose AMD FSR in the launcher or the in-game **F10** menu, and install the AMD FidelityFX files if the launcher prompts for them. From the package folder, set the variables in PowerShell and open the launcher from that same session:

   ```powershell
   $env:LARP_DLSS5 = '0.25'
   $env:LARP_DLSS5_STAGE = 'pre'
   $env:LARP_DLSS5_MODE = 'async'
   $env:LARP_DLSS5_PRESET = '2'
   .\CnfLauncher.exe
   ```

   For an existing installation with the original v1.0.9 `bin\launch.ps1`, set those variables in the script after the `Get-ChildItem env:LARP_*` reset and before `Start-Process`. A direct `bin\larp.exe run … --execute` also accepts inherited variables.
4. Check `logs\play.log` after closing the game, or `logs\play.log.err` while it runs. Look for `DLSS 5 NR: configured`, the selected HIP adapter and `DLSS 5 NR: first result`. If you supply a `HIP_VISIBLE_DEVICES` filter, its first visible GPU must be the one rendering the game. A missing runtime or adapter mismatch leaves AMD FSR available.

## Settings

| Variable | Values |
| --- | --- |
| `LARP_DLSS5` | `0` off (default), `0.25`–`1.0` network resolution |
| `LARP_DLSS5_STAGE` | `pre` (default), `post` for compatible FSR outputs |
| `LARP_DLSS5_MODE` | `async` (default), `sync` |
| `LARP_DLSS5_PRESET` | `0` library default, `1` larger network, `2` smaller network |
| `LARP_DLSS5_STYLE` | `0` default, `1` natural, `2` cinematic |
| `LARP_DLSS5_INTENSITY` | `0`–`1`, default `1` |
| `LARP_DLSS5_LOCAL_TONE`, `LARP_DLSS5_LOCAL_STRUCTURE` | `0`–`2`, default `1` |
| `LARP_DLSS5_SKIN_STRUCTURE` | `auto` (default), or `0`–`2` |
| `LARP_DLSS5_PASSES` | `1`–`8`, default `1` |
| `LARP_DLSS5_KEEP_LOCAL_TONE` | `1` (default), `0` |
| `LARP_DLSS5_STRENGTH` | `0`–`2`, default `1` |
| `LARP_DLSS5_COLOUR_STRENGTH` | `0`–`4`, default `1` |
| `LARP_DLSS5_MAX_RATIO` | `1`–`8`, default `2` |
| `LARP_DLSS5_BLEND_FRAMES` | `0`–`8`, default `4` |
| `LARP_DLSS5_FOLLOW_MOTION` | `1` (default), `0` |
| `LARP_DLSS5_HISTORY` | `0` (default), `1` |
| `LARP_DLSS5_MAX_AGE` | `1`–`60` frames, default `8` |
| `LARP_DLSS5_SHOW_TRACKING` | `0` (default), `1` |
| `LARP_DLSS5_INPUT` | `auto` (default), `linear`, `display` |
| `LARP_DLSS5_EXPOSURE_MODE` | `auto` (default), `game`, `fixed` |
| `LARP_DLSS5_EXPOSURE` | `0.05`–`20`, default `1` |
| `LARP_DLSS5_DIR` | Path to the complete runtime folder |

## Compare with VIctory Bogdy

Use the two port builds with their caches warmed. Match the GPU, driver, Series S/X target, output resolution, display mode, frame cap and AMD FSR quality. Verify the actual FSR provider version in both logs. Start in SDR with frame generation off.

Repeat the same route with NR disabled, then with NR set to `0.25`, `pre`, `async`, preset `2` on both builds. VIctory Bogdy uses the same switches with a `BOGDY_` prefix. Start timing after the first NR result appears in the log. Compare median and p95 frame times and the change from each build's own NR-off baseline.

The port is based on [CNF-KittyGasm v1.0.9 at `e849322`](https://github.com/hawttawtyprincess/CNF-KittyGasm/commit/e849322c1859ae96a10de3711b1f3a3581aeaa32). The integration is adapted from [tjisse/larp-amd at `1853c86`](https://github.com/tjisse/larp-amd/commit/1853c861ad45ed41b82dd3f99bc6d420da1c2c5d) and uses the same runtime loader, adapter probe and Rust ABI tests as the VIctory Bogdy port.
