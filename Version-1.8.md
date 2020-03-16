# 1.8

The whole program was rewritten, all of the syntax was changed.

## NEW SYNTAX

Semicolons!
```
             |
             V
write("hey!");
```
### Loops
Loop loop
```
loop (<number>) {
    //do something <number> times
}
```
While loop
```
while (<condition>) {
    //do something while <condition> is true
}
```
### Variables
Super easy! No types!

`myVar = 10;`

Do complex math! (Thanks to CodingSeb.ExpressionEvaluator)!

`myVar = PI * 123 / (1337 + Sin(42));`

### Flow statements
If/else/elseif
```
if (1 + myvar == 2) {
    //do something
} else if (2 + 2 == myvar) {
    //do something else
} else {
    //do another thing
}
```
Break/Continue

Continue
```
loop (10) {
   if (getLoopIndex() == 5) {
        continue;
   }
   write(getLoopIndex());
}
```
Break

```
a = 0;
while (a < 10) {
   if (a == 3) {
        a = 1337;
        break;
   }
   a++;
}
```