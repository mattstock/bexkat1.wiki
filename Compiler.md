I'm still finding the occasional gap in my GCC port, but it's running more and more complex code with no issues.  The latest was with the Doom port.  It only uses fixed point 16.16 numbers, so easily fits in my design, even without using the FPU features.  The initial port was able to render the menu and the HUD, but the player view itself was a mess.  Turns out that I had two things wrong: I needed to adjust the asr instruction to correctly handle signed values in Verilog, and I needed to add some additional mov opcodes to do zero extension of small values correctly.  Whoops!

I still think that the newlib implementation of doubles is throwing something off, but I don't know where.  As long as I don't use them we're ok.  I also have no idea about any of the trampoline settings and some other GCC settings.  Makes for some fun debugging.


