# Version 2.0

## Shell plugins
See the "Creating a Shell Plugin" page to learn how

## Array Syntax
### Warning: `len([1,2,3])` will not work, due to the inability to customize the expression evaluator for custom array syntax
```
array = [1,2,3];
loop (len(array)) {
    write(array[getLoopIndex()]);
}
```
Output:
```
1
2
3
```
