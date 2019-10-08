## Preface
Most of the "basic engine usage" Wiki is based on the SimpleGame code, so there will be examples referring to that code.

## Initialize the engine
SimpleGame keep all the initialization in `Game.cpp`, directly inside `int main()`.

The first thing to do it's to create an EngineManager object calling:
```cpp
ScrapEngine::Manager::EngineManager(...)
```
This will initialize the engine and create a game instance, creating the window and all the engine stuff.

### The loading screen
Once the engine has been initialized, it will display the loading screen until you start the game. This is useful because you can take all the time you need to load a huge 3D model or to initialize a large amount of objects. So, until you start the game, the loading screen is displayed and you can do whatever you want without slowing down the game render.

### Getting the main managers
The ScrapEngine is divided into Managers, every side of it has a Manager that manage its calls and objects.
There are 2 managers that are very important, the **LogicManagerView** and the **ComponentsManager**. Let's describe the main managers:

* **LogicManagerView:**

* **ComponentsManager:**

But there are others managers that are useful, such as:

* **:**

* **:**

### Starting the game
Once you're done creating the engine and the objects, you can start the game with:
```cpp
scrap_engine_manager_obj->start_game_loop();
```
This will start the game render, starting the execution of the [engine loop](https://github.com/ScrappyCocco/ScrapEngine/wiki/Engine-main-game-loop-description).

For more see [basic engine usage](https://github.com/ScrappyCocco/ScrapEngine/wiki/Basic-engine-usage-(objects-&-calls)).