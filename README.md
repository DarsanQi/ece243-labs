# ECE243 computer organization labs

Avinav Bhandari and I worked through these labs on the Nios II processor for ECE243 at the University of Toronto. We started with a few values in registers and ended up drawing moving boxes and lines on a VGA screen. Each part is its own little program for the DE1-SoC.

## What I worked on

I wrote the Lab 3 routine that walks through a list of 32-bit words, counts the ones and zeros in each word, and keeps the largest count of each. In Lab 4, I wrote an LED counter you can pause with a pushbutton. I also worked on the timer setup and pushbutton handling for the interrupt-driven version in Lab 5. You can follow the progression in the [bit counter](lab3/part3.s), the [polling version](lab4/part2.s), and the [interrupt version](lab5/part3.s).

## Try a lab

For Lab 2, I adapted the course’s maximum-search example to scan a list of 15 numbers. It’s a quick way to try the code without a board.

1. Copy [the Lab 2 maximum search](lab2/part1_big.s) into the editor in [CPUlator for the Nios II DE1-SoC](https://cpulator.01xz.net/?sys=nios-de1soc).
2. Select **Compile and Load**. In the disassembly, set a breakpoint on the instruction at `iloop`, then select **Continue**.
3. At the breakpoint, register `r11` and the memory word at `result` should both hold `0xCA` (202). Change one of the numbers in the list to 250 and try again. The new result should be `0xFA`.

## Lab index

| Lab | What we worked on | Example |
| --- | --- | --- |
| [1](lab1/) | Register arithmetic and loops | [Add two registers](lab1/part2.s) |
| [2](lab2/) | Searching lists and loading word- and byte-sized values | [Search a table of byte-sized grades](lab2/part2_2.s) |
| [3](lab3/) | Bit operations, subroutines, and the stack | [Count ones and zeros across a list](lab3/part3.s) |
| [4](lab4/) | Memory-mapped pushbuttons, LEDs, and timer polling | [Pause an LED counter](lab4/part2.s) |
| [5](lab5/) | Seven-segment displays and handling hardware interrupts | [Timer and button interrupt handlers](lab5/part3.s) |
| [6](lab6/) | Working with pushbuttons and audio in C | [Send input audio to the output](lab6/part2.c) |
| [7](lab7/) | Drawing pixels, swapping framebuffers, and animating lines | [Double-buffered VGA animation](lab7/part3.c) |
