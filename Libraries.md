## Getting Started
Tidal supports two types of libraries:
- **Embedded Libraries**: Built into the compiler.
    - Example:
        ```td
        import(math, embedded);
        print(math.sqrt(16));
        ````
- **External Libraries**: Custom `.tdx` files in your project directory.
    - Example:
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

### Run Functions

To Run Functions using the Above Syntax, You will need to first specify the library name, followed by the function.

Example:
```
import(math, embedded);

print(math.PI);
```

The only exception to this is, the `std()` library, because that will be added to the global scope, and does not
need to be prepended by the library name. You cannot prepend it, or else it will give an error.

## Embedded Library List

### Standard Library
The `std` library is automatically imported in every Tidal program. No explicit import needed. <br>
Check out the inbuilt functions in this library in the [Built In Functions](https://github.com/Tidal-Lang/Tidal/wiki/Functions#built-in-functions) Page.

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
- `sqrt(x)`: Square Root
- `ceil(x)`
- `floor(x)`
- `round(x)`

### System Library
Import using:
```
import(sys);
```
Or explicitly:
```
import(sys, embedded);
```

#### Constants

- `PLATFORM`: Current platform ("windows", "linux", "darwin", or "unknown")
- `ARGV`: Command line arguments array
- `EXECUTABLE`: Path to current executable
- `VERSION`: Tidal version
- `PATH_SEP`: Platform-specific path separator
- `MAXSIZE`: Maximum integer size
- `OS_NAME`: Operating system name
- `ARCH`: System architecture
- `PATH`: System PATH as array

#### Functions

Process Functions:
- `exit(code)`: Exit program with status code
- `getpid()`: Get current process ID

Environment Functions:
- `getenv(name)`: Get environment variable value
- `setenv(name, value)`: Set environment variable
- `unsetenv(name)`: Remove environment variable

Path Functions:
- `getcwd()`: Get current working directory
- `abspath(path)`: Get absolute path

Platform Functions:
- `getloadavg()`: Get system load averages (Unix only)
- `getsizeof(obj)`: Get approximate size of object

### OS Library
Import using:
```
import(os);
```
Or explicitly:
```
import(os, embedded);
```

#### Constants

- `name`: Operating system name ("nt" for Windows, "posix" for Unix)
- `linesep`: System line separator ("\r\n" for Windows, "\n" for Unix)

#### Functions

File Operations:
- `makedirs(path)`: Create directory and all parent directories
- `removedirs(path)`: Remove directory and its empty parent directories
- `rename(src, dst)`: Rename file or directory
- `remove(path)`: Remove a file
- `listdir(path?)`: List directory contents (defaults to current directory)
- `chdir(path)`: Change current working directory
- `exists(path)`: Check if path exists
- `isfile(path)`: Check if path is a file
- `isdir(path)`: Check if path is a directory
- `system(cmd)`: Execute system command, returns exit code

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
Check out the [Developers](https://github.com/Tidal-Lang/Tidal/wiki/For-Developers) Wiki page for more information.

### Contributing
- Add your library to `src/libs/mod.rs`
- Update `Environment::new()` in interpreter.rs
- Create pull request with:
    - Library implementation
    - Documentation (In this Wiki Page).
    - Example usage
    - Test cases
- Remember to follow Rust best practices and include proper error handling. 