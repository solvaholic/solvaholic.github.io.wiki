@solvaholic's notes about getting started 3D printing.

# WIP 3D Printing

Get a [printer](https://www.monoprice.com/product?p_id=21711) and [filament](http://a.co/4Ro67jw).

[Make](https://www.tinkercad.com) or [get](https://www.thingiverse.com/) your model (an `.stl` file, for example).

Slice your model and print it, with [Cura](https://ultimaker.com/en/products/ultimaker-cura-software) and [OctoPrint](https://www.raspberrypi.org/blog/octoprint/).

[Do more!](https://mpselectmini.com/start)

## Hardware

[Printer: MP Select Mini 3D Printer V2](https://www.monoprice.com/product?p_id=21711) ([User's Manual](https://downloads.monoprice.com/files/manuals/21711_Manual_180207.pdf))

[Filament: HATCHBOX PLA 3D Printer Filament](http://a.co/4Ro67jw)

Also get some cleaning filament.

If you want to use OctoPrint, then you'll probably want to run it on a Raspberry Pi or something you can leave connected to your printer.

## Software

### [Cura](https://ultimaker.com/en/products/ultimaker-cura-software)

Use a slicer, like Cura, to produce a `.gcode` file with the exact instructions your printer will follow to print the model described in your `.stl` file.

Your slicer needs to know a lot about how your printer will work. Monoprice provides profiles that tell Cura all about the Select Mini.

You'll also use the slicer to add supports where needed (because it's hard to print on air).

Plan to invest in some trial-and-error as you get to know your printer.

### [OctoPrint](https://octoprint.org/)

Use OctoPrint to control your printer. Your printer can run a `.gcode` file itself, but OctoPrint gives you a handy user interface and lotsa features you'll appreciate later.

[OctoPi](https://octopi.octoprint.org/) is available to get you up and running OctoPrint on a Raspberry Pi quickity quick.

## Notes

In mid-March 2018 I picked up a Monoprice Select Mini 3D Printer V2 and some filament. After investing just a few hours getting everything together my son and I printed our first pieces. :tada:

Beyond what I've written above, here are some notes about that experience:

- Assume the bed is not level when you receive your printer. Make or find a good test pattern and test your calibrations by printing.
- Sometimes it's really, really difficult to pry your parts off the bed. Be careful, and be patient.
- If you tell your slicer to put a raft under your object, plan to run several tests to get the settings OK.
  - Specifically: It can can be hard to find the right air gap between the raft and your object. Too far and you get sloppy work; Too close and you're stuck to the raft.
- It should also be possible to have OctoPrint slice your model for you. Let's explore that.
- What finishing supplies make sense?
