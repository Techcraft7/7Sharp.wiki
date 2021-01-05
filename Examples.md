# 7Sharp examples

Here are some examples of 7Sharp code to help people learn the language!

## Hello, World!

```c
write("Hello, World!");
```

## Print text of every color combination

```c
loop (16) {
    bgColor(getLoopIndex());
    loop (16) {
        writeraw("X");
        fgColor(getLoopIndex());
    }
	write("");
}
resetColor();
```