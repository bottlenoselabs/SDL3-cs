> [!IMPORTANT]
> **This repository is archived.** I no longer use SDL. Please use one of the following instead:
> - https://github.com/dotnet/Silk.NET
> - https://github.com/flibitijibibo/SDL3-CS
> - https://github.com/ppy/SDL3-CS
> - https://github.com/edwardgushchin/SDL3-CS

# SDL3-cs

Manually updated idiomatic C# wrapper with automatic updated C# native bindings for SDL and extensions using the `main` branches for v3.

|Libary|Branch|Link|
|-|-|-|
|`SDL`|`main`|https://github.com/libsdl-org/SDL|
|`SDL_image`|`main`|https://github.com/libsdl-org/SDL_image|
|`SDL_ttf`|`main`|https://github.com/libsdl-org/SDL_ttf|

## Getting Started

### From NuGet

See https://github.com/bottlenoselabs/template-SDL3-cs for a minimum template repository of how to use `SDL3-cs` with NuGet packages. By using the NuGet packages, you do not need to install C/C++ development tools and instead can use pre-built native libraries.

### From source

1. Download and install [.NET 9](https://dotnet.microsoft.com/download).
2. Clone the repository manually with submodules: `git clone --recurse-submodules https://github.com/bottlenoselabs/SDL3-cs`.
3. Build the native shared libraries (SDL and SDL extensions) by running [`./ext/build-native-libraries.sh`](./ext/build-native-libraries.sh).
    - Windows. To execute `.sh` (Bash) scripts on Windows, use Git Bash which can be [installed with Git](https://git-scm.com/download/win). For CMake on Windows, it's recommended to install through [Visual Studio Installer](https://visualstudio.microsoft.com/downloads/) for the workloads "Desktop development with C++" and "Game development with C++". Additionally on Windows, the [NASM assembler](https://www.nasm.us/) is required and to be in your `PATH` environment variable.
    - macOS. Install XCode through the App Store.
    - Linux. See [required packages](https://wiki.libsdl.org/SDL3/README/linux).
4. Run an example suite suite to test things are working. Use '1' and '2' on your keyboard to move between examples in the suite once run.
   - `SDL_GPU`: `dotnet run --project ./src/cs/examples/Examples.Gpu/Examples.Gpu.csproj`
   - `LazyFoo`: `dotnet run --project ./src/cs/examples/Examples.LazyFoo/Examples.LazyFoo.csproj`
5. Add the following C# project to your solution and reference it in one of your C# project:
    - `./src/cs/production/SDL/SDL.csproj`
    - `./src/cs/production/SDL.Native.*.csproj` (Choose the runtime identifiers that make sense for you.)
    - `./src/cs/production/SDL_image.Native.*.csproj` (Choose the runtime identifiers that make sense for you.)
    - `./src/cs/production/SDL_ttf.Native.*.csproj` (Choose the runtime identifiers that make sense for you.)

## Documentation

### "Safe" API

The higher level API that is more idiomatic to C# which does not require usage of the `unsafe` keyword in C#. Basically, it's a wrapper over the direct native C# bindings. Almost all methods and types have built-in extensive XML comments that serve as documentation through your IDE. For examples of the "Safe" API, see the examples:
    
- [`SDL_GPU` examples](./src/cs/examples/Examples.Gpu/Examples)
- [`LazyFoo` examples](./src/cs/examples/Examples.LazyFoo/Examples)

There are however some decisions made that differ from the native bindings.

1. `Options` objects. These are C# classes that are used to create objects. They are intended to be allocated normally and then disposed using `IDisposable` pattern after the object is created. For example, there are `GpuXYZOptions` to properly fill in the `XYZCreateInfo` structs such as `GpuGraphicsPipelineOptions`, `GpuGraphicsShaderOptions`, `GpuSamplerOptios`, `GpuTextureOptions`, etc.

### "Unsafe" API

The lower level API that matches 1-1 to the C libraries and requires usage of the `unsafe` keyword in C#. For more information on how the native C# bindings work, see [`c2cs`](https://github.com/lithiumtoast/c2cs), the tool that generates the bindings for `SDL` and other C libraries at `bottlenoselabs`.

To learn how to use `SDL` in C, check out the [official documentation](https://wiki.libsdl.org/SDL3) and [Lazy Foo' Production](https://lazyfoo.net/tutorials/SDL).

## License

> [!WARNING]
> The information here is NOT legal advice. You may wish to browser the licenses listed here at https://www.tldrlegal.com to get an idea of what you *can do*, *can not do*, and *must do*. For actual legal advice such as what to do when releasing or distributing your project, please consult a lawyer specializng in open source software licenses.

`SDL-cs` is licensed under the MIT License (`MIT`) - see the [LICENSE file](LICENSE) for details.

### Dependencies

All dependencies are compatible with the MIT License (`MIT`).

#### SDL libraries

SDL libraries are the main dependencies which can be found under the `./ext/` folder. These main dependencies are the ones that your C# application at runtime would use and be distributed with.

|SDL Library|License|Link|
|-|-|-|
|`SDL`|zlib License|https://github.com/libsdl-org/SDL/blob/main/LICENSE.txt|
|`SDL_image`|zlib License|https://github.com/libsdl-org/SDL_image/blob/main/LICENSE.txt|
|`SDL_ttf`|zlib License|https://github.com/libsdl-org/SDL_ttf/blob/main/LICENSE.txt|

#### SDL library dependencies

|SDL Library|Library Name|License|Link|
|-|-|-|-|
|`SDL_image`|`aom`|BSD 2-Clause License|https://github.com/libsdl-org/aom/blob/main/LICENSE|
|`SDL_image`|`dav1d`|BSD 2-Clause License|https://github.com/libsdl-org/dav1d/blob/master/COPYING|
|`SDL_image`|`jpeg`|Libjpeg License (Custom BSD-like License)|https://github.com/libsdl-org/jpeg/blob/main/README|
|`SDL_image`|`libavif`|BSD-2-Clause License|https://github.com/libsdl-org/libavif/blob/main/LICENSE|
|`SDL_image`|`libjxl`|BSD 3-Clause License|https://github.com/libsdl-org/libjxl/blob/main/LICENSE|
|`SDL_image`|`libpng`|PNG Reference Library V2 License|https://github.com/libsdl-org/libpng/blob/master/LICENSE|
|`SDL_image`|`libtiff`|LibTIFF License|https://github.com/libsdl-org/libtiff/blob/master/LICENSE.md|
|`SDL_image`|`libwebp`|BSD 3-Clause License|https://github.com/libsdl-org/libwebp/blob/main/COPYING|
|`SDL_image`|`zlib`|zlib License|https://github.com/libsdl-org/zlib/blob/master/LICENSE|
|`SDL_ttf`|`freetype`|FreeType License|https://github.com/libsdl-org/freetype/blob/master/LICENSE.TXT & https://github.com/libsdl-org/freetype/blob/master/docs/FTL.TXT|
|`SDL_ttf`|`hardbuzz`|MIT License (Expat)|https://github.com/libsdl-org/harfbuzz/blob/main/COPYING|
|`SDL_ttf`|`plutosvg`|MIT License|https://github.com/libsdl-org/plutosvg/blob/master/LICENSE|
|`SDL_ttf`|`plutovg`|MIT License|https://github.com/libsdl-org/plutovg/blob/main/LICENSE|
