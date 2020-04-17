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

## Code Organization
SharpDL consists of four main projects: SharpDL, SharpDL.Events, SharpDL.Graphics, and SharpDL.Input. A project for audio is not yet available.

<dl>
    <dt>SharpDL</dt>
    <dd>Responsible for the base <code>Game</code> class, <code>GameTime</code>, and some experimental classes such as <code>Logger</code> and <code>Timer</code>.</dd>
    <dt>SharpDL.Events</dt>
    <dd>responsible for various <code>EventArgs</code> implementations that are based on the <code>SDL_Event</code> union. For example, the SDL_Event union is processed in the SharpDL's <code>Run</code> loop, <code>EventArgs</code> of the proper type are created, and an <code>event</code> of that handles that type is fired. This allows for a more .NET-like event system.</dd>
    <dt>SharpDL.Graphics</dt>
    <dd>Contains any class that is responsible for graphical operations such as creating a SDL_Window, rendering with a SDL_Renderer, creating a SDL_Surface, or loading a SDL_Texture. Examples of some of these classes are <code>Color</code>, <code>Font</code>, <code>Renderer</code>, <code>Window</code>, <code>Texture</code>, <code>TrueTypeText</code>, and more. Some classes do not have direct relations to SDL structures such as <code>Vector</code>, which represents an X,Y coordinate in a 2D space.</dd>
    <dt>SharpDL.Input</dt>
    <dd>Contains classes to handle Keyboard and Mouse input by capturing mapped SDL structures into .NET-style enumerators. Joystick and controller input is not yet available.</dd>
</dl>