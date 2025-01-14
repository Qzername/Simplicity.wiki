To load a model, create object of class Model.

```cs
Model model = new Model("path to model");
```

> [!WARNING]
> The path to the texture must be absolute. Relative paths, such as ./path/to/texture.obj, are not supported.

Now you can draw the model using `window.Draw()`.

The example of this feature is available at [ModelLoadingExample](https://github.com/Qzername/Simplicity/tree/main/Simplicity.NET/Examples/ModelLoadingExample)