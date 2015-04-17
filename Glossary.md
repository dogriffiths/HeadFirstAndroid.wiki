If you want to be a duck, you need to learn how to quack.

![A duck](images/duck.jpg)

Here are some useful phrases to help you converse in Android.

### Dalvik

Dalvik is used to mean one of two things:

- A bytecode format, analogous to (but different from) the Java `.class` bytecode format
- A runtime environment, kind of like the *Java Virtual Machine*

The Dalvik runtime environment was replaced in API 21 with the *Android Runtime*, but the bytecode format is still used in executable files.

### Android Debug Bridge (adb)

This is a server process that runs on your machine and is used to communicate with any connected or virtual Android devices.

Each Android device will run a similar `adb` process, and the two processes will communicate with each other to form a *bridge* between your development machine and the Android machine.

And *Android Debug Bridge* makes it possible to:

- Send files to and receive files from an Android device
- Run commands on the Android device
- Debug apps on the device
- Open a shell on the device
- Read logs on the device

### Android Virtual Device (AVD)

An *Android Virtual Device* is an emulated version of an Android device. AVDs run using an emulator called *QEMU*, and they are *emulated* rather than *simulated*. This means that they can run code that is compiled for the CPU of a real device, like an ARM or Intel processor.

Emulation is a lot slower than simulation and that's why AVDs can be sluggish. You can speed up your device by using Intel's *HAXM* Hypervisor.

### dx

The `dx` command is used to convert compiled Java `.class` and `.jar` files into files in *Dalvik Executable* (`.dex`) format. The `.dex` format is the standard byte-code format used by Android apps. The `dx` command will typically be used to compress all of the Java-compiled code in your app into a single file called `classes.dex`, which will be then be compressed by the `aapt` command.

### aapt

The *Android Asset Packaging Tool* (`aapt`) is kind of like Java's `jar` tool, except instead of compress `.class` files into a zip-like `.jar` file, the `aapt` tool compresses *Dalvik Executable* (`.dex`) files into a zip-like file called an *Android Package* or `.apk` file. The `.apk` file is that standard way to distribute Android apps, and as well as a compiled `classes.dex` file, it will also include all the resource and manifest files that need to be included with your app.
