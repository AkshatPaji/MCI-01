# MCI-01

### Modular Control Interface

so basically, MCI-01 is my attempt at making a modular controller which can be used across different projects instead of having to make a new controller every single time.
the idea is to have one main board with multiple module slots, where each slot can take a different type of input module. this way i can switch between joysticks, buttons, switches and other inputs without redesigning the entire thing.

## The idea

the main board is designed around 7 module slots, with a standard connection layout for each of them.

## Design

the entire thing is being designed in KiCad.
each module is supposed to follow the same connection layout so that different modules can be connected to the same slots.
the controller is intended to work with Arduino, which will handle reading the inputs and using them for whatever project it's connected to.

## AI & Research
my approach was to first look things up on the web and then use AI whenever i needed a bit more help understanding or identifying something.
AI was used as a reference and for clearing up confusion, not to generate the entire design. the actual project design and decisions are still mine.

## Time Tracking & Journal

i used **Lapse** to keep track of my work

## How to open

want to take a look at the project or continue working on it?

pretty simple:

1. Download or clone this repository.
2. Make sure you have [KiCad](https://www.kicad.org/) installed.
3. Open the downloaded project folder.
4. Open `MCI-01.kicad_pro` in KiCad.
5. That's it! You can explore the schematic and PCB layout.

   - for modules open the modules folder then select the individual module
   - 
## Why?
i wanted to build something that i could reuse across multiple robotics projects.
making a separate control board for every project gets annoying pretty quickly, so why not just make one that can do multiple things?
anyways, that's MCI-01. let's see how this goes.

---

*designed by [AkshatPaji](https://github.com/AkshatPaji)*
