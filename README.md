# 65c02 script

Addresses are written as either binary or hexadecimal with H or B prefixes

i.e:

> 6502script

```6502
acc.a.load{HFF}.a
acc.a.load{B11111111}.a
nop ...
```

The addressing mode is written at the end of the line.

i.e:

> 6502script

```asm
acc.y.load{H8FA7}.ax
mem.a.comp{HFF}.zp
nop ...
```
