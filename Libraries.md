## Getting Started
Tidal supports two types of libraries:
- **Embedded Libraries**: Built into the compiler.
    - Can Directly Call Functions. Example:
        ```td
        import(math, embedded);
        print(sqrt(16));
        ````
- **External Libraries**: Custom `.tdx` files in your project directory.
    - Will need to Specify Library before Function Call. Example:
        ```td
        import(mylib, external);
        print(mylib.function());
        ```

## Syntax
To Import Libraries, just use `import()`:
```td
import(math);
```

If you have a external library named `lib.tdx`, you can import it in the same way:

```td
import(lib);
```

But, if your external library is called `math.tdx`, and you import it in the way mentioned above, the Embedded `math.rs` will get loaded, not your custom library. To Fix this, you can explictly define the import:

```
import(math, external);
```
```
import(math, embedded);
```
This will ensure that you are importing the right library.

## Embedded Library List

### Standard Library
The `std` library is automatically imported in every Tidal program. No explicit import needed.

### Math Library
Import using:
```td
import(math);
```
Or Explictly
```
import(math, embedded);
```

#### Constants
- `PI`: 3.14159...
- `E`: 2.71828...
- `TAU`: 6.28318...
- `INF`: Infinity

#### Functions
- `abs(x)`: Absolute value
- `pow(x, y)`: x raised to power y
- `sqrt(x)`: Square root
- `sin(x)`: Sine function
- `cos(x)`: Cosine function
- `tan(x)`: Tangent function
- `log(x)`: Natural logarithm
- `ln(x)`: Natural logarithm (alias)
- `gcd(x, y)`: Greatest Common Divisor

## Creating External Libraries
- Create a file with `.tdx` extension
- Define functions:
    ```td
    func example(x) {
    return x * 2; 
    }
    ```
- Import into your `.td` program:
    ```td
    import(yourLibrary);
    ```
    OR
    ```td
    import(yourLibrary, external);
    ```
- Done! Use the Functions in your code!

## Creating an Embedded Library

### Prerequirements
- Rust (High).
- Cargo Toolchain

### Setup
- Fork the [Tidal Repository](https://github.com/Tidal-Lang/Tidal)
- Create new file in `src/libs/`

### Library Structure
```rs
use super::Library;
use crate::error::Error;
use crate::parser::Value;
use std::collections::HashMap;

pub struct MyLib {
    functions: HashMap<String, Box<dyn Fn(Vec<Value>) -> Result<Value, Error>>>,
    constants: HashMap<String, Value>,
}

impl Library for MyLib {
    fn get_function(&self, name: &str) -> Option<&Box<dyn Fn(Vec<Value>) -> Result<Value, Error>>> {
        self.functions.get(name)
    }

    fn get_constant(&self, name: &str) -> Option<&Value> {
        self.constants.get(name)
    }
}

impl MyLib {
    pub fn new() -> Self {
        let mut lib = MyLib {
            functions: HashMap::new(),
            constants: HashMap::new(),
        };
        lib.register_functions();
        lib.register_constants();
        lib
    }

    fn register_functions(&mut self) {
        self.functions.insert("example".to_string(), Box::new(|args| {
            Ok(Value::Null)
        }));
    }

    fn register_constants(&mut self) {
        self.constants.insert("CONSTANT".to_string(), Value::Number(42));
    }
}
```

### Contributing
- Add your library to `src/libs/mod.rs`
- Update `Environment::new()` in interpreter.rs
- Create pull request with:
    - Library implementation
    - Documentation (In this Wiki Page).
    - Example usage
    - Test cases
- Remember to follow Rust best practices and include proper error handling. 