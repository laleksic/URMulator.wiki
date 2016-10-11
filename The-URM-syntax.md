## Usage

The URMulator outputs the resulting register values for a defined URM program and set starting register values, and (optionally) generates a graph in **.png** format.

For the purposes of the URMulator, an URM program is defined via a plaintext file with instructions written in the URM syntax.

### The URM syntax

Allowed instructions are as follows:

* `Z(x)` Sets register `x` to 0.

* `S(x)` Increases value of register `x` by 1.  
 If register `x` is unused, initializes it to 1.

* `T(x,y)` Sets value of register `y` to that of register `x`.  
If register `y` is unused, initializes it to the value of `x`.  
If `x` is unused, initializes both `x` and `y` to 0.
* `J(x,y,z)` Compares the values of registers `x` and `y`, and if they are equal, skips to instruction number `z`.  
If either of the registers `x` or `y` are unused, they are assumed to have a value of 0.  
 Jumping to instruction number 0, or an instruction larger than the total number of instructions in the program means stopping the program if the registers are equal.  
Jumps where `x=y` (e.g. `J(1,1,0)` are unconditional and will always jump to the designated instruction, or in this case, terminate the program.

Instructions **must** be preceded by a colon (`:`).  
Instructions may be written with both lower and upper case letters. `x`,`y` and `z` **must** be integers.  

Comments may be written before or after instructions, and require no special indication, however they **must not** include colons(`:`).  

You may, for example, number instructions as such `1: z(4)` for your convenience.  

Spaces and new lines are ignored, hence  

    This is a comment
    1    :
    Z (  4  )  This too

is equally valid.

### An example program
If the starting value for register 1 is a multiple of the starting value for register 2, returns 1 as new value for register 1. Otherwise returns 0 as new value for register 1.

    1	:j(3,1,8)	
    2	:j(4,2,6)

    3	:s(3)
    4	:s(4)
    5	:j(1,1,1)

    6	:z(4)
    7	:j(1,1,1)

    8	:z(1)
    9	:j(4,2,11)
    10	:j(1,1,0)
    11	:s(1)
    12	:j(1,1,0)