|Addr     | User | Desc |
|---------|------|------|
|$FFFF8201| MMU | |
|$FFFF8203| MMU | |
|$FFFF820D| MMU | |
|$FFFF8205| MMU | |
|$FFFF8207| MMU | |
|$FFFF8209| MMU | |
|$FFFF820A| GLUE | Synchronization mode(50/60) |
|$FFFF824)| Shifter | Palette / Colour info |
|$FFFF8260| Shifter & GLUE | Resolution (for shifter), 70Hz mode (for GLUE) |

[atari wiki ST/STE Scanlines](https://www.atari-wiki.com/index.php?title=ST_STE_Scanlines)

Notes from Troed about wakestates:

"""
regarding the one cycle difference, here's my notes from when I "discovered" what caused the four wakestates:

GLUE can be offset 0-3 cycles from CPU/MMU
\- all and everything GLUE does is affected

GLUE reads the FREQ register one cycle earlier than the RES register, always

As seen from CPU (Paolo's timings)
WS1 (DL6): screen DE is FREQ 56, RES 56
WS3 (DL5): screen DE is FREQ 56, RES 58
WS4 (DL4): screen DE is FREQ 58, RES 58
WS2 (DL3): screen DE is FREQ 58, RES 60

As seen by GLUE (with the 0-3 offsets)
WS1 (DL6): screen DE is FREQ 56, RES 57
WS3 (DL5): screen DE is FREQ 57, RES 58
WS4 (DL4): screen DE is FREQ 58, RES 59
WS2 (DL3): screen DE is FREQ 59, RES 60

It takes 1 cycle for the above register readings and DE raising

DE is detected by MMU on CPU cycle 60 and it raises LOAD 2 cycles later

62-56 = 6 = DL6
62-57 = 5 = DL5
62-58 = 4 = DL4
62-59 = 3 = DL3

= all (GLUE) wakestates can be explained by GLUE not being on the same cycle as the CPU
"""