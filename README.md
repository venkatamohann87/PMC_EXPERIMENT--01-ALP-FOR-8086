# EXPERIMENT--01-ALP-FOR-8086
## Name : VENKATA MOHAN N
## Roll no : 212224230298
## Date of experiment : 06.12.2026



## Aim:
To Write and execute ALP on fundamental arithmetic and logical operations
## Components required: 
8086  emulator 
## Theory 
Running The Emulator (emu8086) Intro 8086 Microprocessor Emulator, also known as EMU8086, is an emulator of the program 8086 microprocessor. It is developed with a built-in 8086 assembler. This application is able to run programs on both PC desktops and laptops. This tool is primarily designed to copy or emulate hardware. These include the memory of a program, CPU, RAM, input and output devices, and even the display screen. There are instructions to follow when using this emulator. It can be executed into one of the two ways: backward or forward. There are also examples of assembly source code included. With this, it allows the programming of assembly language, reverse engineering, hardware architecture, and creating miniature operating system (OS). The user interface of 8086 Microprocessor Emulator is simple and easy to manage. There are five major buttons with icons and titles included. These are “Load”, “Reload”, “Step Back”, “Single Step”, and “Run”. Above those buttons is the menu that includes “File”, “View”, “Virtual Devices”, “Virtual Drive”, and “Help”. Below the buttons is a series of choices that are usually in numbers and codes. At the leftmost part is an area called “Registers” with an indication of either “H” or “L”. The other side is divided into two, which enables users to manually reset, debug, flag, etc. What is 8086 emulator emu8086 is an emulator of Intel 8086 (AMD compatible) microprocessor with integrated 8086 assembler and tutorials for beginners. Emulator runs programs like the real microprocessor in step-by-step mode. it shows registers, memory, stack, variables and flags.


 ## Running the Emulator :
1.	Download and install emu8086 (www.emu8086.com) It is usually installed in C:\EMU8086 subfolder in the “Windows” directory
2.	  Run  emu8086 icon (on the desktop or in the c:\EMU8086 folder of window) It has green color 
3.		write the code for the appropriate program for ADDITION,SUBTRACTION, MULTIPLICATION,  DIVISION operations 
4.	 Compile the program and check for the errors 
5.	Run (once there is no syntax error) 
6.	Click OK to see/view the output of your program on the Emulator screen. 
7.	After running the program, another menu screen will be displayed, where you have the option to “View” symbol table,
8.	 
![image](https://user-images.githubusercontent.com/36288975/189273263-d65baae9-4b8f-4723-afb3-c0ffa4052b04.png)
9.	Click on emulate to start emulation 
![image](https://user-images.githubusercontent.com/36288975/189273273-9bb36ec1-e2e8-4892-8d35-37707332bfdc.png)
10.	If no errors are found click on run the program and check the status of various flags in the flags tab as shown below 
![image](https://user-images.githubusercontent.com/36288975/189273277-113a2a33-4a40-4ff8-95a5-ecd3a1f504fe.png)
## Programs for arithmetic  operations (16 bit)
ADD:
~~~
Org 100h
Mov ax, [1100h]
Mov bx, [1102h]
add ax,bx
Mov [1200h], ax
Mov [1202h], dx
hlt
~~~
SUBTRACT:
~~~
Org 100h
Mov ax,[1100h]
Mov bx,[1102h]
sub ax,bx
Mov [1200h], ax
Mov [1202h], dx
hlt
~~~

MULTIPLY:
~~~
Org 100h
Mov ax, [1100h]
Mov bx, [1102h]
mul bx
Mov [1200h], ax
Mov [1202h], dx
hlt
~~~
DIVIDE:
~~~
Org 100h
Mov ax, [1100h]
Mov bx, [1102h]
div bx
Mov [1200h], ax
Mov [1202h], dx
hlt
~~~
## Output  

<img width="1920" height="1020" alt="Screenshot 2026-11-05 105147" src="https://github.com/user-attachments/assets/6db5962b-1eac-4842-9733-cd9bdc0cfd59" />

<img width="1920" height="1020" alt="Screenshot 2026-11-05 104926" src="https://github.com/user-attachments/assets/ae4a4bcb-e6dd-46d3-a856-9ac1360b3bc0" />

<img width="1920" height="1020" alt="Screenshot 2026-11-05 104728" src="https://github.com/user-attachments/assets/40dc9461-d54d-489e-9d78-913335bf2909" />

<img width="1920" height="1080" alt="Screenshot 2026-11-05 104529" src="https://github.com/user-attachments/assets/8e2fd97e-32f6-4322-bad1-126e4e6cf0a7" />


## Programs for logical  operations (16 bit)

AND:
~~~
ORG 100H
MOV AX,[1100H ]
MOU BX,[1102H]
AND AX, BX
MOV [1200H], AX
HLT
~~~
OR:
~~~
ORG 100H

MOV AX, [1100H ]
MOU BX, [1102H]
OR AX, BX
MOU [1200H], AX

HLT
~~~
XOR:
~~~
ORG 100H

MOV AX, [1100H ]
MOU BX, [1102H]
XOR AX, BX
MOV [1200H], AX

HLT
~~~
NOT:
~~~
ORG 100H

MOU AX, [1100H]
NOT AX
MOV [1200H], AX

HLT
~~~
## Output  

<img width="1920" height="1020" alt="Screenshot 2026-11-05 141336" src="https://github.com/user-attachments/assets/77eea7f7-bad2-49fb-aef5-7a79246de309" />

<img width="1920" height="1020" alt="Screenshot 2026-11-05 141507" src="https://github.com/user-attachments/assets/2dbdd97d-d8da-46a0-8be2-847274220d68" />

<img width="1920" height="1020" alt="Screenshot 2026-11-05 141559" src="https://github.com/user-attachments/assets/7f3b7053-24c6-4569-8926-12957f12d9a0" />

<img width="1920" height="1020" alt="Screenshot 2026-11-05 141752" src="https://github.com/user-attachments/assets/87d37c2c-a732-46cf-a842-6a69db320f6c" />

## Result :

Thus, The Programs are executed successfully









