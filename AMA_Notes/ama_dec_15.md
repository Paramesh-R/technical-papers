# AMA Questions - Dec 15, 2026


### 1. Difference between match() and closest() in CSS.
- **match()**: Checks whether the current element itself matches the given CSS selector.
  ```html
    <div class="container">
        <button class="btn">Click me</button>
    </div>
    ```
    ---
  ```javascript
    const button = document.querySelector("button");

    console.log(button.matches(".btn"));       // true
    console.log(button.matches(".container")); // false

  ```
- **closest()**: searches for the nearest matching element. starting from current element and moving upwards through its ancestors.
    ```html
    <div class="container">
        <div class="wrapper">
            <button class="btn">Click me</button>
        </div>
    </div>
    ```
  ---
    ```javascript
    const button = document.querySelector("button");

    console.log(button.closest(".wrapper"));   // wrapper div
    console.log(button.closest(".container")); // container div
    console.log(button.closest(".btn"));       // button itself
    console.log(button.closest(".unknown"));   // null
    ```

### 2. Different ways to select elements in the JavaScript DOM.
|Method	| Purpose|
|--	|  --|
|getElementById()	| 	Selects an element by its ID.|
|getElementsByClassName()	| 	Selects elements by class name.|
|getElementsByTagName()	| 	Selects elements by tag name.|
|querySelector()	| 	Selects the first element matching a CSS selector.|
|querySelectorAll()	| 	Selects all elements matching a CSS selector.|

### 3. List some string utility methods in JavaScript.
|Method	|Purpose	|Example|
|--|--|--|
|charAt()|	Returns character at an index	|"""Hello"".charAt(1) → ""e"""|
|at()|	Returns character at an index (supports negative indexes)	|"""Hello"".at(-1) → ""o"""|
|includes()|	Checks whether a string contains a value	|"""Hello"".includes(""ell"") → true"|
|indexOf()|	Returns first matching index	|"""Hello"".indexOf(""l"") → 2"|
|lastIndexOf()|	Returns last matching index	|"""Hello"".lastIndexOf(""l"") → 3"|
|toUpperCase()|	Converts to uppercase	|"""hello"".toUpperCase() → ""HELLO"""|
|toLowerCase()|	Converts to lowercase	|"""HELLO"".toLowerCase() → ""hello"""|

### 4. Difference between a string and a character.
- **Character**: A single symbol, letter, digit or special character
    Example: 'A', '5', '@'.

- **String**: A sequence of zero or more characters. 
    Example: "Hello", "12345", "Hi!".

### 5. Difference between Object.freeze(), Object.seal(), and Object.preventExtensions().
| Feature                      | `freeze()` | `seal()` | `preventExtensions()` |
|------------------------------|------------|----------|-----------------------|
| Add properties               | No         | No       | No                    |
| Delete properties            | No         | No       | Yes                   |
| Modify existing properties   | No         | Yes      | Yes                   |
| Change property descriptors  | No         | No       | Yes (subject to descriptor rules) |

### 6. Is there any difference between Promises and async/await?
Yes. Both are used to handle asynchronous operations in JavaScript
1. Promises

    Uses .then(), .catch() and .finally() to handle asynchronous results.

2. Async/Await

    Provides cleaner syntax to work with Promises. It makes asynchronous code look similar to synchronous code.
### 7. Difference between findIndex() and indexOf().
| `findIndex()` | `indexOf()` |
|---|---|
| Accepts a callback function. | Accepts a value to search for. |
| Returns index of the first matching element. | Returns index of the first matching value. |
| Returns `-1` if not found. | Returns `-1` if not found. |

### 8. Difference between GET and POST requests.
| GET | POST |
|---|---|
| Retrieves data. | Sends data to the server, commonly to create a resource. |
| Parameters are commonly sent in URL. | Data is commonly sent in request body. |
| Can be cached. | Not cached by default. |
| Should not modify server data. | Can modify server data. |

### 9. What is client-server architecture?
A model where two systems communicate with each other.
- Client: Sends requests (Browser, Mobile App).
- Server: Processes requests and sends responses.
Example: Browser requests user details → Server fetches data → Browser displays it.

### 10. Real-time use cases of asynchronous programming.
- Fetching API data.
- File uploads and downloads.
- Sending emails.
- Database operations.
- Chat applications and notifications.
- Payment processing.
- Timers and background tasks.

### 11. If we resolve a Promise with an empty value, will it be resolved?
A Promise can resolve with any JavaScript value, including empty values. It returns **undefined**.

### 12. Difference between includes() and indexOf().
| `includes()` | `indexOf()` |
|---|---|
| Returns boolean (`true` / `false`). | Returns index (`0`, `1`, etc.). |
| Checks whether a value exists. | Finds the position of a value. |
| Returns `false` if not found. | Returns `-1` if not found. |

### 13. What is a cookie?
A cookie is a small piece of data stored in the browser and associated with a website.

Common uses:
- Maintaining login sessions.
- Remembering user preferences.
- Tracking user activity.
Cookies can be sent automatically with matching HTTP requests.

### 14. Difference between Local Storage and Session Storage.

| Local Storage | Session Storage |
|---|---|
| Data persists until manually cleared. | Data lasts for the page session. |
| Shared across tabs of the same origin. | Separate for each tab. |
| Approximately 5–10 MB (browser-dependent). | Approximately 5–10 MB (browser-dependent). |
| Uses `localStorage`. | Uses `sessionStorage`. |
### 15. What is the difference between a web server and an application server?

| Web Server | Application Server |
|---|---|
| Handles HTTP requests and serves web content. | Executes application business logic. |
| Mainly serves static files. | Mainly generates dynamic responses. |
| Examples: Nginx, Apache. | Examples: Express, Django, Spring Boot. |