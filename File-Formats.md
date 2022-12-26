## `.4nsm` File
These files are just basic text files with 4BID-N assembly in them.
They can be run through [My Assembler](https://github.com/Sam36502/4BID-N-Assembly) to generate
a `.4bb` file. At their most basic, these files are just a list of commands with the possibility
of adding comments and using op-codes instead of binary. It also adds a few basic extra features
like defining variable names (as well as pre-defined F-Page address names) and label addresses.

See the repository page for the assembler for more information on its language. Here's an example:

    ;
    ;   Simple program to draw a diagonal line across the screen
    ;
    
    .label loop

        LDA     #1                      ; Set the currently selected pixel on
        STA     _scr_val    _fpage

        LDA     _scr_x      _fpage
        BNE     #$F         #1          ; Stop the program if we've reached the edge
          BRK

        IDC     #1                      ; Increment current X/Y value
        STA     _scr_x      _fpage      
        STA     _scr_y      _fpage

        JMP     loop                    ; Jump back to top of loop

## `.4bb` File
This file format is a fairly compact, easy-to-debug file format for storing
programs which simply stores the program binary. Each command
including a 4-bit instruction and 2 4-bit arguments is stored in 2 bytes with the
high-nyble of the first byte being empty (used to indicate other data in other formats).
The rest of the data is as follows:

    Byte 1:
    0000      Top 4 bits are empty
        0000  Bottom 4 bits of first byte stores the instruction opcode

    Byte 2:
    0000      Top 4 bits are argument 1
        0000  Bottom 4 bits are argument 2

This pattern repeats every 2 Bytes for a total of 512 Bytes for a full program.
Whether empty instructions after the end of the program is stored
is left unspecified, but any reader must be able to handle files shorter than 512 bytes.

## `.4nc` File
This file format is for combining both a program and some stored data to be read from
the "disk". The name is short for "4BID-N Cartridge". It's handy to package the disk data
with the program to allow things like sprites or music data to be easily combined with a game.
The file is the same as for `.4bb` Files (and can be read by the 4BID-N the same as `.4bb` Files)
for the beginning. After the program part, a single byte with a 1 in the highest nyble of the
next byte to indicate a change in format. After this byte, all data is considered the disk data.
When it's read by the 4BID-N, it will overwrite the disk file with this data, so be sure not to
leave any important disk data unsaved!

## `.bin` File
This is the file format read by the disk. It's just regular binary data. When being read by
the 4BID-N, it splits the file by nyble instead of byte.

    ff ff ---> Read as four nybles; each 0b1111