The F-Page (memory page 15) is reserved for special hardware access such as the input states and
screen access. These special addresses are as follows:

| Binary | Hex | Name                    | Description                                     |
|--------|-----|-------------------------|-------------------------------------------------|
| 0000   | 0   | Player 1 D-Pad          | The state of Player 1's D-Pad (DURL)            |
| 0001   | 1   | Player 1 Buttons        | The state of Player 1's Buttons                 |
| 0010   | 2   | Player 2 D-Pad          | The state of Player 2's D-Pad (DURL)            |
| 0011   | 3   | Player 2 Buttons        | The state of Player 2's Buttons                 |
| 0100   | 4   | Screen X                | Horizontal position on the screen to access     |
| 0101   | 5   | Screen Y                | Horizontal position on the screen to access     |
| 0110   | 6   | Pixel Value             | The value of the pixel at the selected position |
| 0111   | 7   | Screen Options          | Options for how to operate the screen           |
| 1000   | 8   | Sound Volume            | Sets the volume of the beeper                   |
| 1001   | 9   | Sound Pitch             | Sets the pitch of the beeper (See table below)  |
| 1010   | A   | Sound Options           | Options for how to operate the sound            |
| 1011   | B   | Random Value            | A pseudo-random number                          |
| 1100   | C   | Disk Address N2         | The high-nyble of the disk address              |
| 1101   | D   | Disk Address N1         | The middle-nyble of the disk address            |
| 1110   | E   | Disk Address N0         | The low-nyble of the disk address               |
| 1111   | F   | Disk Data               | The data at the provided disk address           |

### Controllers
The console accepts input in the form of 4-directional buttons and 4 regular buttons, the
state of which is stored in a pair of nybles for each player. (Player 1 and 2's controllers
are simply mapped to different keys on a keyboard)

Directional Pad (D-Pad)
| Place | Digit | Key   |
|-------|-------|-------|
| 1s    | 000X  | Left  |
| 2s    | 00X0  | Right |
| 4s    | 0X00  | Up    |
| 8s    | X000  | Down  |

Buttons
| Place | Digit | Key      |
|-------|-------|----------|
| 1s    | 000X  | A-Button |
| 2s    | 00X0  | B-Button |
| 4s    | 0X00  | X-Button |
| 8s    | X000  | Y-Button |

### Screen Control
The X & Y position variables select a position on the screen which can then be read or written
from/to the Pixel Value memory address.
Extra options/operations can be activated with address `0x7`:
The highest bit (8s-place) sets whether to clear the screen and the
next higest bit (4s-place) sets whether to invert the screen.

**Lower 2 bits:**
| Binary | Function                   |
|--------|----------------------------|
| 00     | Pixel-Mode addressing      |
| 01     | Horizontal-Mode addressing |
| 10     | Vertical-Mode addressing   |
| 11     | Square-Mode addressing     |

These addressing modes change what section of the screen is selected by the X & Y coordinates.

By default, it's in pixel-mode, which only selects a single pixel at the given position and
sets the value to either 1 or 0 depending if it's on or off.

The other modes select a whole nyble (4-bits) of pixels in different arrangements.
Horizontal and Vertical select a line of 4 pixels starting at the given position and moving
right or down respectively:

    X=3, Y=2
    
    -------...
    -------...
    ---XHHH...
    ---V---...
    ---V---...
    ---V---...
    ..........

The bits of the nyble selected start with the most-significant-bit at the selected
position.

Square-Mode selects a 2x2 square with its top-left corner at the given position:
    
    X=3, Y=2
    
    -------...
    -------...  Bits:
    ---XS--...      84
    ---SS--...      21
    -------...
    -------...
    ..........

The order of these operations is that the screen is first cleared and/or inverted,
then the pixel value address (`0x6`) is updated with the current value on the screen,
before finally - after the next program instruction has run - the value at the pixel value address (`0x6`) is written to the screen

## Sound
The console has basic audio output which can be set to a certain pitch and volume and
plays continuously. The volume is simply a range from zero/off up to a maximum of the
program's master volume (as defined in `options.json`). The pitch is one according to the following table:
(The octave is set by sound options below)

| Binary | Hex | Note |
|--------|-----|------|
| 0000   | 0   | A    |
| 0001   | 1   | Bb   |
| 0010   | 2   | B    |
| 0011   | 3   | C    |
| 0100   | 4   | Cs   |
| 0101   | 5   | D    |
| 0110   | 6   | Ds   |
| 0111   | 7   | E    |
| 1000   | 8   | F    |
| 1001   | 9   | Fs   |
| 1010   | A   | G    |
| 1011   | B   | Gs   |
| 1100   | C   | A    |
| 1101   | D   | Bb   |
| 1110   | E   | B    |
| 1111   | F   | C    |

### Sound Options
The sound options let you select which waveform and octave you're working in.

The upper 2 bits of this nyble select the waveform as follows
| Bits | Nr. | Wave     |
|------|-----|----------|
| 00   | 0   | Square   |
| 01   | 1   | Triangle |
| 10   | 2   | Sawtooth |
| 11   | 3   | Noise    |

The lower 2 bits select the octaves as follows:
| Bits | Nr. | Octave | Lowest Note | Highest Note |
|------|-----|--------|-------------|--------------|
| 00   | 0   | 2      | A1          | C3           |
| 01   | 1   | 3      | A2          | C4           |
| 10   | 2   | 4      | A3          | C5           |
| 11   | 3   | 5      | A4          | C6           |
    
