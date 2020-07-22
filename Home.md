# **LayZ Renderer Engine**

Welcome to the **LayZ Renderer Engine** wiki! The engine is to render both 2 and 3-dimensional shapes and it is written in C/C++.

## How to install

To install the engine download the source code from the GitHub page(click [here](https://github.com/AliKhudiyev/LayZ-Renderer-Engine)). After downloading the source code you have two options to go with:

1. Build the project from scratch with your favourite compiler
2. Use precompiled binaries for Linux/MacOS/Windows

### Linux installation
Type in the terminal:

```
sudo apt-get install libglfw3-dev
sudo apt-get install libglew-dev
```

To build the project from scratch open up the terminal from the project folder and use the commands below:

```
cd build
cmake ..
make
```

To use precompiled binaries all you need to do is to link the libraries with your project. All necessary header files are provided in include directory inside the project folder. You can everything except *include* and *lib* from the project folder and you are good to go.

### MacOS installation

You should install [brew](https://brew.sh/) first and then type in the terminal:

```
brew install glfw3
brew install glew
```

To build the project from scratch open up the terminal from the project folder and use the commands below:

```
cd build
cmake ..
make
```

### Windows installation
Don't do anything and it'll be all fine someday... (Because project contains precompiled binaries and include files for windows already :))

If you are using *Visual Studio* then you can just load the project in there and build it from scratch. However, if you are using another IDE such as CLion then you have to run the CMake after loading the project in the IDE. After running the CMake you have to run the makefile and it will build the project from scratch.

## How to use

After the correct setup, you should be able to easily include all necessary header files or just a single header file called *layz.h*.

```
#include <layz.h>

using namespace std;

int main() {

   auto win = lyz::graphics::Win("LayZ", 640, 480);
   auto renderer = lyz::graphics::Renderer::getRenderer();

   auto rectangle = lyz::graphics::Rectangle(0.0, 0.0, 1.0, 1.0);
   rectangle->setColor(LYZ_COLOR3(0.0, 1.0, 1.0));

   while (win->isRunning()) {
      renderer->store(rectangle);
      renderer->draw();
      
      win->onUpdate();
   }

   return 0;
}
```

## How to uninstall

To uninstall the engine use the *uninstallation* script provided in the project directory. It is going to uninstall all the project files and unset all the modified environment variables which would remain as set if you uninstalled the project by yourself.