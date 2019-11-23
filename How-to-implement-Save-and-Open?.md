## MenuItem

对于 `MenuItem`，它的事件必须绑定到 `FirstRespoder` 上（Control-Drag）。`FirstResponder` 中自带了许多事件，默认被创建的 `MenuItem` 也都绑定了其中的一些事件，我们只需要重写这些事件即可。`FirstResponder` 中的事件可以由 `ViewController` 来重写，于是我们只需要在 `SplitViewController` 中重写即可（一定要写 `@IBAction`）：

```swift
@IBAction func saveMenuItemClicked(_ sender: Any) {
  // do something...
}

@IBAction func openDocument(_ sender: Any?) {
  // do something...
}

@IBAction func newDocument(_ sender: Any?) {
  // do something...
}
```

## NSSavePanel 和 NSOpenPanel

参考教程（和我们的功能关系不大，只是为了找打开 `Finder` 的代码）：https://www.raywenderlich.com/666-filemanager-class-tutorial-for-macos-getting-started-with-the-file-system

得到大概有这么一个流程：

```swift
guard let window = view.window else { return } // get current window

let panel = NSOpenPanel() // create a new panel(finder window)
panel.canChooseFiles = true // configure something
panel.canChooseDirectories = false
panel.allowsMultipleSelection = false
panel.allowedFileTypes = ["gizmo"] // set the allowed file types.

// 发起操作，后面是一个 closure，类似于 arrow function，Swift 允许把最后一个传入的 closure 写在参数外，这样更好看
panel.beginSheetModal(for: window) { (result) in
    if result == NSApplication.ModalResponse.OK {
        let url = panel.urls[0] // get the urls that user selceted
        if let view = self.skView {
            self.loadScene(from: url, presentTo: view) // do something according to the url
        }
    }
}
```

```swift
if let view = self.skView {
    guard let window = view.window else { return }
    
    let panel = NSSavePanel() // Save Panel
    panel.allowedFileTypes = ["gizmo"]
    
    panel.beginSheetModal(for: window) { (result) in
        if result == NSApplication.ModalResponse.OK {
            if let view = self.skView {
                self.saveScene(of: view, to: panel.url!)
            }
        }
    }
}
```

## Save and Load SKScene

由于 `SKScene` 遵守 `NSCoding` 协议，所以可以直接被编码。

### Save

```swift
let data = try NSKeyedArchiver.archivedData(withRootObject: scene, requiringSecureCoding: false)
try data.write(to: url)
```



### Load

`let scene = try NSKeyedUnarchiver.unarchivedObject(ofClasses: [GameScene.self, SKCameraNode.self], from: sceneData) as! GameScene` 必须加上 `SKCameraNode`，不然会报错，不知道为什么。

### 注意

编译器提示我们让 `GameScene`  override `supportsSecureCoding` 并且返回 `true`，照做就是了

```swift
extension GameScene {
    override static var supportsSecureCoding: Bool {
        get {
            return true
        }
    }
}

```

### Code snippets

```swift
extension SplitViewController {
    // MARK: Scene Manager
    func loadScene(from url :URL, presentTo view: SceneView) {
        do{
            let sceneData = try Data(contentsOf: url)
            let scene = try NSKeyedUnarchiver.unarchivedObject(ofClasses: [GameScene.self, SKCameraNode.self], from: sceneData) as! GameScene
            scene.scaleMode = .aspectFit
            view.presentScene(scene)
        } catch {
            print(error)
        }
    }
    
    func createNewScene(presentTo view: SceneView) {
        if let scene = SKScene(fileNamed: "GameScene") {
            // Set the scale mode to scale to fit the window
            scene.scaleMode = .aspectFill
            // Present the scene
            view.presentScene(scene)
        }
    }
    
    func saveScene(of view: SceneView, to url: URL) {
        view.saveScene(to: url)
    }
}
```

```swift
do {
    let data = try NSKeyedArchiver.archivedData(withRootObject: scene, requiringSecureCoding: false)
    try data.write(to: url)
} catch {
    print(error)
}
```



## 事情由谁完成？

ViewController（接收事件）->  SceneView（处理事件）

由于他们之间本身就是关联关系，无需 `delegate`

问题是，打开文件这件事情，应该在哪里完成？ViewController 还是 SceneView？现在保存文件的具体操作是在 SceneView 完成的，因为它是信息专家。但是打开呢？现在的做法是，ViewController 负责打开文件，读取成 Scene，直接交给 SceneView 展示。

