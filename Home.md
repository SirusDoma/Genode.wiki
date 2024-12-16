# Genode
Genode (Game EngiNe On DEmand) is game framework that written in C++17 and built on top of [SFML](https://github.com/SFML/SFML) V3.

As the name suggest, this project is on the contranary side of other common engine or framework; initially, it is not built for general use case in mind. It began with the idea that it would only evolve or change to satisfy the demands of my own game development needs, which favor certain conventions, patterns, and even my own personal preferences.

# Getting Started
## Integration
The easiest way to use Genode in the current form is drop the entire `src` and `include` directly into your SFML game source tree. No particular macros or configurations are required.

Alternatively, you can include the CMake project in your project or build the library as a static library via CMake command and link it into your project:
```shell
cmake -B ./build -DCMAKE_BUILD_TYPE=Release
cmake --build ./build --config Release
```

Genode requires `sfml-system`, `sfml-audio`, `sfml-graphics` and `sfml-window`. Unlike SFML, each module in Genode is not designed to be compiled or distributed individually. As such, omitting one of these dependencies may result in a compilation error (it is untested)

## Tutorials
The following articles introduce modules that teach how to build your game with Genode. It is strongly recommended to read the articles in the following order, which follows low-level to high-level abstraction, so you can decide the right amount of abstraction you need and become familiar with the areas of implementations that you wish to optimize later:

1. [Entities](https://github.com/SirusDoma/Genode/wiki/Entities)
2. [Tasks](https://github.com/SirusDoma/Genode/wiki/Tasks)
3. [Graphics](https://github.com/SirusDoma/Genode/wiki/Graphics)
4. [System](https://github.com/SirusDoma/Genode/wiki/System)
5. [IO](https://github.com/SirusDoma/Genode/wiki/IO)
6. [Scene Graph](https://github.com/SirusDoma/Genode/wiki/Scene-Graph)

## Quick Start
Genode primarily uses `SceneGraph` as its building block. However, you can always omit some of these components and roll out your implementation. This could be useful if you're particular about performance and/or implementation in specific areas. See [Only pay for what you use](https://github.com/SirusDoma/Genode?tab=readme-ov-file#only-pay-for-what-you-use) for more details.

Typically, you will need to implement these 2 classes:
- `Gx::Application`
- `Gx::Scene`

### `Gx::Application`
This class represents your application class; it provides some simple lifecycle events, such as `Boot` and `Shutdown`, which will be called when the application is about to start and exit, respectively. Here's how application class typically look like:

> [!important]
> `Gx::Application` is designed to work with a single thread for polling inputs and rendering; it also only supports a single render window at a time. 
> If this does not fit your use case, use `Gx::SceneDirector` directly or manage `Gx::Scene` objects manually

```cpp
#include <Genode/System/Application.hpp>
#include "MyAwesomeScene.hpp"

class MyAwesomeGame : public Gx::Application
{
public:
    // Application constructor
    MyAwesomeGame(std::string title, const sf::VideoMode& mode, const sf::View& view, const bool fullScreen, const sf::ContextSettings& settings) :
        Gx::Application(std::move(title), mode, view, fullScreen, settings)
    {
    }

protected:
    void Boot() override 
    {
        // Initialize your game here.
        // For example, you can load global resources, load game config, register scene loaders, etc.
        // You should also present your initial scene here

        GetSceneDirector().Present<MyAwesomeScene>();
    }

    int Shutdown() override
    {
        // Called when the game is about to close. Return application exit code here
        return 0;
    }
}
```

### `Gx::Scene`
Scene (also known as State or Page) represents a virtual environment comprising a collection of node objects. A game typically has multiple scenes, such as the Main Menu, Inventory, and Battle scenes.  

In Genode, every object in the `SceneGraph` is made of a `Gx::Node` object, which is a class that represents an object inside the scene. In fact, the `Gx::Scene` class itself is made of `Gx::Node`. Each of node object can have children of another node. This allows you to build a complex object hierarchy inside the scene.  

For this purpose, many SFML drawable entities such as `sf::Sprite`, `sf::Text` and `sf::Shape` are re-implemented to work with `Gx::Node`; see [Drawable re-implementation](https://github.com/SirusDoma/Genode/wiki/Graphics#drawable-re-implementation) for more details.

Here's how a `Gx::Scene` implementation is typically written:

```cpp
#include <Genode/SceneGraph/Scene.hpp>
#include <Genode/Graphics/Sprite.hpp>

class MyAwesomeScene : public Gx::Scene
{
public:
    // Avoid performing complex initialization in the constructor.
    // This is because many scenes' contexts are not initialized when the object is newly constructed.
    MyAwesomeScene() = default;

    // Similar advice also applies to the destructor.
    ~MyAwesomeScene() = default;

protected:
    // Instead, you should do initialization and clean-up in `Initialize` and `Finalize` respectively

    void Initialize() override
    {
        // Initialize texture and sprite
        m_texture = sf::Texture("./some/path/to/texture.png");
        m_sprite  = Gx::Sprite(m_texture);

        // Add sprite into the scene
        // You need to ensure that texture and sprite are alive when it is still part of the active scene
        AddChild(m_sprite);
    }

    void Finalize() override
    {
        // Do clean-up here if necessary
    }

private:
    sf::Texture m_texture;
    Gx::Sprite m_sprite;
}
```

### Running your application
It is straightforward to run your game, simply instantiate your application with required parameters and call `Start()` function to start the game.

```cpp
#include "MyAwesomeGame.hpp"

int main(int argc , char** argv)
{
    auto myGame = MyAwesomeGame(
        "My Awesome Game",            // Title bar string
        sf::VideoMode({1920, 1080}), // sf::VideoMode to initialize the window
        sf::View({0, 0, 1920, 1080}), // Default view of the application
        false                         // Fullscreen mode
    );

    // Start is thread blocking function and it return exit code of the application propagated from `Shutdown()`
    return myGame.Start();
}
```