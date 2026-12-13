<p align="center"><img src="https://github.com/user-attachments/assets/ddd094ce-92c3-4bd4-82c2-18fc3a159020" alt="FristOneRR PanVK" width="220"></p>

<h1 align="center">FristOneRR PanVK</h1>

<p align="center"><b>An open-source Vulkan driver for Mali GPUs on Android (kbase),<br>
built for Winlator, DXVK and emulators.</b></p>

<p align="center">
<a href="../../releases">Download</a> |
<a href="#installation-step-by-step">Install</a> |
<a href="#gpu-support">GPUs</a> |
<a href="https://github.com/FristOneRR-Admin/FristOneRR-Wrapperv1">Wrapper</a> |
<a href="../../issues">Report a problem</a> |
<a href="https://t.me/FirstOneRR">Telegram</a>
</p>

> Download only from the [Releases](../../releases) page of this repository and check the
> [SHA256](#official-download-and-sha256). Files from other places are not ours.

<p align="center">
<img alt="latest release v4.0.0" src="https://img.shields.io/badge/latest%20release-v4.0.0-4c1">
<img alt="license MIT" src="https://img.shields.io/badge/license-MIT-007ec6">
<img alt="GPU Mali (kbase)" src="https://img.shields.io/badge/GPU-Mali%20%28kbase%29-e05d44">
<img alt="wrapper 3.1.0" src="https://img.shields.io/badge/wrapper-3.1.0-8a2be2">
<img alt="dev FristOneRR" src="https://img.shields.io/badge/dev-FristOneRR-555">
</p>

<p align="center">
<a href="#about">About</a> |
<a href="#whats-new-in-400">What's new</a> |
<a href="#optimized-apps">Optimized apps</a> |
<a href="#supported-apps">Apps</a> |
<a href="#directx-support">DirectX</a> |
<a href="#emulators">Emulators</a> |
<a href="#known-issues">Known issues</a> |
<a href="#credits">Credits</a> |
<a href="#license">License</a>
</p>

---

## About

An open-source Vulkan driver (Mesa **PanVK**) for Mali GPUs on Android phones that use
Arm's vendor **kbase** kernel driver. Windows games run through Vulkan in **Winlator** with
**DXVK** and **vkd3d-proton**, and emulators with a custom GPU driver option can use it too,
without the stock Mali driver.

> **Status: 4.0.0** (based on **Mesa 27**). It works well on many Mali phones, but it is not a conformant Vulkan
> implementation. Expect bugs and please report them.

---

## Official download and SHA256

Download only from the [Releases](../../releases) page of this repository.
To check that your file is the original, compare its SHA256 with the table below
(on Android: a file-hash app, or Termux: `sha256sum <file>`).

| File | SHA256 |
|---|---|
| `PanVK-FristOneRR-v4.0.0.zip` (driver) | `7d08faf29e1e0278bbff285e8cf20b0e3781f9edde40b4f9f013ccb98ead4849` |
| `libvulkan_panfrost.so` (inside the driver zip) | `44d4ef39ccd38141115d89fe48f57bdd1dd7daf10262665cd1521f6c52bbc278` |
| `FristOneRR-Wrapper.zip` ([wrapper 3.1.0](https://github.com/FristOneRR-Admin/FristOneRR-Wrapperv1)) | `006fc3d4a48f765b1442e7542f47c58a8ccbb2f63761bed1f943d260a0d6f063` |
| `wrapper-fristonerr.tzst` (same wrapper, tzst package) | `b61cab354a3400cab5ffcc6c4d9312062bc096777d1f9c08e851456a1355b69a` |
| `libvulkan_wrapper.so` (inside the wrapper zip / tzst) | `d4aaa03f0f354c3dcbcbc52cd2dfa6899770ba839f3129267eb9894dd1885298` |

If the SHA256 is different, the file is not ours. Don't install it.

---

## What's new in 4.0.0

> **Use this driver with [FristOneRR-wrapper 3.1.0](https://github.com/FristOneRR-Admin/FristOneRR-Wrapperv1/releases).**

### New shader compiler: Kraid (written in Rust)

On Valhall and newer GPUs (Mali-G57, G68, G77, G78 and the CSF GPUs), shaders are now compiled by
**Kraid**, Mesa's new shader compiler for Mali written in **Rust**, with many FristOneRR tunings on top.

- **Faster games.** Kraid schedules instructions and allocates registers better than the old C compiler,
  so shaders run in fewer GPU cycles and spill less. On top of that, this release moves constant data
  straight into fast GPU registers instead of loading it from memory in every pixel.
  Example: *Tomb Raider* (2013) built-in benchmark, same settings on Mali-G57: **36.3 → 43.2 FPS** (v3.7.0 → v4.0.0).
- **Safer.** Rust checks memory safety when the compiler is built, so a whole class of compiler crash bugs
  can't happen. If the compiler still hits an internal error on one shader, the game keeps running
  instead of crashing.
- **Shorter stutters while shaders compile** on first play: compiling is about 20 % faster in heavy games.

### Compressed textures stay compressed (ASTC / EAC)

Mali GPUs can't read some PC texture formats (BC4–BC7, and on some newer GPUs every BC format).
Before 4.0.0 the driver unpacked them into big uncompressed textures. Now the GPU converts them
into formats it reads natively, and they stay compressed:

| PC format | Now stored as | Memory |
|---|---|---|
| BC4 / BC5 | EAC R11 / RG11 | same size as BC (was 2–4× bigger) |
| BC7, BC2, BC3 | ASTC 4×4 | same size as BC (was 4× bigger) |
| BC1 (GPUs without BC1) | ASTC 4×4 | 2× BC (was 8× bigger) |
| BC6H (HDR) | ASTC 4×4 HDR (where the GPU supports it) | same size as BC |

Less RAM used, less memory bandwidth, and fewer crashes from running out of memory in heavy games.

### Bifrost works again (Mali v6 / v7)

v3.7.0 broke Bifrost GPUs (Mali-G52, G76, G72…): errors, black screens and app restarts.
**4.0.0 fixes this.** Bifrost works again, with the HUD fixed on G52.

### CSF support (Mali v10 – v14) — beta

The driver now starts on the newer **CSF** Mali GPUs (G310 up to the Mali-G1 series, see [GPU support](#gpu-support)),
with DXVK, tessellation and the BC → ASTC/EAC conversion above.
**This is a beta:** see the notes under [GPU support](#gpu-support).

### Bug fixes

- Fixed broken menu graphics in some games (for example missing or partly drawn menu text).
- Many smaller fixes from the optimization work below.

### Simpler setup

- **No settings to tune any more.** The driver picks the best settings for each app and GPU by itself.
  The old environment variables for users (`PANVK_HEAP_MB`, `PANVK_STENCIL_LATE`, `FRR_CLIPDIST`…) were removed.
- **No driver log files** are written on your phone any more.
- **No cache clear needed after updating** (the shader cache resets itself with every new driver version).
  Only if a game shows missing graphics or very low FPS right after the update, clear that container's DXVK cache once.

---

## Optimized apps

4.0.0 was tuned and tested in these apps:

| Platform | App | Notes |
|---|---|---|
| PS Vita | **Vita3K+ v1.4** | Faster rendering and correct graphics in the tested games |
| Switch | **Hokkaido v0.8.0** | |
| Switch | **Peanuts** (native) | |
| Switch | **Eden** | |
| PC (Windows games) | **Winlator Ludashi 4.1** | Recommended app for PC games |
| Native port APKs | Android ports of PC/console games | Many run well; some games may still have bugs |

---

## Installation (step by step)

**What you need**
- A Mali phone with a GPU from the [GPU support](#gpu-support) list.
- An app from the [supported apps](#supported-apps) list.

**Steps**
1. Download `PanVK-FristOneRR-v4.0.0.zip` from [Releases](../../releases). **Don't unzip it.**
2. Open Winlator → **Contents / Drivers → Install**, then pick the **zip file itself**.
3. Open your container's settings (**Edit container**) and set the graphics driver to **Wrapper**.
   In the wrapper/driver settings, choose **FristOneRR v4.0.0 (Mesa 27.0.0)** as the Vulkan driver.
4. Install **FristOneRR-wrapper 3.1.0** (see [Wrapper](#wrapper)) and pick a DXVK version (and vkd3d-proton for D3D12 games).
5. Start the container and check it's working: open **AIO Graphics Test → GPU Info**. The GPU should show as **Mali-…**
   and the driver as **FristOneRR v4.0.0 (Mesa 27.0.0)**.
   The extension count shown in the driver menu does **not** change; only GPU Info inside a running container shows the real number.

**Updating from 3.7.0:** install the new zip and pick **FristOneRR v4.0.0 (Mesa 27.0.0)** in the container settings.
No container reinstall or cache clear is needed.

**Troubleshooting**
- *"Error" when installing the zip:* make sure you picked the original zip (not an extracted folder or a re-zipped copy).
- *No install button:* your Winlator build doesn't support custom drivers. Use one of the [supported apps](#supported-apps).
- **Always set BCn texture emulation to "none".** The driver now converts BC textures itself (see [What's new](#whats-new-in-400)).
  Letting the app convert them too wastes RAM and can show wrong colors.
  (In Bannerlator and Winlator Mali, "auto" also needs the ASTC box ticked, otherwise the picture is wrong.)

---

## Supported apps

| App | Status | BC → ASTC |
|---|---|:---:|
| **Winlator Ludashi 4.1** | ✅ **Recommended for best performance** | — |
| Bannerlator | ✅ | ✅ |
| Winlator Mali 1.2+ (adrenotools) | ✅ | ✅ |
| GameNative | ✅ | — |

> **Tip (Ludashi):** the Ludashi package gives the highest performance, but the phone can get warm.
> Use a phone cooler (air cooling), or lower the resolution to **540p** and lock the frame rate at **30 FPS**.

Set BCn texture emulation to **"none"** in every app (see [Troubleshooting](#installation-step-by-step)).
Some Winlator forks have no option to install custom drivers. They can't load this driver.

---

## DirectX support

With **FristOneRR-wrapper 3.1.0**, DXVK (D3D8–D3D11) and vkd3d-proton (D3D12):

| API | 64-bit games | 32-bit games |
|---|:---:|:---:|
| **D3D8**  | ✅ | ✅ |
| **D3D9**  | ✅ | ✅ |
| **D3D10** | ✅ | ✅ |
| **D3D11** | ✅ | ✅ |
| **D3D12** (vkd3d-proton) | ✅ | ✅ |

### Which DXVK to use

| DXVK | Valhall v9 (G57, G68, G77, G78) | Bifrost (G52, G72, G76) |
|---|:---:|:---:|
| DXVK 1.x, async, Sarek | ✅ | ✅ |
| DXVK 2.0 – 2.4.1 (incl. gplasync, GPLALL) | ✅ | ✅ **Use 2.4.1** (highest working) |
| DXVK 2.5 – 2.6 | ✅ | ❌ freezes (device lost) |
| DXVK 2.7 – 3.x (incl. gplasync, ARM64EC) | ✅ with wrapper 3.1.0 | ❌ doesn't start yet |

On Bifrost, D3D11 games run at feature level 10_1 at most: games that need 11_0 won't start.
D3D10 games: use DXVK 1.x (DXVK 2.x and newer no longer include their own D3D10).

**Vulkan test programs** (for example the *Vulkan cube* in AIO Graphics Test) are not a target of
this driver. If they fail, that doesn't mean games won't work. Test with the D3D tests or a real game.

---

## Wrapper

**Use [FristOneRR-wrapper 3.1.0](https://github.com/FristOneRR-Admin/FristOneRR-Wrapperv1)** with this driver.
It is made for FristOneRR PanVK, supports 32-bit and 64-bit games, D3D12, and DXVK 2.7+ / 3.x.

- **`FristOneRR-Wrapper.zip`:** extract it, then double-click **`install.bat`** inside the container
  (it backs up the app's own wrapper first; `restore.bat` puts it back). Restart the container afterwards.
- **`wrapper-fristonerr.tzst`:** for apps that import wrappers from a `.tzst` file (Bannerlator and others).
  Import it and select it; nothing else to tick. After switching wrappers, **close the app completely** before starting it again.

Full steps: [FristOneRR-wrapper](https://github.com/FristOneRR-Admin/FristOneRR-Wrapperv1#install).

Other wrappers (leegao, Ludashi built-in, GameNative, Bannerlator) can also load the driver, but
they are not tuned for it, and some of them stop DXVK 2.7+ / 3.x from starting.

---

## Emulators

The driver zip can also be installed in emulators that have a **custom GPU driver** option
(install the zip itself, the same way as in Winlator).
Results on Mali-G57 MC2:

| Emulator | Status |
|---|---|
| **PS Vita (Vita3K+ v1.4)** | ✅ **Optimized in 4.0.0.** |
| **Switch (Hokkaido v0.8.0, Peanuts, Eden)** | ✅ **Optimized in 4.0.0.** Many games playable. |
| **PS2** | ✅ **Recommended.** Plays well; some games may stutter. |
| **Xbox ([XboxMali](https://github.com/msx94302-ops/Xbox-Mali/releases/tag/XBOX-MALI-v0.0.5))** | ✅ **Recommended.** Need for Speed Most Wanted (Black Edition): 720p, resolution scale 2x, steady 30 FPS. |
| **Switch (Lemon)** | ⚠️ Texture bugs (wrong colors / purple). Use Eden, Hokkaido or Peanuts. |
| **PS3** | ❌ Not recommended. Beyond what Mali-G57 can do. |
| **PS4** | ❌ Not recommended. Beyond what Mali-G57 can do. |

**Tips**
- The first start of a game compiles shaders; the second start is much faster.
- Heavy Switch games are limited by the CPU: lowering the resolution doesn't raise the FPS in gameplay.
- Close other apps (especially Winlator) before playing: Switch games need a lot of free RAM.
- XboxMali: turn **Hack 60 FPS off**. Original Xbox games are made for 30 FPS; above that the game can look smoother, but the picture or game speed can go wrong.
- XboxMali: resolution scale 1x reaches 30 FPS in every resolution, up to 1080p. Scale 2x looks much sharper but is heavy: if a game stutters at 2x, go back to 1x and play at 1080p (30 FPS).
- XboxMali download: [XBOX-MALI-v0.0.5](https://github.com/msx94302-ops/Xbox-Mali/releases/tag/XBOX-MALI-v0.0.5). *I'm not involved in developing XboxMali; I was just impressed by how well it runs with the PanVK driver I'm developing.*

### Native ports

Native Android ports of PC and console games that let you pick a custom GPU driver can use this driver
(install the zip in the launcher's **GPU driver** section). Many run well; **some games may still have bugs**.

---

## GPU support

✅ works · ⚠️ beta (works with limits, bugs expected) · ❌ not supported

### Bifrost and Valhall (Job Manager)

| Mali generation | GPUs | Status |
|---|---|---|
| **v6** (Bifrost) | Mali-G71, G72 | ✅ Confirmed on G72 MP3 |
| **v7** (Bifrost) | Mali-G31, G51, G52, G76 | ✅ DXVK 1.x and 2.x up to 2.4.1 |
| **v9** (Valhall) — **main target** | **Mali-G57, G68, G77, G78** | ✅ **Best support and performance** |

### Valhall 5th gen (CSF) — beta

| Mali generation | GPUs | Status |
|---|---|---|
| **v10** | Mali-G310, G610, G710 | ⚠️ Beta |
| **v11** | Mali-G615, G715, Immortalis-G715 | ⚠️ Beta |
| **v12** | Mali-G720, Immortalis-G720 | ⚠️ Beta |
| **v13** | Mali-G725, Immortalis-G925 | ⚠️ Beta |
| **v14** | Mali-G1-Pro, G1-Premium, G1-Ultra | ⚠️ Beta |

> **CSF (v10 – v14) is still a beta and still has bugs.** I don't have a CSF phone yet, so I can't
> debug or optimize on real hardware; everything so far was done through testers' logs.
> Expect crashes, wrong graphics in some games and lower performance than on v9.
> Your reports help a lot (see [How to report a problem](#how-to-report-a-problem)).

| Not supported | |
|---|---|
| Midgard (Mali-T series) | ❌ |

Your GPU isn't listed, or works differently than shown? Try it and tell us the result in an [Issue](../../issues).

---

## Known issues

- **CSF (v10 – v14) is a beta:** some games crash or show wrong graphics; performance is not tuned yet.
- Some heavy D3D12 games (for example *Resident Evil 2* and *Stray*) can stutter heavily or crash while loading. Use the game's D3D11 mode if it has one.
- Bifrost (G52 / G76 / G72): D3D11 games that need feature level 11_0 don't start (the GPU has no tessellation or geometry shaders).
- Bifrost (G52 / G76 / G72): DXVK 2.5 and newer don't work yet (use 2.4.1); some DX9 games show black/blue blocks in the sky.
- Switch: Lemon has texture bugs.
- Native port APKs: some games may still have bugs.
- Games that ask for 2× MSAA can't create textures (Mali has no 2× mode). Turn off anti-aliasing or use 4×.
- Bannerlator's **"surfaceflinger"** render option shows wrong colors (blue sky turns red). Use the default renderer.

---

## How to report a problem

Open an [Issue](../../issues) and include:

1. Phone model, SoC and GPU (shown in AIO Graphics Test → GPU Info).
2. App (and version), wrapper, DXVK version, Box64/FEX version.
3. What happens (black screen, crash, freeze, low FPS…), and a video link if you can.
4. Logs:
   - **Wine log:** enable Wine debug in the container settings, then attach `wine_debug.log`.
   - **DXVK log:** set `DXVK_LOG_LEVEL=info` **and** `DXVK_LOG_PATH=C:\` (without `DXVK_LOG_PATH` the file may not be written).

Use an existing issue for the same device or game instead of opening a new one. Videos can't be attached directly, so upload them (YouTube, Google Drive…) and post the link.

---

## Credits

This driver stands on the work of many people. Thank you!

| Who | Contribution |
|---|---|
| **Mesa / PanVK developers** (Collabora, Arm and contributors) | The PanVK Vulkan driver and the Kraid shader compiler this project is built on |
| **funnymdzz** (mesa fork) & **leegao** | The Mesa source used as our base; [bionic-vulkan-wrapper](https://github.com/leegao/bionic-vulkan-wrapper), which FristOneRR-Wrapper is built on; advice throughout the project |
| **Noysz** / [panvk-g99-jm](https://github.com/Noysz/panvk-g99-jm) | Valhall v9 / Job Manager groundwork (included in the base we started from); also our reference for the v9 draw path |
| **Vtgamer998** (MESA-KMOD) | kbase kernel-interface work |
| **mexicanbr0auth** / [mesa-panvk-g57](https://github.com/mexicanbr0auth/mesa-panvk-g57) | PanVK/kbase work for Mali-G57; parts of our code came from this project |
| **wonderkast02** / [panvk-g720-kbase-csf](https://github.com/wonderkast02/panvk-g720-kbase-csf) | Community PanVK-over-kbase work (Mali-G720, CSF) |
| **BossDrk** / [0x8055/panvk-g52-oppo-a38](https://github.com/0x8055/panvk-g52-oppo-a38) | Mali-G52 on Oppo A38 research and testing: found and verified the 56-byte stride fix; Bifrost testing for 4.0.0 |
| **Claude** (AI assistant by Anthropic) | Development help, debugging and code review; audited the code origin and helped write this credit list |
| **CSF testers** | Logs and game results from Mali-G615, G720 and Immortalis phones that made the CSF beta possible |
| **All testers** who opened issues and sent logs | Device reports and game results |

**Code origin (measured at 1.1.0):** of the 1,669 lines we added on top of Mesa, **67 %** don't appear anywhere else, **3.6 %** match mexicanbr0auth, **2.4 %** match Noysz and **0.7 %** match BossDrk's 0x8055 repository; the rest is Mesa code we moved or reused. Full table, per-file details and a script to re-check it yourself are in the [source repository](https://github.com/FristOneRR-Admin/FristOneRR-Panvk-Source).

## Support

☕ Support my work

If you enjoy my projects and would like to support my work, you can buy me a coffee on Ko-fi! Every project I create is and will always remain free, but any support is greatly appreciated and helps me keep working on new projects and improvements.

**Current goal:** a CSF Mali phone, so I can debug and optimize v10 – v14 GPUs on real hardware and take CSF out of beta.

Thank you for your support!

[Support on Ko-fi](https://ko-fi.com/fristonerr) · [CSF phone goal](https://ko-fi.com/fristonerr/goal?g=63)


## License

The driver is built from Mesa (MIT license; see `LICENSE-Mesa.txt` in the zip).
This repository is licensed under the MIT License.
at 2x, go back to 1x and play at 1080p (30 FPS).
- XboxMali download: [XBOX-MALI-v0.0.5](https://github.com/msx94302-ops/Xbox-Mali/releases/tag/XBOX-MALI-v0.0.5). *I'm not involved in developing XboxMali; I was just impressed by how well it runs with the PanVK driver I'm developing.*

### Native ports

| Port | Status |
|---|---|
| **Skyrim (2011) – [Skyrim_Android](https://github.com/ttom795/Skyrim_Android/releases)** | ✅ Picture correct. 960x540, Low: 20–30 FPS on Mali-G57 MC2. Install the driver zip in the launcher's **GPU driver** section. Set **Frame rate cap** to 30. |

---

## Device compatibility

✅ works · ⚠️ works with limits · ❓ waiting for a test result · ❌ not supported

| Device | SoC | GPU | Status |
|---|---|---|---|
| Poco M6 Pro 4G *(dev device)* | Helio G99 | Mali-G57 MC2 | ✅ |
| Samsung Galaxy A15 | Helio G99 | Mali-G57 MC2 | ✅ |
| Samsung Galaxy A17 4G | Helio G99 | Mali-G57 MC2 | ✅ |
| Realme 10 4G | Helio G99 | Mali-G57 MC2 | ✅ |
| Poco M5 | Helio G99 | Mali-G57 MC2 | ✅ |
| Infinix Note 50 Pro | Helio G100 Ultimate | Mali-G57 MC2 | ✅ |
| *(unnamed)* | Helio G100 Ultra | Mali-G57 MC2 | ✅ |
| Infinix Note 30 5G | Dimensity 6080 | Mali-G57 MC2 | ✅ |
| *(unnamed)* | Dimensity 6080 | Mali-G57 MC2 | ✅ |
| Samsung Galaxy A15 5G | Dimensity 6100+ | Mali-G57 MC2 | ✅ |
| Vivo Y29s | Dimensity 6300 | Mali-G57 MC2 | ✅ |
| Redmi Note 11 SE 5G | Dimensity 700 | Mali-G57 MC2 | ✅ |
| *(unnamed)* | Unisoc T820 | Mali-G57 | ✅ |
| Tecno Spark 10C | Unisoc T606 | Mali-G57 MP1 | ✅ |
| Tecno Camon 20 Pro 5G | Dimensity 8050 | Mali-G77 MC9 | ✅ |
| POCO X3 GT | Dimensity 1100 | Mali-G77 MC9 | ✅ |
| *(unnamed)* | Kompanio 1300T | Mali-G77 MC9 | ✅ |
| Samsung Galaxy S20 | Exynos 990 | Mali-G77 MP11 | ❓ |
| *(unnamed)* | — | Mali-G78 MP20 | ✅ |
| Samsung Galaxy S21 | Exynos 2100 | Mali-G78 MP14 | ✅ (`PANVK_ATOM_STRIDE=56`) |
| Redmi Note 12 Pro 5G | Dimensity 1080 | Mali-G68 MC4 | ✅ |
| Samsung Galaxy M33 5G | Exynos 1280 | Mali-G68 MP4 | ✅ |
| Samsung Galaxy Tab S9 FE+ | Exynos 1380 | Mali-G68 MP5 | ✅ |
| Samsung Galaxy A54 | Exynos 1380 | Mali-G68 MP5 | ✅ (`PANVK_ATOM_STRIDE=56`) |
| Samsung Galaxy A26 5G | Exynos 1380 | Mali-G68 MP5 | ✅ |
| Redmi Note 10S | Helio G95 | Mali-G76 MC4 | ✅ |
| Poco M5s | Helio G95 | Mali-G76 MC4 | ✅ |
| Tecno Camon 17 Pro | Helio G95 | Mali-G76 MC4 | ✅ (DXVK 1.x) |
| Huawei P40 Pro | Kirin 990 | Mali-G76 MP16 | ❓ |
| Oppo A38 | Helio G85 | Mali-G52 MC2 | ✅ |
| Xiaomi Redmi 13C | Helio G85 | Mali-G52 MC2 | ✅ |
| RGVITA (tablet) | Unisoc T618 | Mali-G52 MC2 | ✅ |
| *(unnamed)* | — | Mali-G72 MP3 | ✅ |
| Samsung Galaxy A50 | Exynos 9610 | Mali-G72 MP3 | ❓ |
| Samsung F07 | — | — | ✅ |

### By GPU family

| Family | GPUs | Status |
|---|---|---|
| Valhall v9 (Job Manager) | G57, G68, G77, G78 | ✅ Main target |
| Bifrost v7 | G52, G76 | ✅ DXVK 1.x and 2.x up to 2.4.1 |
| Bifrost v6 | G71, G72 | ✅ Confirmed on G72 MP3 |
| Valhall 5th gen (CSF) | G610, G615, G710, G720, Immortalis | ❌ Not supported yet. Planned once I have a device to test on. |
| Midgard | T-series | ❌ Not supported |

Your phone isn't listed? Try it and tell us the result in an [Issue](../../issues).

---

## Environment variables (advanced)

| Variable | Default | What it does |
|---|---|---|
| `FRR_LOG` | `0` | `1` writes the driver's log messages. Turn it on when you report a bug. |
| `PANVK_HEAP_MB` | 25 % of RAM (1024–3072) | GPU memory reported to games (256–16384). On 4 GB phones, `2048` can fix missing or broken textures in heavy games; lower it if Android kills the app. |
| `PANVK_POLY_HEAP_MB` | `16` | Geometry/tessellation scratch heap (4–512). Raise it only if a game draws missing geometry. |
| `PANVK_TILER_HEAP_MB` | `512` | Tiler heap limit (16–2048). Lower values may save RAM in heavy games. |
| `PANVK_STENCIL_LATE` | `0` | `1` fixes black triangles / missing light in some games. Leave it off for other games: it can make them darker and slower. |
| `PANVK_ATOM_STRIDE` | auto | Set `56` only if the driver doesn't start on your phone (some Exynos and G52 phones). |
| `FRR_CLIPDIST` | auto | `1` only if a DX9 game shows wrong water reflections or objects showing through mirrors/portals. |

> ⚠️ **Only use the variables in this table.** The driver has other internal switches
> for development and testing. Setting them can break rendering, lower FPS or crash games.

---

## Known issues

- Some heavy D3D12 games (for example *Resident Evil 2* and *Stray*) don't start or crash while loading. Use the game's D3D11 mode if it has one.
- Bifrost (G52 / G76 / G72): D3D11 games that need feature level 11_0 don't start (the GPU has no tessellation or geometry shaders).
- Bifrost (G52 / G76 / G72): DXVK 2.5 and newer don't work yet (use 2.4.1); some DX9 games show black/blue blocks in the sky.
- Switch: Lemon has texture bugs; Eden needs ASTC Decoding Method = CPU.
- Some games show a see-through triangle on the right side of menus.
- Games that ask for 2× MSAA can't create textures (Mali has no 2× mode). Turn off anti-aliasing or use 4×.
- Heavy games can still be slower than on the stock driver.
- Bannerlator's **"surfaceflinger"** render option shows wrong colors (blue sky turns red). Use the default renderer.

---

## How to report a problem

Open an [Issue](../../issues) and include:

1. Phone model, SoC, GPU and kbase version (shown in AIO Graphics Test → GPU Info).
2. App (Winlator build), wrapper, DXVK version, Box64/FEX version.
3. What happens (black screen, crash, freeze, low FPS…).
4. Logs:
   - **Wine log:** enable Wine debug in the container settings, add `FRR_LOG=1` to the environment variables, then attach `wine_debug.log`.
   - **DXVK log:** set `DXVK_LOG_LEVEL=info` **and** `DXVK_LOG_PATH=C:\` (without `DXVK_LOG_PATH` the file may not be written).

Use an existing issue for the same device or game instead of opening a new one. Videos can't be attached directly, so upload them (YouTube, Google Drive…) and post the link.

---

## Credits

This driver stands on the work of many people. Thank you!

| Who | Contribution |
|---|---|
| **Mesa / PanVK developers** (Collabora, Arm and contributors) | The PanVK Vulkan driver this project is built on |
| **funnymdzz** (mesa fork) & **leegao** | The Mesa source used as our base; [bionic-vulkan-wrapper](https://github.com/leegao/bionic-vulkan-wrapper), which FristOneRR-Wrapper is built on; advice throughout the project |
| **Noysz** / [panvk-g99-jm](https://github.com/Noysz/panvk-g99-jm) | Valhall v9 / Job Manager groundwork (included in the base we started from); also our reference for the v9 draw path |
| **Vtgamer998** (MESA-KMOD) | kbase kernel-interface work |
| **mexicanbr0auth** / [mesa-panvk-g57](https://github.com/mexicanbr0auth/mesa-panvk-g57) | PanVK/kbase work for Mali-G57; parts of our code came from this project |
| **wonderkast02** / [panvk-g720-kbase-csf](https://github.com/wonderkast02/panvk-g720-kbase-csf) | Community PanVK-over-kbase work (Mali-G720, CSF) |
| **BossDrk** / [0x8055/panvk-g52-oppo-a38](https://github.com/0x8055/panvk-g52-oppo-a38) | Mali-G52 on Oppo A38 research and testing: found and verified the 56-byte stride fix |
| **Claude** (AI assistant by Anthropic) | Development help, debugging and code review; audited the code origin and helped write this credit list |
| **All testers** who opened issues and sent logs | Device reports and game results |

**Code origin (measured at 1.1.0):** of the 1,669 lines we added on top of Mesa, **67 %** don't appear anywhere else, **3.6 %** match mexicanbr0auth, **2.4 %** match Noysz and **0.7 %** match BossDrk's 0x8055 repository; the rest is Mesa code we moved or reused. Full table, per-file details and a script to re-check it yourself are in the [source repository](https://github.com/FristOneRR-Admin/FristOneRR-Panvk-Source).

## Support

☕ Support my work

If you enjoy my projects and would like to support my work, you can buy me a coffee on Ko-fi! Every project I create is and will always remain free, but any support is greatly appreciated and helps me keep working on new projects and improvements.

Thank you for your support!

[Support on Ko-fi](https://ko-fi.com/fristonerr)


## License

The driver is built from Mesa (MIT license; see `LICENSE-Mesa.txt` in the zip).
This repository is licensed under the MIT License.
