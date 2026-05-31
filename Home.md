<img align="left" width="80" height="80" src="https://raw.githubusercontent.com/Hydro74000/ngPost/master/src/resources/icons/ngPost.png" alt="ngPost">

# ngPost

Languages: English | [Français](Home-fr)

ngPost v5.4.0 is a high-speed command line and GUI Usenet poster for binaries, designed for secure and efficient data posting. Developed with C++17 and [Qt 6.8.2](https://www.qt.io/blog/qt-6.8.2-released), it features file compression, par2 file generation, a structured post history with article-level resume, and a posting queue for managing multiple uploads.

![ngPost_v5.3.0](https://github.com/Hydro74000/ngPost/blob/master/pics/ngPost_v5.3.0.png?raw=true)

### Overview
The tool can compress files using an external `rar` binary and generate `par2` files prior to posting. For AppImage and Windows users, the application now automatically detects embedded `rar` and `par2` binaries if available. It includes a posting queue feature that allows for the preparation of multiple posts, particularly efficient through the GUI's tab functionality. 

While uploading the current post, the application simultaneously prepares the next one by handling compression and par2 file generation. It offers automation capabilities by scanning folders and posting each file or folder individually after compression, potentially using random archive names and passwords, followed by par2 generation. 

### Documentation map
Start with the path that matches what you want to do:

- **Install or build ngPost**: [Build and install](Build)
- **Set up your config file**: [Configuration](Configuration)
- **Use the CLI**: [Command line usage](Command-Line-Usage)
- **Understand SQLite history and resume**: [History and resume](History-and-Resume)
- **Route only ngPost through a VPN**: [VPN support](VPN-Support)

### Key Features
All the features are [highlighted here](https://github.com/Hydro74000/ngPost/wiki/Features). Some of the prominent ones being:
- **Scoped VPN Support**: route only ngPost traffic through OpenVPN or WireGuard. [Learn more](https://github.com/Hydro74000/ngPost/wiki/VPN-Support).
- **Structured history & article-level resume** (v5.4+): SQLite history, NZB regeneration, and CLI control. [Learn more](https://github.com/Hydro74000/ngPost/wiki/History-and-Resume).
- **Full obfuscation** of the post (UUID subjects/message-IDs).
- **Advanced NFO management**: keep .nfo extensions visible and auto-copy NFO next to NZB.
- **Built-in posting queue**: allows for the addition of items to the queue whilst the queue is processing.
- **Full posting automation**: folder scanning and monitoring.
- **Multithreading**: optimized for modern CPU architectures.
- **Cross-platform**: Native binaries for Linux, Windows, and macOS.

### Getting Started
- **Releases**: [Available here](https://github.com/Hydro74000/ngPost/releases) for Linux, Windows, and macOS.
- **Building**: For building the project yourself, please refer to [the wiki](https://github.com/Hydro74000/ngPost/wiki/Build).
- **Configuration**: [Default paths, migration, and useful keys](https://github.com/Hydro74000/ngPost/wiki/Configuration).
- **Command Line**: [Please visit the wiki](https://github.com/Hydro74000/ngPost/wiki/Command-Line-Usage).

### Thanks
- Matthieu Bruel for the base project.
- [disinclination](https://github.com/disinclination) for previous maintenance.
