# Prerequisites

It is expected that you have written a SwiftUI app before, and are familiar with fundamental Swift/SwiftUI concepts.

To get started:
- [Swift - 100 Days of Swift](https://www.hackingwithswift.com/100)
- [SwiftUI - Apple Tutorials](https://developer.apple.com/tutorials/swiftui)

Helpful links:
- [SwiftOnTap](https://swiftontap.com)
- [Apple Documentation](https://developer.apple.com/documentation/technologies)

# Setting up the Project

Create a new XCode project, with the target being an iOS app.

## Bluetooth permissions

Navigate to the "Info" pane in target settings.

![](../assets/project%20-%20info.png)

Then, click the small plus button at the bottom.

![](../assets/project%20-%20plus.png)

Look for "Privacy - Bluetooth Always Usage Description" and "Privacy - Bluetooth Peripheral Usage Description".

![](../assets/project%20-%20attrs.png)

Find the attributes you just added, and set the value property to "Can this app communicate with Bluetooth peripherals?" and "Grant Bluetooth access" as shown.

![](../assets/project%20-%20text.png)

## Organizing

Create the groups "Views" and "Models", populated as shown.

![](../assets/project%20-%20organize.png)

# Views and Models

It is good practice to partition your SwiftUI apps into *Views* and *Models*.

## Views

The views, of course, are the UI. All code for structuring the UI should be within the Views. Views should not contain much imperative code, or state management.

## Models

The models should house our states and behaviors (i.e variables and functions). Think of them as regular old Objects, the only special property being that the Views usually reflect the state of the model.

# Beginning our Model

This project really only requires one model, the model for our Lamp. As such, in `LampModel.swift`, we will define the class `LampModel`.

Our lamp model will be responsible for a lot, in addition to that of a normal model. Our model will also be the delegate object for the `CBCentralManager` and `CBPeripheral` objects that facilitate Bluetooth communication. As such, our model inherits a lot:

```swift
class LampModel: NSObject, ObservableObject, CBCentralManagerDelegate, CBPeripheralDelegate { }
```

*Remember to import `SwiftUI` and `CoreBluetooth`*

We are going to skip over the Bluetooth stuff for now, and just set up the basics so we can set up our Views as soon as possible.

Our lamp model must contain a *color* attribute that the View can use as a *Binding*. This way, there is bidirectional state control between the View and Model.

In our `LampModel` class, let's create our color attribute.

```swift
// backend color components
private var R: CGFloat = 0
private var G: CGFloat = 0
private var B: CGFloat = 0

// front-facing color interface
var color: Color {
    get { Color(.sRGB, red: R, green: G, blue: B) }
    set(newColor) {
        if let components = UIColor(newColor).cgColor.components {
            R = components[0]
            G = components[1]
            B = components[2]
        }
    }
}
```

You may have expected `color` to be `@Published`, as I just said we want to use it as a *Binding*, but for reasons that will be explained later, we need to store the color as 3 values (R, G, and B) and provide a way for a `Color` type to be used by the View. So `color` needs to be a computed property, and computed properties cannot be Bindings, so we will have to manually inform the Views when `color` changes, but we will worry about that later.

We have enough to start working on our main View now.

# PanelView

This View is the main view of our app. It allows the user to pick a color for the lamp to be.

Navigate over to `PanelView.swift`.

We will provide our lamp object to the View as an `EnvironmentObject` like so:

```swift
struct PanelView: View {
    @EnvironmentObject var lamp: LampModel

    var body: some View {
        Text("Hello, World!")
    }
}
```

You may notice that the preview stops working at this point, you can fix this by providing the environment object to the view:

```swift
struct PanelView_Previews: PreviewProvider {
    static var previews: some View {
        PanelView()
            .environmentObject(LampModel())
    }
}
```

This View will be a `NavigationView` as we want to use `NaviagtionLink` to allow for the traversal of pages.

Inside the `NavigationView` will will have a `List` of the items we which to display in the View, which are simply: a status text, a color picker, and a link to another page.

```swift
NavigationView {
    List {
        Section("Status") {
            HStack {
                Image(systemName: "lightbulb")
                Text("Lamp")
                Spacer()
                Text("Connected")
                    .foregroundColor(.blue)
            }
        }
        
        Section("LED Control") {
            ColorPicker("Color picker", selection: $lamp.color, supportsOpacity: false)
        }
        
        Section("Advanced") {
            NavigationLink(destination: DebugView().environmentObject(lamp)) {
                Text("Debug info")
            }
        }
    }
    .navigationTitle("Controls")
}
.navigationViewStyle(.stack)
```

Notice how we use `$lamp.color` as the binding for the `ColorPicker`. This is how the View connects with the model.