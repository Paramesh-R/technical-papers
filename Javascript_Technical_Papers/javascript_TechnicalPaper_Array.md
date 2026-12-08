
## Popular array utility methods - add codeblocks and mention mutable/immutable

## 1. Basics

### 1.1 `Array.pop()`

- Removes the last element from an array.
- Returns the removed element.
- **Mutable:** Modifies the original array.

```javascript
const numbers = [10, 20, 30];

const result = numbers.pop();

console.log(result);  // 30
console.log(numbers); // [10, 20]
```

### 1.2 `Array.push()`

- Adds one or more elements to the end of an array.
- Returns the new array length.
- **Mutable:** Modifies the original array.

```javascript
const numbers = [10, 20];

const result = numbers.push(30, 40);

console.log(result);  // 4
console.log(numbers); // [10, 20, 30, 40]
```

### 1.3 `Array.concat()`

- Combines two or more arrays.
- Returns a new array.
- **Immutable:** Does not modify the original arrays.

```javascript
const arr1 = [10, 20];
const arr2 = [30, 40];

const result = arr1.concat(arr2);

console.log(result); // [10, 20, 30, 40]
console.log(arr1);   // [10, 20]
```

### 1.4 `Array.slice()`

- Extracts a portion of an array.
- Returns a new array.
- End index is excluded.
- **Immutable:** Does not modify the original array.

```javascript
const numbers = [10, 20, 30, 40, 50];

const result = numbers.slice(1, 4);

console.log(result);  // [20, 30, 40]
console.log(numbers); // [10, 20, 30, 40, 50]
```

### 1.5 `Array.splice()`

- Adds, removes, or replaces elements.
- Returns an array containing the removed elements.
- **Mutable:** Modifies the original array.

```javascript
const numbers = [10, 20, 30, 40];

const result = numbers.splice(1, 2, 100);

console.log(result);  // [20, 30]
console.log(numbers); // [10, 100, 40]
```

### 1.6 `Array.join()`

- Converts array elements into a string.
- Uses the specified separator.
- **Immutable:** Does not modify the original array.

```javascript
const fruits = ["Apple", "Mango", "Orange"];

const result = fruits.join(", ");

console.log(result); // Apple, Mango, Orange
console.log(fruits); // ["Apple", "Mango", "Orange"]
```

### 1.7 `Array.flat()`

- Creates a new array by flattening nested arrays.
- Default flattening depth is `1`.
- **Immutable:** Does not modify the original array.

```javascript
const numbers = [1, [2, 3], [4, [5, 6]]];

console.log(numbers.flat());
// [1, 2, 3, 4, [5, 6]]

console.log(numbers.flat(Infinity));
// [1, 2, 3, 4, 5, 6]
```

## 2. Finding Methods

### 2.1 `Array.find()`

- Returns the first element that satisfies the condition.
- Returns `undefined` if no match is found.
- **Immutable:** Does not modify the original array.

```javascript
const numbers = [10, 20, 30, 40];

const result = numbers.find(num => num > 20);

console.log(result); // 30
```

### 2.2 `Array.indexOf()`

- Returns the index of the first matching element.
- Returns `-1` if the element is not found.
- **Immutable:** Does not modify the original array.

```javascript
const numbers = [10, 20, 30, 20];

console.log(numbers.indexOf(20)); // 1
console.log(numbers.indexOf(50)); // -1
```

### 2.3 `Array.includes()`

- Checks whether an array contains a particular element.
- Returns `true` or `false`.
- **Immutable:** Does not modify the original array.

```javascript
const fruits = ["Apple", "Mango", "Orange"];

console.log(fruits.includes("Mango"));  // true
console.log(fruits.includes("Banana")); // false
```

### 2.4 `Array.findIndex()`

- Returns the index of the first element that satisfies the condition.
- Returns `-1` if no match is found.
- **Immutable:** Does not modify the original array.

```javascript
const numbers = [10, 20, 30, 40];

const result = numbers.findIndex(num => num > 20);

console.log(result); // 2
```

## 3. Higher-Order Functions

Higher-order functions are functions that accept other functions as arguments or return functions.

### 3.1 `Array.forEach()`

- Executes a callback function for each array element.
- Returns `undefined`.
- **Immutable:** Does not modify the original array by itself.

```javascript
const numbers = [10, 20, 30];

numbers.forEach(num => {
    console.log(num);
});
```

### 3.2 `Array.filter()`

- Returns a new array containing elements that satisfy the condition.
- Returns an empty array if no elements match.
- **Immutable:** Does not modify the original array.

```javascript
const numbers = [10, 15, 20, 25, 30];

const result = numbers.filter(num => num > 20);

console.log(result);  // [25, 30]
console.log(numbers); // [10, 15, 20, 25, 30]
```

### 3.3 `Array.map()`

- Executes a callback for every array element.
- Returns a new array containing the transformed elements.
- **Immutable:** Does not modify the original array by itself.

```javascript
const numbers = [1, 2, 3, 4];

const result = numbers.map(num => num * 2);

console.log(result);  // [2, 4, 6, 8]
console.log(numbers); // [1, 2, 3, 4]
```

### 3.4 `Array.reduce()`

- Reduces an array into a single accumulated value.
- Takes an accumulator and current element.
- **Immutable:** Does not modify the original array by itself.

```javascript
const numbers = [10, 20, 30, 40];

const result = numbers.reduce((total, num) => {
    return total + num;
}, 0);

console.log(result); // 100
```

### 3.5 `Array.sort()`

- Sorts array elements.
- Sorts as strings by default.
- **Mutable:** Modifies the original array.
- Use a compare function for numeric sorting.

```javascript
const numbers = [40, 10, 30, 20];

numbers.sort((a, b) => a - b);

console.log(numbers); // [10, 20, 30, 40]
```

Descending order:

```javascript
numbers.sort((a, b) => b - a);

console.log(numbers); // [40, 30, 20, 10]
```

## 4. Mutable vs Immutable Summary

| Method | Mutable / Immutable | Return Value |
|---|---|---|
| `pop()` | Mutable | Removed element |
| `push()` | Mutable | New array length |
| `concat()` | Immutable | New array |
| `slice()` | Immutable | New array |
| `splice()` | Mutable | Removed elements |
| `join()` | Immutable | String |
| `flat()` | Immutable | New array |
| `find()` | Immutable | First matching element |
| `indexOf()` | Immutable | Index |
| `includes()` | Immutable | Boolean |
| `findIndex()` | Immutable | Index |
| `forEach()` | Immutable* | Undefined |
| `filter()` | Immutable* | New array |
| `map()` | Immutable* | New array |
| `reduce()` | Immutable* | Accumulated value |
| `sort()` | Mutable | Sorted array |

*These methods do not modify the original array by themselves. However, callbacks can still modify the original array or objects inside it.*

## 5. Important Points to Remember

- **Mutable methods:** `push()`, `pop()`, `splice()`, `sort()`.
- **Immutable methods:** `concat()`, `slice()`, `join()`, `flat()`, `find()`, `indexOf()`, `includes()`, `findIndex()`, `filter()`, `map()`, `reduce()`.
- `forEach()` is mainly used for iteration.
- `map()` is used for transformation.
- `filter()` is used for filtering.
- `reduce()` is used for accumulation.
- `find()` returns an element, whereas `findIndex()` returns its index.
- `slice()` does not modify the original array, whereas `splice()` does.
# Advanced: Array Methods Chaining

## What is Method Chaining?

Method chaining is the process of calling multiple methods one after another on the same array expression.
- Each method operates on the result returned by the previous method.
- Makes code shorter and more readable.
- Commonly used with `map()`, `filter()`, `sort()`, and `reduce()`.
  
## 1. Basic Example

```javascript
const numbers = [1, 2, 3, 4, 5];

const result = numbers
    .filter(num => num > 2)
    .map(num => num * 2);

console.log(result); // [6, 8, 10]
```

**Execution:**

1. `filter()` returns `[3, 4, 5]`.
2. `map()` transforms it into `[6, 8, 10]`.

## 2. Multiple Methods Chaining

```javascript
const numbers = [10, 5, 30, 20, 15];

const result = numbers
    .filter(num => num > 10)
    .map(num => num * 2)
    .sort((a, b) => a - b);

console.log(result); // [30, 40, 60]
```

**Execution:**

1. `filter()` → `[30, 20, 15]`
2. `map()` → `[60, 40, 30]`
3. `sort()` → `[30, 40, 60]`

**Note:** `sort()` modifies the array returned by `map()`, not the original `numbers` array.

## 3. Chaining with Objects

```javascript
const students = [
    { name: "John", marks: 80 },
    { name: "David", marks: 45 },
    { name: "Sam", marks: 90 },
    { name: "Peter", marks: 60 }
];

const result = students
    .filter(student => student.marks >= 60)
    .map(student => student.name);

console.log(result);

// ["John", "Sam", "Peter"]
```

## 4. Chaining with `reduce()`

```javascript
const numbers = [10, 20, 30, 40, 50];

const result = numbers
    .filter(num => num > 20)
    .map(num => num * 2)
    .reduce((total, num) => total + num, 0);

console.log(result); // 240
```

**Execution:**

1. `filter()` → `[30, 40, 50]`
2. `map()` → `[60, 80, 100]`
3. `reduce()` → `240`

