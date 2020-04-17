## Installation & Setup
### Import NuGet
See the library in the NuGet gallery [here](https://www.nuget.org/packages/SharpDL).

Package Manager:
```
Install-Package SharpDL
```

.NET Core CLI:
```
dotnet add package SharpDL
```

### Download Native SDL2 Libraries
After you've imported the NuGet package, you will still need to download the native SDL2 libraries for your platform and place the libraries alongside your executable.

**Windows & Mac**

- SDL2: https://www.libsdl.org/download-2.0.php
- SDL2_image: https://www.libsdl.org/projects/SDL_image/
- SDL2_ttf: https://www.libsdl.org/projects/SDL_ttf/

**Ubuntu**

While the below will install SDL2 dependencies, SharpDL may still fail to function because of a limitation in the way .NET Core handles native library resolution when libraries are named differently across operating systems. See [#7](https://github.com/babelshift/SharpDL/issues/7).
```bash
apt install libsdl2-2.0-0
apt install libsdl2-image-2.0-0
apt install libsdl2-ttf-2.0-0
```

**Arch / Manjaro**

This doesn't have the same limitation as Ubuntu because the libraries are distributed as simply `libSDL2.so` and thus are resolved by .NET Core properly. See [#7](https://github.com/babelshift/SharpDL/issues/7).
```bash
pacman -S sdl2
```
