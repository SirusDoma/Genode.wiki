# Overview

The Genode IO module provides resource management for your game, including streamlining resource deserialization and managing resource lifetime. Resource loaders also incorporate the [`Gx::Context`](https://github.com/SirusDoma/Genode/wiki/System#context) class, allowing you to create a complex resource loader.

> [!note]
> Currently, Genode does not streamline how you serialize your game resources. However, it provides minimum functionalities for writing data into the local disk.

# Loading resource
Use the `Gx::ResourceLoader` interface to implement resource-loading logic for a particular type. The template parameter determines the type of resource that the resource loader can handle. It is up to you to decide whether a type can be considered a _resource_ and how your loader would affect the resource's lifetime. However, it shouldn't affect the implementation of the deserialization process.

By default, the framework provides three built-in resource loaders: `Gx::TextureLoader`, `Gx::FontLoader`, and `Gx::SoundBufferLoader`. They are also automatically registered within `Gx::ResourceLoaderFactory`, so you don't have to register them manually.

## Basic resource loading
A valid `Gx::ResourceLoader` implementation must override the `LoadFromFile`, `LoadFromMemory`, and `LoadFromStream` functions, which describe how a resource should be loaded from three different sources, respectively.

Typically, a `Gx::ResourceLoader` for sf::Texture will look something like this:
```cpp
class TextureLoader : public Gx::ResourceLoader
{
    public:
        Gx::ResourcePtr<sf::Texture> LoadFromFile(const std::string& path, Gx::ResourceContext&)
        {
            auto texture = std::make_unique<sf::Texture>();
            if (!texture->loadFromFile(path))
                return nullptr;
            
            return texture; // return as std::unique_ptr with a custom deleter (Gx::ResourcePtr)
        }
        
        // Do something similar for LoadFromMemory and LoadFromStream ...
};

// Usage:
TextureLoader loader;
auto texture = loader.LoadFromFile("/path/to/texture.png", Gx::ResourceContext::Default);
```

## Resource loading using a metadata

You may notice that the `LoadFromFile` function does not provide additional parameters for constructing a resource. For example, there's no way to specify the area of the texture image to load in `TextureLoader`. This is intended and part of the design. The framework encourages you to define metadata/definitions for your resources that describe the resource properties for the deserialization process.  

For example, the path parameter in the `LoadFromFile` function should accept the filename of the metadata/definition file instead of the path of the actual texture file itself.

```cpp
class CustomTextureLoader : public Gx::ResourceLoader
{
    public:
        Gx::ResourcePtr<sf::Texture> LoadFromFile(const std::string& path, Gx::ResourceContext&)
        {
            auto texture = std::make_unique<sf::Texture>();
            auto metadata = //.. load your metadata from the given path
            if (!texture->loadFromFile(metadata.GetTexturePath()))
                return nullptr;
            
            return texture;
        }
        
        // Do something similar for LoadFromMemory and LoadFromStream ...
};

// Usage:
CustomTextureLoader loader;
auto texture = loader.LoadFromFile("/path/to/texture/metadata.json", Gx::ResourceContext::Default);
```

You are responsible for designing the metadata/definition structure and determining how it can be deserialized.  

This design will help reduce the number of constants when loading resources and enable you to build various complex resources, which can be useful in many scenarios. However, it is perfectly fine for trivial resources not to have metadata/definitions, particularly when they don't have extra options to construct.

## Loading resource with dependencies
Often, a resource depends on one or multiple resources. For example, `sf::Sprite` require `sf::Texture` to function properly. To load these kinds of resources, you can either resolve the dependencies by loading the resources via `Gx::ResourceLoader` manually or use the provided `Gx::ResourceContext` to load or resolve the resources from a `Gx::ResourceManager`.  

Note that an independent resource loader without `Gx::ResourceManager` will be unable to utilize the resource context. Otherwise, it will throw `Gx::ResourceLoadException`. In such a case, you must load the resource dependency manually.

### Resolving resource dependency manually

Consider following example where `SpriteLoader` need to load the corresponding `sf::Texture` to construct `Gx::Sprite` instance.

```cpp
class SpriteLoader : public Gx::ResourceLoader
{
    public:
        Gx::ResourcePtr<Gx::Sprite> LoadFromFile(const std::string& path, Gx::ResourceContext& ctx)
        {
            auto metadata = // ... load metadata from the given "path" which can be a json/xml file
            
            // WARNING: You have to manage the texture lifetime and make sure it would be alive beyond this scope
            //          Otherwise, the sprite will be invalid
            auto loader  = TextureLoader(); // or Gx::ResourceLoaderFactory::CreateLoader<sf::Texture>();
            auto texture = loader->LoadFromFile(metadata.GetTexturePath(), ctx);
            if (texture)
                return nullptr;

            // Construct the sprite with the texture
            auto sprite = std::make_unique<Gx::Sprite>(&texture.get());
            
            // Set the rest of the attributes from the metadata
            sprite->SetPosition(metadata.GetPosition());
            sprite->SetRotation(metadata.GetRotation());
            // And so on..
            
            // Again, ensure the texture is valid beyond this scope
            // This function currently will return an invalid Sprite
            return sprite;
        }
        
        // Do the same for LoadFromMemory and LoadFromStream ...
};

// Usage:
SpriteLoader loader;
auto sprite = loader.Load("/path/to/sprite/metadata.json", Gx::ResourceContext::Default);
```

### Resolving resource dependency using resource context
If a `Gx::ResourceManager` is bound to the `Gx::ResourceContext`, you can use the context to load or resolve the resource from the `Gx::ResourceManager` automatically. Use `Gx::ResourceContext::Available()` to check whether a resource manager is available.

```cpp
class SpriteLoader : public Gx::ResourceLoader
{
    public:
        Gx::ResourcePtr<Gx::Sprite> LoadFromFile(const std::string& path, Gx::ResourceContext& ctx)
        {
            Gx::ResourcePtr<Gx::Sprite> sprite = nullptr;
            auto metadata = // ... load metadata from the given "path" which can be a json/xml file
            
            if (ctx.Available())
            {
                // You don't have to manage the texture since it is already stored inside the resource manager
                auto& texture = ctx.Acquire<sf::Texture>(metadata.GetTexturePath()); // Accept string that represents resource id
                                                                                     // If the resource is not found, it will be evaluated as both a resource path and a resource id
                sprite = std::make_unique<Gx::Sprite>(texture);
            }
            else 
            {
                // You have to load the texture manually and manage its lifetime..
            }
            
            // Set the rest of the attributes from the metadata
            sprite->SetPosition(metadata.GetPosition());
            sprite->SetRotation(metadata.GetRotation());
            // And so on..
            
            return sprite;
        }
        
        // Do the same for LoadFromMemory and LoadFromStream ...
};

// You need to register the required loaders into the Gx::ResourceLoaderFactory
Gx::ResourceLoaderFactory::Register<sf::Texture, TextureLoader>();
Gx::ResourceLoaderFactory::Register<Gx::Sprite, SpriteLoader>();

// Usage:
Gx::ResourceManager resources;
auto& sprite = resources.AddFromFile<sf::Sprite>("/path/to/sprite/metadata.json"); // Resource loader and its context are automatically resolved by the resource manager
```

The `Gx::ResourceContext::Acquire` also has several overloads to load the resource from the three standard sources. Those sources will only be used when the resource cannot be found within the `Gx::ResourceManager`. To make those `Acquire` function overloads work properly, you must register the appropriate resource loaders via `Gx::ResourceLoaderFactory::Register`.

The resources acquired via `Acquire` are automatically stored inside `Gx::ResourceManager` to delegate its lifetime to the `Gx::ResourceManager` object.

## Resorce Loader Factory
`Gx::ResourceLoaderFactory` provides a central place to register and resolve a resource loader by a given type. 

### Associating resource loader with a resource type
You can simply associate a resource loader with a resource type by calling `Register`.  

```cpp
// Associate Gx::Sprite with SpriteLoader
Gx::ResourceLoaderFactory::Register<Gx::Sprite, SpriteLoader>();

// Alternatively, you can decide how a resource loader should be instantiated with a builder function
Gx::ResourceLoaderFactory::Register<Gx::Sprite, SpriteLoader>([] () -> std::unique_ptr<SpriteLoader>
{
    return std::make_unique<SpriteLoader>(); // return as std::unique_ptr
});
```

To create the registered resource loader from the factory, call `CreateLoader` with the resource type you wish to load.

```cpp
// Create a std::unique_ptr of Gx::ResourceLoader for Gx::Sprite
auto loader = Gx::ResourceLoaderFactory::CreateLoader<Gx::Sprite>();
```

> [!important]
> When you manage your resource with `Gx::ResourceManager`, it is highly recommended that you register all your loaders into the `Gx::ResourceLoaderFactory` so that the resource manager can resolve the appropriate resource loader and load the resource for you when needed.

> [!note]
> `Gx::TextureLoader`, `Gx::FontLoader`, and `Gx::SoundBufferLoader` are automatically registered within `Gx::ResourceLoaderFactory`, so you don't have to register them manually.

### Associating resource loader with a derivative resource type
Sometimes, you may want to create an entity with different logic but shares the same properties as the other entity. For example, you are interested in implementing `Gx::Sprite` to make your own entity like this:

```cpp
class MyCustomEntity : public Gx::Sprite, public Gx::Updatable 
{
protected:
    void Update(const double delta) override
    {
        // your custom entity logic here..
    }

// The rest have similar properties to Gx::Sprite
};
```

By default, you cannot use `Gx::ResourceLoaderFactory::Register` because it only binds one resource type for each resource loader class, and duplicating the `SpriteLoader` logic would be tedious, repetitive, and prone to error in the long run.

To solve this, use `Gx::ResourceLoaderFactory::RegisterDerived` to associate a resource loader already associated with a parent resource type.

```cpp
// Associate Gx::Sprite with SpriteLoader
Gx::ResourceLoaderFactory::Register<Gx::Sprite, SpriteLoader>();

// Associate the resource loader that was associated with Gx::Sprite with the MyCustomEntity
Gx::ResourceLoaderFactory::RegisterDerived<Gx::Sprite, MyCustomEntity>();

// Alternatively, you can specify how the resource should be constructed when `Instantiate` is called
Gx::ResourceLoaderFactory::RegisterDerived<Gx::Sprite, MyCustomEntity>([] (Gx::ResourceContext& ctx) -> Gx::ResourcePtr<MyCustomEntity>
{
    return std::make_unique<MyCustomEntity>();
});

// Create a resource loader for derived type
auto Gx::ResourceLoaderFactory::CreateLoader<MyCustomEntity>();
```

You will then have to use `Instantiate()` in your resource loader to instantiate a resource with the correct type.

```cpp
class SpriteLoader : public Gx::ResourceLoader
{
    public:
        Gx::ResourcePtr<Gx::Sprite> LoadFromFile(const std::string& path, Gx::ResourceContext& ctx)
        {
            // Use `Instantiate()` to create a correct type of resource
            Gx::ResourcePtr<Gx::Sprite> sprite = Instantiate(ctx); 
            
            // The rest of resource loading resource logic here..
        }
        
        // Do the same for LoadFromMemory and LoadFromStream ...
};
```

> [!important]
> `Register` and `RegisterDerived` calls can be out-of-order, but the parent resource type must be associated with the a resource loader by the time a resource loader for derived type is requested.

### Use system context to create resource loader
TBA

# Manage single-type resources
TBA

# Manage multi-type resources
TBA