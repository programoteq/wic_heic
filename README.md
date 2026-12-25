# HEIC plugin for Windows

Open HEIC photos on Windows as easily as JPG.

Many phones and cameras save photos as HEIC, but Windows often cannot open them out of the box. This free plugin, with public source code, adds the missing support to Windows itself. Install it once, and every app that uses the Windows image system (WIC) can open HEIC photos. No converting, and no separate viewer.

### What you get
- HEIC photos open in your usual apps
- Thumbnails in Windows Explorer
- Photo details (EXIF), such as date and camera
- Saving as HEIC, in apps that support it
- File types: `.heic`, `.heif`, `.hif`

### Where it works
In any app that uses WIC, for example Windows Explorer, [RustyFiles](https://github.com/gelenmedya/rustyfiles) and IrfanView.

Known problem: the Windows Photos app can show some portrait photos sideways.

### Installation
1. Download the `.msi` file from [Releases](https://github.com/programoteq/wic_heic/releases) (64-bit Intel/AMD Windows).
2. Open it and follow the steps. The file is not signed, so Windows can show a warning.

For ARM64 or 32-bit Windows, use the [original releases](https://github.com/prsyahmi/wic_heic/releases).

### About this fork
The plugin is made by [prsyahmi](https://github.com/prsyahmi/wic_heic). This unofficial fork offers a newer build: it has libheif 1.23.7 with security fixes, while the original v1.1.20 has libheif 1.23.1.

### How to build

#### Requirements:
- CMake
- Visual Studio C++ Compiler v14
- nasm

#### Steps:
- This repository contains submodule for 3rd party libs, clone with `git clone --recurse-submodules <url>`
- Build 3rd party component (`wic_heic\3rdparty\build.bat`)
- Build solution
- The resulting files will be at `(Build)\[ARCH]\[TARGET]\wic_heic.dll` or `(Build)\x86\Release\wic_heic.dll`

### Built with
[libheif](https://github.com/strukturag/libheif), [libde265](https://github.com/strukturag/libde265) and [kvazaar](https://github.com/ultravideo/kvazaar)
