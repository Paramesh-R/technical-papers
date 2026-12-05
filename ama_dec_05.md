# AMA Questions - Dec 05, 2026


### 1. What is Object.entries()?
Object.entries() converts an object's key-value pairs into an array of arrays.

```javascript
const user = { name: "John", age: 25 };

console.log(Object.entries(user));

// [['name', 'John'], ['age', 25]]
```


---
### 2. what is object in JavaScript?
An Object is a collection of key-value pairs used to store related data.

```javascript
const person = {
    name: "John",
    age: 25
};

console.log(person.name);
console.log(person["age"]);
```

---
### 3. Difference between python3 and python3.x ?
- 3 in the version refers to the entire Python3 version family.
- 3.x refers to a specific release in Python 3, where **x** represents the minor version.
  
Examples:
- Python 3.8
- Python 3.10
- Python 3.12
  
---
### 4. what are the breakpoints for mobile, tablet, and desktop?

Common CSS breakpoints:

|Device|	Screen width|
|----| ----|
|Mobile|	Below 768px|
|Tablet|	768px – 1023px|
|Desktop|	1024px and above|

---
### 5. how do you iterate keys in object?

- Using Object.keys() with for...of:

    ```javascript
    const user = { name: "John", age: 25 };

    for (const key of Object.keys(user)) {
        console.log(key);
    }

    ```

- Object.values() : Get values.
  
- Object.entries() : Get key-value pairs.

- for...in : Iterate over enumerable property keys (including inherited ones).
---
### 6. Difference between slice and splice

**slice()**:
- Does not modify original array	
- Returns selected elements	
- Used to extract elements	

**splice()**:
- Modifies original array
- Returns removed elements
- Used to add, remove or replace elements
---
### 7. why is using a global variable bad
- Can be modified from anywhere.
- Makes debugging difficult.
- Can cause naming conflicts.
- Makes code harder to maintain and test.

Better approach: Use local variables and pass data through function parameters.

---
### 8. name the element whether the element is present in a set
Use the **has()** method.
```javascript
const numbers = new Set([1, 2, 3, 4]);

console.log(numbers.has(3)); // true
console.log(numbers.has(5)); // false
```
---
### 9. what is closure()
A closure is a function that remembers and accesses variables from its outer scope, even after the outer function has finished executing.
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
```

Here, the inner function remembers the count variable.

---
### 10. how to check type of data

Use the typeof operator.
```javascript
typeof "Hello";    // "string"
typeof 25;         // "number"
typeof true;       // "boolean"
typeof undefined;  // "undefined"
typeof {};         // "object"
typeof [];         // "object"
typeof function(){}; // "function"
typeof null;        // "object" due to javascript behavior
```

To check arrays:
```javascript
Array.isArray([1, 2, 3]); // true
```




---
### 11. what is callback function

A callback is a function passed as an argument to another function and executed by that function.

```javascript
function greet(name, callback) {
    console.log("Hello " + name);
    callback();
}

function sayBye() {
    console.log("Goodbye");
}

greet("John", sayBye);
```
--- 
### 12. What is a Ternary operator
It is a shorthand for writing an if-else condition.

Syntax:
```
condition ? expression1 : expression2;
```

Example:
```javascript
const age = 20;

const result = age >= 18 ? "Adult" : "Minor";

console.log(result); // Adult
```

--- 
### 13. Difference between **undefined** and **not defined**

**undefined**	
  - Variable is declared but has no assigned value	
  - Returns undefined	

**Not defined**
- Accessing it throws a ReferenceError
- Variable has not been declared
  
```javascript
let name;

console.log(name); // undefined

console.log(age);  // ReferenceError: age is not defined
```
--- 
### 14. var is a function scope so what does it mean

  - **var** is accessible throughout the function in which it is declared, regardless of the block in which it was declared.
  - With **let**, the variable is block-scoped

    ```javascript
    function test() {
        if (true) {
            var name = "John";
            let name = "John";
        }

        console.log(name); // John
        console.log(name); // ReferenceError
    }

    test();
    ```


  - var : Function scoped.
  - let : Block scoped.
  - const : Block scoped.