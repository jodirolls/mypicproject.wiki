A **Data Transfer Instruction** is an instruction that copies data from one file register to another (see SFRs) or stores an explicitly-specified information (see literals) to a file register. Note that in coding for PIC24F, file registers have fixed addresses; only its contents can move. The subject of editing address pointers is beyond the scope of this document.

# Instruction Format (Assembly)

Data Transfer instructions need two _operands_, a source and a destination file register. Sources can be literal data or another file register. The following list of instructions in Assembly shows some of the addressing modes that we usually use.

Legend: _Ws_ is source register, _Wd_ is destination register, _f_ is an address in memory, and _#lit_ is a literal.

## `mov(.b) Ws, Wd`
Copy contents of file register Ws to file register Wd. For example, `mov WREG, W1` moves the contents of `WREG` to `W1`. 

The instruction `mov.b WREG, W1` copies the lower 8 bits of `WREG` and replaces the lower 8 bits of `W1` with it.

For example, suppose `WREG` contains the data `0x1123` and `W1` has `0x45FE`.

`mov WREG, W1` replaces the contents of `W1` with `0x1123`.

`mov.b WREG, W1` replaces the contents of `W1` with `0x4523`.

## `mov(.b) f, Wd` and `mov(.b) Ws, f`
Copy the data stored in memory location `f` and store it in file register `Wd`. In the other case, copy the contents of file register `Ws` and store it in memory location `f`.

For example, suppose `WREG` contains the data `0x1123` and location `0x1000` has `0x45FE`.

`mov WREG, 0x1000` replaces the contents of memory location with address `0x1000` with `0x1123`.

`mov 0x1000, W1` replaces the contents of `W1` with the contents of `0x1000`.

If you add `.b` in the `mov` instruction, the following can happen. Note that in this demonstration, we will also use the upper byte of `WREG` (`0x1001`).

`mov.b WREG, 0x1000` replaces the contents of `0x1000` with `0x4523`.

`mov.b WREG, 0x1001` replaces the contents of '0x1000' with `0x23FE`.

**Note:** This instruction does not replace the memory location of the file register involved.

## `mov(.b) #lit16/#lit8, Wd` and `mov(.b) #lit16/#lit8, f`
Store the 16-bit data `#lit16` in file register `Wd`. In case of `mov.b`, replace the lower byte of file register `Wd` with the 8-bit data `#lit8`. Same thing when memory location `f` is used. Note, however, that storing data in a literal is not a valid instruction.

For example, say we want to store `#0x1111` in `W1` and `0x1000`. 'W1` currently has `0x234E` and `0x1000` has `0x105A`.

`mov #0x1111, W1` will replace the contents of `W1` with `0x1111`.

`mov.b #0x11, W1` will replace the contents of `W1` with `0x2311`.

`mov.b #0x1111, W1` is an invalid instruction.

`mov W1, #0x1111` is an invalid instruction.

*Warning:* To specify that a number is not a memory location, always add the `#-` prefix.

# Application
Data Transfer Instructions are useful when controlling flags and mapping pins.


