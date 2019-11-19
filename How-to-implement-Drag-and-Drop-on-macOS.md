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

A dragging destination is a view or window that accepts types of data from the dragging pasteboard. You create a dragging destination by adopting `NSDraggingDestination`.

![A dragging session from the point of view of a dragging destination.](https://koenig-media.raywenderlich.com/uploads/2016/06/dragging-session.png)

There are a few steps involved in creating the destination:

1. <u>When building the view</u>, you have to **declare the types that it should receive** from any dragging session.
2. When a dragging image(or anything else) <u>enters the view</u>, you need to implement logic to allow the view to **decide whether to use the data** as well as let the dragging session know its decision.
3. When the dragging image(or anything else) <u>lands on the view</u>, you use data from the **dragging pasteboard** to show it on your view(or give other responses).

### Declare the types that we should receive

```swift
var nonURLTypes: Set<NSPasteboard.PasteboardType>  { return [(kUTTypeTIFF as NSPasteboard.PasteboardType), NSPasteboard.PasteboardType.init(SparkleDrag.type)] }

var acceptableTypes: Set<NSPasteboard.PasteboardType> { return nonURLTypes.union([NSPasteboard.PasteboardType.URL])  }

func setup() {
  registerForDraggedTypes(Array(acceptableTypes))
}
```

​		在这里我们定义了两个集合的类型，集合的类型为 `<NSPasteboard.PasteboardType>`. <u>第一个集合</u> `nonURLTypes` 代表了非 `URL` 的类型，比如 `tiff` 类型和我们自定义的 `SparkleDrag.type`. 而<u>第二个集合</u> `acceptableTypes` 是第一个集合与 `URL` 集合的并集( 注意，这里的 `URL` 并没有规定类型，这里接受了所有的 `URL`，我们需要之后针对 `URL` 的类型选择性地接受).

​		最后我们需要 `registerForDraggedTypes(Array(acceptableTypes))` 来注册我们支持的类型.