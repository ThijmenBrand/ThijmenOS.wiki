### Application Window
An application window in ThijmenOS context is considered the ApplicationWindow class in the [client code](https://github.com/ThijmenBrand/ThijmenOS/blob/master/Client/src/providers/gui/applicationWindow/applicationWindow.ts) this application window is part of the process the created it and is a resource assigned to the process.

**Creating an application window**
An application window is created by the [WindowBuilder](https://github.com/ThijmenBrand/ThijmenOS/blob/master/Client/src/providers/gui/applicationWindow/windowConstructor.ts) class. This class is responsible for generating the frame the application content will live in and rendering the actual application content.

A window is created by creating an instance of this WindowBuilder class and providing the needed parameters to the constuctor which are the parameters defined in the [WindowOptions](https://github.com/ThijmenBrand/ThijmenOS/blob/master/Client/src/types/WindowTypes.ts) interface. Afterwards you can call the `Constuct` method which will return an instance of an application window

**Process and window communication**
All processes have something called a [MessageQueue](#Message%20Queue)

### Message Queue