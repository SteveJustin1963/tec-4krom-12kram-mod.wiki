Welcome to the tec-RAM-STACK wiki!

## Abstract

## Introduction 
the tec1 splits a 4k rom into 2 x 2k parts, 
the ram expands to max of 14k.
this is sufficent to boot a monitor but implactle for more sophisticated os code.
the main goal in taking the tec1 further has been to boot a forth system. to that end at least a 4k rom is need, more is better and also as needed address more ram, but for now 14k is enough.



## Literature Review
TE-12-28


## Observe and Question 
the 4k rom has been split into 2x 2k, it can be combined back into 4k by putting rom-A11 back on the bus. 
now we can shrink forth into 4k and boot


## Theory - Testable
the tec1 adressing is controlled by A13, A12, A11, driving a 8 port decoder 74-138. 

from this 000-111 gives a range of 800-3800 of 2k rams = 14k336 max. the bottom 0000h-7FFh = 4k but as A11-rom is not on the A-bus A10-0 gives 2k of ther rom, switching A11 from logic 0-1 choses high or low 2k.

## Prediction
put rom-A11 on bus, add some gates to address 2k as 4k blocks. this will allow a simple forth to boot

## Method 
Craig Hart; "in that case there is another approach. 
* Leave the '138 wired as is. 
* take an AND gate and hook Y0 and Y1 from the 138 to it. 
* The output of this gate is your ROM /CS. 
* Y2 becomes your RAM /CS 
* and your RAM starts at 0x1000. 
* If you need a second 2K chip, wire it's /CS to Y3 output of the '138."


## Report, figures, tables
https://easyeda.com/editor#id=ca7f0e34e8fe4a03bffd24e4f2ac7bdb

## Results

## Discuss objectively, scientific significance 

## Conclusion 

## Acknowledgements
Craig Hart

## References
https://github.com/SteveJustin1963/tec-BOOKS/blob/master/TE/Mag/talking_electronics_12.pdf


## Iterate, new hypotheses or predictions



## Journal
redesign tec-apus with 4krom/ram stack
maybe add sio or io as well