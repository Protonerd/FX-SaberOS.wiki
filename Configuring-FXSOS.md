Prior to upload code to your Arduino compatible board (DIYino, home brew, etc.) there are a few simple steps to tailor the FX-SaberOS code to fit to your saber prop.

# Saber hardware config
Goto the tab Config_HW.h.
1. First you need to specify which kind of board you are using. Currently the DIYino Prime V1 and the Stardust V2 are supported. Select Prime is using a home-brew board.

`#define DIYINO_PRIME
` or
`#define DIYINO_STARDUST
`
Comment out with `//` the option you do not need.

2. Define how many buttons you have. Currently two setups are supported, a single button setup
`#define SINGLEBUTTON
` or a setup using two buttons (aka 2-buttons)
`//#define SINGLEBUTTON
`

# Saber software config
