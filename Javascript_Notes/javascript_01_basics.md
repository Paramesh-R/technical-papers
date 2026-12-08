# Grammar and Types:
    - Basic syntax & comments
    - Declarations
    - Variable scope
    - Variable hoisting
    - Data structures and types
    - Literals
## Basics:
- JavaScript is case-sensitive.


 - Instructions are called statements.
 - Use semicolons as a best practice.
 - JavaScript supports automatic semicolon insertion (ASI).
 - JavaScript code is broken into tokens before processing.

- **TOKEN**: JS reads source code from left to right breaks it into smaller elements called **tokens**

    - **TOKENS**: keywords, identifiers, operators
- **Comments**: `
  - ```// single line comment``` 
  -  ```/* Multi line comment*/```

- Whitespace: Spaces and Tabs.

- Line terminators: Newline characters.


        ```
        let total = 10 + 20;
        ```

        Here, let, total, =, 10, +, 20 are individual tokens.


## Comments
Comments are ignored during JavaScript execution.

1. Single-line comment
    ```
    // This is a single-line comment
    ```

2. Multi-line comment
    ```
    /*
    This is a
    multi-line comment
    */
    ```

3. Hashbang Comment: specifies which JS engine should execute the script
    ```
    #!/usr/bin/env node
    ```


## Variable Declarations

JavaScript has 5 variable declaration types. The three commonly used ones are:

|Keyword|	Description|
|-----|-------|
|var|	Declares a function-scoped variable.|
|let|	Declares a block-scoped variable; can be reassigned.|
|const|	Declares a block-scoped variable; cannot be reassigned.|


```javascript
var name = "John";
let age = 25;
const PI = 3.14;
```

## Variables
Variables are named containers used to store values. Variable names are called **identifiers**.

Naming Rules:
- Must start with a letter, _ or $.
- Can contain letters, digits (0–9), _ and $.
- Cannot start with a digit.
- Case-sensitive (name ≠ Name).
- Unicode letters are allowed.


## Declaration and initialization
- Declaration: Creating a variable.
- Initializer: Assigning an initial value to a variable.
```javascript
var x = 42;
// let x → Declaration
// = 42  → Initializer

let y = 13;
const z = 10;
```
## Without Initialization
- var and let can be declared without an initial value.
- Their default value is **undefined**.
- const must always be initialized during declaration.

```javascript
let a;
console.log(a); // undefined

const b = 10; // Valid
const c;      // SyntaxError```

```

    - let / var → Initialization is optional.
    - const → Initialization is mandatory.
    


## Destructuring

Extract values from objects and assign them to variables.
```javascript
const user = { name: "John", age: 25 };

const { name } = user;

console.log(name); // John

```
### Important Rules
- Always declare variables before using them.
- Avoid assigning values to undeclared variables.
- let and const are block-scoped.
- var can be function-scoped or global, depending on where it is declared.

## Variable Scope
Scope determines where a variable can be accessed in JavaScript.
Types of Scope
1. Global Scope: Accessible throughout the script.
2. Module Scope: Accessible within the module.
3. Function Scope: Accessible only inside the function.
4. Block Scope: Accessible only inside { }.

let and const – Block Scope
Variables declared with let and const are accessible only within their block.

## Variable Hoisting

**Hoisting:** JavaScript moves variable declarations to the top of their scope during execution.

### 1. `var` Hoisting
- Declaration is hoisted, but initialization is not.
- Accessing before declaration returns `undefined`.

```javascript
console.log(x); // undefined
var x = 10;
```

Equivalent to:

```javascript
var x;
console.log(x); // undefined
x = 10;
```

### 2. `let` and `const` Hoisting
- Cannot be accessed before declaration.
- Accessing them before declaration causes `ReferenceError`.
- This period is called the **Temporal Dead Zone (TDZ)**.

```javascript
console.log(x); // ReferenceError
let x = 10;
```

### 3. Function Hoisting
Function declarations are fully hoisted, including their implementation.

```javascript
greet(); // Hello!

function greet() {
    console.log("Hello!");
}
```

**Remember:**

| Declaration | Before declaration |
|---|---|
| `var` | `undefined` |
| `let` | ReferenceError |
| `const` | ReferenceError |
| Function declaration | Can be called |


## Global Variables

- Global variables are accessible throughout their global scope.
- Global variables are properties of the **Global Object**.

### Global Objects

| Environment | Global Object |
|---|---|
| Browser | `window` |
| All JavaScript environments | `globalThis` |

### Example

```javascript
var phoneNumber = "1234567890";

console.log(window.phoneNumber);     // Browser
console.log(globalThis.phoneNumber); // Global object
```

### Accessing Variables Between Frames

```javascript
parent.phoneNumber;
```

- `parent` refers to the parent window of an iframe.

**Key takeaway:** `globalThis` provides a consistent way to access the global object across JavaScript environments.

## Constants (`const`)

- Declares a block-scoped variable.
- Must be initialized during declaration.
- Cannot be reassigned or redeclared in the same scope.
- Follows the same scope rules as `let`.

### Example

```javascript
const PI = 3.14;
PI = 3.15; // TypeError
```

### Important: Objects and Arrays

`const` prevents reassignment, but allows modification (mutation) of objects and arrays.

**Object:**
```javascript
const user = { name: "John" };
user.name = "David"; // Allowed

user = {}; // TypeError
```

**Array:**
```javascript
const languages = ["HTML", "CSS"];

languages.push("JavaScript"); // Allowed

console.log(languages);
// ["HTML", "CSS", "JavaScript"]
```

**Key takeaway:**
- `const` → Cannot reassign the variable.
- Objects/Arrays declared with `const` → Their contents can still be modified.
## Data Structures and Types

### JavaScript Data Types

JavaScript has **8 data types**:

### 1. Primitive Data Types (7)

| Data Type | Description | Example |
|---|---|---|
| Boolean | True or false value | `true`, `false` |
| null | Intentional absence of value | `null` |
| undefined | Variable declared but not assigned a value | `undefined` |
| Number | Integer or decimal number | `42`, `3.14` |
| BigInt | Large integers | `9007199254740992n` |
| String | Text value | `"Hello"` |
| Symbol | Unique and immutable value | `Symbol("id")` |

### 2. Non-Primitive Data Type (1)

**Object:** Stores collections of values as key-value pairs.

```javascript
const user = {
    name: "John",
    age: 25
};
```

### Important
- Primitive values are immutable.
- Objects are mutable.
- Functions are also objects in JavaScript.

**Key takeaway:** JavaScript has 7 primitive data types and 1 non-primitive data type (`Object`).

## Data Type Conversion

JavaScript is a **dynamically typed language**.

- No need to specify a variable's data type during declaration.
- A variable can hold different data types during execution.
- JavaScript can automatically convert data types when required.

### Example

```javascript
let answer = 42;       // Number

answer = "Hello";      // String (Allowed)

console.log(answer);   // Hello
```

**Key takeaway:** A JavaScript variable can hold different data types without declaring its type explicitly.

## Numbers and the `+` Operator

JavaScript handles the `+` operator differently when strings and numbers are combined.

### 1. Addition (`+`)
- If either operand is a string, JavaScript converts the other value to a string.
- Performs string concatenation instead of numeric addition.

```javascript
42 + " is the answer"; // "42 is the answer"
"37" + 7;              // "377"
```

### 2. Other Arithmetic Operators

Operators like `-`, `*`, `/` convert numeric strings into numbers when possible.

```javascript
"37" - 7; // 30
"37" * 7; // 259
"37" / 7; // 5.2857...
```

**Key takeaway:**
- `+` → String concatenation when a string is involved.
- `-`, `*`, `/` → Numeric conversion when possible.

## Converting Strings to Numbers

JavaScript provides different ways to convert numeric strings into numbers.

### 1. `parseInt()`
Converts a string into a whole number (integer).

```javascript
parseInt("42"); // 42
parseInt("3.14"); // 3
```

### 2. `parseFloat()`
Converts a string into a decimal number.

```javascript
parseFloat("3.14"); // 3.14
```

### 3. `Number()`
Converts a value into a number (integer or decimal).

```javascript
Number("42");   // 42
Number("3.14"); // 3.14
```

### 4. Unary Plus (`+`)
Converts a value into a number.

```javascript
+"42";   // 42
+"3.14"; // 3.14
```

### Radix in `parseInt()`

Radix specifies the number system (base).

```javascript
parseInt("101", 2); // 5 (Binary to Decimal)
```

### Quick Comparison

| Method | Result |
|---|---|
| `parseInt("3.14")` | `3` |
| `parseFloat("3.14")` | `3.14` |
| `Number("3.14")` | `3.14` |
| `+"3.14"` | `3.14` |

**Key takeaway:** Use `Number()` for complete numeric conversion, `parseInt()` for integers, and `parseFloat()` for decimals.

## Literals

Literals are fixed values written directly in JavaScript code.

### Types of Literals

1. Array literals
2. Boolean literals
3. Numeric literals
4. Object literals
5. RegExp literals
6. String literals

### Array Literals

- Arrays store multiple values in a single variable.
- Created using square brackets `[]`.
- Elements are separated by commas.
- Array indexing starts from `0`.
- `length` represents the number of elements, including empty slots.

**Syntax:**

```javascript
const arrayName = [value1, value2, value3];
```

**Example:**

```javascript
const coffees = ["French Roast", "Colombian", "Kona"];

console.log(coffees[0]);    // French Roast
console.log(coffees.length); // 3
```

### Extra Commas in Arrays

Consecutive commas create empty slots (also called array holes).

```javascript
const fish = ["Lion", , "Angel"];

console.log(fish);       // ["Lion", empty, "Angel"]
console.log(fish[1]);    // undefined
console.log(fish.length); // 3
```

- Empty slots are different from explicitly assigned `undefined`.
- Array methods like `map()` skip empty slots.
- A trailing comma at the end is ignored.

**Example:**

```javascript
const items = ["Home", , "School",];

console.log(items.length); // 3
```

**Key takeaway:** Array literals use `[]`. Consecutive commas create empty slots, while a final trailing comma is ignored.

## Boolean Literals

Boolean has only two values:

- `true`
- `false`

```javascript
let isActive = true;
let isLoggedIn = false;
```

**Note:** Primitive Boolean values (`true`, `false`) are different from the `Boolean` wrapper object.
```javascript
let a = false;
let b = new Boolean(false);

if (a) {
    console.log("A is true");
}

if (b) {
    console.log("B is true"); // Executes!
}
// Boolean object is always truthy, even when it wraps false.
```
---

## Numeric Literals

JavaScript supports integer and floating-point numeric literals.

### 1. Integer Literals

Integers can be represented using different number systems.

| Number System | Base | Prefix | Example |
|---|---:|---|---|
| Decimal | 10 | None | `100` |
| Binary | 2 | `0b` | `0b1010` |
| Octal | 8 | `0o` | `0o17` |
| Hexadecimal | 16 | `0x` | `0xFF` |

### BigInt Literals

- Used for integers larger than the safe integer limit of `Number`.
- Add `n` at the end of the integer.

```javascript
const bigNumber = 123456789123456789n;
```

### 2. Floating-Point Literals

Used for decimal numbers. They can also use exponential notation.

```javascript
const a = 3.14159;
const b = .123;
const c = 3.1e+12;
const d = .1e-23;
```

**Key takeaway:**
- Boolean → `true` or `false`.
- Integer → Decimal, Binary, Octal, Hexadecimal.
- BigInt → Integer followed by `n`.
- Floating-point → Decimal numbers, including exponential notation.



## Object Literals

Object literals store data as **key-value pairs** inside curly braces `{}`.

### Syntax

```javascript
const objectName = {
    key1: value1,
    key2: value2
};
```

### Example

```javascript
const car = {
    brand: "Toyota",
    model: "Camry",
    year: 2025
};

console.log(car.brand); // Toyota
console.log(car.year);  // 2025
```

### Property Access

Two ways to access object properties:

```javascript
const car = {
    brand: "Toyota",
    7: "Mazda"
};

// Dot notation
console.log(car.brand);

// Bracket notation
console.log(car["brand"]);
console.log(car[7]);
```

**Use bracket notation** when property names contain spaces, special characters, or are stored in variables.

### Nested Objects

Objects can contain other objects.

```javascript
const car = {
    details: {
        brand: "Toyota",
        model: "Camry"
    }
};

console.log(car.details.brand); // Toyota
```

### Enhanced Object Literals

JavaScript provides shorthand syntax for creating objects.

**1. Property Shorthand**

```javascript
const name = "John";
const age = 25;

const user = { name, age };

// Equivalent to:
// const user = { name: name, age: age };
```

**2. Method Shorthand**

```javascript
const user = {
    greet() {
        console.log("Hello!");
    }
};

user.greet();
```

**3. Computed Property Names**

Property names can be created dynamically using expressions.

```javascript
const key = "name";

const user = {
    [key]: "John"
};

console.log(user.name); // John
```

**Note:** Avoid starting a JavaScript statement directly with an object literal `{}` because JavaScript may interpret it as a block.

---

## RegExp Literals

Regular expressions (RegExp) are patterns used to search and match text.

### Syntax

```javascript
const regex = /pattern/flags;
```

### Example

```javascript
const regex = /ab+c/;

console.log(regex.test("abbc")); // true
```

---

## String Literals

Strings represent text and can be written using single or double quotes.

### Syntax

```javascript
const a = "Hello";
const b = 'World';
```

Both are valid. Opening and closing quotes must match.

### Template Literals

Template literals use backticks (`` ` ``) instead of quotes.

**1. Multiline Strings**

```javascript
const message = `Hello
Welcome to JavaScript`;
```

**2. String Interpolation**

Use `${}` to insert variables or expressions into strings.

```javascript
const name = "John";
const age = 25;

console.log(`My name is ${name} and I am ${age}`);
```

### Tagged Templates

A tagged template passes a template literal to a function for custom processing.

```javascript
function greet(strings, name) {
    return `${strings[0]}${name.toUpperCase()}`;
}

console.log(greet`Hello ${"John"}`);
// Hello JOHN
```

---

## Special Characters in Strings

Special characters are represented using escape sequences (`\`).

| Escape | Meaning |
|---|---|
| `\0` | Null character |
| `\b` | Backspace |
| `\f` | Form feed |
| `\n` | New line |
| `\r` | Carriage return |
| `\t` | Tab |
| `\v` | Vertical tab |
| `\'` | Single quote |
| `\"` | Double quote |
| `\\` | Backslash |

### Example

```javascript
console.log("Hello\nWorld");
// Hello
// World

console.log("Hello\tWorld");
// Hello    World
```

### Escaping Characters

Use a backslash (`\`) before special characters to include them inside strings.

```javascript
const quote = "He said \"Hello\"";

const path = "C:\\temp";

console.log(quote);
console.log(path);
```

**Key Takeaways:**
- Object literals use `{}` and store key-value pairs.
- RegExp literals use `/pattern/flags`.
- String literals use single or double quotes.
- Template literals use backticks.
- `${}` is used for string interpolation.
- Escape sequences represent special characters.