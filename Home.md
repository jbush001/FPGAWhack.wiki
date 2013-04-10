Many years ago, a co-worker of mine at Be posted an interesting bit of sample code called Whack.  The original article is here:

http://www.haiku-os.org/legacy-docs/benewsletter/Issue3-51.html#Engineering3-51-2

And source code is here:

http://www.filewatcher.com/m/Whack.zip.22992-0.html

The app allowed entering formulas to display various patterns on the screen.  The clever bit was that the app would copy the formula entered into the GUI into a file, invoke the system compiler, then load the resulting binary as an add-on. I've attempted to re-create the application an FPGA.

The compiler inputs a formula and converts it to simple microcode. Each microinstruction describes two source registers, and operation, a destination register, and an optional immediate parameter.  There are no control flow or memory access instructions.  The pixel processor itself consists of 8 scratch pad registers and 3 special purpose registers which represent the x and y coordinates of the pixel and 'f', which is the current frame number.

The dot clock for a VGA monitor runs at 25 Mhz.  The main input clock for this board runs at 50Mhz (and Fmax for this design is a little faster than that).  This results in a dilemma: 2 cycles isn't enough to do anything interesting.

The solution is parallel processing.  This design processes 8 pixels at a time.  When these are complete, they are dumped into a FIFO and shifted out a pixel at a time.  This means we can execute 16 microinstructions per pixel.

Colorbars:

(((x >> 6) & 1) * 0xff) | (((x >> 7) & 1) * 0xff00) | (((x >> 8) & 1) * 0xff0000)

![colorbars](wiki/colorbars.JPG)

A grid:

(((x >> 4) & 1) ^ ((y >> 4) & 1)) * 0xffffffff

![checkerboard](wiki/checkerboard.jpeg)

An interesting pattern from the original article:

(((x+y)^0^x)+f)

http://www.youtube.com/watch?v=1tVbqoH7bzc&feature=youtu.be