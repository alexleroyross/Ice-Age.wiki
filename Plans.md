**For now I just want to get all the classes created and organized.  I'll add more stuff to this page later.**

-----
**Classes:**
-----
Now:
- Window: SDL_Window, SDL_Renderer, Viewport rect, WINDOW_W, WINDOW_H
- Entity: Rectangle
- StaticEntity: Render behavior (Inherits Entity)
- PhysicsEntity: Horizontal/vertical movement & collision behavior (Inherits StaticEntity)
- Game: Collision detection, any default values, whatever else is needed
- Graphics: Arrays/vectors for all graphics, rendering(?)
- Level: LEVEL_W, LEVEL_H, Level gen, Level close, Level movements (for viewport & background)
- Player: Input handling (Inherits PhysicsEntity)
- Texture: for easier SDL_Texture manipulation

 **?** Block: For now I may just use StaticEntity for blocks since blocks don't really have any additional properties

 (Maybe just collapse Entity, StaticEntity, and PhysicsEntity into one file (Entities.h/.cpp)?)

-----
Later:
- Audio
- Background
- Collectible
- Enemy
- LevelEditor
- Menu
- Particle

-----
Possibilities (for way down the road when everything else is done):
- PythonBridge (or LuaBridge)
- Projectile