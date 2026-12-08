# 1. forEach() vs map(), filter() and reduce()
|Method	|When to use	|Returns|
|-|-|-|
|forEach()|	Perform an action for each element	|undefined
|map()|	Transform each element	|New array|
|filter()|	Select elements based on a |condition	|New array|
|reduce()|	Accumulate values into a single |result	Accumulated value


```javascript
const numbers = [1, 2, 3, 4, 5];
```

### **forEach** - Perform an action
```javascript
numbers.forEach(num => console.log(num));
```

### **map** - Transform elements
```javascript
const doubled = numbers.map(num => num * 2);
```
### **filter** - Select elements
```javascript
const even = numbers.filter(num => num % 2 === 0);
```

### reduce - Calculate a total
```javascript
const total = numbers.reduce((sum, num) => {
    sum + num, 0;
});
```


# Mutable and Immutable Methods
- Mutable: Modifies the original array or object.
- Immutable: Does not modify the original array or object.
  
|Mutable Methods	|Immutable Methods|
|-|-|
|push()|	map()|
|pop()|	filter()|
|splice()|	slice()|
|sort()|	concat()|
|reverse()|	flat()|

```javascript
const numbers = [10, 20, 30];

// Mutable
numbers.push(40);
console.log(numbers); // [10, 20, 30, 40]

// Immutable
const updated = numbers.map(num => num * 2);

console.log(updated); // [20, 40, 60, 80]
console.log(numbers); // [10, 20, 30, 40]

```


# Error Handling – try...catch
Used to handle runtime errors without abruptly stopping the program.

```javascript
try {
    const result = JSON.parse("invalid JSON");
    console.log(result);
} catch (error) {
    console.error(error.message);
}
```

- **try:** Contains code that might throw an error.
- **catch:** Handles the error if one occurs.
- **finally:** Executes whether an error occurs or not.

```javascript
try {
    console.log("Executing code");
} catch (error) {
    console.error(error.message);
} finally {
    console.log("Execution completed");
}
```

# Throwing Errors
We can manually generate errors using the throw statement.
```javascript
function divide(a, b) {
    if (b === 0) {
        throw new Error("Division by zero is not allowed");
    }

    return a / b;
}

try {
    console.log(divide(10, 0));
} catch (error) {
    console.error(error.message);
}

```
# Difference between throw new Error() and throw "Error message"
Using throw new Error()

```javascript
throw new Error("Something went wrong");
```

- Creates an Error object.
- Contains an error message and stack trace.
- Can be inspected using error.message and error.stack.
- Recommended approach.
  
Using throw "Error message"

```javascript
throw "Something went wrong";
```

- Throws a plain string.
- Does not provide the standard Error object properties.
- Makes debugging and error handling harder.
- Generally avoid this approach.
- 

# Importance of the catch Block
- Prevents unhandled exceptions from propagating.
- Provides an opportunity to handle errors gracefully.
- Helps display meaningful error messages.
- Allows logging errors for debugging.
- Helps maintain application stability.

Important: Don't use empty catch blocks. Never silently ignore errors.
```javascript
try {
    // Risky operation
} catch (error) {
    console.error("Operation failed:", error.message);
}
```

# Spread Operator (...)
Used to expand elements of an iterable or properties of an object.

```javascript
// Array copying
const arr1 = [10, 20, 30];
const arr2 = [...arr1];

// Combining arrays
const combined = [...arr1, 40, 50];

// Object copying
const person = { name: "John", age: 25 };
const updatedPerson = { ...person, city: "Chennai" };

console.log(arr2);
console.log(combined);
console.log(updatedPerson);

```
Important: Spread creates shallow copies, not deep copies.


# Template Literals
Used to create strings using backticks (`).
- Supports variable interpolation.
- Supports multiline strings.
- Makes string formatting easier.

    ```javascript
    const name = "John";
    const age = 25;

    const message = `My name is ${name} and I am ${age} years old.`;

    console.log(message);
    ```

#  Default Parameters
Used to assign default values to function parameters when arguments are missing or undefined.
```javascript
function greet(name = "Guest") {
    console.log(`Hello ${name}`);
}

greet("John"); // Hello John
greet();       // Hello Guest
greet(undefined); // Hello Guest
greet(null);   // Hello null
```

# Destructuring
Allows extracting values from arrays and properties from objects into variables.

Array destructuring
```javascript
const numbers = [10, 20, 30];

const [first, second, third] = numbers;

console.log(first);  // 10
console.log(second); // 20
```

Object destructuring
```javascript
const person = {
    name: "John",
    age: 25
};

const { name, age } = person;

console.log(name); // John
console.log(age);  // 25
```
#  Closures
A closure occurs when an inner function remembers and accesses variables from its outer function, even after the outer function has finished executing.

```javascript
function counter() {
    let count = 0;

    return function () {
        count++;
        console.log(count);
    };
}

const increment = counter();

increment(); // 1
increment(); // 2
increment(); // 3
```

Key point: Closures help maintain private variables and preserve state between function calls.

#  Arrow Functions vs Regular Functions
|Regular Function	|Arrow Function|
|--|--|
|Uses function keyword	|Uses => syntax|
|Has its own this	|Inherits this from surrounding scope|
|Has its own arguments object	|Does not have its own arguments|
|Can be used as constructors with new	|Cannot be used as constructors|
|Can be used as generator functions with function*	|Cannot be generator functions|

```javascript
// Regular function
function add(a, b) {
    return a + b;
}

// Arrow function
const addArrow = (a, b) => a + b;

console.log(add(10, 20));      // 30
console.log(addArrow(10, 20)); // 30

```
Important: Choose arrow functions when you need lexical this, especially in callbacks. Use regular functions when you need their own this or constructor behaviour.


#  Difference between === and ==


|==|===|
|--|--|
|Loose equality	|Strict equality|
|Performs type coercion|	Does not perform type coercion|
|Compares after possible conversion|	Compares without type conversion|

```javascript
console.log(10 == "10");  // true
console.log(10 === "10"); // false

```
Best practice: Prefer === to avoid unexpected type conversions.

#  Why value === undefined is Better than !value
```!value``` checks whether a value is falsy, not whether it is specifically ```undefined```.

```javascript
const value = 0;

if (!value) {
    console.log("Value is missing");
}
```

This condition also matches:
- 0
- false
- ""
- null
- undefined
- NaN
- 
If you specifically want to check for undefined:
```javascript
if (value === undefined) {
    console.log("Value is undefined");
}
```

**Key point:** Use the condition that matches what you actually want to check.

#  Array Utility Methods Chaining
Method chaining allows multiple array methods to be executed in sequence.
```javascript
const numbers = [10, 5, 30, 20, 15];

const result = numbers
    .filter(num => num > 10)
    .map(num => num * 2)
    .sort((a, b) => a - b);

console.log(result); // [30, 40, 60]
```

Execution:
1. filter() → [30, 20, 15]
2. map() → [60, 40, 30]
3. sort() → [30, 40, 60]


# Difference between null and undefined
|null|	undefined|
|--|--|
|Intentional absence of value|	Value not assigned|
|Assigned explicitly|	Usually assigned by JavaScript|
|Type is object|	Type is undefined|

```javascript
let a;
let b = null;

console.log(a);        // undefined
console.log(b);        // null

console.log(typeof a); // undefined
console.log(typeof b); // object
```

# Importing and Exporting Modules using CommonJS
CommonJS is a module system commonly used in Node.js.
Exporting – module.exports
```javascript
// math.js

function add(a, b) {
    return a + b;
}

module.exports = add;
```

Importing – require()
```javascript
// index.js

const add = require("./math");

console.log(add(10, 20)); // 30

```
Exporting Multiple Functions
```javascript
// math.js

function add(a, b) {
    return a + b;
}

function subtract(a, b) {
    return a - b;
}

module.exports = {
    add,
    subtract
};

```

```javascript
// index.js

const { add, subtract } = require("./math");

console.log(add(10, 20));      // 30
console.log(subtract(20, 10)); // 10
```

Remember:
- module.exports exports functionality.
- require() imports functionality.
- CommonJS is different from ES Modules, which use import and export.

# Different Console Methods
|Method|	Purpose|
|--|--|
|console.log()|	General output|
|console.error()|	Display errors|
|console.warn()|	Display warnings|
|console.info()|	Informational messages|
|console.table()|	Display tabular data|
|console.dir()|	Display object properties|
|console.assert()|	Display message when condition is false|
|console.time()|	Start a timer|
|console.timeEnd()|	Stop a timer and display elapsed time|
|console.count()|	Count the number of calls|
|console.trace()|	Print stack trace|
|console.group()|	Group console messages|
|console.groupEnd()|	End a console group|

```javascript
console.log("Hello");
console.error("Something went wrong");
console.warn("Warning message");
console.info("Information");

console.table([
    { name: "John", age: 25 },
    { name: "David", age: 30 }
]);

console.time("Execution");

for (let i = 0; i < 1000; i++) {
    // Some operation
}

console.timeEnd("Execution");
```

#  Coding Best Practices
Follow the best practices mentioned in the LMS.

Important areas to focus on:
- **Indentation**: Maintain consistent indentation.
- **Variable naming**: Use meaningful and descriptive names.
- **Function naming**: Use descriptive names that indicate what the function does.
- **Loop variables**: Use meaningful names instead of unnecessary single-letter variables.
- **Constants**: Use const by default and let when reassignment is required.
- Avoid **var**: Prefer block-scoped declarations.
- **Avoid global variables**: Keep variables within the required scope.
- **Avoid code duplication**: Reuse functions wherever possible.
- **Use strict equality**: Prefer === over ==.
- **Keep functions small**: Each function should ideally perform one task.
- **Handle errors**: Use appropriate error handling.
- **Comments**: Write comments when they add useful context.
- **Formatting**: Maintain consistent spacing and code structure.


# Passing Functions to Other Functions
Functions can be passed as arguments to other functions. These are called callback functions.

The receiving function can invoke the callback whenever required.
```javascript
function greet(name) {
    console.log(`Hello $DIL4`);
}

function processUser(callback) {
    callback("John");
}

processUser(greet);
```

Output:
```Hello John```


Important:
- greet passes the function itself.
- greet() invokes the function immediately.
- The receiving function decides when to invoke the callback.





# Named Functions vs Anonymous Functions
### Named Function
A function with an assigned name.

```javascript
function greet() {
    console.log("Hello");
}
greet();
```

### Anonymous Function
A function without its own name.
```javascript
const greet = function () {
    console.log("Hello");
};

greet();
```

|Named Function|	Anonymous Function|
|---| ---|
|Has a function name|	Has no function name|
|Can be declared using function declaration syntax|	Commonly used as function expressions|
|Function declarations are hoisted	|Function expressions are not hoisted in the same way|

Important: Anonymous functions assigned to variables can still be referenced using those variables.

#  Variable Number of Arguments
- JavaScript allows functions to receive a variable number of arguments.

- Use the Rest Parameter (...) to collect arguments into an array.
    ```javascript
    function sum(...numbers) {
        return numbers.reduce((total, num) => total + num, 0);
    }

    console.log(sum(10, 20));       // 30
    console.log(sum(10, 20, 30));   // 60
    console.log(sum(10, 20, 30, 40)); // 100
    ```

Remember:
- Rest parameters collect multiple arguments into an array.
- Rest parameters must be the last parameter in a function.
- Rest parameters are different from the arguments object.


#  Debugging Strategies
Debugging is the process of identifying and fixing errors in code.
Important Debugging Techniques
1. Read error messages: Understand what the error says.
2. Check stack traces: Identify where the error originated.
3. Use console.log(): Print variable values and execution flow.
4. Use console.table(): Inspect arrays and objects.
5. Use breakpoints: Pause execution at specific lines.
6. Use the debugger statement: Pause execution from code.
7. Check variable types: Verify whether values have the expected types.
8. Reproduce the error: Find the exact steps that cause it.
9. Isolate the problem: Reduce the code to a smaller example.
10. Fix the root cause: Avoid unnecessary workarounds.
Using the debugger Statement
```javascript
function calculate(a, b) {
    debugger;

    const result = a + b;

    return result;
}

calculate(10, 20);

```

When developer tools are open, execution pauses at debugger.
