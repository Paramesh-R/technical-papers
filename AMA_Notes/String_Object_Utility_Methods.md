# JavaScript String and Object Utility Methods

## 1. String Utility Methods

**Note:** Strings are immutable in JavaScript. String methods never modify the original string; they return a new value.

| Method | Purpose | Example | Output | 
|---|---|---|---|
| `toUpperCase()` | Converts to uppercase | `"hello".toUpperCase()` | `"HELLO"` |
| `toLowerCase()` | Converts to lowercase | `"HELLO".toLowerCase()` | `"hello"` |
| `trim()` | Removes spaces from both ends | `"  Hi  ".trim()` | `"Hi"` |
| `includes()` | Checks whether a value exists | `"JavaScript".includes("Script")` | `true` |
| `startsWith()` | Checks starting characters | `"JavaScript".startsWith("Java")` | `true` |
| `endsWith()` | Checks ending characters | `"file.pdf".endsWith(".pdf")` | `true` |
| `indexOf()` | Returns the first matching index | `"Hello".indexOf("l")` | `2` |
| `slice()` | Extracts a portion of a string | `"JavaScript".slice(0, 4)` | `"Java"` |
| `substring()` | Extracts characters between indexes | `"JavaScript".substring(4, 10)` | `"Script"` |
| `replace()` | Replaces the first matching value | `"Hi John".replace("John", "Sam")` | `"Hi Sam"` |
| `replaceAll()` | Replaces all matching values | `"a-a-a".replaceAll("a", "b")` | `"b-b-b"` |
| `split()` | Splits a string into an array | `"a,b,c".split(",")` | `["a","b","c"]` |
| `concat()` | Combines strings | `"Hello".concat(" World")` | `"Hello World"` |
| `repeat()` | Repeats a string | `"Hi ".repeat(3)` | `"Hi Hi Hi "` |
| `charAt()` | Returns character at an index | `"JavaScript".charAt(0)` | `"J"` |

### References

- [MDN – JavaScript String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)
  
### String Methods - Code Examples

```javascript
// ==========================================
// STRING UTILITY METHODS
// ==========================================

// 1. Searching and Checking
console.log("----- Searching and Checking -----");

const message = "Welcome to JavaScript";

console.log(message.includes("JavaScript")); // true
console.log(message.startsWith("Welcome"));  // true
console.log(message.endsWith("Script"));     // true
console.log(message.indexOf("JavaScript"));  // 11


// 2. Extracting and Replacing
console.log("\n----- Extracting and Replacing -----");

const language = "JavaScript";

console.log(language.slice(0, 4));             // Java
console.log(language.substring(4));           // Script
console.log(language.replace("Java", "Type")); // TypeScript


// 3. Splitting a String
console.log("\n----- Splitting a String -----");

const skills = "HTML,CSS,JavaScript";

const result = skills.split(",");

console.log(result); // ["HTML", "CSS", "JavaScript"]


// 4. Removing Spaces
console.log("\n----- Removing Spaces -----");

const username = "  John  ";

console.log(username.trim()); // John
```
---

## 2. JavaScript Object Static Methods (23 Methods)

**Note:** Objects are mutable by default. However, some Object utility methods create new arrays or objects without modifying the original object.


| SNo | Method | Purpose | Example | Mutable or Not – Modifies Original? |
|---:|---|---|---|---|
| 1 | `Object.assign()` | Copies properties from source objects into a target object. | ```Object.assign(user, { age: 30 })``` | **Yes** – Modifies target |
| 2 | `Object.create()` | Creates a new object with the specified prototype. | `Object.create(person)` | **No** – Creates a new object |
| 3 | `Object.defineProperties()` | Adds or modifies multiple properties using property descriptors. | `Object.defineProperties(user, { age: { value: 30, writable: true } })` | **Yes** – Modifies target |
| 4 | `Object.defineProperty()` | Adds or modifies a single property using a property descriptor. | `Object.defineProperty(user, "age", { value: 30, writable: true })` | **Yes** – Modifies target |
| 5 | `Object.entries()` | Returns an array of key-value pairs. | `Object.entries(user)` | **No** – Returns a new array |
| 6 | `Object.freeze()` | Prevents adding, deleting or modifying properties. | `Object.freeze(user)` | **Yes** – Changes object's state |
| 7 | `Object.fromEntries()` | Converts key-value pairs into an object. | `Object.fromEntries([["name", "Sam"]])` | **No** – Creates a new object |
| 8 | `Object.getOwnPropertyDescriptor()` | Returns the descriptor details of a specific property. | `Object.getOwnPropertyDescriptor(user, "name")` | **No** – Returns a new descriptor object |
| 9 | `Object.getOwnPropertyDescriptors()` | Returns descriptors of all own properties. | `Object.getOwnPropertyDescriptors(user)` | **No** – Returns a new object |
| 10 | `Object.getOwnPropertyNames()` | Returns all own string property names, including non-enumerable properties. | `Object.getOwnPropertyNames(user)` | **No** – Returns a new array |
| 11 | `Object.getOwnPropertySymbols()` | Returns all own Symbol properties. | `Object.getOwnPropertySymbols(user)` | **No** – Returns a new array |
| 12 | `Object.getPrototypeOf()` | Returns the prototype of an object. | `Object.getPrototypeOf(user)` | **No** – Only retrieves information |
| 13 | `Object.groupBy()` | Groups iterable elements based on a callback result. | `Object.groupBy(users, user => user.role)` | **No** – Creates a new grouped object |
| 14 | `Object.hasOwn()` | Checks whether an object directly contains a property. | `Object.hasOwn(user, "name")` | **No** – Only checks a property |
| 15 | `Object.is()` | Compares two values to determine whether they are the same value. | `Object.is(10, 10)` | **No** – Only compares values |
| 16 | `Object.isExtensible()` | Checks whether new properties can be added to an object. | `Object.isExtensible(user)` | **No** – Only checks object state |
| 17 | `Object.isFrozen()` | Checks whether an object is frozen. | `Object.isFrozen(user)` | **No** – Only checks object state |
| 18 | `Object.isSealed()` | Checks whether an object is sealed. | `Object.isSealed(user)` | **No** – Only checks object state |
| 19 | `Object.keys()` | Returns an array of own enumerable property names. | `Object.keys(user)` | **No** – Returns a new array |
| 20 | `Object.preventExtensions()` | Prevents adding new properties to an object. | `Object.preventExtensions(user)` | **Yes** – Changes object's state |
| 21 | `Object.seal()` | Prevents adding or deleting properties but allows updating existing writable properties. | `Object.seal(user)` | **Yes** – Changes object's state |
| 22 | `Object.setPrototypeOf()` | Changes the prototype of an existing object. | `Object.setPrototypeOf(user, person)` | **Yes** – Modifies target |
| 23 | `Object.values()` | Returns an array of own enumerable property values. | `Object.values(user)` | **No** – Returns a new array |

---
### References
- [MDN – JavaScript Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)
## Important Notes

### 1. Methods that modify the original object

| Method | What gets modified? |
|---|---|
| `Object.assign()` | Target object's properties |
| `Object.defineProperties()` | Target object's properties |
| `Object.defineProperty()` | Target object's property |
| `Object.freeze()` | Object's property modification permissions |
| `Object.preventExtensions()` | Object's extensibility |
| `Object.seal()` | Object's property modification permissions |
| `Object.setPrototypeOf()` | Object's prototype |

### 2. Important differences

| Methods | Difference |
|---|---|
| `Object.keys()` | Returns property names |
| `Object.values()` | Returns property values |
| `Object.entries()` | Returns key-value pairs |
| `Object.getOwnPropertyNames()` | Includes non-enumerable string properties |
| `Object.getOwnPropertySymbols()` | Returns Symbol properties |
| `Object.getOwnPropertyDescriptors()` | Returns property descriptor details |

### 3. Freeze vs Seal vs Prevent Extensions

| Method | Add Properties | Delete Properties | Modify Existing Properties |
|---|---|---|---|
| `Object.freeze()` | No | No | No |
| `Object.seal()` | No | No | Yes, if writable |
| `Object.preventExtensions()` | No | Yes | Yes, if writable |

### 4. Important Concepts

- **Static methods:** Called directly using `Object.methodName()`.
- **Instance methods:** Called using an object instance, such as `user.hasOwnProperty("name")`.
- **Shallow operations:** `Object.freeze()`, `Object.seal()` and `Object.assign()` do not automatically process nested objects.
- **New object vs original object:** A method returning a new object or array does not necessarily mean the returned value is immutable.



### Object Methods - Code Examples

```javascript


// ==========================================
// OBJECT METHODS - LIVE DEMO
// ==========================================

// Common object
const user = {
    name: "John",
    age: 30
};


// 1. Object.keys()
console.log("\n----- Object.keys() -----");

console.log(Object.keys(user)); // ["name", "age"]


// 2. Object.values()
console.log("\n----- Object.values() -----");

console.log(Object.values(user));   // ["John", 30]


// 3. Object.entries()
console.log("\n----- Object.entries() -----");

console.log(Object.entries(user));  // [["name", "John"], ["age", 30]]


// 4. Object.fromEntries()
console.log("\n----- Object.fromEntries() -----");

const entries = [
    ["name", "John"],
    ["age", 30]
];

const result = Object.fromEntries(entries);

console.log(result);    // { name: "John", age: 30 }


// 5. Object.assign()
console.log("\n----- Object.assign() -----");

const details = {
    city: "New York"
};

Object.assign(user, details);

console.log(user);  // { name: "John", age: 30, city: "New York" }

// Creates a new object instead of modifying user
const newUser = Object.assign({}, user, { country: "India" });

console.log(newUser);
// { name: "John", age: 30, city: "New York", country: "India" }


// 6. Object.freeze()
console.log("\n----- Object.freeze() -----");

const frozenEmployee = {
    name: "John",
    age: 30
};

Object.freeze(frozenEmployee);

frozenEmployee.age = 35;
frozenEmployee.city = "New York";
delete frozenEmployee.name;

console.log(frozenEmployee);
// { name: "John", age: 30 }


// 7. Object.seal()
console.log("\n----- Object.seal() -----");

const sealedEmployee = {
    name: "John",
    age: 30
};

Object.seal(sealedEmployee);

sealedEmployee.age = 35;       // Allowed
sealedEmployee.city = "New York"; // Not allowed
delete sealedEmployee.name;    // Not allowed

console.log(sealedEmployee);
// { name: "John", age: 35 }


// 8. Object.hasOwn()
console.log("\n----- Object.hasOwn() -----");

console.log(Object.hasOwn(user, "name")); // true
console.log(Object.hasOwn(user, "city")); // true
console.log(Object.hasOwn(user, "email")); // false


// 9. Object.create()
console.log("\n----- Object.create() -----");

const person = {
    greet() {
        console.log("Hello!");
    }
};

const employee = Object.create(person);

employee.name = "John";

employee.greet(); // Hello!

console.log(employee.name); // John
console.log(Object.hasOwn(employee, "greet")); // false
console.log(Object.hasOwn(employee, "name"));  // true


// 10. Object.is()
console.log("\n----- Object.is() -----");

console.log(Object.is(10, 10));     // true
console.log(Object.is(10, "10"));   // false
console.log(Object.is(NaN, NaN));   // true
console.log(Object.is(0, -0));      // false
---
