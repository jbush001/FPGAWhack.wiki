Many years ago, a co-worker of mine at Be posted an interesting bit of sample code called Whack.  The original article is here:

http://www.haiku-os.org/legacy-docs/benewsletter/Issue3-51.html#Engineering3-51-2

And source code is here:

http://www.filewatcher.com/m/Whack.zip.22992-0.html

The app allowed entering formulas to display various patterns on the screen.  The clever bit was that the app would copy the formula entered into the GUI into a file, invoke the system compiler, then load the resulting binary as an add-on. I've attempted to re-create the application an FPGA.

The compiler converts a C expression into simple microcode, which specifies   an operation, two source registers, a destination register, and an optional immediate parameter. The pixel processor has 8 scratchpad registers and 3 special purpose registers which represent the screen coordinates x and y, as well as an incrementing frame number f.  The processor does not do any memory accesses or control flow, so it is relatively simple.

The compiler accepts basic C style expressions, including the operators +, -, *, >>, <<, &, |, ^.  The result of the expression is treated as a 24 bit backed RGB color value.

This system does not use a framebuffer and computes the pixel values on the fly. The FPGA runs at 50 Mhz, but the dot clock of the monitor is 25 Mhz, which means we must generate a pixel every other cycle.  Two cycles aren't enough to do anything really interesting.  The solution is to process eight pixels in parallel.  When a batch of pixels are finished processing, they are dumped into a FIFO (which feeds them into the R2R DAC), and the processor starts processing the next batch of pixels.  This means we can execute up to 16 microinstructions for each pixel.

## Example test images

### Colorbars 

(((x >> 6) & 1) * 0xff) | (((x >> 7) & 1) * 0xff00) | (((x >> 8) & 1) * 0xff0000)

![colorbars](wiki/colorbars.JPG)

_note I have an off-by-one bug which results in a single pixel green line on the left.  I'm starting to shift out pixels one cycle late_

### Checkerboard:

(((x >> 4) & 1) ^ ((y >> 4) & 1)) * 0xffffff

![checkerboard](wiki/checkerboard.jpeg)

### Grid:

(((x & 0x1f) == 0) | ((y & 0x1f) == 0)) * 0xffffff

![grid](wiki/grid.JPG)

### Half plane:

((x - y) > 0) * 0xffffff

![halfplane](wiki/halfplane.JPG)

### An interesting pattern from the original article:

(((x+y)^0^x)+f)

http://www.youtube.com/watch?v=1tVbqoH7bzc&feature=youtu.be
