This directory is used to store the BGE/UPBGE runtime. You can basically copy 
and paste the content of Blender/UPBGE installation folder into the specific 
platform directory.

## Folder: engine/Windows32 and engine/Windows64
Should contain the engine runtime files for the Windows platform. Some engine 
files are not needed in the final release of the game, so you can delete these 
files. Below there is a relation of the NEEDED files for the engine to run 
properly on Windows:

```
engine/WindowsXX/2.xx/python/*
engine/WindowsXX/blenderplayer.exe
engine/WindowsXX/OpenAL32.dll
engine/WindowsXX/OpenColorIO.dll
engine/WindowsXX/SDL2.dll
engine/WindowsXX/avcodec-57.dll
engine/WindowsXX/avdevice-57.dll
engine/WindowsXX/avformat-57.dll
engine/WindowsXX/avutil-55.dll
engine/WindowsXX/libsndfile-1.dll
engine/WindowsXX/pthreadVC2.dll
engine/WindowsXX/python35.dll
engine/WindowsXX/swresample-2.dll
engine/WindowsXX/swscale-4.dll
```

Although all the files inside `engine/WindowsXX/2.xx/python/` directory are 
needed, you can safely delete the `engine/WindowsXX/2.xx/python/lib/test/` 
directory in order to save some additional megabytes. All other files CAN be 
safely deleted (including `engine/WindowsXX/blender.exe` executable, 
`engine/WindowsXX/2.xx/datafiles/` and `engine/WindowsXX/2.xx/scripts/` folders).

## Folder: engine/Linux32 and engine/Linux64
Should contain the engine runtime files for the Linux platform. Some engine 
files are not needed in the final release of the game, so you can delete these 
files. Below there is a relation of the NEEDED files for the engine to run 
properly on Linux:

```
engine/LinuxXX/2.xx/python/*
engine/LinuxXX/blenderplayer*
```

Some files and directories can be safely deleted as mentioned on the
[Windows section](#folder-enginewindows32-and-enginewindows64) section above.