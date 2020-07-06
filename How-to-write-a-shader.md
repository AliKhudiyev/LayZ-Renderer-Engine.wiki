# Shaders

Shaders are written in GLSL and although there are several(5) types of shaders they all need to be written in one file. The file has to be in the right format so that the engine would successfully use it. The right format for writing a "generalized shader" is shown below:

```
<VERTEX SHADER>

// vertex code can be empty as well

<GEOMETRY SHADER>

// geometry code can be empty as well

<RASTERIZATION SHADER>

// rasterization code can be empty as well

<FRAGMENT SHADER>

// fragment code can be empty as well

```

If any shader code is not given then it is going to be compiled and used as an empty code, so, it wouldn't big a problem to leave any shader empty.

*Note:* It is usually a good practice to name the generalized shaders with **.glsl** extension.