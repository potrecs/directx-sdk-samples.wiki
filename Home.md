Open ComputeShaderSort11\ComputeShaderSort11_2017_Win10.sln in VS 2017
Build Debug or Release in x64 (better Debug to see more variables under debugger)
In ComputeShaderSort11 project properties -> Debugging -> working directory -> set to "..\ThirdParty\Shaderator"
Put breakpoint anywhere in ComputeShaderSort11.hlsl shader file
Press F5 to Debug

![](http://oi65.tinypic.com/358dwm1.jpg)

VS will start regular debugging session and you will be able to debug the .hlsl shader code as C++ code. You can see all variables when you add them to watch.
CPU shader is obviously very slow. The intention is to provide tools for faster Computer Shader development.

![](http://oi67.tinypic.com/1zp6rvc.jpg)