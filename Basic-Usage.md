When the system starts up you'll be presented with the splash screen
briefly and then you'll have the option to either edit or run the
current program.

The basic controls are based on the "Player-1 controller" mapped
as follows by default

            up 'W'                  Y-btn 'L'
    left 'A'    right 'D'    X-btn 'K'    B-btn 'J'
           down 'S'                 A-btn 'H'

You can select options using the up/down buttons. To select an option, use the player 1
button A (`H` by default). To return to the main menu you can press 'Backspace'. 'Esc' closes
the program entirely, so be careful if you haven't saved your program yet!

## Editor
When you open the editor you'll see an empty field on the left and a 2-pixel "scrollbar" on
the right which indicates the page of the program you're viewing. By using the up/down buttons
you can scroll around the program. By left-clicking in the field on the left you can flip pixels
which each represent bits in the program. Each of the 16 lines on the left side of the screen
represents a single command to the CPU with the leftmost 4 bits representing the instruction
and the following two groups of 4-bits showing the two arguments passed to the instruction.
See [[CPU Instructions]] for more information on what instructions to use here.
By pressing the B-button (`J` by default) you can toggle an overlay to make it easier to see
where the columns/rows are.
To save or load a program, press the X-button (`K` by default) to load from a file or Y-button
(`L` by default) to save to a file. See [[File Formats]] to know more about the different file
formats the system can save to and load from.
With 16 pages of 16 instructions your program can be, at most, 256 commands.

## Running
If you have entered the commands you want and your program is complete, you can return to
the main menu with `Backspace` and select the run option to execute it. Any changes to the
screen will be shown on the screen.