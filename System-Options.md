## Options
If you want to customise the interface, you can do so with the included `options.json` file.
Options include:
| JSON Key         | Description                                                                                             |
|------------------|---------------------------------------------------------------------------------------------------------|
| `splash_millis`  | How many milliseconds to spend on the splash screen                                                     |
| `pixel_size`     | Side length of the 4BID-N pixels in real pixels                                                         |
| `target_fps`     | What framerate to limit the program to. Helps to see what's actually happening (set to -1 for no limit) |
| `color_fg`       | The colour of foreground pixels                                                                         |
| `color_bg`       | The colour of background                                                                                |
| `color_overlay`  | The colour of the editor overlay                                                                        |
| `editor_overlay` | Whether to have the editor overlay on by default (Should save if turned off with it on)                 |
| `debug_keycodes` | Whether to display the last pressed keycode on the screen (helpful for changing controls)               |
| `debug_mode`     | Makes the program wait for a left-click before going to the next step and shows the current command and acc. state |
| `controls`       | A list of various keys and their keycodes (see `debug_keycodes`)                                        |

## Changing Keyboard Inputs
The easiest way to change which keys do what is to set the `debug_keycodes` option by setting it to `true`
and starting the machine. Then, you can press the keys you want each thing to do and write down what the
keycode is. After that, you can change the respective `kc_...` settings in the controls part of `options.json`.
You can also use `0` to unbind the key.
