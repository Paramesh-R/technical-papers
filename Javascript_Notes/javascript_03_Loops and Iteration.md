# Loops and Iteration

Loops execute a block of code repeatedly until a condition is met.

## 1. for Loop

Used when the number of iterations is known.

```javascript
for (initialization; condition; update) {
    // Code to execute
}
```
Example:

```javascript
for (let i = 0; i < 5; i++) {
    console.log(i);
}
```

Execution order:
1. Initialization – runs once.
2. Condition – checked before each iteration.
3. Code block – executes if condition is true.
4. Update – runs after each iteration.
5. Repeats from step 2.

# while Loop
Executes as long as the condition is true.
let i = 0;
```javascript
while (i < 5) {
    console.log(i);
    i++;
}
```

- Condition is checked before execution.
- May execute zero times.
- Ensure the condition eventually becomes false to avoid infinite loops.

# do...while Loop
Executes the code at least once before checking the condition.
let i = 0;
```
do {
    console.log(i);
    i++;
} while (i < 5);
```

Difference:
- while: Checks condition first.
- do...while: Executes first, then checks condition.




# break Statement
Terminates the current loop immediately.
```javacript
for (let i = 0; i < 10; i++) {
    if (i === 5) {
        break;
    }
    console.log(i);
}

Output: 0 1 2 3 4
```





# continue Statement
Skips the current iteration and moves to the next one.
```javascript
for (let i = 0; i < 5; i++) {
    if (i === 2) {
        continue;
    }
    console.log(i);
}


Output: 0 1 3 4
```

## Difference:
- break: Exits the loop.
- continue: Skips the current iteration.


# Labeled Statement
- Assigns a name to a statement or loop. 
- Can be used with break and continue to control outer loops.

```javascript
outerLoop: for (let i = 0; i < 3; i++) {
    for (let j = 0; j < 3; j++) {
        if (i === 1 && j === 1) {
            break outerLoop;
        }
    }
}

```

# for...in Loop
Iterates over the enumerable property keys of an object.
```javascript
const person = {
    name: "John",
    age: 25
};

for (const key in person) {
    console.log(key, person[key]);
}


Output:
name John
age 25

```

- Iterates over property names (keys).
- Not recommended for iterating over array elements.

# for...of Loop
Iterates over values of iterable objects such as arrays, strings, Maps, and Sets.
```javascript
const fruits = ["Apple", "Banana", "Mango"];

for (const fruit of fruits) {
    console.log(fruit);
}


Output:
Apple
Banana
Mango
```

# for...in vs for...of
|Feature|	``for...in``	|for...of|
|----|--|--|
|Iterates over| 	Keys| 	Values| 
|Common use	|Objects	| Arrays, strings, Maps, Sets| 
|Example|	for (const key in obj)	| for (const value of arr)| 

To iterate over both keys and values of an object:
```javascript
const person = { name: "John", age: 25 };

for (const [key, value] of Object.entries(person)) {
    console.log(key, value);
}
```

## Quick Reference
|Loop|	Purpose|
|--|---|
|for	|Repeat a known number of times|
|while	|Repeat while condition is true|
|do...while	|Execute at least once|
|for...in	|Iterate over object keys|
|for...of	|Iterate over iterable values|
|break	|Exit loop|
|continue	|Skip current iteration|