Every object that can be drawn on the screen inherits from Drawable. While you cannot create your own Drawable yet, you can load custom objects. For more information, see the **Model Loading** page.

# Drawing objects on screen

To draw objects, use `window.Draw()` method:
```cs
Window window = new("Basic window");

Cube cube = new Cube(new(10,0,0));

while (!window.ShouldClose())
{
    window.FrameCalculations();
    window.Clear(new Color(50, 75, 75));

    window.Draw(cube);

    window.Render();
}
```

# Drawable properties and methods

### Transform

Contains data about the object's position and rotation. It also provides useful tools, such as the object's directional vectors.

### Color

Specifies the color of the object.
The default color is white.

***

Example of drawing is available [here](https://github.com/Qzername/Simplicity/tree/main/Simplicity.NET/Examples/ObjectsShowcase)
