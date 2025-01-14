Camera uses perspective view by default and for now there is no way in changing it.

Camera contains transform, which contains exact data about orientation and position object. Additionaly transform contains helpful tools, for example directions.

You can as well change the FOV of the camera.

You cannot create additional camera (yet) - window contains one and only one camera.

```cs
Window window = new("Basic window with basic stuff");

window.Camera.Transform.Position = new Vector3(0, 0, -2);
window.Camera.FOV = 90;
```

Example of basic camera movement can be found in [ObjectShowcase example](https://github.com/Qzername/Simplicity/tree/main/Simplicity.NET/Examples/ObjectsShowcase)
