As with all other classes in this project, the controller object is instantiated by assigning it to an object such as:

`connection = seamoth.DataConnection()`

The controller class is seperated into two types, server and client, and is built on a UDP based architecture.

## Server

Assigning your data connection to be a server is as simple as starting it as a server, such as:

`connection.startServer(1111)`

Starting the server requires an input of the port it will be listening and communicating through. **THIS FUNCTION WILL CAUSE YOUR CODE TO HANG UNTIL A CONNECTION TO A CLIENT IS SECURED, USE ONLY AT THE START OF YOUR CODE.**

Inputs:
* Port (int)

Outputs:
* Server IP (string)

## Client

Assigning your data connection to be a client is as simple as starting it as a client, such as:

`connection.startClient("111.111.11.1" 1111)`

Starting the client requires an input of the port it will be listening and communicating through, and the ip address of the server it will be communicating to.

Inputs:
* Server IP (string)
* Port (int)

Outputs:
* None

## Send

Sending messages works similar to a message board, "posting" to its connected ip and port. You can send from both the server and the client. Sending is as simple as:

`connection.send("hello".encode("utf-8"))`

Anything you send must be in the form of a byte array. One way to do this that works consistently is using the `.encode` and `.decode` functions on a string. It is recomended to use the UTF-8 encoding scheme for this process such as shown above.

Inputs:
* Message (Byte array)

Outputs:
* None