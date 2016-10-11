### Invoking URMulator from terminal

    urm [-guv?V] [-l X] [--graph] [--limit=X][--gui] [--verbose] [--help]
    [--usage] [--version] INPUT REG1 REG2 REG3 ...
    
    -g, --graph                Generate Graphviz graph
    -l, --limit=X              Stop after X instructions (inf.loop safeguard)
    -u, --gui                  GTK2 powered graphic interface
    -v, --verbose              Print register information after each instruction
    -?, --help                 Give this help list
        --usage                Give a short usage message
    -V, --version              Print program version

Mandatory or optional arguments to long options are also mandatory or optional
for any corresponding short options.

Running `urm Multiples 25 6` will simply run the URM program defined in the plaintext file `Multiples` for the set starting register values of 25 and 6 for registers 1 and 2 respectively and print the resulting register values, both to standard terminal output and to a file entitled `Multiples.out` in the working directory.

Running the same with the `-g` or `--graph` option would produce a Graphviz generated graph in the **.png** in the working directory entitled `Multiples.graph`. Graph colors, size and output format are currently hardcoded, though they will be made customizable in future.

To prevent infinite loops, such as would be caused by a program like this,

    1:J(1,1,1)

the URMulator has a limit on how many functions to execute before it terminates the program. It defaults to 10000, though in some cases that will not suffice, and you can set it to any number you like with the `--limit=X` option, where `X` is your chosen limit.

The `--verbose` option influences output, and makes it print registers values after each instruction, rather than only the end values. Contrast:

Without `--verbose`:

    Reached end of program.

    Performed 144 instructions.

    Output:
    R1=0
    R2=6
    R3=25
    R4=1

With `--verbose`:

    Executing instructions:
    1:No jump
    2:No jump
    3:R3=1
    4:R4=1
    5:Jump to 1
    1:No jump
    2:No jump
    3:R3=2
    4:R4=2
    5:Jump to 1

    ... etc ...

    1:Jump to 8
    8:R1=0
    9:No jump
    10:Jump to 0
    Reached end of program.

    Performed 144 instructions.

    Output:
    R1=0
    R2=6
    R3=25
    R4=1

### Graphical interface
Starting the URMulator with the `-u` or `--gui` option will initiate the GUI,
and also all other options and arguments will be ignored, as they will be set
within the GUI. The usage of the GUI itself should be self explanitory.