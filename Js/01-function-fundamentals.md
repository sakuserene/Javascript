# Stage 1: Essential Functions
## Unit 01: Function Fundamentals

**Previous:** JavaScript Loop Patterns  
**Next:** Unit 02 - Parameters and Arguments  
**Target mastery:** Independent understanding and practical application

In this unit, we build on variables, expressions, conditional statements and plain loops. Our focus is understanding how functions allow us to organize existing logic into independent, reusable operations. All four concept clusters are taught together because they are closely related.

## Table of contents

1. [Learning objectives](#1-learning-objectives)
2. [Introduction and mental model](#2-introduction-and-mental-model)
3. [Function anatomy and declarations](#3-function-anatomy-and-declarations)
4. [Function invocation and execution](#4-function-invocation-and-execution)
5. [Function naming](#5-function-naming)
6. [Progressive real-world examples](#6-progressive-real-world-examples)
7. [Common mistakes](#7-common-mistakes)
8. [Progressive exercises and solutions](#8-progressive-exercises-and-solutions)
9. [Summary and key takeaways](#9-summary-and-key-takeaways)
10. [Mastery checkpoint](#10-mastery-checkpoint)
11. [Curriculum coverage](#11-curriculum-coverage)
12. [Lesson navigation](#12-lesson-navigation)

## 1. Learning objectives

- Explain what a function is and why it is useful.
- Recognize and explain the components of a function.
- Declare and invoke functions.
- Write functions with and without parameters.
- Write functions with and without explicit return values.
- Understand how execution enters and exits a function.
- Call functions repeatedly with different inputs.
- Choose meaningful function names.
- Convert existing JavaScript logic into reusable functions.

## 2. Introduction and mental model

### 2.1 What is a function?

A function is a reusable unit of code designed to perform a particular operation. Instead of writing the same instructions repeatedly, we can place those instructions inside a function and execute them whenever necessary.

A function can receive information, process information, produce a result, perform an action, and combine multiple operations. A function does not necessarily need to receive inputs or explicitly return a result.

### 2.2 The input-process-output mental model

```text
Input: price = 500, quantity = 3
  |
  v
Function: calculateTotal
Process: 500 * 3
  |
  v
Output: 1500
```

Think of a function as a small machine. You provide information, the machine performs an operation, and it may give you a result. The same machine can process different inputs without changing its internal instructions.

### 2.3 Why do functions exist?

Consider a shop calculating the total cost of three separate purchases.

Without functions:

```js
const price1 = 500;
const quantity1 = 3;
const total1 = price1 * quantity1;
console.log(total1);

const price2 = 200;
const quantity2 = 4;
const total2 = price2 * quantity2;
console.log(total2);

const price3 = 150;
const quantity3 = 2;
const total3 = price3 * quantity3;
console.log(total3);
```

Output:

```text
1500
800
300
```

Notice that the calculation is repeated: `price1 * quantity1`, `price2 * quantity2`, `price3 * quantity3`. The values change, but the operation remains the same.

With a function:

```js
function calculateTotal(price, quantity) {
  return price * quantity;
}

console.log(calculateTotal(500, 3));
console.log(calculateTotal(200, 4));
console.log(calculateTotal(150, 2));
```

Output:

```text
1500
800
300
```

The calculation is now defined once and executed three times.

### 2.4 Benefits of functions

| Benefit | Explanation |
|---|---|
| Reusability | Write an operation once and use it repeatedly. |
| Parameterization | Perform the same operation using different inputs. |
| Readability | Give meaningful names to operations. |
| Organization | Group related instructions together. |
| Maintainability | Change an operation in one place. |
| Testability | Test individual operations independently. |
| Decomposition | Break large problems into smaller problems. |

### 2.5 Functions versus loops

| Loop | Function |
|---|---|
| Repeats instructions | Organizes reusable instructions |
| Controlled by iteration | Executed through invocation |
| Can exist inside a function | Can be called inside a loop |
| Primarily handles repetition | Primarily handles reusable operations |

A function does not replace a loop. It can contain a loop.

```js
function displayNumbers() {
  for (let i = 1; i <= 3; i++) {
    console.log(i);
  }
}

displayNumbers();
displayNumbers();
```

Output:

```text
1
2
3
1
2
3
```

The loop controls repetition inside the function. Calling the function again repeats the entire operation.

## 3. Function anatomy and declarations

### 3.1 General syntax

```js
function functionName(parameters) {
  // Instructions
  return result;
}
```

A function declaration defines a named function.

```js
function calculateTotal(price, quantity) {
  const total = price * quantity;

  return total;
}

const result = calculateTotal(500, 3);
```

### 3.2 Components of a function

| Component | Example |
|---|---|
| Keyword | `function` |
| Function name | `calculateTotal` |
| Parameters | `(price, quantity)` |
| Function body | Instructions within curly braces |
| Return statement | `return total;` |
| Invocation | `calculateTotal(500, 3)` |
| Arguments | `500, 3` |

#### A. Function keyword

The `function` keyword introduces a traditional function declaration. It tells JavaScript that we are defining a function.

#### B. Function name

`calculateTotal` identifies the function and allows us to invoke it later. The name should communicate the operation the function performs.

#### C. Parameter list

`(price, quantity)` contains local bindings that receive input values when the function is called.

| Parameter | Responsibility |
|---|---|
| `price` | Price of one item |
| `quantity` | Number of items |

Parameters do not require `let` or `const` in the parameter list.

#### D. Function body

```js
{
  const total = price * quantity;
  return total;
}
```

The function body contains the instructions that execute when the function is invoked. The curly braces mark the beginning and end of the body.

#### E. Return statement

`return total;` ends the current function execution and sends a value back to the calling code.

#### F. Function invocation

`calculateTotal(500, 3)` executes the function. The values `500` and `3` are called arguments. JavaScript assigns them to the corresponding parameters by position.

| Argument | Parameter |
|---:|---|
| 500 | `price` |
| 3 | `quantity` |

We will study parameters and arguments in greater depth in Unit 02.

### 3.3 Expression decomposition

```js
const result = calculateTotal(500, 3);
```

JavaScript processes the right-hand side before completing the variable initialization.

| Step | Operation |
|---|---|
| 1. Evaluate the arguments | `500, 3` |
| 2. Invoke the function | `calculateTotal(500, 3)` |
| 3. Initialize parameters | `price = 500; quantity = 3` |
| 4. Execute the calculation | `500 * 3 = 1500` |
| 5. Return the result | `return 1500` |
| 6. Initialize result | `const result = 1500` |

The function call is an expression that evaluates to the returned value. Therefore `const result = calculateTotal(500, 3);` produces the same value in `result` as `const result = 1500;`. The difference is that the function calculates the value dynamically.

### 3.4 Four basic function configurations

| Configuration | Receives inputs through parameters | Explicitly returns a value |
|---|---|---|
| Without parameters or explicit return | No | No |
| With parameters but no explicit return | Yes | No |
| Without parameters but with return | No | Yes |
| With parameters and return | Yes | Yes |

#### Configuration 1: Without parameters or explicit return

```js
function displayWelcome() {
  console.log("Welcome to our shop");
}
displayWelcome();
```

Output: `Welcome to our shop`. The function performs an action using fixed information.

#### Configuration 2: With parameters but no explicit return

```js
function greetCustomer(name) {
  console.log("Welcome, " + name);
}
greetCustomer("Alice");
greetCustomer("David");
```

```text
Welcome, Alice
Welcome, David
```

The function receives information and performs an action using that information.

#### Configuration 3: Without parameters but with return

```js
function getDeliveryFee() {
  return 150;
}
const fee = getDeliveryFee();
console.log(fee);
```

Output: `150`. The function produces a value without requiring arguments.

#### Configuration 4: With parameters and return

```js
function calculateDeliveryFee(distance, rate) {
  return distance * rate;
}
const fee = calculateDeliveryFee(10, 25);
console.log(fee);
```

Output: `250`. The function receives information, processes it and returns a result. This configuration is particularly useful for reusable calculations and data processing.

### 3.5 What happens when there is no return statement?

```js
function displayMessage() {
  console.log("Hello");
}
const result = displayMessage();
console.log(result);
```

```text
Hello
undefined
```

`console.log("Hello")` displays information. The function finishes without explicitly returning a value, so its call evaluates to `undefined`. A function without an explicit return value still has a result: `undefined`, assuming it completes normally. We will examine this thoroughly in Unit 03.

## 4. Function invocation and execution

### 4.1 Defining versus invoking a function

```js
function displayMessage() {
  console.log("Processing payment");
}
```

This makes the function available. It does not execute the function body.

```js
displayMessage();
```

This executes the instructions inside the function. Output: `Processing payment`.

Think of defining a function as creating a set of instructions and invoking it as requesting that those instructions be performed.

### 4.2 Entering and exiting a function

```js
console.log("Start");
function processOrder() {
  console.log("Checking order");
  console.log("Processing order");
}
processOrder();
console.log("End");
```

```text
Start
Checking order
Processing order
End
```

| Step | Execution location | Operation | Output |
|---:|---|---|---|
| 1 | Calling code | Display start message | Start |
| 2 | Calling code | Invoke `processOrder()` | - |
| 3 | Function body | Execute first instruction | Checking order |
| 4 | Function body | Execute second instruction | Processing order |
| 5 | Function body | Reach end of function | - |
| 6 | Calling code | Resume after invocation | - |
| 7 | Calling code | Display end message | End |

For ordinary synchronous functions, the calling code waits for the function to finish before continuing.

### 4.3 Calling a function repeatedly

```js
function calculateSquare(number) {
  return number * number;
}
console.log(calculateSquare(2));
console.log(calculateSquare(5));
console.log(calculateSquare(8));
```

```text
4
25
64
```

Each invocation executes the same function body using its own parameter binding.

| Invocation | `number` | Expression | Returned value |
|---:|---:|---|---:|
| 1 | 2 | `2 * 2` | 4 |
| 2 | 5 | `5 * 5` | 25 |
| 3 | 8 | `8 * 8` | 64 |

The function does not need to be declared again for each invocation.

#### Execution practice

Try arguments from 0 to 20. For example, `calculateSquare(5)` initializes `number = 5`, evaluates `5 * 5`, and returns `25`.

### 4.4 Calling multiple functions

```js
function displayHeader() {
  console.log("SALES REPORT");
}
function calculateTotal(price, quantity) {
  return price * quantity;
}
function displayFooter() {
  console.log("End of report");
}
displayHeader();
const total = calculateTotal(200, 5);
console.log(total);
displayFooter();
```

```text
SALES REPORT
1000
End of report
```

| Function | Responsibility |
|---|---|
| `displayHeader()` | Display the report heading |
| `calculateTotal()` | Calculate the purchase cost |
| `displayFooter()` | Display the closing message |

This introduces function decomposition, which we will study in Unit 08.

### 4.5 Function reference versus invocation

```js
function greet() {
  console.log("Hello");
}
```

| Expression | Meaning |
|---|---|
| `greet` | Refers to the function itself |
| `greet()` | Invokes the function |

Referencing a function does not execute its body. We will explore function references more deeply when studying function forms and first-class functions.

## 5. Function naming

### 5.1 Naming conventions

JavaScript functions commonly use `camelCase`: `calculateTotal`, `findMaximum`, `countStudents`, `displayReport`. The first word begins with a lowercase letter. Subsequent words begin with uppercase letters. This is a naming convention, not a JavaScript syntax requirement.

### 5.2 Use descriptive names

Poor names:

```js
function f() {}
function doIt() {}
function process() {}
```

Better names:

```js
function calculateSalary() {}
function displayInvoice() {}
function countAvailableProducts() {}
```

A good function name helps the reader understand what the function does without inspecting its entire body.

### 5.3 Verb-based names

| Verb | Typical responsibility | Example |
|---|---|---|
| `calculate` | Perform a calculation | `calculateAverage` |
| `get` | Obtain a value | `getDeliveryFee` |
| `find` | Search for a value | `findMaximum` |
| `count` | Count items | `countAdults` |
| `filter` | Select matching items | `filterAvailableProducts` |
| `generate` | Create values | `generateNumbers` |
| `display` | Present information | `displayReport` |
| `validate` | Check validity | `validatePassword` |
| `convert` | Change a representation | `convertTemperature` |
| `update` | Modify information | `updateBalance` |

### 5.4 Boolean function names

Functions that return `true` or `false` often begin with `is`, `has`, `can` or `should`.

```js
function isAdult(age) {
  return age >= 18;
}
function hasEnoughMoney(balance, price) {
  return balance >= price;
}
console.log(isAdult(21));
console.log(hasEnoughMoney(500, 800));
```

```text
true
false
```

These functions are commonly called predicate functions. Their names communicate that they answer a yes-or-no question.

### 5.5 Names should communicate responsibility

```js
function calculateTotal(price, quantity) {
  console.log(price * quantity);
}
```

Although this function performs a calculation, it displays the result rather than returning it. A clearer design is:

```js
function calculateTotal(price, quantity) {
  return price * quantity;
}
```

Alternatively, if displaying the total is its intended responsibility:

```js
function displayTotal(price, quantity) {
  console.log(price * quantity);
}
```

The name should reflect the function's intended behavior.

## 6. Progressive real-world examples

| Example | New challenge |
|---|---|
| 1. Shop announcement | Define and invoke reusable actions |
| 2. Purchase calculator | Receive inputs and return calculated results |
| 3. Student marks analyzer | Encapsulate loop logic and reuse returned results |

### Example 1: Shop announcement system

**Difficulty:** Foundational

A shop wants to display a welcome message, opening hours and a closing message. The welcome message should be reusable.

```js
function displayWelcome() {
  console.log("Welcome to our shop");
}
function displayOpeningHours() {
  console.log("Opening hours: 8 AM - 6 PM");
}
function displayClosingMessage() {
  console.log("Thank you for visiting");
}
displayWelcome();
displayOpeningHours();
displayClosingMessage();
displayWelcome();
```

#### Expected output

```text
Welcome to our shop
Opening hours: 8 AM - 6 PM
Thank you for visiting
Welcome to our shop
```

#### Detailed code explanation

`function displayWelcome()` declares a function named `displayWelcome`. The empty parentheses indicate that no parameters are declared. The function body contains one instruction, which displays a fixed message. `displayWelcome();` invokes the function and executes its body. Calling it a second time executes the same instruction again.

| Call | Function | Action |
|---:|---|---|
| 1 | `displayWelcome()` | Display welcome message |
| 2 | `displayOpeningHours()` | Display opening hours |
| 3 | `displayClosingMessage()` | Display closing message |
| 4 | `displayWelcome()` | Display welcome message again |

Functions can organize and reuse actions even when they do not require parameters or explicit return values.

### Example 2: Purchase cost calculator

**Difficulty:** Intermediate

A shop needs to calculate the total cost of different purchases. Each purchase has a price and a quantity. The calculated totals should be reusable in other calculations.

| Component | Description |
|---|---|
| Inputs | Price and quantity |
| Processing | Multiply price by quantity |
| Output | Purchase total |
| Function name | `calculatePurchaseTotal` |

```js
function calculatePurchaseTotal(price, quantity) {
  const total = price * quantity;
  return total;
}
const purchase1 = calculatePurchaseTotal(500, 3);
const purchase2 = calculatePurchaseTotal(250, 4);
const purchase3 = calculatePurchaseTotal(100, 2);
const grandTotal = purchase1 + purchase2 + purchase3;
console.log(purchase1);
console.log(purchase2);
console.log(purchase3);
console.log(grandTotal);
```

#### Expected output

```text
1500
1000
200
2700
```

#### Detailed code explanation

`function calculatePurchaseTotal(price, quantity)` declares a reusable calculation function with two parameters. `const total = price * quantity;` calculates the purchase cost and stores it in a local variable. For the first invocation, `price = 500` and `quantity = 3`, so `const total = 500 * 3;` evaluates to `const total = 1500;`.

`return total;` returns the calculated value and ends the function invocation. `const purchase1 = calculatePurchaseTotal(500, 3);` evaluates the call to `1500`, which initializes `purchase1`. The same process occurs for the other two purchases.

#### Expression decomposition

```js
const grandTotal = purchase1 + purchase2 + purchase3;
// Substitute returned values:
// 1500 + 1000 + 200
// 2500 + 200
// 2700
```

| Invocation | `price` | `quantity` | Local `total` | Returned value | Stored in |
|---:|---:|---:|---:|---:|---|
| 1 | 500 | 3 | 1500 | 1500 | `purchase1` |
| 2 | 250 | 4 | 1000 | 1000 | `purchase2` |
| 3 | 100 | 2 | 200 | 200 | `purchase3` |

#### Variable declaration reasoning

`total` belongs to the current purchase calculation. Every invocation creates its own local `total` binding. The purchase variables are declared outside the function because the calling code needs to use their returned values later.

#### Alternative approach

```js
function calculatePurchaseTotal(price, quantity) {
  return price * quantity;
}
```

Both approaches produce the same result. The first is useful when you want to inspect an intermediate calculation. The second is concise when the calculation is simple. Returning values allows function results to participate in subsequent calculations.

### Example 3: Student marks analyzer

**Difficulty:** Advanced for this unit

A teacher wants to calculate the total marks and average marks of different students. Each student's marks are stored in an array. The same processing logic should work for any nonempty array of numeric marks.

| Function | Input | Output |
|---|---|---|
| `calculateTotalMarks` | Array of marks | Total marks |
| `calculateAverageMarks` | Array of marks | Average marks |

We will encapsulate the previously learned accumulation pattern rather than relearning it from scratch.

```js
function calculateTotalMarks(marks) {
  let total = 0;
  for (let i = 0; i < marks.length; i++) {
    total += marks[i];
  }
  return total;
}
function calculateAverageMarks(marks) {
  const total = calculateTotalMarks(marks);
  const average = total / marks.length;
  return average;
}
const studentA = [70, 80, 90];
const studentB = [60, 75, 90];
console.log(calculateTotalMarks(studentA));
console.log(calculateAverageMarks(studentA));
console.log(calculateTotalMarks(studentB));
console.log(calculateAverageMarks(studentB));
```

#### Expected output

```text
240
80
225
75
```

#### Detailed code explanation

**Part A: Receiving an array.** `function calculateTotalMarks(marks)` declares a parameter that receives the supplied array. Calling `calculateTotalMarks(studentA)` makes `[70, 80, 90]` accessible to the function.

**Part B: Initializing the accumulator.** `let total = 0;` is inside the function so every invocation starts with a fresh accumulator, outside the loop so its value persists across iterations, and uses `let` because its value changes.

**Part C: Processing the array.** The `for` loop accumulates the array elements. The difference is that the array is supplied through a parameter rather than hard-coded into the processing logic.

#### Expression decomposition

`total += marks[i];` is equivalent to `total = total + marks[i];`. During the second iteration, `i = 1`, `total = 70`, `marks[i] = 80`. Substitution: `total = 70 + 80;`. Result: `total = 150;`.

| Iteration | `i` | `marks[i]` | `total` before | `total` after |
|---:|---:|---:|---:|---:|
| 1 | 0 | 70 | 0 | 70 |
| 2 | 1 | 80 | 70 | 150 |
| 3 | 2 | 90 | 150 | 240 |

When `i` becomes `3`, the loop condition is false. `return total;` returns `240`.

**Part D: Calling a function from another function.** Instead of writing another accumulation loop, the average function reuses `calculateTotalMarks`.

`const total = calculateTotalMarks(marks);` receives `240` for Student A, equivalent to `const total = 240;`. Next, `const average = total / marks.length;` becomes `const average = 240 / 3;`, resulting in `80`. Finally, `return average;` returns `80` to the original calling code.

```text
Calling code: calculateAverageMarks([70, 80, 90])
  -> calculateAverageMarks
     -> calculateTotalMarks: 70 + 80 + 90
     <- returns 240
     -> 240 / 3 = 80
  <- returns 80
```

| Step | Active function | Operation | Result |
|---:|---|---|---|
| 1 | Calling code | Invoke `calculateAverageMarks(studentA)` | - |
| 2 | `calculateAverageMarks` | Receive marks | `[70, 80, 90]` |
| 3 | `calculateTotalMarks` | Initialize accumulator | 0 |
| 4 | `calculateTotalMarks` | Accumulate marks | 240 |
| 5 | `calculateTotalMarks` | Return total | 240 |
| 6 | `calculateAverageMarks` | Initialize local total | 240 |
| 7 | `calculateAverageMarks` | Divide by array length | 80 |
| 8 | `calculateAverageMarks` | Return average | 80 |
| 9 | Calling code | Display result | 80 |

| Student | Marks | Starting accumulator | Total | Average |
|---|---|---:|---:|---:|
| A | `[70, 80, 90]` | 0 | 240 | 80 |
| B | `[60, 75, 90]` | 0 | 225 | 75 |

The accumulator resets because it is declared inside `calculateTotalMarks`.

#### Edge case

`calculateAverageMarks([])` calculates `0 / 0`, producing `NaN`. This example assumes a nonempty array of numeric marks. We will learn how to handle invalid and empty inputs using validation and guard clauses in later units.

Functions allow us to encapsulate previously learned loop patterns, reuse calculations and combine smaller operations into larger solutions.

## 7. Common mistakes

### Mistake 1: Declaring a function without invoking it

```js
function displayMessage() {
  console.log("Hello");
}
```

There is no output because the function body has not been executed. Correct: add `displayMessage();` to produce `Hello`.

### Mistake 2: Forgetting invocation parentheses

```js
function greet() {
  console.log("Hello");
}
greet;
```

The expression `greet` references the function but does not execute it. Correct: `greet();`.

### Mistake 3: Hard-coding values unnecessarily

```js
function calculateTotal() {
  return 500 * 3;
}
```

This function always calculates the same purchase total. A more reusable approach:

```js
function calculateTotal(price, quantity) {
  return price * quantity;
}
console.log(calculateTotal(500, 3));
console.log(calculateTotal(200, 4));
```

```text
1500
800
```

Hard-coded values are not always wrong. They are appropriate when the function intentionally represents a fixed operation or value.

### Mistake 4: Confusing displaying with returning

```js
function calculateTotal(price, quantity) {
  console.log(price * quantity);
}
const total = calculateTotal(500, 3);
console.log(total);
```

```text
1500
undefined
```

Correct:

```js
function calculateTotal(price, quantity) {
  return price * quantity;
}
const total = calculateTotal(500, 3);
console.log(total);
```

Output: `1500`.

### Mistake 5: Writing instructions after an unconditional return

```js
function calculateTotal(price, quantity) {
  return price * quantity;
  console.log("Calculation completed");
}
```

The `console.log()` statement is unreachable because `return` ends the function invocation. If the message is necessary, place it before the return:

```js
function calculateTotal(price, quantity) {
  const total = price * quantity;
  console.log("Calculation completed");
  return total;
}
```

### Mistake 6: Declaring an accumulator outside the function unnecessarily

```js
let total = 0;
function calculateTotal(values) {
  for (let i = 0; i < values.length; i++) {
    total += values[i];
  }
  return total;
}
console.log(calculateTotal([10, 20]));
console.log(calculateTotal([5, 10]));
```

```text
30
45
```

The second invocation begins with the previous total of `30`.

| Invocation | Starting total | Sum of input values | Returned total |
|---:|---:|---:|---:|
| 1 | 0 | 30 | 30 |
| 2 | 30 | 15 | 45 |

Correct:

```js
function calculateTotal(values) {
  let total = 0;
  for (let i = 0; i < values.length; i++) {
    total += values[i];
  }
  return total;
}
console.log(calculateTotal([10, 20]));
console.log(calculateTotal([5, 10]));
```

```text
30
15
```

| Invocation | Starting total | Sum of input values | Returned total |
|---:|---:|---:|---:|
| 1 | 0 | 30 | 30 |
| 2 | 0 | 15 | 15 |

When a variable belongs to an independent function operation, it should generally be declared inside that function. We will explore variable placement in greater depth in Unit 05.

## 8. Progressive exercises and solutions

Attempt each exercise independently before reading its solution.

### Exercise 1: Display a receipt heading

**Difficulty:** Foundational

Create a function named `displayReceiptHeader` that displays the following heading. Invoke it twice.

```text
====================
SHOP RECEIPT
====================
```

#### Solution

```js
function displayReceiptHeader() {
  console.log("====================");
  console.log("SHOP RECEIPT");
  console.log("====================");
}
displayReceiptHeader();
displayReceiptHeader();
```

```text
====================
SHOP RECEIPT
====================
====================
SHOP RECEIPT
====================
```

The function contains three instructions. Each invocation executes all three instructions sequentially. No parameters are necessary because the heading is fixed.

### Exercise 2: Calculate a worker's salary

**Difficulty:** Foundational to intermediate

Create a function named `calculateSalary` that receives the number of hours worked and the hourly rate. Return the calculated salary.

| Hours | Hourly rate | Expected result |
|---:|---:|---:|
| 8 | 500 | 4000 |
| 6 | 300 | 1800 |
| 10 | 400 | 4000 |

#### Solution

```js
function calculateSalary(hours, rate) {
  const salary = hours * rate;
  return salary;
}
console.log(calculateSalary(8, 500));
console.log(calculateSalary(6, 300));
console.log(calculateSalary(10, 400));
```

```text
4000
1800
4000
```

**Expression decomposition:** `const salary = hours * rate;` becomes `const salary = 8 * 500;` for the first invocation. The expression evaluates to `4000`. The return statement sends that value back to the calling code.

| Call | Hours | Rate | Salary |
|---:|---:|---:|---:|
| 1 | 8 | 500 | 4000 |
| 2 | 6 | 300 | 1800 |
| 3 | 10 | 400 | 4000 |

`salary` is declared inside the function because it belongs to the current calculation.

### Exercise 3: Check product affordability

**Difficulty:** Intermediate

Create a function named `canAffordProduct` that receives a customer's balance and the product price. Return `true` if the balance is sufficient. Otherwise, return `false`.

#### Solution

```js
function canAffordProduct(balance, price) {
  return balance >= price;
}
console.log(canAffordProduct(1000, 800));
console.log(canAffordProduct(500, 700));
console.log(canAffordProduct(500, 500));
```

```text
true
false
true
```

**Expression decomposition:** `return balance >= price;` becomes `return 1000 >= 800;` for the first invocation. The comparison evaluates to `true`, which is returned.

| Balance | Price | Comparison | Returned value |
|---:|---:|---|---|
| 1000 | 800 | `1000 >= 800` | `true` |
| 500 | 700 | `500 >= 700` | `false` |
| 500 | 500 | `500 >= 500` | `true` |

Alternative approach:

```js
function canAffordProduct(balance, price) {
  if (balance >= price) {
    return true;
  } else {
    return false;
  }
}
```

Both approaches are valid. The first is more concise because the comparison already produces a boolean value. The name begins with `can` because the function answers a yes-or-no question.

### Exercise 4: Count students who passed

**Difficulty:** Intermediate to challenging

Create a function named `countPassedStudents`. It should receive an array of marks and a passing mark, count students whose marks are greater than or equal to the passing mark, and return the count. Use plain loops.

```js
const marks = [45, 70, 30, 80, 50];
```

Test with passing marks of `50` and `70`.

#### Solution

```js
function countPassedStudents(marks, passingMark) {
  let count = 0;
  for (let i = 0; i < marks.length; i++) {
    if (marks[i] >= passingMark) {
      count++;
    }
  }
  return count;
}
const marks = [45, 70, 30, 80, 50];
console.log(countPassedStudents(marks, 50));
console.log(countPassedStudents(marks, 70));
```

```text
3
2
```

`marks` receives the array, while `passingMark` receives the threshold used for comparison. `let count = 0;` is inside the function and outside the loop. Every invocation starts counting from zero.

During the second iteration of the first invocation, `marks[i] = 70` and `passingMark = 50`. The condition `marks[i] >= passingMark` becomes `70 >= 50`, which evaluates to `true`, so `count++` executes.

| `i` | Mark | Condition | Count before | Count after |
|---:|---:|---|---:|---:|
| 0 | 45 | false | 0 | 0 |
| 1 | 70 | true | 0 | 1 |
| 2 | 30 | false | 1 | 1 |
| 3 | 80 | true | 1 | 2 |
| 4 | 50 | true | 2 | 3 |

We have not changed the counting pattern. We have made the input collection and matching condition configurable through parameters.

### Exercise 5: Calculate a discounted shopping bill

**Difficulty:** Challenging

Create three functions:

- `calculateSubtotal` - receives an array of prices and returns their sum.
- `calculateDiscount` - receives a subtotal and a discount percentage and returns the discount amount.
- `calculateFinalTotal` - receives the subtotal and discount amount and returns the remaining amount.

```js
const prices = [500, 300, 200];
const discountRate = 10;
```

Expected final total: `900`.

#### Solution

```js
function calculateSubtotal(prices) {
  let total = 0;
  for (let i = 0; i < prices.length; i++) {
    total += prices[i];
  }
  return total;
}
function calculateDiscount(subtotal, rate) {
  return subtotal * (rate / 100);
}
function calculateFinalTotal(subtotal, discount) {
  return subtotal - discount;
}
const prices = [500, 300, 200];
const discountRate = 10;
const subtotal = calculateSubtotal(prices);
const discount = calculateDiscount(
  subtotal,
  discountRate
);
const finalTotal = calculateFinalTotal(
  subtotal,
  discount
);
console.log(subtotal);
console.log(discount);
console.log(finalTotal);
```

```text
1000
100
900
```

**Expression decomposition: Discount calculation.** `return subtotal * (rate / 100);` becomes `return 1000 * (10 / 100);`. Evaluate the parenthesized expression: `return 1000 * 0.1;`. Final result: `return 100;`.

**Expression decomposition: Final total.** `return subtotal - discount;` becomes `return 1000 - 100;`. Final result: `return 900;`.

| Step | Function | Inputs | Returned value |
|---:|---|---|---:|
| 1 | `calculateSubtotal` | `[500, 300, 200]` | 1000 |
| 2 | `calculateDiscount` | `1000, 10` | 100 |
| 3 | `calculateFinalTotal` | `1000, 100` | 900 |

The accumulator is declared inside `calculateSubtotal` because it belongs to the accumulation operation. The variables `subtotal`, `discount` and `finalTotal` in the calling code store returned results so they can be reused in subsequent operations.

A larger problem can be solved by combining several smaller functions, each with a clear responsibility.

## 9. Summary and key takeaways

### 9.1 Essential syntax reference

| Operation | Syntax |
|---|---|
| Declare a function | `function greet() {}` |
| Invoke a function | `greet()` |
| Declare parameters | `function add(a, b) {}` |
| Supply arguments | `add(10, 20)` |
| Return a value | `return result;` |
| Return an expression | `return a + b;` |
| Store a returned value | `const result = add(10, 20);` |
| Display a returned value | `console.log(add(10, 20));` |
| Reference a function | `add` |

### 9.2 Function execution model

```text
Function declaration
|
\-- Function becomes available
    |
    \-- Function invocation
        |
        +-- Evaluate arguments
        +-- Initialize parameters
        +-- Execute function body
        +-- Return a value or finish normally
        \-- Resume calling code
```

### 9.3 Pattern recognition

| When you need to... | Consider using... |
|---|---|
| Repeat an operation with different inputs | Parameters |
| Reuse a calculated result | Return values |
| Perform an output operation | An action-oriented function |
| Process an array repeatedly | A function containing a loop |
| Answer a yes-or-no question | A predicate function |
| Solve a large problem | Multiple cooperating functions |
| Keep calculations independent | Local variables |
| Avoid repeating instructions | Reusable functions |

### 9.4 Fundamental principles

A function declaration defines an operation. An invocation executes that operation. Parameters make operations configurable. Return values make results reusable. Functions can contain variables, expressions, conditions, loops and calls to other functions. A well-designed function communicates its responsibility through its name and performs a meaningful operation.

## 10. Mastery checkpoint

### 10.1 Knowledge assessment

1. Does declaring a function automatically execute its body? (Yes / No)
2. What is the result of a function that completes normally without an explicit return? (0 / null / undefined)
3. Which expression invokes a function? (`calculateTotal` / `calculateTotal()`)
4. What happens after a return statement executes? (The function continues / The current function invocation ends / The entire program always ends)
5. Where should an accumulator be declared if every function call must start at zero? (Outside the function / Inside the function and outside the loop / Inside the loop)
6. Which is the most descriptive name for a function returning whether someone is an adult? (`processAge` / `displayAge` / `isAdult`)

#### Answers and explanations

1. No. A declaration makes the function available. Invocation executes its body.
2. `undefined`. JavaScript implicitly returns undefined.
3. `calculateTotal()`. The parentheses perform the invocation.
4. The current function invocation ends. Return ends the current function invocation and sends its result to the caller.
5. Inside the function and outside the loop. This creates a fresh accumulator for each invocation while preserving it across iterations.
6. `isAdult`. The `is` prefix communicates a boolean result.

### 10.2 Practical mastery checklist

- [ ] Explain the purpose of functions.
- [ ] Identify all components of a function.
- [ ] Declare and invoke functions independently.
- [ ] Write functions with and without parameters.
- [ ] Write functions with and without explicit returns.
- [ ] Call functions repeatedly with different inputs.
- [ ] Trace execution between a function and its caller.
- [ ] Store and reuse returned values.
- [ ] Encapsulate an existing loop inside a function.
- [ ] Choose descriptive function names.
- [ ] Combine smaller functions to solve a problem.

Check an objective when you can demonstrate it independently, not merely recognize it in the notes.

## 11. Curriculum coverage

### 11.1 Concepts covered

| Concept cluster | Teaching coverage |
|---|---|
| Introduction and mental model | Complete |
| Purpose and benefits | Complete |
| Reusable operations | Complete |
| Input-output relationships | Complete |
| Function anatomy | Complete |
| Function declarations | Complete |
| Functions with and without parameters | Complete |
| Functions with and without explicit returns | Complete |
| Function invocation | Complete |
| Repeated invocation | Complete |
| Calling functions with different inputs | Complete |
| Basic execution flow | Complete |
| Function naming | Complete |

Teaching coverage does not automatically mean mastery. Use the exercises and mastery checkpoint to assess your understanding.

### 11.2 Concepts introduced but not yet studied in depth

| Concept | When we will study it |
|---|---|
| Parameter initialization and argument evaluation | Unit 02 |
| Missing and extra arguments | Unit 02 |
| Default and rest parameters | Unit 02 |
| Return behavior and return paths | Unit 03 |
| Early returns and guard clauses | Unit 03 |
| Functions with control structures | Unit 04 |
| Local variables and variable lifetime | Unit 05 |
| Call stack and hoisting | Unit 05 |
| Argument passing and mutation | Unit 06 |
| Function problem-solving patterns | Unit 07 |
| Function decomposition | Unit 08 |
| Function references and function forms | Unit 09 |

These concepts have been intentionally introduced at a basic level to establish a mental model. They will receive deeper treatment in their designated units.

### 11.3 Stage 1 progress

**1 of 10 units taught (10%).**

- [x] Unit 01: Function Fundamentals (taught)
- [ ] Unit 02: Parameters and Arguments (next)
- [ ] Unit 03: Return Values and Behavior
- [ ] Unit 04: Functions and Control Flow
- [ ] Unit 05: Function Execution, Scope and Lifetime
- [ ] Unit 06: Argument Passing and Mutation
- [ ] Unit 07: Practical Function Patterns
- [ ] Unit 08: Function Decomposition and Reusability
- [ ] Unit 09: Function Forms
- [ ] Unit 10: Integrated Practical Application

### Teaching decisions

All four concept clusters have been taught together because they reinforce one another. Previously studied loop patterns have been applied rather than retaught. The examples deliberately use traditional function declarations and plain loops. Arrow functions, built-in array methods and advanced function behavior are reserved for later units.

## 12. Lesson navigation

**Previous:** JavaScript Loop Patterns  
**Current:** Unit 01: Function Fundamentals  
**Next:** Unit 02: Parameters and Arguments

We will explore how functions receive, evaluate and process inputs, including parameter ordering, reassignment, missing arguments, default parameters and rest parameters.
