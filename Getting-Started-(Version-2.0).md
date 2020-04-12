# Introduction

## The Game Loop

Calling the `Run` method on the `Game` class will result in the following:

1. `Initialize` will initialize `SDL` with `SDL_INIT_EVERYTHING` flag, initialize `SDL_ttf`, and initialize `SDL_image`.
2. `LoadContent` will perform a no-op.
3. Until the `Quit` method is called, the game loop will call `Update` to update the game state and `Draw` to draw the game state. Note that the game loop uses a [Fixed Time Step](https://gafferongames.com/post/fix_your_timestep/) approach
4. `UnloadContent` will dispose the `Window`, `Renderer`, `SDL_ttf`, `SDL_image`, and `SDL`.

## Creating a Blank Window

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

## Rendering Textures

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