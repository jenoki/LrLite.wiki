# Welcome to the LrLite wiki!

## what’s this?
LrLite is Programmable USB Keyboard development project.
![LrLite example](https://www.flickr.com/photos/47436932@N05/46365168971/)
## how this work?
LrLite has 12 buttons and 1 rotator dial, once LrLite connects to PC/Mac, then push button / rotate dial, LrLite predefined code to PC/Mac, that act as keyboard strokes.

## how to define keys?
Now keyboard definitions are in program source code. 
In future releases, definitions are set by PC/Mac.

## how to build?
LrLite has made from 2 elements.
### 1. Print Circuit Board(PCB)
LrLite is embedded hardware project, that needs Microcontroller on board.
Repository contains PCB board gerber files, 
You can order PCB on manufacturing service(such as elecrow/seeed fusion etc.), using this gerber files.
And solder other electric components.
### 2. Microcontroller firmware.
Firmware works on microcontroller, watching whether buttons are pushed , sending keycords to PC/Mac via USB...blah,blah,blah.

