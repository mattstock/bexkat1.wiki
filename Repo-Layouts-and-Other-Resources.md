# GitHub Repos

I have the work on this project currently split into three repos.  The main FPGA design and any local tools, target code, etc, will live in [bexkat1](https://github.com/mattstock/bexkat1).  I'm currently retargeting binutils to provide cross-assembler and linker support for the CPU, and so I have forked the existing GNU repo for that as [binutils-bexkat1](https://github.com/mattstock/binutils-bexkat1).  I used the LCC compiler as the initial C compiler for the system, and so I have a fork of that repo as [lcc](https://github.com/mattstock/lcc).  Now I'm using the [GCC compiler](https://github.com/mattstock/bexkat1-gcc) and [newlib](https://github.com/mattstock/bexkat1-newlib).

# Resources
Some good stuff:

* [Home Brew CPU](http://www.homebrewcpu.com/) - Inspiration
* [LCC](https://sites.google.com/site/lccretargetablecompiler/Home) - Compiler code and book
* [GGX/Moxie](http://atgreen.github.io/ggx/) - A good introduction to retargeting GNU tools


