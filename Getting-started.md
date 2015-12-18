### Known issues

Random number generation is not implemented yet.

### Install required software

You need Ubuntu 15.10 64-bit to run the prebuilt version. (Other versions of Linux are not supported at this time)

If you don't have Android SDK's ADB, `sudo apt-get install android-tools-adb`

Install [Android NDK](http://developer.android.com/ndk/downloads/index.html) - version r10e Linux 64-bit

### Configure NDK and linker

run
`export ANDROID_NDK_HOME=/path/to/ndk`

### Install and run SwiftAndroid

Extract the downloaded file:

`tar xf swift_android_2015-12-12.tar.xz`

Write a simple Hello World program, and save it as hello.swift.

Now, try building the executable:

`swiftandroid/bin/swiftc-android hello.swift`

### Run the resulting executable

Push the executable and all its dependent libraries to the Android device.

There's a script that will do this for you: run

`swiftandroid/bin/swift-android-push hello`

to push hello and the libraries to /data/local/tmp

Run the executable, passing LD_LIBRARY_PATH to where the executable and libraries are saved

`adb shell LD_LIBRARY_PATH=/data/local/tmp /data/local/tmp/hello`

### Issues, problems?

Please report any issues to the [issue tracker](https://github.com/SwiftAndroid/swift/issues)
