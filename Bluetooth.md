Modern BLE (Bluetooth Low Energy) systems rely on the *Service -> Characteristic* architecture.

Your iPhone can scan for BLE devices advertising **services**, to decide whether to connect to them or not.

A service is like an Object, it contains states, and represents some kind of data or behavior.

Services contain **characteristics**, which are the states of the service. You can configure characteristics to be readable and writable.

In the case of our lamp, we will have one service *Lamp* with three characteristics: *R*, *G*, and *B* (The red, blue, and green values).

Here is a flowchart of how our BLE system will work:

```mermaid
flowchart TD
Peripheral --> Lamp
    subgraph "Client (iPhone)"
    C(Central Manager) --> Peripheral
    end

    subgraph "Server (ESP32)"
    subgraph Services
    Lamp --> R
    Lamp --> G
    Lamp --> B
    subgraph Characteristics
    R
    G
    B
    end
    end
    end
```