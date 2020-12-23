# 1.9

## New syntax
- `import "<path to file[.7slib] OR some system lib.sys>"`

### System libraries

#### random.sys

- `nextInt(int, int);` next int within range
- `nextDouble(double, double);` next double within range
- `next()` random int
- `seed(int);` set RNG seed

##### Example

```
import "random.sys";

loop (10) {
    write(nextInt(1, 10));
}
```

#### io.sys



## New Shell commands

- `export <path>` export code in editor to 7slib file at `<path>`