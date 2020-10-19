Welcome to the XLEngine wiki!
```
vcpkg install devil enet glew sdl2 --triplet x64-windows
```
Manually Add to C: From External Drive:
```
C:\Program Files (x86)\Windows Kits\10\Lib\10.0.18362.0\um\x64
C:\Program Files (x86)\Windows Kits\10\Include\10.0.18362.0\um\gl
```
1. add `glew32.dll (glew32d.dll - change name)` from vcpkg
2. also add `DevIL.dll, jpeg62.dll, libpng16.dll, tiff.dll` 
3. possibly add the *.pdb with them