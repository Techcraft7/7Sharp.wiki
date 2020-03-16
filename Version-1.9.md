# 1.9

## New syntax
- `import "<path to file.7slib OR some system lib.sys>"`

### System libraries

#### random.sys

- `nextInt(int, int);` next int within range
- `nextDouble(double, double);` next double within range
- `seed(int);` set RNG seed

#### io.sys

- `getContents(string);` get contents of file
- `writeFile(string, string);` write text to file (1st argument is path 2nd is text) 

### Custom Libraries

To create a library, put your code into the editor and run `export <path to save lib>`. Dont put the file extention or you might get `mylib.<extention you put>.7slib`!

***

Libraries only load functions! No code is executed on start!

## New functions
- `clear();` clear the screen (combine with `bgColor` to set console background color!
- `wait(int);` wait a few milliseconds
- `len(Array/string);` get the length of a string or array
- `chars(string);` convert a string to a character array

## Array Examples

Loop through array
```
array = new int[] { 1, 3, 3, 7 };
loop (len(array)) {
    write(array[getLoopIndex()]);
}
```

## New Shell commands

- `export <path>` export code in editor to path