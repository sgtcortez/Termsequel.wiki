This is the **CMake** tutorial, which aims to help you compile the project!    

# Summary
- [Installation](#Installation)    
- [Compiling Termsequel](#Compiling-Termsequel)    

# Installation
You will need to download the CMake for yourself. You can use a package manager too, if available.   
For information, [check this page](https://cmake.org/download/)

# Compiling Termsequel
You will need a **C++ compiler** first! For information about which [compiler](https://github.com/sgtcortez/Termsequel/wiki/Compilers) to use, take a look.     
By default, **CMake** will get your default compiler(in case, you have gcc and clang, CMake will use the default).     
If you want to override the **compiler**, you can specify the compiler at build time.   

**Example:** Running CMake    
```shell
$ mkdir build
$ cmake -B ./build 
$ cmake --build ./build
```
or
**Example:** Another way
```shell
$ mkdir build
$ cd build
$ cmake ../
$ cmake --build .
```

**Example** Overriding the default compiler    
```shell
$ cd Termsequel
$ mkdir build 
$ cd build  
$ cmake -DCMAKE_CXX_COMPILER=clang++ ../
```


