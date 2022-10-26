As with all other classes in this project, the ui object is instantiated by assigning it to an object such as:

`ui = seamoth.UI()`

## Live Video Display

The controller class takes an input of a camera frame to start initial functionality, and more inputs are possibly needed as functionality expands. The class is currently uses tkinter and is meant to be used as your viewport to the submarine. The class runs entirely in a separate thread and shows the video from an internal buffer. You can write to the ui by referencing the internal buffer such as such as:

`ui.frame = frame`

The current ui object only uses the video, which is expected to be the frame data from the camera class. Camera and UI are separate to allow data connections through an internet or similar connections without impeding functionality.

## Optional Settings

The UI class, as you may have noticed, contains a few optional settings. Setting these is as simple as inputting values into the UI every frame. Currently, the UI class has input for:

* Connection Status
* Connection Details
* Input Data

The data for these sections do have defaults, meaning they do not need to be set to a specific value. However, if you do want to use a specific value, its as simple as setting it such as:

`ui.value = value`

The corresponding UI value types for the above inputs is as follows:

* Connection Status : `ui.connectionStatus = status` where status is a string representing the current status
* Connection Details : `ui.connectionDetails = (ip, port)` where the tuple of ip and port represents the ip and port you are listening from (these can be retrieved from the [DataConnection](https://github.com/TheMagnificentMiles/Seamoth/wiki/DataConnection) class with `conn.IP` and `conn.PORT` respectively.
* Input Data : `ui.controllerValues = controllerValues` where controllerValues is the dictionary outputted by the [Controller](https://github.com/TheMagnificentMiles/Seamoth/wiki/Controller) class