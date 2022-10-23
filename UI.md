As with all other classes in this project, the ui object is instantiated by assigning it to an object such as:

`ui = seamoth.UI()`

## Live Video Display

The controller class takes an input of a camera frame to start initial functionality, and more inputs are possibly needed as functionality expands. The class is currently uses tkinter and is meant to be used as your viewport to the submarine. The class runs entirely in a separate thread and shows the video from an internal buffer. You can write to the ui by referencing the internal buffer such as such as:

`ui.frame = frame`

The current ui object only uses the video, which is expected to be the frame data from the camera class. Camera and UI are separate to allow data connections through an internet or similar connections without impeding functionality.