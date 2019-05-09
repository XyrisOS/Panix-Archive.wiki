# Defining the Panix μKernel Development Plan
Micro-Kernels, by definition, are designed to keep as little code in real-mode and to reduce the number of tasks the kernel implements. Everything which can feasibly be placed in userland should be. This includes drives, and all other low-level processes which interact with hardware. The benefit of having a micro-kernel architecture comes from the outstanding ability to recover from a process crash. So, given that the eventual goal is to have Panix be a micro-kernel, how are we going to meet this goal?

## Minimum Requirements ([Link](https://en.wikipedia.org/wiki/Microkernel#Essential_components_and_minimality))
> As a microkernel must allow building arbitrary operating system services on top, it must provide some core functionality. At a minimum, this includes:
> - some mechanisms for dealing with address spaces, required for managing memory protection
> - some execution abstraction to manage CPU allocation, typically threads or scheduler activations
> - inter-process communication, required to invoke servers running in their own address spaces

## The Process
1. Complete the WYOOS tutorial series (at minimum to the point where multiple processes are implemented).
2. Transition keyboard, mouse, and pci drivers away from the kernel by refactoring the DriverManager class.
3. Refactor any necessary classes to also be a userland process.
4. Remove all unnecessary c-stdlib functions which went unused in the kernel.
5. Add memory protection to the WYOOS multitasking implementation.
6. Add inter-process communication to Panix (either through our own design or by modifying the WYOOS code)
7. Add threads???

Granted, this is a fairly high-level overview of what we need to do to transition Panix to a micro-kernel, but every plan has to start somewhere, and Panix isn't that far into development, so there's still a lot to design before we can even begin to refactor the kernel.