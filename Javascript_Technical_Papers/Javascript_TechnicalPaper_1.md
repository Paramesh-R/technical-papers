## Different datatypes in JavaScript?

|Primitive|	Non-Primitive|
|----| ----|
|Stores a single value|	Stores collections or complex data|
|Immutable	|Objects are mutable|
|Compared by value|	Compared by reference|
|Example: Number, String	|Example: Object, Array|



#### Seven primitive data types:
- **number** for numbers of any kind: integer or floating-point, integers are limited by ±(253-1).
    ```javascript
    typeof 10;            // "number"
    ```
- **bigint** for integer numbers of arbitrary length.
    ```javascript
    typeof 10n;           // "bigint"
    ```
- **string** for strings. A string may have zero or more characters, there’s no separate single-character type.
    ```javascript
    typeof "Hello";       // "string"
    ```
- **boolean** for true/false.
    ```javascript
    typeof true;          // "boolean"
    ```
- **null** for unknown values – a standalone type that has a single value null.
-   ```javascript
    typeof null;     // "object"
    ```
- **undefined** for unassigned values – a standalone type that has a single value undefined.
    ```javascript
    typeof undefined;     // "undefined"
    ```
- **symbol** for unique identifiers.
    ```javascript
    typeof Symbol();      // "symbol"
    ```

#### one non-primitive data type:
- **object** for more complex data structures.
  ```javascript
  const user = {
    name: "Bruce",
    age: 36
    };
    ```
    ```javascript
    typeof {};            // "object"
    typeof [];            // "object"
    typeof function(){};  // "function"
    ```
---

## Scopes in javaScript.
It determines where a variable can be accessed in the code.
1. **Global Scope**
Variables declared outside functions or blocks are accessible throughout the program (subject to module boundaries).
    ```javascript
    let name = "Bruce";

    function greet() {
        console.log(name);
    }

    greet(); // Bruce
    console.log(name); // Bruce
    ```

2. **Function Scope**
Variables declared inside a function are accessible only within that function.
    ```javascript
    function greet() {
        let message = "Hello";
        console.log(message);
    }

    greet(); // Hello

    console.log(message); // ReferenceError
    ```

3. **Block Scope**
Variables declared using let and const inside {} are accessible only within that block.
    ```javascript
    if (true) {
        let age = 30;
        const name = "Bruce";
    }

    console.log(age);  // ReferenceError
    console.log(name); // ReferenceError
    ```

    **Important**: var does not follow block scope.

    ```javascript
    if (true) {
        var age = 30;
    }

    console.log(age); // 30
    ```

4. **Lexical Scope:**
An inner function can access variables from its outer function based on where the function is defined.
    ```javascript
    function outer() {
        let name = "Bruce";

        function inner() {
            console.log(name);
        }

        inner();
    }

    outer(); // Bruce
    ```

    The inner function can access the outer function's variables.

----

# let, var, const



### 1. var
- Function-scoped.
- Can be redeclared.
- Can be reassigned.
- Hoisted and initialized with undefined.
- Does not follow block scope.
    ```javascript
    var name = "Bruce";
    var name = "John"; // Allowed

    name = "David";    // Allowed

    console.log(name); // David
    ```


    Block scope behavior:
    ```javascript
    if (true) {
        var age = 30;
    }

    console.log(age); // 30

    ```
    var is accessible outside the block because it is function-scoped, not block-scoped.

### 2. let
- Block-scoped.
- Cannot be redeclared in the same scope.
- Can be reassigned.
- Hoisted but remains in the Temporal Dead Zone (TDZ) until declaration.
  
    ```javascript
    let name = "Bruce";

    // let name = "John"; // SyntaxError

    name = "David"; // Allowed

    console.log(name); // David
     ```
    Block scope behavior:

    ```javascript
        if (true) {
        let age = 30;
        }

        console.log(age); // ReferenceError
    ```

### 3. const
- Block-scoped.
- Cannot be redeclared in the same scope.
- Cannot be reassigned.
- Must be initialized during declaration.
- Hoisted but remains in the TDZ until declaration.
    ```javascript
    const name = "Bruce";

    // const name = "John"; // SyntaxError
    // name = "David";      // TypeError

    console.log(name);


    ```
    Important: const with objects and arrays
const prevents reassignment, but it does not make objects or arrays immutable.

    ```javascript
    const user = {
        name: "Bruce"
    };

    user.name = "John"; // Allowed

    user = {}; // TypeError
    ```

    The object can be modified, but the variable cannot point to a different object.

4. Comparison
   
    |Feature	|var	|let	|const|
    |-|-|-|-|
    |Scope	|Function	|Block	|Block|
    |Redeclaration	|Yes	|No	|No|
    |Reassignment	|Yes	|Yes	|No|
    |Hoisting	|Yes	|Yes	|Yes|
    |Initial value	|undefined	|TDZ	|TDZ|
    |Must initialize?	|No	|No	|Yes|

----


## why we must not use var

- It does not follow block scope.

- It allows accidental redeclaration.

- Hoisting can cause unexpected behaviour.

- It makes debugging and maintaining code difficult.




# why using global variables is bad
  - Unwanted Modification may lead to unexpected behavior.
  - Naming Conflicts: Different parts of an application may accidentally use the same variable name.
  - Difficult to debug when variable changes unexpectedly.

# truthy and falsy values

|FALSY VALUE|TRUTHY VALUE|
|---|---|
|false|"hello"|
|0|"0"|
|-0|"false"|
|0n|[]|
|""|{}|
|null|function() {}|
|undefined|-1|
|NaN|1|

All values other than falsy values are truthy.






## Function hoisting:
- Function hoisting allows us to call a function before its declaration in the code.

    ```javascript
    greet(); // Hello

    function greet() {
        console.log("Hello");
    }
    ```
- **Function expressions** are not fully hoisted.
    ```javascript
    greet(); // ReferenceError

    const greet = function() {
        console.log("Hello");
    };
    ```
- **Arrow functions** also behave like function expressions.
    ```javascript
    greet(); // ReferenceError

    const greet = () => {
        console.log("Hello");
    };
    ```
|Function Type	Hoisting |Behaviour|
|--|--|
|Function declaration	Fully |hoisted|
|Function expression with var	Variable initialized as |undefined|
|Function expression with let	|TDZ|
|Function expression with const	|TDZ|
|Arrow function with let / const	|TDZ|



## what happens when a function does not have a return statement
JavaScript automatically returns undefined when a function does not have a return statement.
```javascript
function greet() {
    console.log("Hello!");
}

const result = greet();

console.log(result); // undefined

```



## different ways of declaring a function

1. Function Declaration
    ```javascript
    function greet() {
        console.log("Hello!");
    }

    greet();
    ```

   - Can be called before its declaration (hoisting).
   - Has a function name.
     
2. Function Expression
    ```javascript
    const greet = function() {
        console.log("Hello!");
    };

    greet();
    ```

   - Function assigned to a variable.
   - Cannot be called before initialization.
   - Can be anonymous or named.
3. Arrow Function
    ```javascript
    const greet = () => {
        console.log("Hello!");
    };

    greet();
    ```


      - Shorter syntax.
      - Does not have its own this.
      - Cannot be used as a constructor.
      - 
4. Anonymous Function
   
    - A function without a name, commonly used as a callback.
    ```javascript
    setTimeout(function() {
        console.log("Hello!");
    }, 1000);

    ```

1. Immediately Invoked Function Expression (IIFE)
   -   A function that executes immediately after being created.
    ```javascript
    (function() {
    console.log("Hello!");
    })();
    ```

Quick comparison

|Type|	Hoisted?|	Own this?|
|- |-| -|
|Function Declaration|	Yes|	Yes|
|Function Expression|	No*|	Yes|
|Arrow Function|	No*|	No|
|IIFE	|Depends on how declared|	Depends on function type|

*The variable declaration follows its own hoisting rules, but the function expression cannot be called before initialization when assigned using let or const.


## pass by reference and pass by value - add codeblocks


JavaScript always uses **Pass by Value**. However, the behaviour differs between primitive and non-primitive data types.

### 1. Pass by Value (Primitive Types)

- A copy of the actual value is passed.
- Changes made inside the function do not affect the original variable.

```javascript
let a = 10;

function changeValue(x) {
    x = 20;
}

changeValue(a);

console.log(a); // 10
```

### 2. Objects and Arrays (Reference Value)

- A copy of the reference value is passed.
- Both variables refer to the same object in memory.
- Modifying object properties affects the original object.
- Reassigning the parameter does not affect the original variable.

```javascript
let person = {
    name: "John"
};

function changeName(obj) {
    obj.name = "David";
}

changeName(person);

console.log(person.name); // David
```

### Reassigning the Parameter

```javascript
let person = {
    name: "John"
};

function changePerson(obj) {
    obj = {
        name: "David"
    };
}

changePerson(person);

console.log(person.name); // John
```

### 3. Key Differences

| Primitive Types | Objects and Arrays |
|---|---|
| A copy of the value is passed. | A copy of the reference value is passed. |
| Changes do not affect the original value. | Property changes affect the original object. |
| Examples: Number, String, Boolean. | Examples: Object, Array, Function. |

### Key Takeaway

- JavaScript always uses **Pass by Value**.
- Primitive values are copied directly.
- Objects and arrays pass a copy of their reference value.
- Modifying object properties affects the original object.
- Reassigning the parameter does not affect the original reference.
  
  
## different types of for loops - for with numbers, for..in, for..of, forEach, while

Loops are used to execute a block of code repeatedly.

## 1. `for` Loop

Used when we know how many times the loop should execute.

```javascript
for (let i = 0; i < 5; i++) {
    console.log(i);
}

// Output: 0 1 2 3 4
```

- Initialization: `let i = 0`
- Condition: `i < 5`
- Increment: `i++`

## 2. `for...in` Loop

Used to iterate over the **keys (property names)** of an object.

```javascript
const person = {
    name: "John",
    age: 25,
    city: "Chennai"
};

for (let key in person) {
    console.log(key, person[key]);
}
```

**Output:**
```text
name John
age 25
city Chennai
```

- Iterates over enumerable property keys.
- Commonly used with objects.
- Avoid using it for array iteration when order matters.

## 3. `for...of` Loop

Used to iterate over the **values** of iterable objects such as arrays, strings, Maps and Sets.

```javascript
const fruits = ["Apple", "Mango", "Orange"];

for (let fruit of fruits) {
    console.log(fruit);
}
```

**Output:**
```text
Apple
Mango
Orange
```

- Directly accesses values.
- Does not require an index.
- Supports `break` and `continue`.

## 4. `forEach()` Method

Used to execute a callback function for each array element.

```javascript
const numbers = [10, 20, 30];

numbers.forEach((number, index) => {
    console.log(index, number);
});
```

**Output:**
```text
0 10
1 20
2 30
```

- Available on arrays.
- Provides value, index and original array as callback arguments.
- Cannot be stopped using `break` or `continue`.
- Does not return a new array.

## 5. `while` Loop

Executes a block of code as long as the condition is true.

```javascript
let i = 0;

while (i < 5) {
    console.log(i);
    i++;
}
```

**Output:**
```text
0 1 2 3 4
```

- Checks the condition before execution.
- Useful when the number of iterations is unknown.
- Make sure the condition eventually becomes false to avoid infinite loops.

## 6. Quick Comparison

| Loop | Purpose |
|---|---|
| `for` | Iterate using an index or counter |
| `for...in` | Iterate over object keys |
| `for...of` | Iterate over iterable values |
| `forEach()` | Execute a callback for each array element |
| `while` | Repeat while a condition is true |

## Key Takeaways

- Use `for` when you need index-based iteration.
- Use `for...in` for object properties.
- Use `for...of` for iterable values.
- Use `forEach()` for simple array iteration.
- Use `while` when the number of iterations is unknown.


## searching mdn (mozilla developer network)
MDN Web Docs is a free documentation platform for learning and referencing web technologies such as HTML, CSS, and JavaScript.

Website: MDN Web Docs
1. How to Search on MDN
- Open the MDN website.
- Use the search bar to search for a specific topic.
- Enter keywords such as:
  - JavaScript Array
  - Array.prototype.map()
  - JavaScript for...of
  - Promise
- Open the relevant documentation page.
2. Search Using Google
You can also search MDN directly through Google.

Use the following format:
<topic> mdn


Examples:
JavaScript closures mdn
JavaScript promises mdn
Array filter method mdn
JavaScript event loop mdn


3. Tips for Effective Searching
- Search using specific technical terms.
- Include JavaScript in your search query.
- Prefer official MDN documentation.
- Read examples and try them yourself.
- Refer to the browser compatibility section when learning Web APIs.
Useful Links
- MDN JavaScript Guide
- MDN JavaScript Reference
- MDN Learn Web Development
Key Takeaway: Make MDN your primary reference for understanding JavaScript concepts, syntax, methods, and browser APIs
