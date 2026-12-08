# Expressions and Operators

- **Expression:** A valid piece of code that produces a value.
  - `x = 7` → assigns `7` to `x`.
  - `3 + 4` → produces `7`.


- **Side effects:** Expressions that change something, such as assigning a value.


- **Operator precedence:** Determines the order of evaluation. Use parentheses `()` to override it.
  
```javascript
  1 + 2 * 3;   // 7
  (1 + 2) * 3; // 9

```
-   Binary operator: Requires two operands (a + b).

-   Unary operator: Requires one operand (!a, ++a).

-   Ternary operator: Requires three operands (condition ? a : b).
  

## 1. Assignment Operators
Assign values to variables or object properties.

| Operator | Meaning |
|---|---|
| = | Assign |
| += | Add and assign |
| -= | Subtract and assign |
| *= | Multiply and assign |
| /= | Divide and assign |
| %= | Remainder and assign |
| **= | Exponent and assign |
| &&= | Assign if left side is truthy |
| ||= | Assign if left side is falsy |
| ??= | Assign if left side is null or undefined |
|...|Spread  Operator - splits iterables into individual elements|

```javascript
let x = 10;
x += 5; // 15 (same as x = x + 5)
```

### Assigning object properties:

```javascript
const obj = {};
obj.name = "John";
obj["age"] = 25;
```
### Destructuring
Extract multiple values from arrays or objects.
```javascript
const [a, b] = [10, 20];

const { name, age } = { name: "John", age: 25 };
```

### Assignment chaining
Assignments return the assigned value.

```javascript
let x, y;
y = x = 10; // Both become 10
```
Avoid assignment chains in **const** variable declarations:

```javascript
const z = y = x = 10; // Only z is declared
```


## 2. Comparison Operators
Compare values and return true or false.

|Operator|Meaning|
|--|--|
|==|Equal (allows type conversion)|
|!=|Not equal (allows type conversion)|
|===|Strict equal (no type conversion)|
|!==|Strict not equal|
|>|Greater than|
|<|Less than|
|>=|Greater than or equal|
|<=|Less than or equal|

```javascript
5 == "5";  // true
5 === "5"; // false
5 !== "5"; // true
```
Prefer === and !== to avoid unexpected type conversions.

## 3. Arithmetic Operators

|Operator|Meaning|Example|
|-|-|-|
|+ | Addition| 5 + 2 -> 7|
|- | Subtraction|5 - 2 -> 3|
|*|Multiplication|5 * 2 -> 10|
|/|Division|5 / 2 -> 2.5|
|%|Remainder|5 % 2 -> 1|
|**|Exponentiation|2 ** 3 -> 8|
|++|Increment|x++|
|--|Decrement|x--|

### Prefix vs Postfix:
```javascript
let x = 5;

console.log(++x); // 6 (increment, then return)
console.log(x++); // 6 (return, then increment)
```

### Unary operators:
```javascript
-5;    // -5
+"10"; // 10 (converts to number)
```

## 4. Bitwise Operators
Operate on the binary (32-bit) representation of numbers.

|Operator|Meaning|
|--|--|
|&|AND|
|\||OR|
|^|XOR|
|~|NOT (inverts bits)|
|<<|Left shift|
|>>|Right shift (preserves sign)|
|>>>|Zero-fill right shift|

Example:
```javascript
15 & 9; // 9
15 | 9; // 15
15 ^ 9; // 6
```

Bitwise operators are mainly useful for low-level operations and bit manipulation.

## 5. Logical Operators
|Operator|Meaning|
|-|-|
|&&|AND|
|\|\||OR|
|!|NOT|
|??|Nullish coalescing|


Important:``` &&```, ```||```, and ```??``` return operand values, not necessarily Boolean values.
```javascript
"Cat" && "Dog"; // "Dog"
"Cat" || "Dog"; // "Cat"

null ?? "Default";      // "Default"
undefined ?? "Default"; // "Default"
0 ?? 10;                // 0
```

### || vs ??
```|| ```uses the right value when the left value is falsy.

```?? ```uses the right value only when the left value is null or undefined.
```javascript
0 || 10; // 10
0 ?? 10; // 0
```
### Short-circuit evaluation
JavaScript stops evaluating when the result is already determined.

```javascript
false && doSomething(); // Function is not called
true || doSomething();  // Function is not called
```

#### Logical AND (&&)
- If the first operand is falsy, JavaScript stops.
- Otherwise, it evaluates the second operand.
 ```javascript
let age = 15;

age >= 18 && console.log("Eligible");
```

#### Logical OR (||)
- If the first operand is truthy, JavaScript stops.
- Otherwise, it evaluates the second operand.

```javascript
console.log(true || false);  // true
console.log(false || 10);    // 10
```

Example:
```javascript
let username = "";

let name = username || "Guest";

console.log(name); // Guest
```

Key difference
| Operator | Stops when |
|---|---|
| && | First operand is falsy |
| \|\| | First operand is truthy |




## 6. BigInt Operators
BigInt supports most arithmetic and bitwise operations.
```javascript
const a = 10n + 20n; // 30n
```
- Cannot mix BigInt and Number in arithmetic.

- Convert explicitly using **BigInt()** or **Number()**.

- \>\>\> is not supported for BigInt.

- BigInt division rounds towards zero.
```javascript
1n + 2;           // TypeError
1n + BigInt(2);   // 3n
Number(1n) + 2;   // 3
```


## 7. String Operators
The + operator concatenates strings.
```javascript
"Hello " + "World"; // "Hello World"

let text = "Hello";
text += " World"; // "Hello World"
```
## 8. Conditional (Ternary) Operator
Short alternative to if...else.

Syntax:
```javascript
condition ? valueIfTrue : valueIfFalse;
```

Example:
```javascript
const status = age >= 18 ? "Adult" : "Minor";
```



## 9. Comma Operator
Evaluates multiple expressions and returns the value of the last expression.
```javascript
const result = (1 + 2, 3 + 4); // 7
```
Commonly used in for loops:
```javascript
for (let i = 0, j = 5; i <= j; i++, j--) {
  console.log(i, j);
}
```
## 10. Unary Operators

|Operator|	Meaning|
|--| -|
|delete|	Deletes an object property|
|typeof|	Returns the type as a string|
|void|	Evaluates an expression and returns undefined
|!|	Logical NOT|
|+|	Converts to number|
|-|	Negates a number|
|++| / --	Increment / decrement|


### delete
```javascript
const user = { name: "John", age: 25 };

delete user.age;

console.log(user); // { name: "John" }
```
Avoid using delete on array elements. It leaves an empty slot and does not change array length. Use splice() to remove elements.

### typeof
Returns the type of a value as a string.
```javascript
typeof "Hello";      // "string"
typeof 10;           // "number"
typeof true;         // "boolean"
typeof undefined;    // "undefined"
typeof {};           // "object"
typeof [];           // "object"
typeof null;         // "object" (historical behavior)
typeof (() => {});   // "function"
```
### void
Evaluates an expression but always returns undefined.
```javascript
void (1 + 2); // undefined
```
## 11. Relational Operators
### in
Checks whether a property exists in an object (including inherited properties).
```javascript
const user = { name: "John" };

"name" in user; // true
"age" in user;  // false
```
For arrays, checks the index, not the element value.
```javascript
const fruits = ["Apple", "Mango"];

0 in fruits;       // true
"Apple" in fruits; // false
```
### instanceof
Checks whether an object is an instance of a particular constructor.
```javascript
const arr = [];

arr instanceof Array;  // true
arr instanceof Object; // true
```

## 12. Basic Expressions


### this
Refers to the object on which a method is called.
```javascript
const user = {
  name: "John",
  getName() {
    return this.name;
  }
};

user.getName(); // "John"
```

---
### Grouping Operator ()
Controls the order of evaluation.


```javascript
1 + 2 * 3;   // 7
(1 + 2) * 3; // 9
```
---
### Property Accessor
Access object properties using ```dot``` or ```bracket``` notation.

```javascript
user.name;
user["name"];
```
---

### Optional Chaining ?.
Safely accesses properties or calls methods when a value might be null or undefined.


```javascript
user?.address?.city;
user?.getName?.();
```


Returns **undefined** instead of throwing a TypeError when the value before ?. is nullish.

---

### new
Creates an instance of an object.
```javascript
const date = new Date();
const map = new Map();
```

---
### super
Used in classes to access the parent class's constructor or methods.
```javascript
super();        // Calls parent constructor
super.method(); // Calls parent method
```
---