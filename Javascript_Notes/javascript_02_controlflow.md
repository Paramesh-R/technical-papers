# JavaScript Statements

- Statements are instructions executed by JavaScript.
- Statements are separated by semicolons (`;`).
- Any JavaScript expression can also be used as a statement.
- Control flow statements control the order in which code executes.

## Block Statement

Groups multiple statements using `{ }`.

```javascript
{
    let x = 10;
    console.log(x);
}
```

- Commonly used with if, for, and while.
- var is not block-scoped.
- let and const are block-scoped.

## Conditional Statements
Execute code based on conditions.

### if...else
```javascript
if (condition) {
    // Executes if true
} else {
    // Executes if false
}
```

### else if
Used to check multiple conditions in sequence.
```javascript
if (age < 18) {
    console.log("Minor");
} else if (age < 60) {
    console.log("Adult");
} else {
    console.log("Senior");
}
```

#### Falsy Values

These values evaluate to false in conditions:
- false
- undefined
- null
- 0
- NaN
- "" (empty string)

All other values, including objects, are truthy.

Note: new Boolean(false) creates an object, which is truthy.

----
## switch Statement

Used to execute code based on matching cases.
```javascript

switch (fruit) {
    case "Apple":
        console.log("Apple");
        break;

    case "Banana":
        console.log("Banana");
        break;

    default:
        console.log("Unknown fruit");
}

```

- case defines possible matches.
- break exits the switch statement.
- Without break, execution continues into the next case (fall-through).
- default executes when no case matches.

## Exception Handling

Used to handle errors without abruptly stopping normal program execution.

### throw

Throws an exception.
```javascript
throw new Error("Something went wrong");
```

----


### try...catch
```javascript

try {
    // Code that might throw an error
} catch (error) {
    console.error(error);
}

```


- try: Contains code to execute.
- catch: Handles exceptions thrown inside try.
- error: Contains the thrown value.


----


### finally

Executes after ```try``` and ```catch```, whether an exception occurs or not.

```javascript
try {
    // Try code
} catch (error) {
    console.error(error);
} finally {
    // Always executes
}
```

**Important**: Avoid returning a value from finally. It can override a return value or exception from ```try``` or ```catch```.

----

### Error Object
Use Error to create standard JavaScript errors.
```javascript
const error = new Error("Invalid input");

console.log(error.name);    // Error
console.log(error.message); // Invalid input
```

Key Takeaways
- { } groups statements into blocks.
- if...else handles conditions.
- switch handles multiple possible values.
- throw raises an exception.
- try...catch handles exceptions.
- finally always executes.