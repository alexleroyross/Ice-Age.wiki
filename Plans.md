**General Notes:**
-----

- Design level(s)
- Menus
- World Map
- Title Screen

- ~~Collectible~~
- ~~Add licensing to source files~~
- ~~Comment all the code~~
- ~~Add proper level ending (and maybe beginning)~~

-----
**Classes:**
-----
- ~~Window: SDL_Window, SDL_Renderer, Viewport rect, WINDOW_W, WINDOW_H~~
- ~~Entity: Rectangle~~
- ~~StaticEntity: Render behavior (Inherits Entity)~~
- ~~PhysicsEntity: Horizontal/vertical movement & collision behavior (Inherits StaticEntity)~~
- ~~Game: Collision detection, any default values, whatever else is needed~~
- ~~Graphics: Arrays/vectors for all graphics, rendering(?)~~
- ~~Level: LEVEL_W, LEVEL_H, Level gen, Level close, Level movements (for viewport & background)~~
- ~~Player: Input handling (Inherits PhysicsEntity)~~
- ~~Texture: for easier SDL_Texture manipulation~~
- ~~Audio~~

- **Scrapped (using StaticEntity instead):** ~~Block~~
- **Scrapped (contained in Graphics):** ~~Particle~~
- **Scrapped (contained in Graphics):** ~~Background~~

-----
Later:
- Enemy

-----
Possibilities (for way down the road when everything else is done):
- PythonBridge (or LuaBridge)
- Projectile
- LevelEditor