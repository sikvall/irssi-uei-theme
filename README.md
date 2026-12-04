# IRSSI theme

This is an irssi theme with my favourite colours only.

## Instructions 

1. Install the theme file uei.theme in your .irssi folder.
2. Start the application and enter the following commands:
```
/set colors_ansi_24bit on
/set hilight_color %ZFF87D7
/set theme uei
/save
```
3. Quit the application
4. Set an alias in your rc startup such as:
```sh
alias irssi-uei='printf "\033]11;#00005f\007\033]10;#ffd75f\007"; irssi; printf "\033]111\007\033]110\007"'
```
5. Start with the alias.
6. Enjoy.

> **Note:** Requires Irssi 1.2+ and a terminal with 24-bit truecolor support. If you run Irssi inside `tmux` or `screen`, OSC 10/11 background/foreground sequences require passthrough wrapping to take effect.
