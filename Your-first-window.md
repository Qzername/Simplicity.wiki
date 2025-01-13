# Creating a basic window

If you want ready to go code, check out [BasicWindow example](https://github.com/Qzername/Simplicity/tree/main/Simplicity.NET/Examples/BasicWindow)

If you're looking for ready-to-use code, check out the [BasicWindow example](https://github.com/Qzername/Simplicity/tree/main/Simplicity.NET/Examples/BasicWindow).

You can create a window by first creating an instance of the Window class:

`Window window = new("Basic window");`

`"Basic window"` being the title of the window.

To display the window, use the following code:

```cs
//without shouldclose window would not render anything and will not close. You will get probably a white window 
while (!window.ShouldClose())
{
    //calculation needed for camera and calculates deltaTime
    window.FrameCalculations();
    //window is clear by color that is provided. Colors attributes are ranging from 0 to 255
    window.Clear(new Color(50, 75, 75));

    //here goes drawing
    //for example:
    //window.Draw(Drawable)

    window.Render();
}
```

# Additional window methods and properties

### DeltaTime

Time elapsed since the last frame, measured in seconds.

### Camera

The camera is an important feature and deserves its own dedicated page. Please refer to the relevant section for more details.

### GetKey

Checks the status of a key. This method allows you to determine whether a specific key on the keyboard is pressed.

**Example:**
```cs
if (window.GetKey(KeyCode.G) == KeyStatus.Pressed)
    Console.WriteLine("G is pressed!");
```

You can see more advanced example of this in [ObjectShowcase example](https://github.com/Qzername/Simplicity/tree/main/Simplicity.NET/Examples/ObjectsShowcase)

### SetMouseInputMode

Sets the input mode for the mouse, either enabling or disabling the mouse cursor when it's over the window.

**Example:**
```cs
window.SetMouseInputMode(MouseInputMode.Enable);
```

### GetCursorPos

As the name suggests, return the position X and Y of the cursor

### Close

As the name implies, this method closes the window.

***

If you get "internal library error" please check if everything that library needs are in theirs place. That is basic shaders and three needed DLLs. Check Installation page for more information. Please note that in future versions this process will be easier.