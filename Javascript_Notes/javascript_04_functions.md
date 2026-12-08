# JavaScript Functions

Functions are reusable blocks of code that perform a specific task.

## 1. Function Declaration

Defines a named function using the `function` keyword.

```javascript
function square(number) {
    return number * number;
}

console.log(square(5)); // 25
```
- number: Parameter (input).
- 5: Argument (actual value passed).
- return: Sends the result back.

## 2. Function Expression
Stores a function in a variable.
```javascript
const square = function (number) {
    return number * number;
};

console.log(square(5)); // 25
```

- Can be anonymous (without a name).
- Can also have a name (named function expression).

## 3. Calling a Function
Executes a function by using its name followed by parentheses.
```javascript
square(5);
```

- Defining a function does not execute it.
- A function must be in scope when called.
- Function declarations are hoisted. 
- function expressions are not hoisted.

## 4. Parameters and Arguments
- Parameter: Variable defined in the function.
- Argument: Actual value passed when calling the function.


```javascript
function add(a, b) { // Parameters
    return a + b;
}

add(10, 20); // Arguments

```

### Passing Objects and Arrays
Objects and arrays can be modified inside a function, and those changes are visible outside.
```javascript   
const person = { name: "John" };

function updatePerson(obj) {
    obj.name = "David";
}

updatePerson(person);
console.log(person.name); // David

```
Reassigning the parameter itself does not change the original variable.

## 5. Function Hoisting
Function declarations can be called before they appear in the code.

```javascript
console.log(square(5)); // 25

function square(n) {
    return n * n;
}

```

- Works with function declarations.
- Does not work with function expressions declared using let or const before initialization.

## 7. Recursion
A function calling itself is called recursion.
```javascript
function factorial(n) {
    if (n <= 1) {
        return 1; // Base condition
    }

    return n * factorial(n - 1);
}

console.log(factorial(5)); // 120
```

- Base condition stops recursion.
- Each recursive call uses the function call stack.

## IIFE (Immediately Invoked Function Expression)
A function that executes immediately after being defined.
```javascript
(function () {
    console.log("Executed immediately");
})();
```

- Creates its own scope.
- Useful for keeping variables private.

## 8. Function Scope
Variables declared inside a function cannot be accessed outside it.

```javascript
function greet() {
    const message = "Hello";
    console.log(message);
}
greet();
// console.log(message); // ReferenceError

```

Inner functions can access variables from their outer functions.

## 9.Closures
A closure is a function that remembers variables from its outer scope, even after the outer function has finished executing.

```javascript
function counter() {
    let count = 0;

    return function () {
        count++;
        return count;
    };
}
const increment = counter();

console.log(increment()); // 1
console.log(increment()); // 2
console.log(increment()); // 3
```

- Inner function retains access to count.
- Useful for data privacy and maintaining state.

## 10.  arguments Object
Contains arguments passed to a regular function.

```javascript
function add() {
    console.log(arguments[0]);
    console.log(arguments.length);
}

add(10, 20, 30);
```

- Array-like, but not a real array.
- Has indexed values and length.
- Not available in arrow functions.
  
## 11. Default Parameters
Provides default values when arguments are omitted or undefined.
```javascript
function multiply(a, b = 1) {
    return a * b;
}

multiply(5); // 5
multiply(5, 2); // 10
```

## 12. Rest Parameters
Collects remaining arguments into a real array using ....
```javascript
function sum(...numbers) {
    return numbers.reduce((total, n) => total + n, 0);
}

console.log(sum(10, 20, 30)); // 60
```


## 13.  Arrow Functions
Shorter syntax for writing function expressions.

```javascript
const square = (n) => {
    return n * n;
};
```

For a single expression, you can omit {} and return.
```javascript
const square = n => n * n;
```

Multiple parameters:
```javascript
const add = (a, b) => a + b;
```

- Arrow functions are always anonymous.
- Do not have their own this.
- Do not have their own arguments.
- Cannot be used as constructors with new.

Regular Function vs Arrow Function

|Feature|	Regular Function|	Arrow Function|
|-----|---|---|
|Syntax|	function() {}	|() => {}|
|Own ```this```	|Yes|	No|
|Own ```arguments```| 	Yes|	No|
|Constructor (new)	|Yes (if constructible)	|No|
|Hoisting|	Function declarations are hoisted|	No|

Key Takeaways
- Function declarations and expressions define functions.
- Parameters receive arguments.
- return sends a value back.
- Function declarations are hoisted.
- Recursion means a function calls itself.
- Closures retain access to outer variables.
- Default parameters provide fallback values.
- Rest parameters collect arguments into an array.
- Arrow functions provide shorter syntax and inherit this from their surrounding scope.
