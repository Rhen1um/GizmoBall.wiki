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

在这里我们定义了两个集合，集合的类型为 `<NSPasteboard.PasteboardType>`. <u>第一个集合</u> `nonURLTypes` 代表了非 `URL` 的类型，比如 `tiff` 类型和我们**自定义**的 `SparkleDrag.type`. 而<u>第二个集合</u> `acceptableTypes` 是第一个集合与 `URL` 集合的并集( 注意，这里的 `URL` 并没有规定类型，这里接受了所有的 `URL`，我们需要之后针对 `URL` 的类型选择性地接受).

最后我们需要 `registerForDraggedTypes(Array(acceptableTypes))` 来注册我们支持的类型.

#### Further filtering

我们之前说，`URL` 并没有指定具体的类型，所以必须进一步筛选。定义辅助函数 `shouldAllowDrag(_:NSDraggingInfo) -> Bool`:

```swift
//1. Created a dictionary to define the desired URL types (images).
let filteringOptions = [NSPasteboard.ReadingOptionKey.urlReadingContentsConformToTypes:NSImage.imageTypes]

func shouldAllowDrag(_ draggingInfo: NSDraggingInfo) -> Bool {
  
  var canAccept = false
  
  //2. Got a reference to the dragging pasteboard from the dragging session info.
  let pasteBoard = draggingInfo.draggingPasteboard
  
  //3. Asked pasteboard if it has any URLs and whether those URLs are references to images. If it has images, it accepts the drag. Otherwise, it rejects it.
  if pasteBoard.canReadObject(forClasses: [NSURL.self], options: filteringOptions) {
    canAccept = true
  } else if let types = pasteBoard.types, nonURLTypes.intersection(types).count > 0 {
    canAccept = true
    //Here you’re checking if the nonURLTypes set contains any of the types received from the pasteboard, and if that’s the case, accepts the drag operation.
  }
  return canAccept
  
}
```

`NSView` conforms to `NSDraggingDestination`, so e need to override the `draggingEntered(_:)` method by adding this code inside the `DestinationView` class implementation:

```swift
  override func draggingEntered(_ sender: NSDraggingInfo) -> NSDragOperation {
    print("Entered")
    let allow = shouldAllowDrag(sender)
    
    return allow ? .copy : NSDragOperation()
    // What does .copy mean? NSDragOperation() means doing nothing.
    // In this config, if the dragging pasteboard has an image then it returns .copy to show the user that you’re about to copy the image. Otherwise it returns NSDragOperation() if it doesn’t accept the dragged items.
    // Does it means .copy just decide the hint that's showed for user?
  }
```

至此我们已经选择出来我们想要的类型。我们也可以在`prepareForDragOperation(_: NSDraggingInfo)` 中选择接受或拒绝，这是我们决定接受或拒绝的最后时机。

### Updating hints when user moves the mouse point

```swift
optional func draggingUpdated(_ sender: NSDraggingInfo) -> NSDragOperation
```

This method provides the destination with an opportunity to modify the dragging operation depending on the position of the mouse pointer inside of the destination view or window object. For example, <u>you may have several graphics or areas of text contained within the same view and wish to tailor the dragging operation</u>, or to ignore the drag event completely, depending upon which object is underneath the mouse pointer at the time when the user releases the dragged image and the `performDragOperation(_:)` method is invoked.

### Process when user releases the dragged item inside the view

我们根据 `draggingInfo` 来决定不同的处理

```swift
override func performDragOperation(_ draggingInfo: NSDraggingInfo) -> Bool {
  
  let pasteBoard = draggingInfo.draggingPasteboard

  //Convert the window-based coordinate to a view-relative coordinate.
  let point = convert(draggingInfo.draggingLocation, from: nil)
  
  //读取的是指定格式的 URL
  if let urls = pasteBoard.readObjects(forClasses: [NSURL.self], options:filteringOptions) as? [URL], urls.count > 0 {
    delegate?.processImageURLs(urls, center: point)
    return true
  }
  //读取的是 image(tiff)
  else if let image = NSImage(pasteboard: pasteBoard) {
    delegate?.processImage(image, center: point)
    return true
  }
  // 读取的是我们自定义的类型
  else if let types = pasteBoard.types, types.contains(NSPasteboard.PasteboardType(rawValue: SparkleDrag.type)),
    let action = pasteBoard.string(forType: NSPasteboard.PasteboardType(rawValue: SparkleDrag.type)) {
    delegate?.processAction(action, center:point)
    return true
  }
  return false
  
}
```



## Creating a Dragging Source

All dragging sources must conform to the `NSDraggingSource` protocol.  We’ll need to supply the data of two different types: a standard *Cocoa* type (an image) and custom type that we create.

### Supplying a Standard Dragging Type

The dragging source will be `ImageSourceView` — the class of the view that has the image.

The class needs to adopt the necessary protocols `NSDraggingSource` and `NSPasteboardItemDataProvider`.

```swift
// MARK: - NSDraggingSource
extension ImageSourceView: NSDraggingSource {
  
  //This method is required by NSDraggingSource. It tells the dragging session what sort of operation you’re attempting when the user drags from the view. In this case it’s a generic operation.
  func draggingSession(_ session: NSDraggingSession, sourceOperationMaskFor context: NSDraggingContext) -> NSDragOperation {
    return .generic
  }
  
}

// MARK: - NSDraggingSource
extension ImageSourceView: NSPasteboardItemDataProvider {

    //This implements the mandatory NSPasteboardItemDataProvider method.
  func pasteboard(_ pasteboard: NSPasteboard?, item: NSPasteboardItem, provideDataForType type: NSPasteboard.PasteboardType) {
    //  TIFF 准备数据，从文件系统获取一张 unicorn 的图
    if let pasteboard = pasteboard, type.rawValue == String(kUTTypeTIFF), let image = NSImage(named:"unicorn") {
      
      //只是做一些图片特效
      let finalImage = image.tintedImageWithColor(NSColor.randomColor())
      let tiffdata = finalImage.tiffRepresentation
      //为 pasteboard 设置数据
      pasteboard.setData(tiffdata, forType:type)
    }
  }
```

#### Start a Dragging Session

In a real world project, the best moment to initiate a dragging session <u>depends on your UI.</u>

Here is a demo hat we'll start the drag on `mouseDown(with:)`.

```swift
override func mouseDown(with theEvent: NSEvent) {
  //1. 依赖于 NSPasteboardItemDataProvider
  let pasteboardItem = NSPasteboardItem()
  pasteboardItem.setDataProvider(self, forTypes: [(kUTTypeTIFF as NSPasteboard.PasteboardType)])

  //2. contens 是 NSImage，是拖放的时候显示的缩略图
  let draggingItem = NSDraggingItem(pasteboardWriter: pasteboardItem)
  draggingItem.setDraggingFrame(self.bounds, contents:snapshot())

  //3.
  beginDraggingSession(with: [draggingItem], event: theEvent, source: self)
}

```

### Dragging Custom Types

#### Declare a custom type

我们定义一下自己操作的类型(其实就是一些字符串，包括 `type`, `action` ):

```swift
enum SparkleDrag {
  static let type = "com.razeware.StickerDrag.AppAction"
  static let action = "make sparkles"
}
```

Dragging source types must be [Uniform Type Identifiers](https://developer.apple.com/library/ios/documentation/FileManagement/Conceptual/understanding_utis/understand_utis_intro/understand_utis_intro.html). These are reverse-coded name paths that describe a data type.

For example, if you print out the value of `kUTTypeTIFF` you’ll see that it is the string *public.tiff*. 

To avoid a collision with an existing type, you can define the identifier like this: *bundle identifier* + *AppAction*. It is an arbitrary value, but you keep it under the private namespace of the application to minimize the risk of using an existing name.

If you attempt to construct a `NSPasteboardItem` with a type that isn’t *UTI*, the operation **will fail.**

#### Select NSDragOperation

我们来到 `AppActionSourceView`:

```swift
// MARK: - NSDraggingSource
extension AppActionSourceView: NSDraggingSource {
  
  func draggingSession(_ session: NSDraggingSession, sourceOperationMaskFor
    context: NSDraggingContext) -> NSDragOperation {
    
    //因为示例教程中不需要拖放至外界，所以可以判断一下操作
    switch(context) {
    case .outsideApplication:
      return NSDragOperation()
    case .withinApplication:
      return .generic
    }
  }
}
```

This code block differs from `ImageSourceView` because you’ll place private data on the pasteboard that has no meaning outside the app. That’s why you’re using the `context`parameter to return a `NSDragOperation()` when the mouse is dragged outside your application.

#### Start a Dragging session

```swift
override func mouseDown(with theEvent: NSEvent) {
  
  let pasteboardItem = NSPasteboardItem()
  //直接 setString 不需要 NSPasteboardItemDataProvider. action 只是一个描述的字符串
  pasteboardItem.setString(SparkleDrag.action, forType: NSPasteboard.PasteboardType(rawValue: SparkleDrag.type))
  
  let draggingItem = NSDraggingItem(pasteboardWriter: pasteboardItem)
  draggingItem.setDraggingFrame(self.bounds, contents:snapshot())
  
  beginDraggingSession(with: [draggingItem], event: theEvent, source: self)
  
}
```

You constructed a pasteboard item and placed the data directly inside it for your custom type. In this case, the data is a custom action identifier that the receiving view may use to make a decision.

You can see how this differs from `ImageSourceView` in one way. Instead of deferring data generation to the point when the view accepts the drop with the `NSPasteboardItemDataProvider` protocol, the dragged data goes directly to the pasteboard.