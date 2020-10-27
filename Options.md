You can run wsolve by invoking `wsolve`.

There are multiple command line options for controlling how wsolve behaves:

Option | Description
--- | ---
`--help`, `-h` | Prints a list and a short description of each command line option.
`--input [file]`, `-i [file]` | Specifies an input file. You can specify this option multiple times to input multiple files. More on the syntax of input files are found on the page [Input syntax](wiki/Input-syntax). If you do not specify any input files, input will be read from stdin instead.
`--output [file]`, `-o [file]` | By default, wsolve writes its output to stdout. If you specify a filename (prefix) with this option, the output will instead be written to `[file].scheduling.csv` (if applicable) and `[file].assignment.csv`.
`--verbosity [level]`, `-v [level]` | Controls how much information will be printed while wsolve is running. `level` is a number between 0 (no messages will be printed) and 3 (all messages will be printed). The default is 1 (only errors will be printed).
`--any`, `-a` | If this flag is given, wsolve will not attempt to optimize the solution and will output the first solution it finds.
`--pref-exp [value]`, `-p [value]` | Sets the preference exponent. This influences which solutions are deemed "fairer" than others. For more information on this parameter and what it does see [Algorithm](wiki/Algorithm). The default is 3.0.
`--timeout [duration]`, `-t [duration]` | Controls how much time wsolve will spend optimizing the solution. You can specify this time like in this example: `2w3d7h30m45s` (2 weeks, 3 days, 7 hours, 30 minutes and 45 seconds). The default is 60 seconds.
`--cs-timeout [duration]`, `-m` | Controls how much time wsolve will spend on trying to satisfy critical set constraints when solving for valid schedulings (more on critical sets see [Algorithm](wiki/Algorithm)). The syntax for this option is the same as it is for the `--timeout` option. Higher values tend to make wsolve take more time to find new solutions. On the other hand, higher values tend to cause found solutions to be better. The default value is 3 seconds.
`--no-cs` | On large inputs, critical set analysis can take significant time. If this flag is given, wsolve will not perform critical set analysis.
`--threads [num]`, `-j [num` | Controls how many threads wsolve will use for computation.