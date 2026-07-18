# Overview
The Genode Graphics module is an extension of the SFML Graphics module. It works by introducing additional abstraction layers or re-implementing some SFML Graphics components. In addition, it introduces several new components, such as `Gx::Animation` and `Gx::SpriteBatch`.

# Drawable Re-implementation
Most of the drawable classes in SFML have been re-implemented in Genode. They behave and have functions similar to those of their SFML counterparts. However, renderables in the Genode counterpart implement the `Gx::Node` class, allowing you to integrate with the `SceneGraph` environment seamlessly.

In addition, some entities provide extra functions than the original SFML entities. Note that you can always use SFML entities as they are, but you will need extra effort to develop additional layers to interact and work with the high-level abstraction classes (such as `SceneGraph` components). Alternatively, you can mix the low-level interfaces from the `Entities` module to work with higher-level abstraction classes when dealing with SFML drawable entities. Refer to the `SceneGraph` documentation for more details.

That being said, here are some notable changes:

## Sprite
`Gx::Sprite` has the `Gx::BlendMode` property, which can conveniently control the sprite render blending with one of the built-in blending modes.

## Text & Font
### Font
- Character width is adjustable; it is still inferred from Character height when left unspecified (which behaves exactly the same as SFML font behavior).

### Text
- Spacing, such as Letter Spacing and Line Spacing, is defined in absolute units rather than as a factor.
- Italic Shear is configurable.
- You can set individual character colors based on the character index.
- Outline offset is adjustable.
- String can be masked and unmasked.
- Introduce the `OnGeometryUpdated` virtual function, which will be called when the geometry is updated.

# Render Surface concept
`Gx::RenderSurface` is one of the building block classes in the graphics module that aims to extend or re-purpose `sf::RenderTarget` capabilities without re-implementing it or making intrusive changes directly in SFML implementation. This is particularly useful when you need capabilities to aggregate and manipulate vertices or render states from multiple renderable objects while acting similarly to `sf::RenderTarget`. 

By the time this documentation was written, implementing `sf::RenderTarget` could not have achieved this because the `draw` function was not `virtual` and was not overridable. Furthermore, most of the `sf::RenderTarget` internal states directly deal with the OpenGL render pipeline, which higher-level implementations may find undesirable.

All rendering pipelines in Genode use `Gx::RenderSurface` instead of `sf::RenderTarget` as defined in the `Gx::Renderable` interface. When you find yourself in a situation where you only have a `sf::RenderTarget` instance but need to deal with one of the Genode rendering pipelines, use the `Gx::RenderSurfaceAdaptor` class to wrap the `sf::RenderTarget` object as a `Gx::RenderSurface` object. 

Refer to the `Gx::SpriteBatch` class for the `Gx::RenderSurface` implementation.

# Animation
`Gx::Animation` is an animated sprite that utilizes the texture coordinates (also known as texture rect) and transformation properties to animate the sprite. This means you must group your texture into a single sprite sheet/tileset to utilize this class. Here's what the constructor looks like:

`Animation(const sf::Texture& texture, const sf::Time& duration, std::initializer_list<Frame> frames)`

Parameters:
- `texture`: The `sf::Texture` for the animated sprite.
- `duration`: The time that animation will take to finish the animation from start to finish, expressed in `sf::Time`.
- `frames`: The animation frames to use; each frame has properties such as texcoord, origin, position, rotation, and scale that will be applied when the frame is activated.

> [!IMPORTANT]
> The duration of each frame currently cannot be fine-controlled. Unfortunately, this is designed by default.
> The original game has to deal with pre-existing assets where each frame has a fixed duration. The assets then occasionally use extra duplicate frames to make certain frames appear longer.  
> 
> Refactoring these assets required non-trivial efforts back then; thus, this behavior is preserved.
> However, this design may be changed in the future.

> [!CAUTION]
> Similar to how you would use `sf::Texture` with `sf::Sprite`, you must correctly manage the lifetime of your textures and make sure that they live as long as they are used by any resources such as animation and sprite. See [The white square problem](https://www.sfml-dev.org/tutorials/2.6/graphics-sprite.php#the-white-square-problem) for more details.
>
> Using multiple textures for a single animation instance is not supported.

This class has a few states to indicate the status of the animation that can be retrieved by calling `GetState()`:

- `Initial`: Animation is in the initial state, indicating the instance has been created or the animation has been reset.
- `Running`: Animation is currently running.
- `Stopped`: Animation is interrupted and no longer running; the last activated frame remains active.
- `Completed`: Animation is completed; the last activated frame remains active.

The following code illustrates the usage of `Gx::Animation`

```cpp
sf::Texture texture = // Create or load the texture..

// Instantiate animation
auto animation = Gx::Animation
(
    texture,        // Texture to use
    sf::seconds(1), // The animation will last 1 seconds
    {               // Define 5 frames, each frame has 10x10px size and arranged sequentially in horizontal layout
        Gx::Animation::Frame
        {
            {{0, 0}, {10, 10}}
        },
        Gx::Animation::Frame
        {
            {{10, 0}, {10, 10}}
        },
        Gx::Animation::Frame
        {
            {{20, 0}, {10, 10}}
        },
        Gx::Animation::Frame
        {
            {{30, 0}, {10, 10}}
        },
        Gx::Animation::Frame
        {
            {{40, 0}, {10, 10}}
        }
    }
);

// Animation frame can be added after instantiation, but it cannot be removed
animation.AddFrame(Gx::Animation::Frame{ { {50, 0}, {10, 10} } }); // add the 6th frame

// You can also inspect the animation frames
for (std::size_t i = 0; i < animation.GetFrameCount(); i++)
{
    auto& frame = animation.GetFrame(i);
    // Frame is a non-const reference, so you can do something with the frame here..
}

// Alter animation speed properties
animation.SetDuration(sf::seconds(3.f)); // Change animation duration to 3s
animation.SetSpeed(2);                   // Set speed modifer to 2 
                                         // This means the animation will play at twice the speed, and the actual animation duration is halved

// Set how many times the animation will be repeated. The default value is 0 (no repeat)
animation.SetRepeatCount(10); // repeat 10 times

// .. or set the loop mode. When the loop mode is activated, it will be looped indefinitely, and the repeat count will be ignored
animation.SetLoop(true);

// Set animation callback. It will called when the animation state is changed
animation.SetAnimationCallback([] (Gx::Animation& it)
{
    if (it.GetState() == Gx::Animation::AnimationState::Playing)
        std::cout << "Animation started!" << std::endl;
});
```

To start the animation, simply call the `Update(delta)` with the delta frame in your game loop

```cpp
// Update the animation with a delta frame
// You don't have to check the animation state before updating it 
// The animation will only play when the animation state is `Running`
animation.Update(delta);

// Then draw/render the animation either with `sf::RenderTarget` or `Gx::RenderSurface`
surface.Render(animation);
```

> [!IMPORTANT]
> The animation frame has optional transformation properties that will be applied when the frame is activated.
> If you wish to transform your animation without interfering with the animation frame transform changes, you should apply the transform changes before rendering the animation via `transform` of the `sf::RenderStates` or `Gx::RenderStates`.  
>
> Alternatively, you can attach the animation to another `Gx::Node` object and use that parent to apply the transformation.  
> See `SceneGraph` documentation for more details.

Call `Stop()` and `Reset()` to stop and restart your animation, respectively. Calling one of these methods will trigger the animation callback.
```cpp
// Stop the animation. The last activated frame remains active
animation.Stop();

// Reset animation to initial state. The first frame will be activated
animation.Reset();
```

# Sprite Batch
`Gx::SpriteBatch` provides functionalities to render multiple renderable objects in a single OpenGL render call. This could improve performance significantly when you need to render hundreds or even thousands of objects that share the same texture without manually dealing with vertex arrays.  

The implementation is an altered version of [@Marioalexsan](https://github.com/Marioalexsan) [SFML Sprite Batch implementation](https://github.com/SFML/SFML/pull/2166) that incorporates the [Render Surface concept](#render-surface-concept).

The sprite batch class implements the render surface class, so you can use it to render multiple renderable objects like usual.
```cpp
// Create sprite batch with layer sort mode
Gx::SpriteBatch batch(Gx::SpriteBatch::Mode::LayerSort);

Gx::Sprite sprite1 = //...
Gx::Sprite sprite2 = //...
Gx::Animation animation1 = //...
Gx::Animation animation2 = //...

// Then, in the main loop between the main surface/target clear() and display()..
batch.Render(sprite1);
batch.Render(sprite2);

// Render call can be arranged with states.Layer
// For example, the following code will make the batcher to render the animation1 after animation2
auto states = Gx::RenderStates::Default; // Create a new states based on the default states
states.Layer = 1;
batch.Render(animation1, states);

// Switch back to the default layer
states.Layer = 0;
batch.Render(animation2, states);

// ...

// Finally, you can render the batch to an actual surface to render the objects that has been rendered to this batch in a single call
surface.Render(batch);
```

> [!NOTE]
> Sprite Batch support dealing with multiple renderable objects with different textures. However, using a single texture will yield the best performance. The best practice is to keep the number of textures as low as possible in any scenario.

`Gx::SpriteBatch` also implements `Gx::Node`, `Gx::RenderableContainer` and `Gx::UpdatableContainer`. This means renderable nodes can be attached to the batch via `AddChild`, and they will be submitted into the batch automatically every time the batch is rendered, without calling `batch.Render(...)` for each object manually.

## Batch Mode
The batch mode determines how the batched objects are grouped and ordered before rendering:

- `Mode::Deferred`: Creates a batch for each contiguous group of objects that use the same texture. The render order is the same as the order in which the objects were batched, similar to how rendering works with `sf::RenderTarget`. Best when consecutive objects tend to share the same texture.
- `Mode::TextureSort`: Reorders all objects by texture before drawing. This minimizes the number of draw calls when objects with different textures are interleaved, but the draw order within the batch is no longer guaranteed. Best when the objects do not overlap each other.
- `Mode::LayerSort`: Groups objects into layers based on the `Layer` value of the render states, then reorders the objects in each layer by texture. Layers are drawn from the lowest to the highest value. Best when objects are organized on layers and do not overlap within a layer.

## Batch Usage
The batch usage determines how the batch data is prepared on each render:

- `Usage::Stream`: Rebuilds the batch from scratch on every flush. All submitted vertices are re-sorted (according to the batch mode) and the batch groups are recomputed each frame.
- `Usage::Dynamic`: Locks the batch in on flush and diffs subsequent submissions against it. As long as the batch structure is unchanged, sorting and batch computation are skipped entirely, and only the vertices that actually changed are rewritten. A full rebuild only happens when the batch structure changes. This is the default usage.

The batch structure refers to the sequence of texture and layer pairs of the submitted triangles. Moving, scaling, recoloring, or animating the texture coordinates of the batched objects only alters vertex data and does not change the structure. Adding or removing objects, reordering the submissions, or changing an object's texture or layer changes the structure.

Use `Usage::Dynamic` when the batch content is mostly stable from frame to frame: the same set of objects is submitted in the same order, even if the objects are constantly moving or animating. This is the common case for scene compositions such as UI, tile maps, and playfield objects, where the diffing avoids the per-frame sorting cost.

Use `Usage::Stream` when the batch composition changes structurally on most frames, such as particle-like workloads where objects spawn and expire constantly or textures change every frame. In this situation, `Usage::Dynamic` would detect a structure change and rebuild anyway, so it only adds the overhead of comparing and retaining the previous batch structure, which `Usage::Stream` does not pay.

The usage can be specified at construction alongside the batch mode, or changed later via `SetBatchUsage()`:

```cpp
// Construct with explicit mode and usage
auto batch = Gx::SpriteBatch(Gx::SpriteBatch::Mode::LayerSort, Gx::SpriteBatch::Usage::Stream);

// Or change the usage later; the batch will be rebuilt on the next render
batch.SetBatchUsage(Gx::SpriteBatch::Usage::Dynamic);
```

## Limitations
`Gx::SpriteBatch` has limitations compared to a normal render surface typically made to directly work with `sf::RenderTarget`.

- It cannot render `sf::VertexBuffer` since they're already live in GPU.
- It doesn't have a view.
- Render states such as blending mode and shader must be consistent across render calls between objects rendered to the batch.

# Vertex Pool
`Gx::VertexPool` is a CPU-side vertex storage that manages a single contiguous vertex buffer and hands out segments of it as `Gx::VertexSpan` objects. Instead of allocating a vertex array per object, multiple objects can rent segments from a shared pool, which keeps the vertex memory reusable across frames and renderable in a single call.

The pool implements the `Gx::Poolable<Gx::VertexSpan>` interface, which defines the renting contract:

- `Rent(size)`: Rents a contiguous segment of the specified vertex count and returns it as a `Gx::VertexSpan`. A free segment is reused when one is available; otherwise, the pool grows.
- `Return(span)`: Returns a rented span back to the pool. The vertices in the span are cleared to transparent, and the segment becomes available for future `Rent` calls (adjacent free segments are merged).

```cpp
// Create a pool of triangles with an initial capacity
auto pool = Gx::VertexPool(sf::PrimitiveType::Triangles, 1024);

// Rent 6 vertices (2 triangles) and write them
Gx::VertexSpan span = pool.Rent(6);
span[0] = sf::Vertex{{0,  0}, sf::Color::White, {0,  0}};
// ... write the remaining vertices

// Render the whole pool in a single call, or render the span individually
surface.Render(pool);
surface.Render(span);

// Return the span once it is no longer needed
pool.Return(span);
```

In addition to renting, `Transfer` copies an existing `std::vector<sf::Vertex>` or `sf::VertexArray` into the pool and returns the corresponding span. `Reset` clears every vertex while keeping the storage, and `Clear` discards the storage entirely.

`Gx::VertexSpan` is a movable, non-copyable view over its segment. It exposes an STL-style container interface (`operator[]`, `begin`/`end`, `front`/`back`, `data`, `size`, `empty`), plus `offset()` to locate the segment within the pool. Both `Gx::VertexPool` and `Gx::VertexSpan` implement `Gx::Renderable`: rendering the pool draws every vertex it holds, while rendering a span draws only its own segment, both using the primitive type of the pool.

## Scoped spans
By default, a span is not returned to the pool automatically; you own its lifetime and must call `Return` when you are done with it. Use the `Rent(size, scoped)` overload with `scoped` set to `true` to rent a scoped span instead: a scoped span returns itself to the pool when it is destroyed, following the [RAII](https://en.wikipedia.org/wiki/Resource_acquisition_is_initialization) idiom.

```cpp
{
    // Rent a scoped span; no manual Return is needed
    Gx::VertexSpan span = pool.Rent(6, true);
    span[0] = sf::Vertex{{0, 0}, sf::Color::White, {0, 0}};
    // ... use the span

} // The span is destroyed here and its segment is returned to the pool automatically
```

The scoped flag travels with the span when it is moved, and the moved-from span no longer returns anything, so a scoped span can be safely stored as a member or handed off without returning its segment twice.

> [!CAUTION]
> A non-scoped span keeps its segment in use until you call `Return`. If you neither return it nor rent it as scoped, the segment stays reserved and its stale vertices remain visible when the whole pool is rendered.

> [!NOTE]
> Spans address the pool by offset, so they remain valid when the pool grows. However, raw pointers and iterators obtained from a span may be invalidated whenever the pool grows; do not hold onto them across `Rent` or `Transfer` calls.

`Gx::VertexPool` is used internally by [`Gx::SpriteBatch`](#sprite-batch) and [`Gx::ParticleSystem`](#particle-system).

# Particle System
`Gx::ParticleSystem` renders and manages particles on top of a [`Gx::VertexPool`](#vertex-pool). The system implements `Gx::Node`, so it can be attached to a scene like any other node, and all particles are drawn in a single render call using a single texture.

The system is composed of three parts:

- `Gx::ParticleSystem`: Owns the vertex pool, the texture, and a collection of emitters. It updates the emitters every frame and renders the pooled vertices.
- `Gx::ParticleEmitter`: Spawns particles, either manually via `Emit()` or automatically on an emission rate, and updates the spawned particles until they are destroyed.
- `Gx::Particle`: A single particle that owns a `Gx::VertexSpan`. Derive from this class to define how the particle looks and behaves.

## Implementing a particle
A particle receives its vertex span at construction and animates it in `Update`. Call `Destroy()` to deactivate the particle; the emitter removes deactivated particles on its next update.

```cpp
class SparkParticle : public Gx::Particle
{
public:
    SparkParticle(Gx::Poolable<Gx::VertexSpan>& pool, const sf::Vector2f& position) :
        Gx::Particle(pool.Rent(6)),
        m_pool(pool)
    {
        // Initialize the rented vertices around the given position here..
    }

    void Update(const sf::Time& delta) override
    {
        m_lifetime += delta;
        if (m_lifetime >= sf::seconds(1))
        {
            Destroy();
            return;
        }

        // Animate the vertices here, e.g., move them upward and fade the color out
        for (auto& vertex : GetVertices())
        {
            vertex.position.y -= 50.f * delta.asSeconds();
            vertex.color.a     = static_cast<std::uint8_t>(255 * (1 - m_lifetime / sf::seconds(1)));
        }
    }

    void Destroy() override
    {
        // Return the vertices so the pool can reuse the segment
        m_pool.Return(GetVertices());
        Gx::Particle::Destroy();
    }

private:
    Gx::Poolable<Gx::VertexSpan>& m_pool;
    sf::Time m_lifetime;
};
```

> [!CAUTION]
> The particle is responsible for returning its vertex span when it is destroyed, as shown in the `Destroy` override above.
> Otherwise, the segment stays in use and the last state of the particle remains visible, since the system renders the whole pool.

## Emitting particles
Emitters are added to the system via `AddEmitter`. An emitter spawns particles through an emission trigger: a function that receives the `Gx::Poolable<Gx::VertexSpan>` to rent vertices from and returns the newly created particle.

```cpp
auto system = Gx::ParticleSystem();
system.SetTexture(texture); // All particles share a single texture

// Add an emitter that spawns 10 particles every 0.5 seconds, indefinitely
auto& emitter = system.AddEmitter(10, sf::milliseconds(500), std::nullopt, [] (Gx::Poolable<Gx::VertexSpan>& pool)
{
    return std::make_unique<SparkParticle>(pool, sf::Vector2f{320, 240});
});

// Attach the system to the scene; it will be updated and rendered like any other node
AddChild(system);
```

The emission rate consists of the number of particles to spawn per emission (`count`), the time between emissions (`interval`), and how many times the emission repeats (`repeatCount`, where `std::nullopt` repeats indefinitely). An emitter constructed with only a trigger does not emit on its own; call `Emit()` on the emitter (or on the system, which triggers every emitter) to spawn particles manually.

Custom emitter implementations can also be added via the `AddEmitter<T>(args...)` template overload, which is useful when the emission logic needs its own state or a custom `Emit` behavior.

# Font Manager
`Gx::FontManager` creates `sf::Font` instances from a font name or a file path, and caches the underlying font data so that repeated requests do not read the font file again.

`Create(nameOrPath)` resolves the font in the following order:

1. The font data cache, keyed by the lower-cased file name.
2. The [virtual file system](https://github.com/SirusDoma/Genode/wiki/IO#file-system), so fonts shipped with your assets (including fonts inside archives) are found first. When a bare name is given, common font extensions (`.ttf`, `.otf`, `.ttc`, `.dfont`) are probed.
3. The fonts installed on the operating system, looked up per platform (the registry on Windows, CoreText on macOS, and fontconfig on Linux when it is enabled).

`CreateDefault()` resolves the default user interface font of the operating system instead, which is useful as a fallback when no font asset is available.

```cpp
auto fonts = Gx::FontManager();

// Create a font from an asset file, or from a font installed on the system
auto font = fonts.Create("NotoSans-Regular.ttf");
if (!font)
    font = fonts.CreateDefault();
```

The manager can also be pre-seeded with in-memory font data via `Store(key, bytes)`, which is useful for embedded fonts. Use `GetData`/`GetDefaultData` to access the raw cached bytes, and `Clear` to drop the cache.

> [!CAUTION]
> Fonts created by the manager are backed by the cached font data. Do not `Clear` the cache (or destroy the manager) while fonts created from it are still in use.