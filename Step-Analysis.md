                  <<< First steps(Building Virtual box) >>>

Download the virtual box  program and create a version of the operating system (Mint Linux)

                 <<< Second steps(Building Boot_loader) >>>

open the terminal and write the following:

1-Install nasm and qemu by typing the following command:

sudo apt-get install (nasm)

sudo apt-get install (qemu)

(Sometime the version need to update by command :sudo apt update)

2. We create a desktop folder called MYOS and add the document boot.s

3- Compile the code by command: 
 
nasm -f bin boot .s -o boot.bin

4- Run the code by command: sudo qemu-system-x86-64 boot.bin

                 <<< Third steps(Building Kernel) >>>

On the Linux mint In virtual box you need the other tools:

1-GNU GRUB (Linux mint is installed on virtual box)

2- GCC (assembly language)

3- xorriso (creates, loads, manipulates ISO)

4- Grub-mkrescue (this package internally calls the xorriso functionality to build an ISO image.)

5- Qemu (Emulator to boot our kernel in virtual machine)


some command must written  on terminal:

gcc --version    [to know version of the gcc must be 6.4 or more]

man as           [the description of GNU]

sudo apt-get install xorriso   [to install xorriso]

man xorriso       [the description of xorriso]

man grub-mkrescue  [the description of grub]

sudo apt-get install qemu  [to install qemu (emulation)]


Then open the terminal and write the following:

inside the desktop  MyOS:

1-Creation document on MyOS folder called grub.cfg

2-Creation document on MyOS folder called kernel.h

3-Creation document on MyOS folder called kernel.c

4-Creation document on MyOS folder called linker.ld

These files are for reading from the keyboard

6-Creation document on MyOS folder called Keyboard .h

7-Creation document on MyOS folder called char.h

8-Creation document on MyOS folder called char.c

9-Creation document on MyOS folder called types.h

10-Creation document on MyOS folder called utiles.c

11-Creation document on MyOS folder called utiles.h

#Finally Open the terminal of MyOS and write (sh run.sh) to run all of these documents   

                   <<< Last Steps(User Interface) >>>

We need to update kernel.c to contains an application

( Welcome screen-Authentication screen-Calculate age - array_sum_max -power )
