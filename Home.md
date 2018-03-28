Welcome to the minizip wiki!

**Code Examples**

* [Compressed stream tests](https://github.com/nmoinvaz/minizip/blob/master/test/test.c)
* [Code to copy raw entries from one zip file to another](https://gist.github.com/chenxiaolong/bcbb0835182ef16a25f09db8d99e0619) by chenxiaolong
* [Buffered streaming](https://gist.github.com/chenxiaolong/dbab3fbef51b9d0fa969e220dbb85967) by chenxiaolong

**Resources**

* [PKWARE APP NOTE](https://pkware.cachefly.net/webdocs/casestudies/APPNOTE.TXT)

**OSX Instructions**

To create XCode projects

* `cmake -G Xcode`

**Windows Zlib Installation**

* `cmake -DCMAKE_INSTALL_PREFIX="C:\Program Files (x86)\zlib" .`
* `cmake --build . --config Release --target INSTALL`

Or

* `cmake -DZLIB_LIBRARY:FILEPATH="C:\Program Files (x86)\zlib\lib\zlibstaticd.lib" .`
* `cmake -DZLIB_INCLUDE_DIR:PATH="C:\Program Files (x86)\zlib\include" .`