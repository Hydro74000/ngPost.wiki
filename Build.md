<img align="left" width="80" height="80" src="https://raw.githubusercontent.com/disinclination/ngPost/master/src/resources/icons/ngPost.png" alt="ngPost">

# ngPost

## How to Build

### Dependencies
To successfully build the application, ensure that the following dependencies are installed:

- **build-essential**: Includes C++ compiler, libstdc++, make, etc.
- **qt6-default**: Contains Qt6 libraries and headers.
- **qt6-qmake**: Used to generate moc files and create the Makefile.
- **libssl**: Version 1.0.2 or 1.1; it should already be installed on your system.

### Build Process
Follow these steps to build the application:

1. Navigate to the `src` folder.
2. Run `qmake` to prepare the build environment.
3. Execute `make` to compile the application.

Once these steps are completed, the executable **ngPost** should be generated. You can copy it to a location in your PATH to make it accessible from any directory.

### Cross-Platform Compatibility
The application is developed using C++/Qt, allowing it to be built and run on various operating systems, including Linux, Windows, MacOS, and Android. However, releases have been specifically made for:

- Linux x64
- Windows x64 (Windows 7 and above)
- MacOS

For building on other operating systems, it is recommended to install Qt and load the project in QtCreator for the easiest experience.