**Lab Journal - Creating Virtual Machines**

Explanation \
This lab involved creating two different virtual machines (VMs) through VMware Workstation. I was able to follow the documentation about creating a windows 10 VM, which required me to locate a folder from CYBER-SHARE in my file explorer. I was able to use that folder to make a windows 10 VM. Additionally, I had to download an ISO file to create an Ubuntu VM that used Linux. Lastly, I was able to access a remote VDI from viewportal.champlain.edu. 
 \
Terms \
Virtual Machine - A virtual machine is the virtualization or emulation of a computer. 
.iso file - an .iso file is a copy of a disk. It is also called an iso image. 
VDI - Virtual Desktop Infrastructure is the hosting of desktop environments on a central server. 
 \
Things done \
I had to download an .iso file so that I could create a Linux VM. I did this from https://ubuntu.com/download. 
Once I created the VM, I had to set up Ubuntu’s operating system.
I also logged into viewportal.champlain.edu to access the student VMs. I’m hoping that we get to use some of the tools from the other VDIs. 

Github: https://github.com/fosamil0x/SYS-140-SP24/wiki 
Sources Used:
https://en.wikipedia.org/wiki/Virtual_machine
https://www.freecodecamp.org/news/what-is-an-iso-file-explained-in-plain-english/#:~:text=An%20ISO%20file%20is%20an,of%20large%20sets%20of%20data. 
https://www.citrix.com/solutions/vdi-and-daas/what-is-vdi-virtual-desktop-infrastructure.html#:~:text=Virtual%20desktop%20infrastructure%20(VDI)%20is,end%20clients%20over%20a%20network. 


**Lab Journal Entry - Data Types and Representation**

Binary -> Decimal \
I have noticed that there are a couple methods for converting binary numbers to decimal numbers. The way that works best for me is as follows: starting from the rightmost digit, multiply the number that you have there (either a 0 or a 1) by 2 to the power of 0 (2^0). Move one digit to the left, but this time multiply that digit by 2 to the power of 1 (2^1). Continue adding one to the exponent each time that you move to the left. Add all of the numbers that you have gotten together, and you will have a decimal number. For example, take the binary number 0100 1011. If you were to go from left to right, there is a one in the first, second, fourth, and seventh position of the number. This means we multiply 1x2^0, 1x2^1, 1x2^3, and 1x2^6. After adding the answers to each of those pieces together, we would get 75. 
 \
Hex -> Decimal \
This is a very similar process to the one listed above. There are 2 small things that change with Hex. First, we are using both letters and numbers to represent data here. The digits 0-9 represent 0-9, but then we use A for 10, B for 11, C for 12, D for 13, E for 14, and F for 15. Another change is that, instead of 2^x, we use 16^x. Both of these changes are because hexadecimal uses base 16, which means we need 16 characters (0-9 and A-F) to represent all of the possible values in a given place. For example, if we had 2A 3F, we would multiply F, or 15, by 16^0, 3x16^1, A, or 10, by 16^2, and 2x16^3. Adding all of these answers together would give us ​​10815 in decimal. 
 \
Float-Toy \
The only pattern that I noticed was that each of the Hex digits at the end of the number was affected by 4 of the binary bits. The rightmost bit was affected by the four rightmost binary digits, the next hex bit over was affected by the next four binary bits over, and so on and so forth. 

Github: https://github.com/fosamil0x/SYS-140-SP24/wiki/Lab-Journal 


**Lab Journal - The CPU**

_What must you do with data in order for a CPU to perform functions on it?_

A CPU needs to fetch and decode data before performing any functions with it. 

_Where does data go while the CPU is working on it?_

_Data that is being worked with in the CPU is stored in the registers of the CPU._

_What are flags and what are they used for?_

Flags are a way to indicate what is happening with the numbers in the registers. They are used for determining if numbers are equal or not between one register and another. 

