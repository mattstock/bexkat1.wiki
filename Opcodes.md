# Opcode Formats

## Key

* rn = register 
* i16 = signed 16-bit constant
* u16 = unsigned 16-bit constant
* i32 = signed 32-bit constant
* u32 = unsigned 32-bit constant
* c16 = signed or unsigned 16-bit constant
* c32 = signed or unsigned 32-bit constant

## Opcode List

* ld.i rn, c16      = immediate register load
* ld.l rn, c32      = immediate register load
* ld rn, u32        = direct register load
* ld.sp rn, i16     = indexed register load from sp+i16 memloc
* st rn, u32        = direct register store to u32 memloc
* st.sp rn, i16     = indexed register store to sp+i16 memloc
* inc rn            = increment rn
* dec rn            = decrement rn
* add ra, rb, rc    = ra gets rb + rc
* add.i ra, rb, i16 = ra gets rb + i16
* add.l ra, rb, i32 = ra gets rb + i32
* xor, xor.i, xor.l
* sub, sub.i, sub.l
* and, and.i, and.l
* or, or.i, or.l
* neg ra, rb        = ra gets ~rb 
* lsl ra, rb        = ra gets rb << 1
* asr ra, rb        = ra gets rb >> 1 with sign extension
* lsr ra, rb        = ra gets rb >> 1
* mov ra, rb        = ra gets rb
* cmp ra, rb        = compare ra, rb, result in ccr
* beq               = if ccr z=0, jump to pc+1+i16
* bge
* bgeu 
* bgt
* ble
* bleu
* blt
* bltu
* bne
* bra i16           = jump to pc+1+i16
* jmp u32           = jump to u32
* ret               = pop new pc from stack
* call u32          = push pc on stack, jump to u32

