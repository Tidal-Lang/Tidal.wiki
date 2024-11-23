This page documents key built-in functions and user-defined function in Tidal.

## Built In Functions

### `print()`

```
print("Hello World"); /* Outputs: Hello World */
print(42);           /* Outputs: 42 */
print([1,2,3]);     /* Outputs: [1, 2, 3] */
```

### `input()`

```
var x = int(input("Please Enter Value: "));
```

### `type()`

```
var num = 42;
print(type(num));    /* Outputs: int */

var text = "hello";
print(type(text));   /* Outputs: str */
```

### `len()`

```
var string = 42;
print(len(string));
```

### `del()`

```
var x = 42;
print(x);

del(x);

var x = 10;
print(x);
```

## User Functions

### Function Definition

```
func greet(name) {
    print("Hello " + name);
}
```

### `return` Statement

```
func add(x, y) {
    return x + y;
}

var sum = add(5, 3);
```