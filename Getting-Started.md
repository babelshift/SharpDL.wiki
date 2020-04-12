## Getting Started (Version 3.0+)

Version 3.0 rearchitected the structure of the engine to favor [composition over inheritance](https://en.wikipedia.org/wiki/Composition_over_inheritance). As such, it will help to understand the fundamentals of [dependency injection](https://en.wikipedia.org/wiki/Dependency_injection). Don't worry, you don't need to be an expert to use the framework. 

While this approach introduces more boilerplate to the bootstrapping process, it also allows for more flexibility in how the engine is implemented. In fact, you can even inject your own implementations of dependencies to change the behavior of your game.

SharpDL has helper extensions which make wiring up all of its inner dependencies easy (examples below) but requires the use of the `Microsoft.Extensions.DependencyInjection` framework. You can use a different dependency injection container, but you'll need to wire up the game engine dependencies on your own.

### The Game Loop

Calling the `Start` method on the `IGame` interface will result in the following:

1. `Initialize` will initialize `SDL` with `SDL_INIT_EVERYTHING` flag, initialize `SDL_ttf`, and initialize `SDL_image`.
2. `LoadContent` will perform a no-op.
3. Until the `End` method is called on the `IGame` interface, the game loop will call `Update` to update the game state and `Draw` to draw the game state. Note that the game loop uses a [Fixed Time Step](https://gafferongames.com/post/fix_your_timestep/) approach
4. `UnloadContent` will dispose the `Window`, `Renderer`, `SDL_ttf`, `SDL_image`, and `SDL`.

### Creating a Blank Window

1. First create a console application.

   `dotnet new console -o MyFirstSharpDL`

2. Create a `MainGame` class which implements the `IGame` interface and takes an injected dependency on `IGameEngine`.

   ```c#
   public class MainGame : IGame
   {
       private readonly IGameEngine engine;
       
       public MainGame(IGameEngine engine)
       {
           this.engine = engine;
       }
       
       // Must be implemented as part of IGame interface. 
       // Usually just used to start the engine.
       public void Run()
       {
           engine.Start(GameEngineInitializeType.Everything);
       }
   }
   ```

3. Update `Program.cs` to create your dependency injection container, add the game engine to it, and run your `MainGame` class. See comments below.

   ```c#
   class Program
   {
       static void Main(string[] args)
       {
           // Create dependency injection container with configured services.
           ServiceProvider serviceProvider = GetServiceProvider();
           
           // Get instance of your implemented game and then run it.
           var game = serviceProvider.GetService<IGame>();
           game.Run();
       }
   
       // Creates the dependency injection container, registers services with the container,
       // and returns the built container.
       private static ServiceProvider GetServiceProvider()
       {
           var services = new ServiceCollection();
           ConfigureServices(services);
           var serviceProvider = services.BuildServiceProvider();
           return serviceProvider;
       }
   
       private static void ConfigureServices(ServiceCollection services)
       {
           // Add the game engine components and your game to the dependency injection container.
           services.AddSharpGame<MainGame>();
       }
   }
   ```

4. Add an `Initialize` method to your `MainGame` class. Update the `MainGame` constructor to set the engine's `Initialize` action to your method. This will inject your implementation into the game loop.

   ```c#
   private IWindow window;
   private IRenderer renderer;
   
   public MainGame(IGameEngine engine)
   {
   	this.engine = engine;
   	engine.Initialize = () => Initialize();
   }
   
   // Create a window from the engine's window factory.
   // Create a renderer using that window from the engine's renderer factory.
   private void Initialize()
   {
   	window = engine.WindowFactory.CreateWindow("Example 0 - Sandbox");
   	renderer = engine.RendererFactory.CreateRenderer(window);
   }
   ```

5. Build and run to see a blank window.

   `dotnet build`

   `dotnet run`

### Drawing Textures

1. Follow the steps from the above `Creating a Blank Window` example.

2. Add a `LoadContent` method to your `MainGame` class. Update the `MainGame` constructor to set the engine's `LoadContent` action to your method. This will inject your implementation into the game loop.

   ```c#
   private IWindow window;
   private IRenderer renderer;
   private Texture texture;
   
   public MainGame(IGameEngine engine)
   {
   	this.engine = engine;
   	engine.Initialize = () => Initialize();
   	engine.LoadContent = () => LoadContent();
   }
   
   // Load a surface into memory from the image at your path.
   // Create a GPU-driven texture using a renderer and a surface.
   private void LoadContent()
   {
   	Surface surface = new Surface("image.png", SurfaceType.PNG);
   	texture = new Texture(renderer, surface);
   }
   ```

3. Add a `Draw` method to your `MainGame` class. Update the `MainGame` constructor to set the engine's `Draw` action to your method. This will inject your implementation into the game loop.

   ```c#
   private IRenderer renderer;
   private Texture texture;
   
   public MainGame(IGameEngine engine)
   {
   	this.engine = engine;
   	engine.Initialize = () => Initialize();
   	engine.LoadContent = () => LoadContent();
   	engine.Draw = (gameTime) => Draw(gameTime);
   }
   
   // Clear the screen to prevent stale renders.
   // Draw the texture at (100, 100).
   // Commit renders to the window.
   private void Draw(GameTime gameTime)
   {
   	renderer.ClearScreen();
   	texture.Draw(100, 100);
   	renderer.RenderPresent();
   }
   ```

4. Add an `UnloadContent` method to your `MainGame` class. Update the `MainGame` constructor to set the engine's `UnloadContent` action to your method. This will inject your implementation into the game loop.

   ```c#
   private Texture texture;
   
   public MainGame(IGameEngine engine)
   {
   	this.engine = engine;
   	engine.Initialize = () => Initialize();
   	engine.LoadContent = () => LoadContent();
   	engine.Draw = (gameTime) => Draw(gameTime);
   	engine.UnloadContent = () => UnloadContent(gameTime);
   }
   
   // Always dispose your assets!
   private void UnloadContent()
   {
   	texture.Dispose();
   }
   ```

5. Build and run to see drawn textures

   `dotnet build`

   `dotnet run`

### Add Console Logging

The SharpDL game engine allows you to inject whatever logging framework you want to use (provided that the framework implements a provider for the `using Microsoft.Extensions.Logging` framework).

1. Add the `Microsoft.Extensions.Logging.Console` NuGet package to your game project.

   `dotnet add package Microsoft.Extensions.Logging.Console`

2. Update `Program.cs` to add console logging to the dependency injection container with filtering to whatever log level you prefer. Example below allows `Trace` and above.

   ```c#
   private static void ConfigureServices(ServiceCollection services)
   {
       services.AddSharpGame<MainGame>()
       .AddLogging(config => {
           config.AddConsole();
       })
       .Configure<LoggerFilterOptions>(options => {
           options.AddFilter<ConsoleLoggerProvider>(null, LogLevel.Trace);
       });
   }
   ```

3. Add an injected `ILogger<MainGame>` dependency to your `MainGame` constructor.

   ```c#
   private readonly IGameEngine engine;
   private readonly ILogger<MainGame> logger;
   
   public MainGame(IGameEngine engine, ILogger<MainGame> logger)
   {
   	this.engine = engine;
       this.logger = logger;
   	engine.Initialize = () => Initialize();
   	engine.LoadContent = () => LoadContent();
   	engine.Draw = (gameTime) => Draw(gameTime);
   	engine.UnloadContent = () => UnloadContent(gameTime);
   }
   ```

4. Use the logger in your `MainGame` class where you see fit. For example, this example logs when your injected implementation of the `LoadContent` method finishes.

   ```c#
   private readonly ILogger<MainGame> logger;
   
   private void LoadContent()
   {
   	Surface surface = new Surface("image.png", SurfaceType.PNG);
   	texture = new Texture(renderer, surface);
       logger.LogInformation("LoadContent finished.");
   }
   ```

5. Build and run to see logs that look like below. These are trace events occurring in the engine.

   ```bash
   dotnet build
   dotnet run
   
   trce: SharpDL.Graphics.WindowFactory[0]
         Window created. Title = Example 0 - Sandbox, X = 100, Y = 100, Width = 1280, Height = 720, Handle = 2031943582128.
   trce: SharpDL.Graphics.RendererFactory[0]
         Renderer created. Handle = 2031943582928, Window Title = Example 0 - Sandbox, Window Handle = 2031943582128.
   trce: SharpDL.GameEngine[0]
         SDL_Event: SDL_AUDIODEVICEADDED
   ```

## Getting Started (Version 2.0)

### The Game Loop

Calling the `Run` method on the `Game` class will result in the following:

1. `Initialize` will initialize `SDL` with `SDL_INIT_EVERYTHING` flag, initialize `SDL_ttf`, and initialize `SDL_image`.
2. `LoadContent` will perform a no-op.
3. Until the `Quit` method is called, the game loop will call `Update` to update the game state and `Draw` to draw the game state. Note that the game loop uses a [Fixed Time Step](https://gafferongames.com/post/fix_your_timestep/) approach
4. `UnloadContent` will dispose the `Window`, `Renderer`, `SDL_ttf`, `SDL_image`, and `SDL`.

### Creating a Blank Window

1. First create a console application.

   `dotnet new console -o MyFirstSharpDL`

2. Create a `MainGame` class which inherits from `Game` to handle your game logic.

   ```c#
   using SharpDL;
   
   namespace MyFirstSharpDL
   {
       public class MainGame : Game
       {
           
       }
   }
   ```

3. Update `Program.cs` to create a new instance of your `MainGame` and start it with the `Run` method.

   ```c#
   namespace MyFirstSharpDL
   {
       class Program
       {
           static void Main(string[] args)
           {
               MainGame game = new MainGame();
               game.Run();
           }
       }
   }
   ```

4. Override the `Initialize` method in your `MainGame` class to create a `Window` and `Renderer`. In this case, we are rendering at position (100, 100) in a window of size (1152, 720) with acceleration and v-sync.

   ```c#
   protected override void Initialize()
   {
       // Important. This initializes the engine.
       base.Initialize();
       
   	// Create your window and renderer
       CreateWindow("MyFirstSharpDL", 100, 100, 1152, 720, WindowFlags.Shown);
       CreateRenderer(RendererFlags.RendererAccelerated | RendererFlags.RendererPresentVSync);
   }
   ```

5. Build and run to see a blank window.

   `dotnet build`

   `dotnet run`

### Rendering Textures

1. Follow the steps from the above `Creating a Blank Window` example.

2. Override the `LoadContent` method in your `MainGame` class to load a PNG image.

   ```c#
   private Texture texture;
   
   protected override void LoadContent()
   {
       base.LoadContent();
       
       // Load a PNG into a surface object and create a texture from it
       Surface surface = new Surface("logo.png", SurfaceType.PNG);
       texture = new Texture(Renderer, texture);
   }
   ```

3. Override the `Draw` method in your `MainGame` class to draw the texture.

   ```c#
   protected override void Draw(GameTime gameTime)
   {
       base.Draw(gameTime);
       
       // Clear the screen of any previous draws
       Renderer.ClearScreen();
       
       // Draw the texture at position (100, 100) and commit the renderer
       texture.Draw(100, 100);
       Renderer.RenderPresent();
   }
   ```

4. Override the `UnloadContent` method in your `MainGame` class to dispose of textures. Forgetting this step can lead to memory leaks. Any object created through SDL is not tracked by the garbage collector automatically and needs to be manually cleaned up.

   ```c#
   protected override void UnloadContent()
   {
       base.UnloadContent();
       texture.Dispose();
   }
   ```

5. Build and run the game.

   `dotnet build`

   `dotnet run`