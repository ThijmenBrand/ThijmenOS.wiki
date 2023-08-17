### Application Window
An application window in ThijmenOS context is considered the ApplicationWindow class in the [client code](https://github.com/ThijmenBrand/ThijmenOS/blob/master/Client/src/providers/gui/applicationWindow/applicationWindow.ts) this application window is part of the process the created it and is a resource assigned to the process.

**Creating an application window**
An application window is created by the [WindowBuilder](https://github.com/ThijmenBrand/ThijmenOS/blob/master/Client/src/providers/gui/applicationWindow/windowConstructor.ts) class. This class is responsible for generating the frame the application content will live in and rendering the actual application content.

A window is created by creating an instance of this WindowBuilder class and providing the needed parameters to the constuctor which are the parameters defined in the [WindowOptions](https://github.com/ThijmenBrand/ThijmenOS/blob/master/Client/src/types/WindowTypes.ts) interface. Afterwards you can call the `Constuct` method which will return an instance of an application window

**Process and window communication**
the application window communicates to the underlaying process through a message bus registered to the namespace of the window handle. this means the process can listen for incoming messages from the window as well as send messages to the window through this method.

### Message Queue
**message queue namespaces**
A message queue namespace is the idenfitication of a particular message queue, a process can create different message queues that live on different namespaces, this is in order to seperate messages from different communications.

Then there is the global namespace which is used by the system to communicate to the process and is created upon process creation. in order to read messages from this namespace you do not need to provide a namespace.

### DLL
I want it too. A file with code that is loaded into memory and which programs then can use. Such as a dialog box or some other thing.