https://www.raywenderlich.com/1016-drag-and-drop-tutorial-for-macos

This drag and drop tutorial for macOS covered the basics of the Cocoa drag and drop mechanism, including:
* Creating a dragging destination and accepting several different types of data
* Using the dragging session lifecycle to provide user feedback of the drag operation
* Decoding information from the pasteboard
* Creating a dragging source and providing deferred data
* Creating a dragging source that provides a custom data type

## Pasteboards and Dragging Sessions
Drag and drop involves a source and a destination.

You drag an item from a source, which needs to implement the `NSDraggingSource` protocol. Then you drop it into a destination, which must implement the `NSDraggingDestination protocol` in order to accept or reject the items received. `NSPasteboard` is the class that facilitates the exchange of data.

The whole process is known as a dragging session:

![](https://koenig-media.raywenderlich.com/uploads/2016/07/dragging-session-macro2.png)

When you drag something with your mouse, e.g., a file, the following happens:
* A dragging session kicks off when you initiate a drag.
* Some data bits — often an image and URL — are chosen to represent the information placed on the dragging pasteboard.
* You drop that image on a destination, which chooses to reject or accept it and take some action — for instance, move the file to a new folder.
* The dragging session concludes.

That’s pretty much the gist of it. It’s a pretty simple concept!

## Creating a Dragging Destination

![A dragging session from the point of view of a dragging destination.](https://koenig-media.raywenderlich.com/uploads/2016/06/dragging-session.png)