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

![](assets/project%20-%20info.png)

Then, click the small plus button at the bottom.

![](assets/project%20-%20plus.png)

Look for "Privacy - Bluetooth Always Usage Description" and "Privacy - Bluetooth Peripheral Usage Description".

![](assets/project%20-%20attrs.png)

Find the attributes you just added, and set the value property to "Can this app communicate with Bluetooth peripherals?" and "Grant Bluetooth access" as shown.

![](assets/project%20-%20text.png)

## Organizing

Create the groups "Views" and "Models", populated as shown.

![](assets/project%20-%20organize.png)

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
class LampModel: ObservableObject { }
```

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

This View will be a `NavigationView` as we want to use `NavigationLink` to allow for the traversal of pages.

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

If you preview this View now, you should see our list, with a functional color picker.

![](assets/view%20-%20color%20picker.png)

# Bluetooth Functionality

Let's update our model to handle Bluetooth communication with the lamp.

In `LampModel.swift` import SwiftUI and CoreBluetooth.

```swift
import SwiftUI
import CoreBluetooth
```

Update our class definition to inherit some more protocols:

```swift
class LampModel: NSObject, ObservableObject, CBCentralManagerDelegate, CBPeripheralDelegate {
    ...
```

Now we are going to add some more member variables for using Bluetooth:

```swift
// CB objects
var centralManager: CBCentralManager!
var peripheral: CBPeripheral?
```

- The `CBCentralManager` allows us to essentially control the Bluetooth module on our iPhone. We can scan for peripherals advertising certain services, handle events, etc.
- The `CBPeripheral` let's us interact with a connected Bluetooth peripheral. We can read and write to characteristics, subscribe to notifications, etc.

The reason our model inherits `CBCentralManagerDelegate` and `CBPeripheralDelegate` is because our model *will be* the delegate object for both. Meaning, we will write the functions that are called on certain events, such as connection and disconnection, on characteristic value update, etc.

```swift
// UUID and characteristic organization
let SERVICE_UUID: CBUUID = CBUUID(string: "d692a318-2485-4317-9cef-794a22ee7a3f")

var characteristics: [String: CBCharacteristic] = [:]

let characteristic_key: [CBUUID: String] = [
    CBUUID(string: "57393a70-64a7-4d66-9892-9280a6b68bfd"): "R",
    CBUUID(string: "acde099b-8769-4d12-a924-4aef77cdcb5f"): "G",
    CBUUID(string: "411c9a4e-69e5-4b95-b3b1-5fae8b071514"): "B"
]

// UI interface variables
@Published var connected: Bool = false
@Published var loaded: Bool = false
```

- `SERVICE_UUID` is just a constant used to reference the service UUID we chose when writing the firmware for the ESP32.
- `characteristics` is a dictionary mapping the name of the characteristic, to it's corresponding object. This allows us to easily access our characteristics, for reading and writing values and such.
- `characteristic_key` allows us to easily check if a discovered characteristic is one that we care about, and append it to the `characteristics` dictionary.
- `connected` and `loaded` are all simple flags to indicate to the UI what state to be in, we will use them later.

---

Next we will write our first function, the constructor!

```swift
override init() {
    super.init()
    centralManager = CBCentralManager(delegate: self, queue: nil)
}
```

As you can see, it is rather simple. All we needed to do was attach to the central manager, and assign ourselves as the delegate.

## Event Handlers

Since we are the delegate of the central manager and peripheral, there are many event handlers for us to write. We will go through them one by one.

### Central Manager

#### didUpdateState

```swift
func centralManagerDidUpdateState(_ central: CBCentralManager) {
    switch central.state {
    case .poweredOff:
        print("Is Powered Off.")
    case .poweredOn:
        print("Is Powered On.")
        startScanning()
    case .unsupported:
        print("Is Unsupported.")
    case .unauthorized:
        print("Is Unauthorized.")
    case .unknown:
        print("Unknown")
    case .resetting:
        print("Resetting")
    @unknown default:
        print("Error")
    }
}
```

When the central manager's state changes (or we just attach to it) this function is called. We decide what to do based on the state of the central manager.

As you can see, `.poweredOn` is the state we care about. We immediately start scanning for the lamp with a call to  `startScanning()` which we will write soon.

#### didDiscover peripheral

```swift
func centralManager(_ central: CBCentralManager, didDiscover peripheral: CBPeripheral, advertisementData: [String : Any], rssi RSSI: NSNumber) {
    
    print("Discovered peripheral: \(peripheral)")
    
    self.peripheral = peripheral
    
    centralManager.connect(self.peripheral!)
}
```

When we discover the lamp, we assign our `peripheral` object to be the discovered peripheral, and connect to it.

#### didConnect peripheral

```swift
func centralManager(_ central: CBCentralManager, didConnect peripheral: CBPeripheral) {
    print("Connected!")
    
    self.peripheral!.delegate = self
    self.peripheral!.discoverServices([SERVICE_UUID])
    
    stopScanning()
    
    // inform UI
    withAnimation {
        connected = true
    }
}
```

When we called `centralManager.connect(self.peripheral!)`, upon success, this function was called.

We assign the delegate of the peripheral to ourselves, and instruct it to discover available services (we are looking for our lamp service).

We tell the central delegate to stop scanning with a call to `.stopScanning()`, and inform the UI that we have connected to the lamp.

#### didDisconnect peripheral

```swift
func centralManager(_ central: CBCentralManager, didDisconnectPeripheral peripheral: CBPeripheral, error: Error?) {
    print("Disconnected.")
    
    self.peripheral = nil
    
    // inform UI
    withAnimation {
        connected = false
        loaded = false
    }
    
    startScanning()
}
```

We set `peripheral` back to `nil`, and tell the UI that the lamp is no longer connected.

We resume scanning for the lamp.

#### Helpers

Now let's write those helper functions:

```swift
func startScanning() {
    print("Scanning")
    centralManager.scanForPeripherals(withServices: [SERVICE_UUID])
}

func stopScanning() {
    centralManager.stopScan()
}
```

### Peripheral

Now that we have assigned the delegate of the peripheral to ourselves, let's implement the event handlers.

#### didDiscoverServices

```swift
func peripheral(_ peripheral: CBPeripheral, didDiscoverServices error: Error?) {
    guard let services = peripheral.services else { return }
    
    print("Discovering services...")
    
    for service in services {
        print("Service: \(service)")
        peripheral.discoverCharacteristics(nil, for: service)
    }
}
```

First we make sure that the peripheral does in fact have services.

Then, for each service we discovered, we query the peripheral for the characteristics of each service, which will call the next function as they are discovered.

#### didDiscoverCharacteristicsFor service

```swift
func peripheral(_ peripheral: CBPeripheral, didDiscoverCharacteristicsFor service: CBService, error: Error?) {
    guard let characteristics = service.characteristics else { return }
    
    print("Discovering characteristics for service: \(service)")
    
    for characteristic in characteristics {
        print("Characteristic: \(characteristic)")
        print("\t- R/W: \(characteristic.properties.contains(.read))/\(characteristic.properties.contains(.write))")
        
        if let name = characteristic_key[characteristic.uuid] {
            print("\t- Characteristic key: \(name)")
            self.characteristics[name] = characteristic

            self.peripheral?.readValue(for: characteristic)
        }
    }
    
    if characteristics.count == characteristic_key.count { // discovered all expected characteristics
        // inform UI
        withAnimation {
            loaded = true
        }
        
        // spawn daemon updater thread
        DispatchQueue.global().async {
            self.updatePeriodic()
        }
    }
}
```

Naturally, we first check that there are in fact characteristics available.

Then, for each characteristic, we do the following:
1. Check that the discovered characteristic is one we expect (is it in our dictionary).
2. If it is, then we read its value (calling the next function).

After processing each characteristic, we check that our characteristics dictionary is what we expect (it should be filled with all of the expected characteristics, no more, no less).

If it is, we inform the UI to proceed, and spawn a background task for sending the color values to the lamp (we will implement later).

#### didUpdateValueFor characteristic

```swift
func peripheral(_ peripheral: CBPeripheral, didUpdateValueFor characteristic: CBCharacteristic, error: Error?) {
        guard let data = characteristic.value else { return }
        
        switch characteristic_key[characteristic.uuid] {
        case "R":
            R = loadColor(data: data)
        case "G":
            G = loadColor(data: data)
        case "B":
            B = loadColor(data: data)
        default:
            print("Updated value for invalid characteristic.")
        }
        
        // inform UI to update to reflect computed property (color) change
        objectWillChange.send()
    }
```

*Note: Typically, this function will be used to continuously let us know what the characteristic values of the peripheral are, if the device changed them and we wanted to read them. In the case of the lamp, the only time we want to do this is upon first connecting to it, so if it had a color set before we connect, the UI displays that color, and we do not override it.*

Once again, we first make sure the characteristic value exists.

Then we check which variable to update with that value based on which characteristic updated (we will write `loadColor` later).

If you remember, back in [Beginning our Model](https://github.com/AdinAck/EnVision-Tutorial-Lamp/wiki/App#beginning-our-model), I mentioned that

~~~
we will have to manually inform the Views when `color` changes
~~~

We are doing that here. As we receive a new value for R, G, or B, we know that the `color` attribute will need to be recomputed for the UI to reflect the change. To ensure this, we call `objectWillChange.send()`.

### More Helpers

#### updatePeriodic

```swift
private func updatePeriodic() {
    while connected {
        Thread.sleep(forTimeInterval: 0.25)
        
        for (key, value) in zip(["R", "G", "B"], [R, G, B]) {
            guard let _ = peripheral else { return }
            peripheral?.writeValue(Data([UInt8(value * 255)]), for: characteristics[key]!, type: .withResponse)
        }
    }
}
```

This is the function we spawned back in [didDiscoverCharacteristicsFor service](https://github.com/AdinAck/EnVision-Tutorial-Lamp/wiki/App#diddiscovercharacteristicsfor-service).

Every so often (0.25 seconds) we write the currently selected color value to the peripheral.

If we did this with `.onChange` rather than a slow loop like this, the peripheral would be flooded with new colors to display, and would severely lag behind realtime.

#### loadColor

```swift
private func loadColor(data: Data) -> CGFloat {
    return CGFloat(
        data.withUnsafeBytes({ (rawPtr: UnsafeRawBufferPointer) in
            return rawPtr.load(as: UInt8.self)
        })
    ) / 255.0
}
```

This function converts the raw bytes received over Bluetooth into a number from 0 to 1.

---

All done! Our lamp model is complete :)

The model:
- Encapsulates the state of the lamp
- Searches for and connects to the lamp
- Handles all necessary Bluetooth events
- Provides interfaces for the UI to read and write to the lamp

# Final Touches

At this point, the UI *will* work somewhat, but may be a bit unstable due to the UI assuming the lamp is connected.

Let's make it such that `PanelView` is only visible when the lamp is connected and loaded.

In `ContentView.swift`, we will initialize our lamp model with:

```swift
@StateObject var lamp = LampModel()
```

In the body, we will use an `if` statement to decide whether or not to display `PanelView` based on the value of `lamp.loaded`. If it is loaded, we display it, and provide it with the lamp model. Otherwise, we display a `ProgressView`.

```swift
if lamp.loaded {
    PanelView()
        .environmentObject(lamp)
} else {
    VStack {
        Spacer()

        HStack {
            Spacer()

            VStack {
                ProgressView()
                    .padding()
                
                Text(lamp.connected ? "Connected. Loading..." : "Looking for device...")
                    .font(.caption)
                    .foregroundColor(.secondary)
            }

            Spacer()
        }

        Spacer()
    }
}
```

---

At this point, your app is just about done, you may have noticed the `DebugView` in the project tree and `NavigationLink`, this displays some useful information, such as the connected peripheral name, number of discovered characteristics, information about each characteristic, etc.

I will leave the development of this View as an exercise for you, you can do it. And if you can't... the code is in this repository for you to copy (and learn from). But the hard stuff has been done already.

Now you have reached the end of this project, and if you like you can check out the other EnVision tutorials.

Enjoy your lamp!

\- Adin Ackerman