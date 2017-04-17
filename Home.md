# _Moonscript++ - Compiles moon-script to binary._ #

**________________________________________________________________**

`moonxx compile`

or

`moonxx help`

to get started. Its easy, and auto detects .moon and .lua files, compiles all the files, and dynamically links all the compiled files with the other .lua or .moon files in directory. **To better explain this, every C program has a main file. Just running _moonxx compile_ will compile every .lua or .moon file in directory and then link it to the other resources during compilation. No .lua files or .moon files will be removed. run**

`moonxx clean remove`

**To clean some of the noise from the output.**

`moonxx compile test.moon`

**Will compile a file with no modules included.**

`moonxx compile test.moon all`

**Will compile test.moon with all .moon or .lua files found in directory**

`moonxx compile test.moon all ~/projects/tests`

**Will compile test.moon with all modules included in the ~/projects/tests directory**

`moonxx compile test.moon none ~/projects/tests`

**Will compile test.moon with no modules in ~/projects/tests**

`moonxx compile test.moon all current`

**Compiles test.moon with all modules in current directory, current directory is ALWAYS default if nothing specified**

`moonxx compile test.moon all current none gcc`

**Uses GCC instead of clang - _clang is default_, and _none_ signifies no compiler arguments**

`moonxx compile test.moon none ~/projects/tests none gcc`

**Will compile test.moon with no modules in ~/projects/tests with no compiler arguments going to gcc**


### _**moonxx** **-**_ _compile_/**clean** | _FileName_/**remove**/**move**  | _all_/_none_  | _current_/_DirectoryName_  | _CompilerArgs_/_none_ | _clang_/_gcc_ ###

