I've been using the following manual, command-line based process to package releases. This assumes the dotnet tools are in your PATH.  You also need to know where a copy of `SDL2.DLL` can be found [below, I assume a copy of `SDL2.DLL` exists in the `CivOne` root folder].

An automated process would be a big improvement.

1. In Visual Studio, insure that CivOne builds correctly in Release mode.
2. In a command line window, change directory to the `CivOne\runtime\sdl` folder.
3. Create a "self-contained" package [includes all the dotnet runtime for people who haven't installed dotnet; is much larger]. 
```
dotnet publish --self-contained -c release -r win-x64
copy ..\..\sdl2.dll bin\release\netcoreapp2.1\win-x64\publish
```
4. Create the full release by zipping up the contents of the resulting publish folder (`CivOne\runtime\sdl\bin\release\netcoreapp2.1\win-x64\publish`).
5. Delete the results of step 3: `rmdir /S /Q bin\release\netcoreapp2.1\win-x64`
6. Create the minimal package.
```
dotnet publish --self-contained false -c release -r win-x64
copy ..\..\sdl2.dll bin\release\netcoreapp2.1\win-x64\publish
```
7. Create the minimal release by zipping up the contents of the resulting publish folder (`CivOne\runtime\sdl\bin\release\netcoreapp2.1\win-x64\publish`).
8. Cleanup. `rmdir /S /Q bin\release\netcoreapp2.1\win-x64`

