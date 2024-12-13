# Graphics
The Genode Graphics module is an extension of the SFML Graphics module. It works by introducing additional abstraction layers or re-implementing some SFML Graphics components. In addition, it introduces several new components, such as `Gx::Animation` and `Gx::SpriteBatch`.

# Drawable Re-implementation
Most of the drawable classes in SFML have been re-implemented in Genode. They behave and have functions similar to those of their SFML counterparts. However, entities in the Genode counterpart implement the `Gx::Node` class, allowing you to integrate with the `SceneGraph` environment seamlessly.

In addition, some entities provide extra functions than the original SFML entities. Note that you can always use SFML entities as they are, but you will need extra effort to develop additional layers to interact and work with the high-level abstraction classes (such as `SceneGraph` components). Alternatively, you can mix the low-level interfaces from the `Entities` module to work with higher-level abstraction classes when dealing with SFML drawable entities directly. Refer to `SceneGraph` documentation for more details.

That being said, here are some notable changes:

## Sprite
`Gx::Sprite` has the `Gx::BlendMode` property, which can be used to conveniently control the sprite render blending with one of the built-in blending modes.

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

# Render Surface Concept
`Gx::RenderSurface` is one of the building block classes in the graphics module that aims to extend `sf::RenderTarget` capabilities without re-implementing it or making intrusive changes directly in SFML implementation. This is particularly useful when you need capabilities to pull and manipulate vertices or render states from multiple renderable objects while acting similarly to `sf::RenderTarget`. 

By the time this documentation was written, implementing `sf::RenderTarget` could not have achieved this because the `draw` function was not `virtual` and was not overridable. Furthermore, most of the `sf::RenderTarget` internal states directly deal with the OpenGL render pipeline, which higher-level implementations may find undesirable.

All rendering pipelines in Genode use `Gx::RenderSurface` instead of `sf::RenderTarget` as defined in the `Gx::Renderable` interface. When you find yourself in a situation where you only have a `sf::RenderTarget` instance but need to deal with one of the Genode rendering pipelines, use the `Gx::RenderSurfaceAdaptor` class to wrap the `sf::RenderTarget` object as a `Gx::RenderSurface` object. 

Refer to the `Gx::SpriteBatch` class for the `Gx::RenderSurface` implementation.

# Animation
TBA

# Sprite Batch
TBA