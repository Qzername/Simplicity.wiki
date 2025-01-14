The camera uses a perspective view by default, and currently, there is no way to change it.

The camera contains a transform, which holds precise data about the orientation and position of the object. Additionally, the transform provides helpful tools, such as direction vectors.

You can also change the camera's field of view (FOV).

It is not possible to create additional cameras (yet) – the window contains one and only one camera.

```cs
Window window = new("Basic window with basic stuff");

window.Camera.Transform.Position = new Vector3(0, 0, -2);
window.Camera.FOV = 90;
```

Example of basic camera movement can be found in [ObjectShowcase example](https://github.com/Qzername/Simplicity/tree/main/Simplicity.NET/Examples/ObjectsShowcase)
