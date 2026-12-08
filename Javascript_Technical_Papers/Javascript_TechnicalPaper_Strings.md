
# Popular String Utility Methods in JavaScript

Strings are used to store and manipulate text in JavaScript.

**Important:** Strings are immutable in JavaScript. String methods never modify the original string; they return a new string or another value.

## 1. String Methods

### 1.1 `String.length`

- Returns the number of characters in a string.
- **Immutable:** Does not modify the original string.

```javascript
const name = "JavaScript";

console.log(name.length); // 10
```

### 1.2 `String.toUpperCase()`

- Converts all characters into uppercase.
- **Immutable:** Returns a new string.

```javascript
const text = "javascript";

console.log(text.toUpperCase()); // JAVASCRIPT
console.log(text);               // javascript
```

### 1.3 `String.toLowerCase()`

- Converts all characters into lowercase.
- **Immutable:** Returns a new string.

```javascript
const text = "JAVASCRIPT";

console.log(text.toLowerCase()); // javascript
```

### 1.4 `String.trim()`

- Removes whitespace from both ends of a string.
- **Immutable:** Returns a new string.

```javascript
const text = "  Hello World  ";

console.log(text.trim()); // "Hello World"
console.log(text);        // "  Hello World  "
```

### 1.5 `String.slice()`

- Extracts a portion of a string.
- End index is excluded.
- Supports negative indexes.
- **Immutable:** Returns a new string.

```javascript
const text = "JavaScript";

console.log(text.slice(0, 4));  // Java
console.log(text.slice(-6));    // Script
```

### 1.6 `String.substring()`

- Extracts characters between two indexes.
- End index is excluded.
- Negative values are treated as `0`.
- **Immutable:** Returns a new string.

```javascript
const text = "JavaScript";

console.log(text.substring(0, 4)); // Java
```

### 1.7 `String.replace()`

- Replaces the first matching occurrence by default.
- **Immutable:** Returns a new string.

```javascript
const text = "Hello World";

console.log(text.replace("World", "JavaScript"));
// Hello JavaScript
```

### 1.8 `String.replaceAll()`

- Replaces all matching occurrences.
- **Immutable:** Returns a new string.

```javascript
const text = "apple apple apple";

console.log(text.replaceAll("apple", "mango"));
// mango mango mango
```

### 1.9 `String.split()`

- Splits a string into an array.
- Uses the specified separator.
- **Immutable:** Does not modify the original string.

```javascript
const text = "Apple,Mango,Orange";

console.log(text.split(","));
// ["Apple", "Mango", "Orange"]
```

### 1.10 `String.includes()`

- Checks whether a string contains a particular value.
- Returns `true` or `false`.
- **Immutable:** Does not modify the original string.

```javascript
const text = "JavaScript";

console.log(text.includes("Script")); // true
console.log(text.includes("Python")); // false
```

### 1.11 `String.indexOf()`

- Returns the index of the first matching occurrence.
- Returns `-1` if not found.
- **Immutable:** Does not modify the original string.

```javascript
const text = "JavaScript";

console.log(text.indexOf("Script")); // 4
console.log(text.indexOf("Python")); // -1
```

### 1.12 `String.startsWith()` and `String.endsWith()`

- Checks whether a string starts or ends with a particular value.
- Returns `true` or `false`.
- **Immutable:** Does not modify the original string.

```javascript
const text = "JavaScript";

console.log(text.startsWith("Java")); // true
console.log(text.endsWith("Script")); // true
```

### 1.13 `String.charAt()`

- Returns the character at the specified index.
- **Immutable:** Does not modify the original string.

```javascript
const text = "JavaScript";

console.log(text.charAt(0)); // J
console.log(text.charAt(4)); // S
```

### 1.14 `String.concat()`

- Combines two or more strings.
- **Immutable:** Returns a new string.

```javascript
const first = "Hello";
const second = " World";

console.log(first.concat(second)); // Hello World
```

## 2. String Methods Summary

| Method | Purpose | Mutable / Immutable |
|---|---|---|
| `length` | Get string length | Immutable |
| `toUpperCase()` | Convert to uppercase | Immutable |
| `toLowerCase()` | Convert to lowercase | Immutable |
| `trim()` | Remove surrounding whitespace | Immutable |
| `slice()` | Extract part of a string | Immutable |
| `substring()` | Extract part of a string | Immutable |
| `replace()` | Replace first match | Immutable |
| `replaceAll()` | Replace all matches | Immutable |
| `split()` | Convert string into array | Immutable |
| `includes()` | Check for a substring | Immutable |
| `indexOf()` | Find substring position | Immutable |
| `startsWith()` | Check beginning | Immutable |
| `endsWith()` | Check ending | Immutable |
| `charAt()` | Get character at index | Immutable |
| `concat()` | Combine strings | Immutable |

