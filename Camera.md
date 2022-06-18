# Camera

As with all other classes in this project, the controller object is instantiated by assigning it to an object such as:

`camera = seamoth.Camera()`

The controller class takes no inputs currently, and instead reads from the first camera that it finds. The class stores the active camera connection and reads on a function call. Reading the camera data in your main loop is as simple as calling the read function such as:

`values = camera.readCameraData()`

These values are returned as a opencv camera capture array.