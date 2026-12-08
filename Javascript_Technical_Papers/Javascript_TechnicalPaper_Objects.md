## popular object utility methods - add codeblocks and mention mutable/immutable
# Popular Object Utility Methods in JavaScript

Objects store data in key-value pairs.

JavaScript provides built-in methods through the `Object` constructor to create, inspect, copy, and manipulate objects.

## 1. Object Methods

### 1.1 `Object.keys()`

- Returns an array containing the object's own enumerable property names.
- **Immutable:** Does not modify the original object.

```javascript
const person = {
    name: "John",
    age: 25,
    city: "Chennai"
};

console.log(Object.keys(person));
// ["name", "age", "city"]
```

### 1.2 `Object.values()`

- Returns an array containing the object's own enumerable property values.
- **Immutable:** Does not modify the original object.

```javascript
const person = {
    name: "John",
    age: 25
};

console.log(Object.values(person));
// ["John", 25]
```

### 1.3 `Object.entries()`

- Returns an array of key-value pairs.
- Each pair is represented as an array.
- **Immutable:** Does not modify the original object.

```javascript
const person = {
    name: "John",
    age: 25
};

console.log(Object.entries(person));

// [["name", "John"], ["age", 25]]
```

### 1.4 `Object.fromEntries()`

- Converts an array of key-value pairs into an object.
- **Immutable:** Creates a new object.

```javascript
const entries = [
    ["name", "John"],
    ["age", 25]
];

const person = Object.fromEntries(entries);

console.log(person);
// { name: "John", age: 25 }
```

### 1.5 `Object.assign()`

- Copies properties from one or more source objects into a target object.
- **Mutable:** Modifies the target object.
- Performs a shallow copy.

```javascript
const person = {
    name: "John"
};

const details = {
    age: 25
};

Object.assign(person, details);

console.log(person);
// { name: "John", age: 25 }
```

To create a new object without modifying the original:

```javascript
const person = {
    name: "John",
    age: 25
};

const updatedPerson = Object.assign({}, person, {
    city: "Chennai"
});

console.log(updatedPerson);
// { name: "John", age: 25, city: "Chennai" }

console.log(person);
// { name: "John", age: 25 }
```

### 1.6 `Object.freeze()`

- Prevents adding, removing, or modifying existing properties.
- **Mutable:** Does not modify the object's contents, but changes its mutability state.
- Provides shallow freezing.

```javascript
const person = {
    name: "John",
    age: 25
};

Object.freeze(person);

person.age = 30;
person.city = "Chennai";

console.log(person);
// { name: "John", age: 25 }
```

### 1.7 `Object.seal()`

- Prevents adding or removing properties.
- Existing properties can still be modified.
- **Mutable:** Changes the object's extensibility state.

```javascript
const person = {
    name: "John",
    age: 25
};

Object.seal(person);

person.age = 30;
person.city = "Chennai";

console.log(person);
// { name: "John", age: 30 }
```

### 1.8 `Object.hasOwn()`

- Checks whether an object has a particular own property.
- Returns `true` or `false`.
- **Immutable:** Does not modify the original object.

```javascript
const person = {
    name: "John",
    age: 25
};

console.log(Object.hasOwn(person, "name")); // true
console.log(Object.hasOwn(person, "city")); // false
```

### 1.9 `Object.create()`

- Creates a new object using an existing object as its prototype.
- **Immutable:** Creates a new object without modifying the prototype object.

```javascript
const person = {
    greet() {
        console.log("Hello!");
    }
};

const user = Object.create(person);

user.name = "John";

user.greet(); // Hello!
console.log(user.name); // John
```

### 1.10 `Object.is()`

- Compares two values.
- Similar to strict equality (`===`), but handles `NaN` and signed zero differently.
- **Immutable:** Does not modify any values.

```javascript
console.log(Object.is(10, 10));   // true
console.log(Object.is(NaN, NaN)); // true
console.log(Object.is(0, -0));    // false
```

### 1.11 `Object.getOwnPropertyNames()`

- Returns an array of all own property names, including non-enumerable properties.
- **Immutable:** Does not modify the original object.

```javascript
const person = {
    name: "John",
    age: 25
};

console.log(Object.getOwnPropertyNames(person));
// ["name", "age"]
```

## 2. Object Methods Summary

| Method | Purpose | Mutable / Immutable |
|---|---|---|
| `Object.keys()` | Get property names | Immutable |
| `Object.values()` | Get property values | Immutable |
| `Object.entries()` | Get key-value pairs | Immutable |
| `Object.fromEntries()` | Convert entries into object | Immutable |
| `Object.assign()` | Copy properties | Mutable (target) |
| `Object.freeze()` | Prevent property modifications | Changes object state |
| `Object.seal()` | Prevent adding/removing properties | Changes object state |
| `Object.hasOwn()` | Check own property | Immutable |
| `Object.create()` | Create object with a prototype | Immutable (prototype) |
| `Object.is()` | Compare two values | Immutable |
| `Object.getOwnPropertyNames()` | Get all own property names | Immutable |

## 3. Important Points to Remember

- **Strings are immutable:** String methods never change the original string.
- **Objects are mutable:** Their properties can be modified.
- `Object.keys()`, `Object.values()`, and `Object.entries()` return arrays.
- `Object.assign()` performs a shallow copy, not a deep copy.
- `Object.freeze()` and `Object.seal()` are shallow operations.
- `Object.freeze()` does not automatically freeze nested objects.



