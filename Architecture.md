# CPU Design

The design is somewhat flexible at this point, but a few things have emerged as important to have right away, and others that I may tack on later.  Here are the current key features:

* 32-bit address bus (byte addressable)
* 16-bit data bus
* Big endian
* Variable-width opcodes:
* 16-bit opcode
* 16-bit opcode w/16-bit relative address
* 16-bit opcode w/32-bit absolute address
* 16-bit opcode w/16-bit immediate value
* 16-bit opcode w/32-bit immediate value
* 32-bit opcode

I considered a stack-based processor for a little while, but decided that I'd start with something traditional, and once I had this sorted out I might try getting a stack system together with a nice forth compiler.  So at the moment, the majority of the opcodes have source and destination as registers, a few that allow operations on local memory, and simple load and store operations.  There are 32 general purpose 32-bit registers.  Due to the byte addressability within the CPU but the 16-bit memory width, we have a 2-byte alignment that needs to take place for memory fetch and store.  I will likely need to implement 8-bit low/high handling relocations to deal with 8-bit operations.

In the future, I may add additional opcodes for double words and/or floating point operations.  I also have not yet exposed the special registers like the stack pointer, even though call and return opcodes exist.  There are also opportunities to add pipelining and other speed improvements, but it's unlikely I'll go there.  More likely is to add a protected mode of some form to allow support for a real multitasking OS.

# Implementation

Unlike a few hardcore folks, I'm implementing my design in an FPGA.  I believe it will allow me to focus on the parts of the design I find most interesting, and allow me to skip the "where is that broken wire?" drudgery.  I'm starting with the Terasic DE1 board, which has the Altera Cyclone II FPGA on it along with a variety of useful peripherals.  While this chip is a little long in the tooth from a production standpoint, it is quite inexpensive and the bundle of memory and IO it comes with is very convenient.

# Machine

Building a CPU isn't enough, you need to define the machine that it lives in.  In addition to several memory flavors I/O, and indicators from the FPGA board, I have attached a PS/2 keyboard, a 32x16 RGB LED matrix, a rotary encoder (with RGB LED indicator and pushbutton), a 16x2 LCD text module, and a SpeakJet phoneme-to-speech chip.  This should give my machine plenty of interesting I/O to work with. My memory map so far looks like this:

    Monitor ROM:     ffc00000-ffffffff
    LED Matrix:      ff400100-ff4013ff
    Keyboard:        ff400030-ff40003f
    Serial1:         ff400020-ff40002f
    Serial0:         ff400010-ff40001f
    Encoder:         ff401000-ff40000f
    Flash:           fe000000-fe3fffff
    SDRAM:           00800000-00ffffff
    SRAM:            00000000-0007ffff       

There is plenty of gaps to add more if needed.  I also considered having the switches on the DE1 be able to relocate some of these as needs change.  For example, the monitor ROM is currently synthesized within the FPGA to make it convenient for initial testing.  For "production," I will likely want to swap the flash in at the top of memory and have it hold the monitor/bios code.
 