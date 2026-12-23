# Third-party components

## Qt and Qt for Python

4IM3 Studio and 4IM3 Player use Qt 6.12.0, PySide6 Essentials 6.12.0, and Shiboken6 6.12.0 under the GNU Lesser General Public License, version 3. Qt and Qt for Python are copyright The Qt Company Ltd. and their respective contributors. The full [LGPL v3](licenses/LGPL-3.0-only.txt) and [GPL v3](licenses/GPL-3.0-only.txt) texts are included.

The `qt-sources` folder in the Windows ZIP contains the Qt Base, Qt SVG, Qt Image Formats, and Qt for Python 6.12.0 source archives. Qt for Python contains the sources for both PySide6 and Shiboken6. The archives also contain build files and notices for code included in those modules. [Qt third-party attributions](https://doc.qt.io/qt-6.12/licenses-used-in-qt.html) and [Qt for Python attributions](https://doc.qt.io/qtforpython-6/licenses.html) describe the upstream components.

### Replace Qt or the Python bindings

1. Close Studio, Player, and any game windows. Make a copy of the extracted application or game directory.
2. Build a compatible 64-bit Windows Qt 6.12.0 release with MSVC 2022. Use the matching PySide6 and Shiboken6 sources if you are modifying the bindings. Match the Qt DLL and plugin build when replacing both. [Build Qt on Windows](https://doc.qt.io/qt-6.12/windows-building.html) · [Build Qt for Python](https://doc.qt.io/qtforpython-6/building_from_source/index.html).
3. In `_studio_runtime` or `_player_runtime`, replace the relevant `Qt6*.dll` files in the runtime root and any matching plugin DLLs in `PySide6/plugins`. For a bindings change, replace the matching `PySide6` and `shiboken6` package files and their `pyside6.abi3.dll` and `shiboken6.abi3.dll` libraries as applicable. Keep the existing names and relative paths. An exported game has `_player_runtime` beside its executable.
4. Launch the executable in the copied folder. Each executable loads the runtime files from its own package directory.

Recipients may modify these LGPL libraries and reverse engineer the application as needed to debug those modifications, as provided by the LGPL. Exported Windows games include the Player runtime, Qt source archives, and notices. Keep them with the game when sharing it.

## Other runtime components

| Component | License and project information |
| --- | --- |
| CPython | [Python license](licenses/CPython.txt) |
| LuaJIT | [LuaJIT license](licenses/LuaJIT.txt) and [project source](https://luajit.org/download.html) |
| PyInstaller bootloader | [PyInstaller license and bootloader exception](licenses/PyInstaller.txt) |
| OpenSSL 3.0.18 | [OpenSSL license](licenses/OpenSSL.txt) |
| libffi 3.4.4 | [libffi license](licenses/libffi.txt) |
| Mesa 11.2.2 and LLVM 3.6.2 | The Windows software OpenGL fallback uses Mesa llvmpipe with LLVM. The `qt-sources` folder includes the upstream sources and their license files. [Qt's Mesa build information](https://wiki.qt.io/MesaLlvmpipe) |
| Microsoft Visual C++ runtime | [Microsoft redistributable documentation](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist) |
