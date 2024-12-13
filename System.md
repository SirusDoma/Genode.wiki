# Overview
The Genode System module contains core components that serve as your application bootstrappers and framework-wide classes such as `Gx::Exception`. The `System` module in Genode has a different concept from the SFML System module, which encapsulates the low-level operating system features.

At the time of writing, the System module has two core components: `Gx::Application` and `Gx::Context`.

# Application
This class represents your application (or game) in a high-level perspective. It is an abstract class that encapsulates the traditional game loop and presents it into separate application lifecycles and delegates functions.

## Lifecycle and Delegates
Here are the following lifecycle methods that `Gx::Application` provides that you can override:

- `Boot()`: Called when the application is about to start. Use this method to initialize global dependencies, states and resources.
- `Update(double delta)`: Called every frame. Use this method to perform your game logic. 
- `Render(RenderSurface&, RenderStates) const`: Called every frame. Use this method to render your objects.
- `Shutdown()`: Called when the application is about to exit. Use this method to stop operations and destroy any external or manually managed resources. You also need to return the application exit code. You can return `0` to indicate the game was run successfully.

In addition to the lifecycle methods, there are several event delegates that you can implement too:
- `OnWindowCreated(sf::RenderWindow&)`: Called when the main application window was created or re-created.
- `OnFocusChanged(bool)`: Called when the main application window focus state was changed.
- `OnResized(const sf::Vector2u&)`: Called when the main application window was resized.
- `OnInputReceived(const sf::Event&)`: Called when foreign events from the main application window have been polled.
- `OnClose()`: Called when the main application window is about to close, return `true` to proceed with the close event; otherwise, return `false` to cancel it.

`Boot` and `Shutdown` are pure virtual functions, so your application must implement them. `Gx::Application` implements `Gx::RenderSurface` and so you can use it as the rendering surface. See the [Render Surface concept](https://github.com/SirusDoma/Genode/wiki/Graphics#render-surface-concept) for more details.

> [!note]
> Only a single application instance can exist.  
> Starting another application instance via `Start()` will throw `Gx::Exception`.

> [!important]
> #### Single-threaded application
> The application class is designed to run on a single thread with the following execution order in each frame: Input Polling -> Update -> Render. Without calling `Start`, the application will not be bootstrapped correctly, and manually calling these operations will lead to unexpected behavior.
>
> #### One window at a time
> The application class is designed to handle only one window at a time. Furthermore, SFML currently has a limitation that prevents you from changing the window state once a render window is created. The framework will re-create the window at any point should you change the window state via `SetWindowState()` method.  
> 
> Currently, you cannot use the `Gx::Application` class if you wish to write a multi-threaded application or work with multiple windows simultaneously.

## Example
Here's what a minimum example of `Gx::Application` implementation would look like:
```cpp
class MyAwesomeGame : public Gx::Application
{
public:
    using Gx::Application::Application; // forward constructors

protected:
    void Boot() override
    {
        // Do some initialization here!

        // Load the texture and sprite
        m_texture = sf::Texture("/some/path/to/the/texture.png");
        m_sprite = Gx::Sprite(texture);
    }

    void Update(double delta)
    {
        // Move the sprite by 10px to the right every 5 seconds
        m_elapsed += delta;
        if (m_elapsed >= 5000)
        {
            m_sprite.Move({10, 0});
            m_elapsed -= 5000;

            // Reset position if it reach certain point
            if (m_sprite.GetPosition().x >= 500)
            {
                m_sprite.SetPosition({0, 0});
            }
        }
    }

    RenderStates Render(RenderSurface& surface, RenderStates states) const
    {
        surface.Render(m_sprite, states);
        return states;
    }

private:
    double m_elapsed;
    sf::Texture m_texture;
    Gx::Sprite m_sprite;
};
```

To start application, simply instantiate your application class and call `Start()` function.

```cpp
#include "MyAwesomeGame.hpp"

int main(int argc , char** argv)
{
    auto myGame = MyAwesomeGame(
        "My Awesome Game",            // Title bar string
        sf::VideoMode({1920, 1080}),  // sf::VideoMode to initialize the window
        sf::View({0, 0, 1920, 1080}), // Default view of the application
        false                         // Fullscreen mode
    );

    // Start is a thread-blocking function, and it returns the exit code of the application propagated from `Shutdown()`
    return myGame.Start();
}
```

# Context
TBA