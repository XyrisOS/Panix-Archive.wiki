# Panix Style Guide (WIP)
This style guide is based on our own preference as the creators of Panix, as well as Google's C++ Style Guide, which can be found [here](https://google.github.io/styleguide/cppguide.html#Self_contained_Headers). This is a living style guide, so it is subject to changes in the future as this project evolves.

Panix will be using C++ 17 with all of the flags specified in the Makefile available in the top directory of the repository. (For those who are too lazy to look this up, here are the following flags:

`-fno-pie -g -ffreestanding -Wall -Wextra -fno-exceptions -m32 -lstdc++ -std=c++17`

Additionally, this project compiles for both macOS Mojave (10.14) and Ubuntu Bionic Beaver (18.0) given the following conditions:
* For macOS, the `i386-elf-gcc` package is installed via [Homebrew](https://brew.sh/).
* For Ubuntu, the GNU C++ Compiler (GCC) is required, but a link to `gcc`, `ld` and `gdb` will need to be created with the format `i386-elf-*` where `*` represents `gcc`, `ld`, and `gdb`.
* For both macOS and Ubuntu, nasm will need to be installed using the appropriate package manager (i.e. `brew` or `apt`). Additionally, `qemu` and `make` will need to be installed in order to properly run, debug, and distribute Panix. Once again, this can be installed using the appropriate package manager.
* All documentation will be generated using Doxygen. (Once again, this can be installed for both macOS and Ubuntu using their respective package managers). The appropriate Doxygen header will be provided below as an example of how to document classes as well as functions. We recommend installing the "Doxygen Documentation Generator" plugin for Visual Studio Code, which can be found [here](https://marketplace.visualstudio.com/items?itemName=cschlosser.doxdocgen).

## Header Files
Each header file should contain a single given class and should correspond to a given source (implementation) file. There are few exceptions to this, one of which is to have a constant declaration file (i.e. ASCII colors, variable types, etc.) However, exceptions are exceptions and headers should have a corresponding source file most of the time. Additionally, public and private keywords within classes should be indented by four (4) spaces (i.e. one (1) tab) and not be inline with the class keyword.
### Self-Contained Headers
"All header files should be self-contained. Users and refactoring tools should not have to adhere to special conditions to include the header. Specifically, a header should have header guards and include all other headers it needs." (Taken from [Google's Style Guide](https://google.github.io/styleguide/cppguide.html#Self_contained_Headers))
### The #define Guard
All headers should include a #define guard using the style given below. Class names should be unique, so there should be no need to include the file path in the include guard as per standard include guards. This is subject to change in the future (but is unlikely).
```
#ifndef CLASSNAME_H
#define CLASSNAME_H

// #includes go here
// Namespace declaration(s) go here
// Class declaration(s) go here
// Class function declarations go here
// Class variables go here

#endif  /* CLASSNAME_H */
```
### Forward Declarations

### Inline Functions

### Functions and #include Order

### Doxygen Header
```
/**
 * @file *.h
 * @author Keeton Feavel and James Osborne
 * @brief 
 * @version 0.1
 * @date 2019-03-05
 * 
 * @copyright Copyright (c) 2019
 * 
 */
```
Both source and header files need to include this Doxygen header. The `@file` tag should accurately reflect the filename of the associated `.cpp` or `.h` file. The `@brief` tag should provide a brief description of the header and the associated class within. For the source file, the description `[Class-name] definitions file` will suffice. The `@version` and `@date` tags should be updated appropriately as well as the copyright year. ***This section regarding copyright and version is subject to change.***

## Scoping
### Namespaces

### Static and Global Functions

### Local Variables

## Classes
### Constructors

### Inheritance

### Operator Overloading

### Access Control

### Declaration Order

## Functions
### Output Parameters

### Function Length

### Function Overloading

### Default Arguments

### Doxygen Header
For all functions, the following Doxygen header should be used to properly document its parameters and usage. An example function has also been provided.
```
/**
 * @brief 
 * 
 * @param x 
 * @return int 
 */
int function(bool x) {
    return false;
}
```
This header was automatically generated using the "Doxygen Documentation Generator" plugin for Visual Studio, which will automatically generate this header according to this style guide. If you are using a different editor, save the basic header as a code snippet, or keep in mind that the Doxygen header needs to include a `@brief`, `@param` (as appropriate), a `@return` (as appropriate) and must sit directly above the function declaration in the header file.

## Naming Conventions
### General Naming Guidelines

### File Names

### Type Names

### Variable Names

### Constant Names

### Function Names

### Namespace Names

### Enumerator Names

### Macro Names

### Exceptions to Convention

## Formatting Guidelines
### Tabs vs. Spaces
Four (4) spaces are to be used instead of tabs. This is mostly personal preference, but if you're looking for some sort of reason here, then check out [this article](https://stackoverflow.blog/2017/06/15/developers-use-spaces-make-money-use-tabs/).