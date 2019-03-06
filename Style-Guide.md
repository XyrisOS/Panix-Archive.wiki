# Panix Style Guide (WIP)
This style guide is based on our own preference as the creators of Panix, as well as Google's C++ Style Guide, which can be found [here](https://google.github.io/styleguide/cppguide.html#Self_contained_Headers). This is a living style guide, so it is subject to changes in the future as this project evolves.

Panix will be using C++ 17 with all of the flags specified in the Makefile available in the top directory of the repository. (For those who are too lazy to look this up, here are the following flags:

`-fno-pie -g -ffreestanding -Wall -Wextra -fno-exceptions -m32 -lstdc++ -std=c++17`

Additionally, this project compiles for both macOS Mojave (10.14) and Ubuntu Bionic Beaver (18.0) given the following conditions:
* For macOS, the `i386-elf-gcc` package is installed via [Homebrew](https://brew.sh/).
* For Ubuntu, the GNU C++ Compiler (GCC) is required, but a link to `gcc`, `ld` and `gdb` will need to be created with the format `i386-elf-*` where `*` represents `gcc`, `ld`, and `gdb`.
* For both macOS and Ubuntu, nasm will need to be installed using the appropriate package manager (i.e. `brew` or `apt`). Additionally, `qemu` and `make` will need to be installed in order to properly run, debug, and distribute Panix. Once again, this can be installed using the appropriate package manager.

## Header Files
### Self-Contained Headers

### The #define Guard

### Forward Declarations

### Inline Functions

### Functions and #include Order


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