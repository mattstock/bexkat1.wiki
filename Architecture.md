# CPU Design

I've gone through a few iterations on the design, both as part of the trial and error learning process, and as I wanted to add new options.  Here are the current key features:

* 32-bit address bus (byte addressable)
* 32-bit data bus
* Big endian (actually has unsupported little endian support in both assembler in CPU core)
* 32-bit opcodes, with an optional 32-bit arg
* Addressing modes: inherent, direct, PC indexed, register indexed

At the moment, the majority of the opcodes have source and destination as registers and simple load and store operations.  There are 32 general purpose 32-bit registers.  At the moment, %30 is used as the frame pointer, and the stack pointer is handled by special opcodes, and %15 is the return value for function calls.  All arguments are pushed onto the stack, though I may change that to registers eventually.  We have 4-byte alignment that needs to take place for memory fetch and store.  The CPU supports byte addressable memory, and so there are byte enable signals and bytelane flow.

# Implementation

Unlike a few hardcore folks, I'm implementing my design in an FPGA.  I believe it will allow me to focus on the parts of the design I find most interesting, and allow me to skip the "where is that broken wire?" drudgery.  I started the work on a Terasic DE1 board, and while the CPU itself can still run on that system (as well as something far smaller most likely), I've moved to the Terasic DE2i-150 board and the Altera Cyclone IV family.

## Exceptions

Exception handling is quite primitive at this point.  I have a simple vector block defined for interrupts, and currently only the reset address is defined.  There is support to remap the base of the vector table, and so I anticipate remapping this into RAM in most system configs.  No other interrupts are defined right now, but the main trick left is to implement stack push before jumping into the ISR, and defining a few new opcodes to enable and disable interrupts.

## Protected mode

A protection bit/supervisor mode is defined, with a separate stack pointer.  It is effectively unused at the moment, but once I finish with exceptions I'll return to this.

## Memory protection

There is no memory protection at the moment.  There is a simple bus controller that does arbitration and hadles the memory map, but that's it.

## Caching and Pipelining

No caching or pipelining at the moment.  The design is still being fleshed out, so adding additional complex behaviors at this time will likely make my head explode.

# Machine

Building a CPU isn't enough, you need to define the machine that it lives in.  In addition to several memory flavors I/O, and indicators from the FPGA board, I have attached a 32x16 RGB LED matrix, a rotary encoder (with RGB LED indicator and pushbutton), a 16x2 LCD text module, and a SpeakJet phoneme-to-speech chip.  This should give my machine plenty of interesting I/O to work with. 

 