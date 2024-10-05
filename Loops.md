# Loops
## `for` Loop

The `for` keyword is used to iterate over a range or a collection. This loop will execute a block of code for each item in the specified range or collection.

### Syntax
```
for (initial declaration; final declaration; step increment;)  {
    /* code to execute for each iteration */
}
```

Example
```
for (var i = 0; i < 5; i = i + 1;) {
     print(i);
}
```

# Keywords

## `break`
The break keyword can be used to exit a loop prematurely. If a break statement is encountered, the loop will terminate, and the program will continue executing the code following the loop.

## `continue`
The continue keyword is used to skip the current iteration of the loop and proceed to the next iteration. When a continue statement is encountered, the remaining code in the loop for that iteration is skipped.