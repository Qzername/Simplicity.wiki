> [!NOTE]
> This page covers installation for C# only. I just wanted to note this because I may make more wrappers for more languages in the future. 

As this is still in the early stages of development, I did not publish a NuGet package. I plan to do this in the future when the library is ready for it. For now, you’ll need to manually add the DLL to your project. It’s more annoying than difficult.

1. Download DLLs from latest release
2. Link Simplicity.NET to your project
3. Add the other DLLs (assimp's dll and Simplicity.dll)  to your project and ensure they are set to always copy to the output directory.

Alternatively, you can place them where your EXE file is located without adding them to your solution.