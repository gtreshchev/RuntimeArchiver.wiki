![Runtime Archiver Documentation](https://github.com/gtreshchev/RuntimeArchiver/raw/main/Resources/Documentation/banner.jpg)

Runtime Archiver is an open-source plugin for archiving and unarchiving files and directories. Currently supports Zip, Oodle, Tar, LZ4 and GZip formats.

## How to install
There are two ways to install the plugin:
1. [Through the marketplace](https://www.unrealengine.com/marketplace/product/runtime-archiver).
2. Manual installation. Select and download [the release](https://github.com/gtreshchev/RuntimeArchiver/releases) for the required engine version, extract the archive into your plugins project folder to get the following path: **"[ProjectName] / Plugins / RuntimeArchver"**. Afterward, regenerate the project files and rebuild the project.

## Basic internal description
Plugin uses TDEF low level compressor and TINFL decompressor for zip archives.<br>
The tar archiver complies with the [basic specification](https://www.gnu.org/software/tar/manual/html_node/Standard.html) but does not include additional fields like Magic, Version, UName/GName, and others. It only supports files and directories.

## Full example of archiving and unarchiving files
![Full example](https://github.com/gtreshchev/RuntimeArchiver/raw/main/Resources/Documentation/fullexample.png)

P.S. If this looks rather confusing to you and you want something simpler, check out the [async operations example](https://github.com/gtreshchev/RuntimeArchiver/wiki/3.-Async-operations).