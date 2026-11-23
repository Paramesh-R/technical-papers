# AMA Questions - Nov 23, 2026

### 1. What is rem
rem - "root em"

Relative units of measurements in CSS based on the font size of Root```<html>``` element

```
html {
  font-size: 16px; /* Default browser root size */
}

h1 {
  font-size: 2rem; /* 2 × 16px = 32px */
}

p {
  font-size: 1rem; /* 1 × 16px = 16px */
  padding: 1.5rem; /* 1.5 × 16px = 24px */
}
```

### 2. difference between margin and padding
**padding :** space inside an element's border (between the content and the border)

**margin :** space outside an element's border(between the element and neighboring element)

### 3. What is grid in css
Grid is two dimensional layout system that let user to arrange elements into rows and columns simultaneously.

### 4. How to make characters underlined
HTML: ```<u> ```tag can be used for underline

CSS: ```text-decoration: underline;```


### 5. list some importing package that we use
- os
- sys
- math
- json
- datetime

### 6. How to generate random number using math

Python directly does not support random number generation using Python math function. We use random.randint(min_val, max_val) to generate random numbers.

```
import random

# Cleaner equivalent to the math.floor formula above
custom_num = random.randint(5, 15)
```

### 7. what will be the difference when we use padding for two, three, and four elements

 Padding with 2 Values (top/bottom | left/right)
padding: 10px 20px;
• Top & Bottom: 10px
• Left & Right: 20px


Padding with 3 Values (top | left/right | bottom)
padding: 10px 20px 30px;
• Top: 10px
• Left & Right: 20px
• Bottom: 30px

Padding with 4 Values (top | right | bottom | left)



|Syntax	|Top	|Right	|Bottom	|Left|
|-------------|-|-|-|-|
|padding: 10px; (1 value)	|10px	|10px	|10px	|10px|
|padding: 10px 20px; (2 values)	|10px	|20px	|10px	|20px|
|padding: 10px 20px 30px; (3 values)	|10px	|20px	|30px	|20px|
|padding: 10px 20px 30px 40px; (4 values)	|10px	|20px	|30px	|40px|


### 8. grid template is a shorthand for what
grid-template shorthand property is used for setting **grid-template-rows**, **grid-template-columns** and  **grid-template-areas**

```
.container {
  display: grid;
  
  /* Shorthand */
  grid-template: 100px 1fr / 200px 1fr 1fr;
  
  /* Equivalent longhand */
  grid-template-rows: 100px 1fr;
  grid-template-columns: 200px 1fr 1fr;
  grid-template-areas: none;
}

```
### 9. what is ```<article>``` tag?

<article> tells browsers, search engines, and screen readers that the content inside is a standalone piece of composition.

### 10. types of css
Inline CSS : applies styles direct;t to a singleHTML element using styled inline.

Internal CSS :all style rules inside style tag within head section

External CSS : store all style rules in a separate .css file and link it to one or more HTML files using the ```<link>``` tag in the ```<head>```

### 11. how to reverse a string using slicing in python

Python's slice syntax follows the format ```string[start:stop:step]```:
• start (left blank): Starts from the end of the string automatically when the step is negative.
• stop (left blank): Continues all the way past the first character.
• step (-1): Moves backward one character at a time from right to left.


### 12. What is the priority of css mentioning

!important > Inline CSS > Internal CSS > External CSS > Browser Default


### 13. What is the order of priority in css for class, ID and element
In CSS, ID selectors have the highest priority, followed by Class selectors, and finally Element selectors (ID > Class > Element).

### 14. What is meta data
metadta is "data about data" - information that describes your webpage for browsers , search engines and social media platforms rather than appearing visibly on the page itself.

```<meta>``` tag is the HTML element used to define that infomation inside the ```<head> ```section.


### 15. what is linter
It is code analysis tool. It checks for Logical errors, Syntax errors, Formatting rules and style rules.

### 16. what are the value of position property?
- static (default)
- relative
- absolute
- fixed
- sticky



















