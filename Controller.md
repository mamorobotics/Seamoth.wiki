# Controller

As with all other classes in this project, the controller object is instantiated by assigning it to an object such as:

`controller = seamoth.Controller()`

The controller class takes no inputs currently, and instead reads from the first game controller that it finds. The class is currently tested to work with a PS5 DualSense controller, however controls should be relatively normalized for other types of controllers. The class runs in a separate thread to read controller input and assigns read values to an internal buffer in the object. Reading the controllers in your main loop is as simple as refrencing that buffer such as:

`values = controller.controllerValues`

These values are returned as a dictionary with the following values:

`LeftJoystickX` `LeftJoystickY` `LeftThumb` 

`RightJoystickX` `RightJoystickY` `RightThumb`

`RightTrigger` `RightBumper`

`LeftTrigger` `LeftBumper` 

`Menu` `Start`

`DpadX` `DpadY` 

`A` `X` `Y` `B`




