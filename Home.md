Welcome to the pathfind wiki!

## What This is About

I heard someone talking about the pathfinding for Laser Squad, or maybe for UFO: Enemy Unknown. He said they'd cheated and used zones where mostly the AI would just move between zones on predictable lines.

So that raised the question, would there have been a viable way to do it without cheating? Thus this repository wants to run as if it's in a Laser-Squad-on-Spectrum environment, so free memory in the single-digits kilobytes *maybe* and 3.5MHz of CPU with z80 (like Intel 8080) instruction set. Running in a fraction of a second (~250ms?) would be fine as the game does a vignette of AI moves after the player turn, but completing in less than one screen refresh cycle (~20ms, enough time for ~70k instructions) would be great.

## TODO

* Implement true 4-bit mode
* Dogfood - straight line mode (no timeouts)

* Drop x/y

* Replace cost sort with plain min
* Drop backwards checks if possible?
* get 250x running fast

* Run with fixed memory size

* Try actual LS maps?