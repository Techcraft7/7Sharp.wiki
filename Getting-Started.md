# Getting started with 7Sharp

## How to edit code
1. Run 7Sharp
2. Type `edit` in the shell to open the editor
3. Type code
4. Click edit
5. Type `run` into the shell to run the code. Some beta builds will print A LOT of debug output, you can ignore this.

## Basic syntax

### Calling functions

- No arguments > `name();`
- 1 argument > `name(123);`
- 2 arguments > `name(123, 456);`
- etc.

Example:

`write(“Hi!”);`

### Defining variables

`name = value;`

Examples

```
x = 2 + 2;
name = read();
y = “x is “ + x;
z = name;
w = 42 * 1337;
c = 3 / 2;
modulusTest = c % 2;
```

### Loops

#### loop Loop
```
loop (n) {
    // code to be run n times
    // the function getLoopIndex() will get the current index of the current loop loop. Think about it as the i variable in C’s for loop
}
```
#### While loop
```
while (condition) {
    // this code will run while condition is true
}
```
### If statements
```
// just an if
if (a) {
    // will run if a is true
}
// if else
if (b) {
    // code here
} else {
  // this will run is b is false
}
// else if
if (c) {
  // code
} else if (d) {
  // will run if c is false but d is true
}
// you can add as many else ifs as you want
else {
  // this is optional, but this will run if none of the other if else’s above run
}
```