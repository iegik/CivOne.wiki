# How to build and run on Linux?

I recommend you use Visual Studio Code for development, as it will automatically format the files in the right way. If you wish to contribute code, please use Visual Studio Code.

## Building with Visual Studio Code
* You need to install the .NET Core 2.0, available here: https://www.microsoft.com/net/learn/get-started/linuxubuntu
* You also need to install the C# for Visual Studio Code (powered by OmniSharp) extension, which will automatically be recommended once you open the project
* Open the project folder with Visual Studio Code
* VScode will ask you to Restore depencencies, click on the Restore button
* To build the project, press Ctrl+Shift+B
* To build and run the project, press F5
* Under the debug tab, there's a couple of options available:
	- Launch Game will run the game normally
	- Launch Setup will start the game with the Setup screen
	- Launch Demo will show a demo screen
	- Launch Free will start the game without loading game data files
	- Launch Win32 is not usable on Linux
	- Launch OpenTK will launch the OpenTK runtime, which is no longer maintained

## Building and running without Visual Studio Code
* You need to install the .NET Core 2.0, available here: https://www.microsoft.com/net/core#linuxubuntu
* Open a terminal and browse to the CivOne folder
* Open the runtime folder that you intend to use:
```
cd runtime/sdl
```
* The first time, you need to run the following command:
```
dotnet restore
```
* After that, you can build the project by typing:
```
dotnet build
```
* You can run the project by typing:
```
dotnet run
```

## Building and running with JetBrains Rider (TODO)
...
