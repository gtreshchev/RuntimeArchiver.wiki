![Unreal Archiver Documentation](https://github.com/gtreshchev/UnrealArchiver/raw/main/Resources/Documentation/banner.jpg)

Unreal Archiver is an open-source plugin for archiving and unarchiving files and directories. Currently supports ZIP format.

## How to install
There're two ways to install the plugin:
1. [Through the marketplace (not supported yet)](https://www.unrealengine.com/marketplace/product/unreal-archiver).
2. Manual installation. Select and download [the release](https://github.com/gtreshchev/UnrealArchiver/releases) for the required engine version, extract the archive into your plugins project folder to get the following path: **"[ProjectName] / Plugins / UnrealArchver"**.

## Basic internal description
Plugin uses TDEF low level compressor and TINFL decompressor for zip archives.

## Full example of archiving and unarchiving files
![Full example](https://github.com/gtreshchev/UnrealArchiver/raw/main/Resources/Documentation/fullexample.png)

P.S. If this looks rather confusing to you and you want simpler operations, see the [asynchronous operations example](https://github.com/gtreshchev/UnrealArchiver/wiki/4.-Recursive-operations).