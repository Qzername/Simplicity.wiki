To apply a texture to objects, first, create a Texture2D object:

```cs 
Texture2D texture = new("path to texture");
```

> [!WARNING]
> The path to the texture must be absolute. Relative paths, such as ./path/to/texture.jpg, are not supported.

Currently, only JPG files have been tested with textures. If you encounter loading issues, try using a different format.

Next, set the texture to be active:

```cs
texture.SetActive()
```

Once activated, every object drawn afterward will use this texture until another texture is activated.

Example is available [here](https://github.com/Qzername/Simplicity/tree/main/Simplicity.NET/Examples/TextureExample)