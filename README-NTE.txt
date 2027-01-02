RenoDX for Neverness to Everness - v1.0 source (mod files only)
===============================================================

These are only the files the NTE mod adds to RenoDX. Use this zip if you
already have a RenoDX checkout or just want to read the code. To build the
addon, add them to a RenoDX checkout as described below.

Contents
  src/games/nevernesstoeverness/             the mod
  src/shaders/tonemap/psychov/psychov39.hlsl PsychoV-39 tone mapper it uses
  LICENSE                                    RenoDX license (MIT)

Source commit: 0b4a7155a9ecc278b9e7a23e5ca889675aea1cfa
  https://github.com/muheras/renodx/tree/nevernesstoeverness
Based on RenoDX commit: b3ed369424f77005afe8e43825506f4f8ace7cf9

Building
  1. Get RenoDX at the commit above, with submodules:
       git clone https://github.com/clshortfuse/renodx.git
       cd renodx
       git checkout b3ed369424f77005afe8e43825506f4f8ace7cf9
       git submodule update --init --recursive
  2. Copy the src folder from this zip over the one in the checkout.
  3. Set up the tools listed in docs/CONTRIBUTING.md, then from a Visual Studio
     x64 developer prompt:
       powershell -ExecutionPolicy Bypass -File scripts\setup-dev-env.ps1 -Update -Tools dxc,slang
       cmake --preset clang-x64
       cmake --build --preset clang-x64-release --target nevernesstoeverness

Output: build\Release\renodx-nevernesstoeverness.addon64

RenoDX is created by ShortFuse: https://github.com/clshortfuse/renodx
