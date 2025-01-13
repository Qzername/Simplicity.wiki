> [!NOTE]
> This page covers installation for C# only. I just wanted to note this because I may make more wrappers for more languages in the future. 

As this is still in the early stages of development, I have not published a NuGet package. I intend to do this in the future when I feel the library is ready for it. For now, you’ll need to go through the process of manually adding the DLL to your project. It’s more annoying than difficult.

1. Download DLLs from latest release
2. Link Simplicity.NET to your project
3. Add the other DLLs (assimp's dll and Simplicity.dll)  to your project and ensure they are set to always copy to the output directory.

Alternatively, you can place them where your EXE file is located without adding them to your solution.

4. Create a Shader directory and add two basic shaders: a vertex shader (the file should end with .vert) and a fragment shader (the file should end with .frag). You can find examples of these shaders in the library's examples. Remember to set them to always copy to the output directory.
5. You can now use the library.