Many years ago, a co-worker of mine at Be posted an interesting bit of sample code called Whack.  The original article is here:

http://www.haiku-os.org/legacy-docs/benewsletter/Issue3-51.html#Engineering3-51-2

And source code is here:

http://www.filewatcher.com/m/Whack.zip.22992-0.html

The app allowed entering formulas to display various patterns on the screen.  The clever bit was that the app would copy the formula entered into the GUI into a file, invoke the system compiler, then load the resulting binary as a shared library. I've attempted to re-create the application an FPGA.

The compiler converts a C expression into a simple instruction set.  Each instruction contains the following fields:
<pre>
+---------+---------+---------+--------------+------+------------------------+
| dest(3) | srca(3) | srcb(3) | operation(4) | c(1) |   constant value (32)  |
+---------+---------+---------+--------------+------+------------------------+
</pre>

* **operation** Which arithmetic operation to perform, one of:
  - add
  - sub
  - mul
  - and
  - or
  - xor
  - greater
  - greater/equal
  - less
  - less/equal
  - equal
  - not equal
* **dest** Destination register to store result
* **srca** first source operand register
* **srcb** second source operand register
* **c** If true, the second operand will use the constant value instead of a register value
* **constant value** If c is set, use this as the second operand.

An instruction that is all zeroes is no operation (it actually corresponds to and r0, r0, r0, which has no
effect).

The pixel processor has 4 scratchpad registers (r0-r3) and 4 special purpose registers (r4-r7) which represent the screen coordinates x and y, an incrementing frame number f, and storage for the result.  Any result stored into r11 will be latched and displayed on the screen when the program is finished. The processor does not do any memory accesses or control flow.

The compiler accepts basic C style expressions, including the operators +, -, *, >>, <<, &, |, ^, >, >=, <, <=, ==, !=. It can also use parenthesis to denote precedence. The result of the expression is treated as a 24 bit packed RGB color value.

This system does not use a framebuffer and computes the pixel values on the fly. The FPGA runs at 50 Mhz, but the dot clock of the monitor is 25 Mhz, which means it must generate a pixel every other cycle.  Two cycles aren't enough to do anything really interesting.  The solution is to process eight pixels in parallel.  When a batch of pixels are finished processing, they are copied in parallel into a FIFO, and the processor starts processing the next batch of pixels. The FIFO feeds a pixel to the R2R DAC every other cycle. This means it will execute 16 instructions pixel pixel (the pixel processor just executes 16 instructions from program memory in a repeating loop and doesn't have a notion of program length; the compiler pads the program out with NOPs).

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