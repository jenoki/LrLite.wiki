# Welcome to the LrLite wiki!

## what’s this?
LrLite is Programmable USB Keyboard development project.
![LrLite example](https://github.com/jenoki/LrLite/blob/master/LrLite.png)
## how this work?
LrLite has 12 buttons and 1 rotator dial, once LrLite connects to PC/Mac, then push button / rotate dial, LrLite predefined code to PC/Mac, that act as PC/Mac keyboard strokes.

## how to define keys?
At This moment, Keyboard definitions are in program source code. 
In future releases, definitions are set by PC/Mac.
Key define can set with Shift/Ctrl/Alt/(Win/Apple) key combinations ,useful for key combination.

## how to build?
LrLite has made from 2 elements.
### 1. Print Circuit Board(PCB)
LrLite is embedded hardware project, that needs Micro-controller on board.
Repository contains PCB board gerber files, 
You can order PCB on manufacturing service(such as elecrow/seeed fusion etc.), using this gerber files.
And solder other electric components. 
Bills of Materials on same folder with Gerber.
### 2. Microcontroller firmware.
Firmware works on micro-controller, Watching whether buttons are pushed , Sending keycords to PC/Mac via USB...blah,blah,blah.

## What Equipments is needed?
### 1. ST micro 'ST-Link/V2' programmer debugger.
Used for programming STM32 chip.(key definitions also)
It's enough with chap ST-V2 clone.