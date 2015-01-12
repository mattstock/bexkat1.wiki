## 1/11/15

It looks like while the code output by lcc is not particularly tight, most if not all of the basic functions you would expect out of integer C are working.  Tests:

* Signed and unsigned comparisons
* Simple (int, short, char, ptr, array) local (register and stack) variables
* Static local variables (e.g. globals with local scope)
* Simple global variables
* Simple function parameters and return values
* Register save/restore when entering function
* Stack frame management (deep recursive function calls)
* Switch statements
* Integer math ops ( ++, --, +=, -=, +, -, *, %, /)
* Bitwise ops ( |, &, <<, >>, ~)

Things that still need work/testing:

* Floating point operations
* Enumerated types
* Structs

