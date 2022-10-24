As with all other classes in this project, the controller object is instantiated by assigning it to an object such as:

`camera = seamoth.Camera()`

## Reading

The controller class takes in no inputs, and instead reads from the first camera that it finds. The class stores the active camera connection and reads on a function call. Reading the camera data in your main loop is as simple as calling the read function such as:

`image = camera.readCameraData()`

These values are returned as a opencv image array.

Inputs:
* None

Outputs:
* Image (cv2 Image Array)

## Encoding

In order to properly send an image over a network, compression and conversion of the camera data into a "sendable" byte array is required. Doing this is as simple as calling the `encode` function in the Camera class such as:

`seamoth.Camera.encode(image, quality)`

Where image is the image you want to encode. The function is separated from the read class to allow for customization of the image before it is sent through the network.

Inputs:
* Image (cv2 Image Array)
* Quality (Int)

Outputs:
* Image (Byte Array)

## Decoding

In order to properly read your encoded image from the network, decompression and deconversion of the camera data into a "displayable" opencv image array is required. Doing this is as simple as calling the `decode` function in the Camera class such as:

`seamoth.Camera.decode(image)`

Where image is the image you want to decode.

Inputs:
* Image (Byte Array)
* Quality

Outputs:
* Image (cv2 Image Array)