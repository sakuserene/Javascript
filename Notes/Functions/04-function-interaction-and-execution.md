# **Module 2: JavaScript Functions**

## **Unit 04: Function Interaction and Execution**

In the previous units, we learned how to define functions, pass arguments, return values, manage scope and control variable lifetime.

In this unit, we will learn how individual functions interact and cooperate to solve larger programming problems.

Instead of thinking about a program as one large block of code, you will begin thinking about it as a collection of smaller operations working together.

The primary objective is to develop **functional decomposition, execution tracing and computational problem-solving skills.**

## **Learning objectives**

By the end of this unit, you should be able to:

- Call functions from within other functions.
- Understand caller and called function relationships.
- Trace execution across multiple functions.
- Understand the call stack and execution contexts.
- Determine the order of evaluation in nested function calls.
- Transfer information between functions using parameters and return values.
- Combine functions through composition.
- Coordinate functions with loops and conditionals.
- Decompose complex problems into smaller operations.
- Design independent, reusable and cooperating functions.
- Identify and debug function interaction errors.

[Previous: Unit 03 â€” Scope and Variable Lifetime](03-scope-and-variable-lifetime.md) | [Next: Unit 05 â€” Function Expressions and Arrow Functions](05-function-expressions-and-arrow-functions.md)

## **Table of Contents**

1. [Introduction to Function Interaction](#1-introduction-to-function-interaction)
2. [Calling Functions Within Functions](#2-calling-functions-within-functions)
3. [Function Execution Flow](#3-function-execution-flow)
4. [Execution Contexts](#4-execution-contexts)
5. [The Call Stack](#5-the-call-stack)
6. [Nested Function Calls and Evaluation Order](#6-nested-function-calls-and-evaluation-order)
7. [Data Flow Between Functions](#7-data-flow-between-functions)
8. [Function Composition](#8-function-composition)
9. [Combining Functions With Conditionals](#9-combining-functions-with-conditionals)
10. [Combining Functions With Loops](#10-combining-functions-with-loops)
11. [Functional Decomposition](#11-functional-decomposition)
12. [Function Responsibilities and Dependencies](#12-function-responsibilities-and-dependencies)
13. [Integrated Problem-Solving](#13-integrated-problem-solving)
14. [Common Errors and Debugging](#14-common-errors-and-debugging)
15. [Independent Exercises and Solutions](#15-independent-exercises-and-solutions)
16. [Summary and Mastery Assessment](#16-summary-and-mastery-assessment)

# **1. Introduction to Function Interaction**

## **1.1 Understanding function interaction**

Function interaction occurs when functions communicate, invoke one another or cooperate to perform a larger operation.

Consider a simplified online ordering system.

Processing an order may involve calculating the subtotal, determining the delivery fee, calculating tax and determining the final amount.

Instead of placing all these operations inside one large function, each operation can have its own function.

Conceptual decomposition of an order-processing operation into smaller responsibilities.

Each function performs a specific responsibility, while the overall program coordinates those responsibilities.

## **1.2 Independent functions versus cooperating functions**

Independent functions:

```
function calculateWidth() {
  return 10;
}

function calculateHeight() {
  return 5;
}
```

These functions can execute independently.

Cooperating functions:

```
function calculateWidth() {
  return 10;
}

function calculateHeight() {
  return 5;
}

function calculateArea() {
  const width = calculateWidth();
  const height = calculateHeight();

  return width * height;
}

console.log(calculateArea());
```

Output:

```
50
```

The `calculateArea()` function depends on the results produced by the other two functions.

### **Important terminology**

| Term          | Meaning                                             |
| ------------- | --------------------------------------------------- |
| Caller        | The code or function initiating a function call     |
| Callee        | The function being called                           |
| Invocation    | The act of calling a function                       |
| Dependency    | An operation or value another function relies on    |
| Composition   | Combining functions using their results             |
| Decomposition | Dividing a larger problem into smaller problems     |
| Coordination  | Organizing multiple operations to accomplish a task |

# **2. Calling Functions Within Functions**

A function body can contain another function invocation.

General structure:

```
function helperFunction() {
  // Perform an operation
}

function mainFunction() {
  helperFunction();
}

mainFunction();
```

The function being called does not have to be declared inside the calling function.

## **Example 1 â€” Beginner: Calculating a worker's payment**

### **Question**

A construction worker is paid according to the number of hours worked. The worker also receives a fixed transport allowance.

Create two functions:

- `calculateBasicPay()` calculates payment before allowances.
- `calculateDailyPay()` uses the first function and adds the transport allowance.

### **Test cases**

| Hours | Hourly rate | Allowance | Expected payment |
| ----- | ----------- | --------- | ---------------- |
| 8     | 250         | 300       | 2300             |
| 6     | 400         | 200       | 2600             |
| 4     | 150         | 0         | 600              |

### **Problem analysis**

The calculation consists of two operations.

\\[ \text{Basic pay}=\text{hours}\times\text{rate} \\]

\\[ \text{Daily pay}=\text{basic pay}+\text{allowance} \\]

The second operation depends on the first.

### **Solution**

```
function calculateBasicPay(hours, rate) {
  return hours * rate;
}

function calculateDailyPay(hours, rate, allowance) {
  const basicPay = calculateBasicPay(hours, rate);

  return basicPay + allowance;
}

console.log(calculateDailyPay(8, 250, 300));
console.log(calculateDailyPay(6, 400, 200));
console.log(calculateDailyPay(4, 150, 0));
```

Output:

```
2300
2600
600
```

### **Detailed code explanation**

```
function calculateBasicPay(hours, rate)
```

This function receives only the information necessary to calculate basic pay.

It does not need the transport allowance because that is not part of its responsibility.

```
const basicPay = calculateBasicPay(hours, rate);
```

This statement performs several operations:

1. Reads the current values of `hours` and `rate`.
2. Invokes `calculateBasicPay()`.
3. Passes those values as arguments.
4. Waits for the synchronous function call to complete.
5. Receives its returned value.
6. Initializes `basicPay` with that value.

```
return basicPay + allowance;
```

The calling function uses the returned value to complete its own calculation.

### **Trace table**

For `calculateDailyPay(8, 250, 300)`:

| Step | Active operation                   | Result                 |
| ---- | ---------------------------------- | ---------------------- |
| 1    | Invoke `calculateDailyPay()`       | Parameters initialized |
| 2    | Invoke `calculateBasicPay(8, 250)` | Control enters helper  |
| 3    | Evaluate `8 * 250`                 | 2000                   |
| 4    | Return to `calculateDailyPay()`    | 2000                   |
| 5    | Initialize `basicPay`              | 2000                   |
| 6    | Evaluate `2000 + 300`              | 2300                   |
| 7    | Return final payment               | 2300                   |

### **Design reasoning**

Separating the basic payment calculation allows it to be reused in other calculations, such as overtime pay, weekly earnings or payroll deductions.

## **Example 2 â€” Intermediate: Measuring the length of a running track**

### **Question**

A running track consists of two straight sections and two semicircular ends.

Write functions that calculate the curved distance, total track length and distance covered after a specified number of laps.

Use `3.14159` as the approximation of pi.

### **Solution**

```
function calculateCurvedDistance(radius) {
  return 2 * 3.14159 * radius;
}

function calculateTrackLength(straightLength, radius) {
  const straightDistance = 2 * straightLength;
  const curvedDistance = calculateCurvedDistance(radius);

  return straightDistance + curvedDistance;
}

function calculateRunningDistance(straightLength, radius, laps) {
  const trackLength = calculateTrackLength(
    straightLength,
    radius
  );

  return trackLength * laps;
}

console.log(calculateRunningDistance(100, 30, 5));
```

Approximate output:

```
1942.477
```

### **Expression decomposition**

```
2 * 3.14159 * radius
```

The two semicircles together form a complete circle.

For a radius of 30:

```
2 Ã— 3.14159 Ã— 30
= 188.4954
```

```
const trackLength = calculateTrackLength(
  straightLength,
  radius
);
```

This invokes a function that itself invokes another function.

The dependency chain is:

```
calculateRunningDistance()
    |
    +-- calculateTrackLength()
            |
            +-- calculateCurvedDistance()
```

### **Trace table**

| Function                   | Calculation      | Returned value |
| -------------------------- | ---------------- | -------------- |
| `calculateCurvedDistance`  | 2 Ã— 3.14159 Ã— 30 | 188.4954       |
| `calculateTrackLength`     | 200 + 188.4954   | 388.4954       |
| `calculateRunningDistance` | 388.4954 Ã— 5     | 1942.477       |

### **Design reasoning**

Each function works at a different level of abstraction.

The lowest-level function calculates geometry. The middle function understands the track's structure. The highest-level function understands the running activity.

# **3. Function Execution Flow**

## **3.1 Understanding the transfer of control**

When an ordinary synchronous function calls another function, execution of the calling function pauses at that invocation until the called function completes normally.

Execution then resumes from the appropriate point in the caller.

Consider:

```
function prepare() {
  console.log("Preparing");
}

function start() {
  console.log("Before preparation");

  prepare();

  console.log("After preparation");
}

start();
```

Output:

```
Before preparation
Preparing
After preparation
```

JavaScript does not execute the entire `start()` function before executing `prepare()`.

It transfers control when it encounters the invocation.

## **Example 3 â€” Beginner: Document scanning workflow**

### **Question**

Simulate a document scanning operation consisting of:

- Starting the scanner.
- Checking the document.
- Scanning the document.
- Completing the operation.

### **Solution**

```
function checkDocument() {
  console.log("Checking document");
}

function scanDocument() {
  console.log("Scanning document");
}

function operateScanner() {
  console.log("Scanner started");

  checkDocument();
  scanDocument();

  console.log("Scanning completed");
}

operateScanner();
```

Output:

```
Scanner started
Checking document
Scanning document
Scanning completed
```

### **Execution trace**

| Step | Active function  | Operation                  |
| ---- | ---------------- | -------------------------- |
| 1    | `operateScanner` | Display scanner started    |
| 2    | `checkDocument`  | Display checking document  |
| 3    | `operateScanner` | Resume execution           |
| 4    | `scanDocument`   | Display scanning document  |
| 5    | `operateScanner` | Resume execution           |
| 6    | `operateScanner` | Display scanning completed |
| 7    | Script           | Continue after invocation  |

Notice that `checkDocument()` and `scanDocument()` do not return meaningful calculated values.

Their purpose is to perform operations.

Functions can therefore cooperate through returned values, performed operations, or both.

## **Example 4 â€” Intermediate: Predicting execution order**

### **Question**

Determine the exact output without executing the following program.

```
function inspect() {
  console.log("D");

  return 12;
}

function measure() {
  console.log("B");

  const result = inspect();

  console.log("E");

  return result + 3;
}

console.log("A");

const value = measure();

console.log("F");
console.log(value);
```

### **Answer**

```
A
B
D
E
F
15
```

### **Detailed trace**

| Step | Statement or operation | Output | Returned value |
| ---- | ---------------------- | ------ | -------------- |
| 1    | `console.log("A")`     | A      |                |
| 2    | Invoke `measure()`     |        |                |
| 3    | `console.log("B")`     | B      |                |
| 4    | Invoke `inspect()`     |        |                |
| 5    | `console.log("D")`     | D      |                |
| 6    | `return 12`            |        | 12             |
| 7    | Initialize `result`    |        |                |
| 8    | `console.log("E")`     | E      |                |
| 9    | `return result + 3`    |        | 15             |
| 10   | Initialize `value`     |        |                |
| 11   | `console.log("F")`     | F      |                |
| 12   | `console.log(value)`   | 15     |                |

### **Important distinction**

Function declaration order and function execution order are different.

A function declared first does not necessarily execute first. Invocation determines when its body executes.

# **4. Execution Contexts**

## **4.1 What is an execution context?**

An execution context is an internal JavaScript mechanism used to track the evaluation of code.

For learning purposes, think of it as the environment associated with currently executing code.

It helps JavaScript keep track of information such as:

- The current function invocation.
- Parameter and local variable bindings.
- Access to enclosing lexical environments.
- The execution state of the code.

An execution context is not an ordinary JavaScript object that you need to create manually.

## **4.2 Script and function execution contexts**

When JavaScript evaluates an ordinary script, it establishes a script execution context.

When a function is invoked, a function execution context is established for that invocation.

```
const base = 100;

function calculate(value) {
  const result = value + base;

  return result;
}

const answer = calculate(20);
```

**Script execution context**

base `100`

calculate

&#x20;Function binding

answer

&#x20;Awaiting initialization

&#x20;calculate(20)

**Function execution context**

value `20`

result `120`

Returned value **120**

After the function returns, `answer` is initialized with `120`.

## **Example 5 â€” Beginner: Separate invocations**

```
function calculateDifference(first, second) {
  const difference = first - second;

  return difference;
}

const resultA = calculateDifference(90, 30);
const resultB = calculateDifference(45, 15);

console.log(resultA);
console.log(resultB);
```

Output:

```
60
30
```

### **Execution context comparison**

| Binding        | First invocation | Second invocation |
| -------------- | ---------------- | ----------------- |
| `first`        | 90               | 45                |
| `second`       | 30               | 15                |
| `difference`   | 60               | 30                |
| Returned value | 60               | 30                |

Each invocation has its own parameter and local variable bindings.

The second invocation does not overwrite the first invocation's local variables.

## **Example 6 â€” Intermediate: Identical variable names in different functions**

### **Question**

Predict the output and explain whether the local variables interfere with one another.

```
function calculateAdjustment(value) {
  const result = value * 2;

  return result;
}

function calculateReading(value) {
  const result = calculateAdjustment(value) + 5;

  return result;
}

console.log(calculateReading(10));
```

### **Answer**

```
25
```

### **Trace table**

| Active function       | `value` | `result`            |
| --------------------- | ------- | ------------------- |
| `calculateReading`    | 10      | Not yet initialized |
| `calculateAdjustment` | 10      | 20                  |
| `calculateReading`    | 10      | 25                  |

Although both functions declare a variable named `result`, they are different bindings belonging to different function invocations.

This combines our previous understanding of scope with function execution.

# **5. The Call Stack**

## **5.1 Understanding a stack**

A stack is a structure in which the most recently added item is the first item removed.

This is called **Last In, First Out (LIFO).**

Imagine stacking plates.

The last plate placed on the stack is the first one removed.

## **5.2 The JavaScript call stack**

JavaScript uses an execution context stack, commonly called the call stack, to manage active function invocations.

When a function is invoked, its execution context is pushed onto the stack.

When it completes, its context is removed from the active stack, and execution resumes in the caller.

## **Example 7 â€” Beginner: Three cooperating functions**

```
function third() {
  console.log("Third");
}

function second() {
  third();

  console.log("Second");
}

function first() {
  second();

  console.log("First");
}

first();
```

Output:

```
Third
Second
First
```

### **Interactive call stack trace**

### **Call stack simulator**

Step 1 of 10

Script begins

Active call stack

Script

Top frame executes first

Console output

No output yet

&#x20;PreviousReset

Next&#x20;

### **Static trace table**

| Step | Call stack, bottom to top       | Operation        |
| ---- | ------------------------------- | ---------------- |
| 1    | Script                          | Begin            |
| 2    | Script â†’ first                  | Call first       |
| 3    | Script â†’ first â†’ second         | Call second      |
| 4    | Script â†’ first â†’ second â†’ third | Call third       |
| 5    | Script â†’ first â†’ second â†’ third | Display Third    |
| 6    | Script â†’ first â†’ second         | Third completes  |
| 7    | Script â†’ first â†’ second         | Display Second   |
| 8    | Script â†’ first                  | Second completes |
| 9    | Script â†’ first                  | Display First    |
| 10   | Script                          | First completes  |

## **Example 8 â€” Intermediate: Returning through the call stack**

### **Question**

A scientific instrument converts a measured voltage into a calibrated value and then into a percentage of its maximum reading.

Implement the three calculations as cooperating functions.

### **Solution**

```
function calibrateVoltage(voltage) {
  return voltage + 0.5;
}

function calculatePercentage(value, maximum) {
  return value / maximum * 100;
}

function calculateInstrumentReading(voltage, maximum) {
  const calibrated = calibrateVoltage(voltage);

  const percentage = calculatePercentage(
    calibrated,
    maximum
  );

  return percentage;
}

console.log(calculateInstrumentReading(2, 5));
```

Output:

```
50
```

### **Call stack trace**

| Step | Active stack                                              | Returned value |
| ---- | --------------------------------------------------------- | -------------- |
| 1    | Script â†’ calculateInstrumentReading                       |                |
| 2    | Script â†’ calculateInstrumentReading â†’ calibrateVoltage    |                |
| 3    | Script â†’ calculateInstrumentReading                       | 2.5            |
| 4    | Script â†’ calculateInstrumentReading â†’ calculatePercentage |                |
| 5    | Script â†’ calculateInstrumentReading                       | 50             |
| 6    | Script                                                    | 50             |

Notice that `calibrateVoltage()` completes before `calculatePercentage()` begins.

They are not simultaneously active on the stack.

## **5.3 Call stack versus scope chain**

These concepts are related but serve different purposes.

| Call stack                                    | Scope chain                     |
| --------------------------------------------- | ------------------------------- |
| Tracks active execution                       | Determines variable lookup      |
| Changes as functions are called and completed | Determined by lexical structure |
| Explains execution order                      | Explains variable accessibility |
| Follows invocation relationships              | Follows enclosing environments  |

A function does not automatically gain access to another function's local variables merely because that function called it.

# **6. Nested Function Calls and Evaluation Order**

A function invocation can appear inside another function's argument list.

```
outer(inner());
```

Before `outer()` can receive its argument, JavaScript must evaluate `inner()`.

## **Example 9 â€” Beginner: Converting a digital image measurement**

### **Question**

A digital image has a width and height measured in pixels.

Calculate its total pixels, then convert the result into megapixels.

One megapixel equals 1,000,000 pixels.

### **Solution**

```
function calculatePixels(width, height) {
  return width * height;
}

function convertToMegapixels(pixels) {
  return pixels / 1000000;
}

const megapixels = convertToMegapixels(
  calculatePixels(4000, 3000)
);

console.log(megapixels);
```

Output:

```
12
```

### **Expression decomposition**

```
convertToMegapixels(calculatePixels(4000, 3000))
```

First:

```
calculatePixels(4000, 3000)
```

Returns:

```
12000000
```

The expression effectively becomes:

```
convertToMegapixels(12000000)
```

Which returns:

```
12
```

### **Equivalent expanded version**

```
const pixels = calculatePixels(4000, 3000);

const megapixels = convertToMegapixels(pixels);
```

Both versions produce the same result.

The expanded version makes intermediate values easier to inspect and debug.

## **Example 10 â€” Intermediate: Multiple function calls as arguments**

### **Question**

Predict the output of this program.

```
function measureLeft() {
  console.log("Left");

  return 8;
}

function measureRight() {
  console.log("Right");

  return 12;
}

function combine(first, second) {
  console.log("Combining");

  return first + second;
}

console.log(
  combine(measureLeft(), measureRight())
);
```

### **Answer**

```
Left
Right
Combining
20
```

JavaScript evaluates argument expressions from left to right.

Therefore:

```
combine(measureLeft(), measureRight())
```

is evaluated as follows:

| Step | Expression        | Result      |
| ---- | ----------------- | ----------- |
| 1    | `measureLeft()`   | 8           |
| 2    | `measureRight()`  | 12          |
| 3    | `combine(8, 12)`  | 20          |
| 4    | `console.log(20)` | Displays 20 |

Neither measuring function remains active when `combine()` begins executing.

## **Example 11 â€” Advanced: Evaluation order with changing state**

### **Question**

A machine issues sequential identification numbers.

Predict the values assigned to the parameters of `calculateDifference()`.

```
let nextNumber = 10;

function issueNumber() {
  const number = nextNumber;

  nextNumber++;

  return number;
}

function calculateDifference(first, second) {
  return second - first;
}

const difference = calculateDifference(
  issueNumber(),
  issueNumber()
);

console.log(difference);
console.log(nextNumber);
```

### **Answer**

```
1
12
```

### **Trace table**

| Operation                     | `nextNumber` before | Returned value | `nextNumber` after |
| ----------------------------- | ------------------- | -------------- | ------------------ |
| First `issueNumber()`         | 10                  | 10             | 11                 |
| Second `issueNumber()`        | 11                  | 11             | 12                 |
| `calculateDifference(10, 11)` | 12                  | 1              | 12                 |

### **Expression decomposition**

```
const number = nextNumber;
```

Captures the current primitive value.

```
nextNumber++;
```

Increments the external variable.

```
return number;
```

Returns the previously captured value rather than the incremented value.

### **Design reasoning**

Evaluation order becomes especially important when functions modify external state.

When possible, avoid hiding several state-changing operations inside a single complicated expression.

This version is easier to understand:

```
const firstNumber = issueNumber();
const secondNumber = issueNumber();

const difference = calculateDifference(
  firstNumber,
  secondNumber
);
```

# **7. Data Flow Between Functions**

## **7.1 How functions exchange information**

Functions primarily exchange information through parameters, arguments and return values.

```
Caller
   |
   | Arguments
   v
Called function
   |
   | Returned value
   v
Caller
```

Parameters provide input. Return values provide output.

## **Example 12 â€” Beginner: Determining a parcel's volumetric weight**

### **Question**

A courier calculates volumetric weight using:

\\[ \text{Volumetric weight} =\frac{\text{length}\times\text{width}\times\text{height}}{5000} \\]

Dimensions are measured in centimetres.

The chargeable weight is whichever is greater: actual weight or volumetric weight.

Create cooperating functions to determine chargeable weight.

### **Solution**

```
function calculateVolume(length, width, height) {
  return length * width * height;
}

function calculateVolumetricWeight(length, width, height) {
  const volume = calculateVolume(
    length,
    width,
    height
  );

  return volume / 5000;
}

function calculateChargeableWeight(
  length,
  width,
  height,
  actualWeight
) {
  const volumetricWeight = calculateVolumetricWeight(
    length,
    width,
    height
  );

  if (volumetricWeight > actualWeight) {
    return volumetricWeight;
  }

  return actualWeight;
}

console.log(calculateChargeableWeight(50, 40, 30, 8));
console.log(calculateChargeableWeight(50, 40, 30, 15));
```

Output:

```
12
15
```

### **Trace table**

| Operation         | First parcel | Second parcel |
| ----------------- | ------------ | ------------- |
| Calculate volume  | 60000        | 60000         |
| Divide by 5000    | 12           | 12            |
| Actual weight     | 8            | 15            |
| Compare weights   | 12 > 8       | 12 > 15       |
| Chargeable weight | 12           | 15            |

### **Data flow diagram**

Data flow, rather than the chronological order of function invocation.

## **Example 13 â€” Intermediate: One returned value used in several operations**

### **Question**

A household installs a solar system.

Each solar panel produces a specified number of watts. The system receives an average number of effective sunlight hours each day.

Calculate daily energy production, energy remaining after household consumption and potential daily savings.

### **Solution**

```
function calculateDailyEnergy(panels, watts, sunlightHours) {
  return panels * watts * sunlightHours / 1000;
}

function calculateSurplus(produced, consumed) {
  if (produced > consumed) {
    return produced - consumed;
  }

  return 0;
}

function calculateSavings(produced, consumed, electricityRate) {
  let usableEnergy = produced;

  if (consumed < produced) {
    usableEnergy = consumed;
  }

  return usableEnergy * electricityRate;
}

const produced = calculateDailyEnergy(6, 400, 5);

const surplus = calculateSurplus(produced, 9);

const savings = calculateSavings(produced, 9, 25);

console.log(produced);
console.log(surplus);
console.log(savings);
```

Output:

```
12
3
225
```

### **Detailed explanation**

```
panels * watts * sunlightHours / 1000
```

The expression calculates watt-hours and converts them into kilowatt-hours.

```
6 Ã— 400 Ã— 5 = 12000 Wh
12000 Ã· 1000 = 12 kWh
```

```
const surplus = calculateSurplus(produced, 9);
```

Uses the previously calculated energy production.

```
const savings = calculateSavings(produced, 9, 25);
```

Reuses the same value for a different purpose.

There is no need to calculate daily energy production twice.

### **Interactive exploration**

### **Solar energy calculator**

400-watt panels Â· Electricity rate: KSh 25/kWh

Number of panels

6

Effective sunlight hours

5 hours

Household consumption

9 kWh

Daily production

# **12 kWh**

Daily savings

# **KSh 225**

Used: 9 kWh

Surplus: 3 kWh

### **Design principle**

When several operations depend on the same calculated value, calculate it once, store it and reuse it where appropriate.

# **8. Function Composition**

## **8.1 Understanding composition**

Function composition involves using the output of one function as the input of another function.

```
function first(value) {
  return value + 10;
}

function second(value) {
  return value * 2;
}

console.log(second(first(5)));
```

Output:

```
30
```

The mathematical representation is:

\\[ second(first(x)) \\]

Composition is not simply calling several unrelated functions.

There must be a meaningful relationship between their inputs and outputs.

## **Example 14 â€” Beginner: Normalizing a sensor measurement**

### **Question**

A temperature sensor produces raw measurements that require two adjustments:

- Subtract an offset of 10.
- Multiply the corrected reading by 0.5.

Create separate functions for the two adjustments.

### **Solution**

```
function removeOffset(value, offset) {
  return value - offset;
}

function applyScale(value, scale) {
  return value * scale;
}

function normalizeReading(rawValue) {
  return applyScale(
    removeOffset(rawValue, 10),
    0.5
  );
}

console.log(normalizeReading(90));
console.log(normalizeReading(50));
```

Output:

```
40
20
```

### **Trace table**

| Raw value | Remove offset | Apply scale | Final value |
| --------- | ------------- | ----------- | ----------- |
| 90        | 80            | 80 Ã— 0.5    | 40          |
| 50        | 40            | 40 Ã— 0.5    | 20          |

## **8.2 Composition order matters**

Changing the order of functions can change the result.

```
function addFive(value) {
  return value + 5;
}

function triple(value) {
  return value * 3;
}

console.log(triple(addFive(10)));
console.log(addFive(triple(10)));
```

Output:

```
45
35
```

### **Comparison**

**Add, then multiply**

## **10**

Add 5

## **15**

Multiply by 3

# **45**

**Multiply, then add**

## **10**

Multiply by 3

## **30**

Add 5

# **35**

## **Example 15 â€” Intermediate: Restoring an encoded number**

### **Question**

A simple mathematical encoding system transforms a number by:

1. Adding a secret offset.
2. Multiplying the result by a factor.

Write functions that encode and decode the number.

Decoding must reverse both the operations and their order.

This is a mathematical exercise, not secure encryption.

### **Solution**

```
function addOffset(number, offset) {
  return number + offset;
}

function multiplyByFactor(number, factor) {
  return number * factor;
}

function divideByFactor(number, factor) {
  return number / factor;
}

function removeOffset(number, offset) {
  return number - offset;
}

function encode(number, offset, factor) {
  const shifted = addOffset(number, offset);

  return multiplyByFactor(shifted, factor);
}

function decode(number, offset, factor) {
  const divided = divideByFactor(number, factor);

  return removeOffset(divided, offset);
}

const encoded = encode(17, 5, 3);
const decoded = decode(encoded, 5, 3);

console.log(encoded);
console.log(decoded);
```

Output:

```
66
17
```

### **Trace table**

| Stage    | Operation      | Value |
| -------- | -------------- | ----- |
| Original | Starting value | 17    |
| Encoding | Add 5          | 22    |
| Encoding | Multiply by 3  | 66    |
| Decoding | Divide by 3    | 22    |
| Decoding | Subtract 5     | 17    |

### **Why reverse the order?**

The last encoding operation must be the first decoding operation.

Encoding:

\\[ (x+5)\times3 \\]

Decoding:

\\[ \frac{y}{3}-5 \\]

Subtracting 5 before dividing would produce an incorrect result.

This example develops the ability to reason about dependencies and inverse operations.

# **9. Combining Functions With Conditionals**

Functions can cooperate by making decisions based on results returned from other functions.

A common structure is:

```
function checkCondition(value) {
  return value > 0;
}

function performOperation(value) {
  if (checkCondition(value)) {
    return value * 2;
  }

  return 0;
}
```

## **Example 16 â€” Beginner: Checking whether a photograph can be printed**

### **Question**

A photograph is suitable for printing if its pixel width and height meet the required dimensions at a specified pixels-per-inch resolution.

Create a function that calculates the required pixels and another that determines whether the photograph qualifies.

### **Solution**

```
function calculateRequiredPixels(inches, resolution) {
  return inches * resolution;
}

function canPrint(
  imageWidth,
  imageHeight,
  printWidth,
  printHeight,
  resolution
) {
  const requiredWidth = calculateRequiredPixels(
    printWidth,
    resolution
  );

  const requiredHeight = calculateRequiredPixels(
    printHeight,
    resolution
  );

  return imageWidth >= requiredWidth &&
         imageHeight >= requiredHeight;
}

console.log(canPrint(3000, 2400, 10, 8, 300));
console.log(canPrint(2500, 2400, 10, 8, 300));
```

Output:

```
true
false
```

### **Expression decomposition**

```
imageWidth >= requiredWidth &&
imageHeight >= requiredHeight
```

The first comparison checks horizontal resolution.

The second comparison checks vertical resolution.

The logical AND operator requires both comparisons to be true.

### **Trace table**

| Image       | Required width | Required height | Width valid | Height valid  | Result |
| ----------- | -------------- | --------------- | ----------- | ------------- | ------ |
| 3000 Ã— 2400 | 3000           | 2400            | true        | true          | true   |
| 2500 Ã— 2400 | 3000           | 2400            | false       | Not evaluated | false  |

The second comparison is skipped in the second case because `&&` short-circuits when its left operand is false.

## **Example 17 â€” Intermediate: Determining a manufacturing operation**

### **Question**

A manufacturing machine can process a metal sheet only if:

- Its thickness is between 1 and 8 millimetres.
- Its width does not exceed 120 centimetres.
- Its required processing power does not exceed the available power.

Required processing power is calculated as thickness multiplied by width multiplied by 0.5.

Create separate validation and calculation functions.

### **Solution**

```
function hasValidDimensions(thickness, width) {
  return thickness >= 1 &&
         thickness <= 8 &&
         width > 0 &&
         width <= 120;
}

function calculateRequiredPower(thickness, width) {
  return thickness * width * 0.5;
}

function determineOperation(thickness, width, availablePower) {
  if (!hasValidDimensions(thickness, width)) {
    return "Invalid dimensions";
  }

  const requiredPower = calculateRequiredPower(
    thickness,
    width
  );

  if (requiredPower > availablePower) {
    return "Insufficient power";
  }

  return "Ready to process";
}

console.log(determineOperation(5, 100, 300));
console.log(determineOperation(8, 120, 400));
console.log(determineOperation(10, 100, 600));
```

Output:

```
Ready to process
Insufficient power
Invalid dimensions
```

### **Trace table**

| Thickness | Width | Available power | Valid dimensions | Required power | Result             |
| --------- | ----- | --------------- | ---------------- | -------------- | ------------------ |
| 5         | 100   | 300             | true             | 250            | Ready              |
| 8         | 120   | 400             | true             | 480            | Insufficient power |
| 10        | 100   | 600             | false            | Not calculated | Invalid dimensions |

### **Expression decomposition**

```
if (!hasValidDimensions(thickness, width))
```

First, the validation function executes.

If it returns `false`, the logical NOT operator converts that value to `true`.

The guard clause executes and ends the calling function.

This prevents unnecessary calculations.

## **Example 18 â€” Advanced: Selecting a pricing policy**

### **Question**

A museum has the following admission rules:

- Children under 6 enter free.
- Visitors aged 6â€“17 pay KSh 300.
- Visitors aged 18â€“59 pay KSh 800.
- Visitors aged 60 and above pay KSh 400.
- Residents receive a 20% discount.
- On weekends, paying visitors are charged an additional KSh 100.

Free visitors must not pay the weekend surcharge.

Design functions that separate age-based pricing, resident discounts and weekend charges.

### **Solution**

```
function calculateAgePrice(age) {
  if (age < 6) {
    return 0;
  }

  if (age < 18) {
    return 300;
  }

  if (age < 60) {
    return 800;
  }

  return 400;
}

function applyResidentDiscount(price, isResident) {
  if (isResident) {
    return price * 0.8;
  }

  return price;
}

function applyWeekendCharge(price, isWeekend) {
  if (isWeekend && price > 0) {
    return price + 100;
  }

  return price;
}

function calculateAdmission(age, isResident, isWeekend) {
  const agePrice = calculateAgePrice(age);

  const discountedPrice = applyResidentDiscount(
    agePrice,
    isResident
  );

  return applyWeekendCharge(
    discountedPrice,
    isWeekend
  );
}

console.log(calculateAdmission(4, true, true));
console.log(calculateAdmission(15, true, true));
console.log(calculateAdmission(35, false, true));
console.log(calculateAdmission(65, true, false));
```

Output:

```
0
340
900
320
```

### **Trace table**

| Age | Resident | Weekend | Age price | Discounted | Final |
| --- | -------- | ------- | --------- | ---------- | ----- |
| 4   | true     | true    | 0         | 0          | 0     |
| 15  | true     | true    | 300       | 240        | 340   |
| 35  | false    | true    | 800       | 800        | 900   |
| 65  | true     | false   | 400       | 320        | 320   |

### **Design reasoning**

Each function represents a different business rule.

If the museum changes its age categories, only `calculateAgePrice()` needs modification.

If the weekend surcharge changes, only `applyWeekendCharge()` needs modification.

This demonstrates separation of responsibilities.

# **10. Combining Functions With Loops**

Functions and loops can cooperate in several ways.

A loop can repeatedly invoke a function. A function can contain a loop. A function containing a loop can invoke other functions during each iteration.

These patterns allow previously learned loop operations to become reusable units of logic.

## **Example 19 â€” Beginner: Generating square tiles**

### **Question**

A tile manufacturer produces square tiles with side lengths ranging from 1 to 5 centimetres.

Display each side length and its corresponding area using a reusable area function.

### **Solution**

```
function calculateSquareArea(side) {
  return side * side;
}

for (let side = 1; side <= 5; side++) {
  const area = calculateSquareArea(side);

  console.log(side, area);
}
```

Output:

```
1 1
2 4
3 9
4 16
5 25
```

### **Trace table**

| Iteration | `side` | Function invocation      | Returned area |
| --------- | ------ | ------------------------ | ------------- |
| 1         | 1      | `calculateSquareArea(1)` | 1             |
| 2         | 2      | `calculateSquareArea(2)` | 4             |
| 3         | 3      | `calculateSquareArea(3)` | 9             |
| 4         | 4      | `calculateSquareArea(4)` | 16            |
| 5         | 5      | `calculateSquareArea(5)` | 25            |

Each iteration creates a new invocation of `calculateSquareArea()`.

The loop controls repetition. The function controls the calculation.

## **Example 20 â€” Intermediate: Counting numbers with a specific digit sum**

### **Question**

A numerical puzzle requires finding how many positive integers within a given range have a digit sum equal to a target.

For example:

```
23 â†’ 2 + 3 = 5
104 â†’ 1 + 0 + 4 = 5
```

Write one function that calculates the sum of a number's digits and another that counts qualifying numbers.

### **Problem decomposition**

```
Count qualifying numbers
    |
    +-- Visit each number
    |
    +-- Calculate its digit sum
    |
    +-- Compare with target
    |
    +-- Increment count if equal
```

### **Solution**

```
function calculateDigitSum(number) {
  let sum = 0;

  while (number > 0) {
    const digit = number % 10;

    sum += digit;

    number = (number - digit) / 10;
  }

  return sum;
}

function countMatchingNumbers(start, end, target) {
  let count = 0;

  for (let number = start; number <= end; number++) {
    const digitSum = calculateDigitSum(number);

    if (digitSum === target) {
      count++;
    }
  }

  return count;
}

console.log(countMatchingNumbers(10, 25, 5));
console.log(countMatchingNumbers(1, 10, 1));
```

Output:

```
2
2
```

### **Detailed expression decomposition**

```
const digit = number % 10;
```

The remainder after division by 10 gives the final decimal digit of a nonnegative integer.

For `number = 23`:

```
23 % 10 = 3
```

```
sum += digit;
```

Equivalent to:

```
sum = sum + digit;
```

Adds the extracted digit to the accumulator.

```
number = (number - digit) / 10;
```

Removes the last digit.

For 23:

```
(23 - 3) / 10
= 20 / 10
= 2
```

### **Inner function trace**

For `calculateDigitSum(23)`:

| Iteration | Number before | Digit | Sum after | Number after |
| --------- | ------------- | ----- | --------- | ------------ |
| 1         | 23            | 3     | 3         | 2            |
| 2         | 2             | 2     | 5         | 0            |

Returned value:

```
5
```

### **Outer function trace**

For `countMatchingNumbers(10, 25, 5)`:

| Number | Digit sum | Matches target? | Count |
| ------ | --------- | --------------- | ----- |
| 10     | 1         | false           | 0     |
| 11     | 2         | false           | 0     |
| 12     | 3         | false           | 0     |
| 13     | 4         | false           | 0     |
| 14     | 5         | true            | 1     |
| 15     | 6         | false           | 1     |
| 16     | 7         | false           | 1     |
| 17     | 8         | false           | 1     |
| 18     | 9         | false           | 1     |
| 19     | 10        | false           | 1     |
| 20     | 2         | false           | 1     |
| 21     | 3         | false           | 1     |
| 22     | 4         | false           | 1     |
| 23     | 5         | true            | 2     |
| 24     | 6         | false           | 2     |
| 25     | 7         | false           | 2     |

### **Why separate the loops?**

The inner function solves digit extraction and accumulation.

The outer function solves range traversal and counting.

Separating them makes both patterns easier to understand and reuse.

## **Example 21 â€” Advanced: Counting valid rectangular layouts**

### **Question**

A designer has exactly 24 identical square panels.

The panels must form a complete rectangle without unused panels.

Count the distinct rectangular layouts where:

- The width does not exceed the length.
- All panels are used.
- Rotating a rectangle does not create a new layout.

For 24 panels, the possible layouts are:

```
1 Ã— 24
2 Ã— 12
3 Ã— 8
4 Ã— 6
```

### **Solution**

```
function isValidWidth(totalPanels, width) {
  return totalPanels % width === 0;
}

function countLayouts(totalPanels) {
  let count = 0;

  for (
    let width = 1;
    width * width <= totalPanels;
    width++
  ) {
    if (isValidWidth(totalPanels, width)) {
      const length = totalPanels / width;

      console.log(width, length);

      count++;
    }
  }

  return count;
}

console.log("Total layouts:", countLayouts(24));
```

Output:

```
1 24
2 12
3 8
4 6
Total layouts: 4
```

1 Ã— 24

2 Ã— 12

3 Ã— 8

4 Ã— 6

### **Expression decomposition**

```
totalPanels % width === 0
```

Checks whether the panels can be divided evenly into rows.

```
width * width <= totalPanels
```

The length must be at least as large as the width.

Since:

\\[ length=\frac{totalPanels}{width} \\]

The requirement becomes:

\\[ width\leq\frac{totalPanels}{width} \\]

Multiplying both sides by the positive width gives:

\\[ width^2\leq totalPanels \\]

This prevents counting both `4 Ã— 6` and `6 Ã— 4`.

### **Trace table**

| Width | Width squared | Remainder     | Valid layout | Count |
| ----- | ------------- | ------------- | ------------ | ----- |
| 1     | 1             | 0             | 1 Ã— 24       | 1     |
| 2     | 4             | 0             | 2 Ã— 12       | 2     |
| 3     | 9             | 0             | 3 Ã— 8        | 3     |
| 4     | 16            | 0             | 4 Ã— 6        | 4     |
| 5     | 25            | Not evaluated | Loop stops   | 4     |

### **Design reasoning**

This problem combines mathematical reasoning, validation, loop boundaries, counting and function interaction.

The most important challenge is not writing the loop. It is determining an appropriate stopping condition.

# **11. Functional Decomposition**

## **11.1 Understanding decomposition**

Functional decomposition is the process of breaking a complex operation into smaller, meaningful operations.

Instead of immediately writing code, identify:

- The required final result.
- The information needed to produce it.
- The intermediate calculations.
- The decisions that must be made.
- The operations that repeat.
- The relationships between those operations.

## **11.2 Top-down and bottom-up approaches**

| Top-down                            | Bottom-up                           |
| ----------------------------------- | ----------------------------------- |
| Start with the overall problem      | Start with smaller operations       |
| Identify required components        | Build reusable functions            |
| Break components into smaller tasks | Combine functions into larger tasks |
| Focus on architecture               | Focus on implementation             |

Both approaches can be combined.

## **Example 22 â€” Intermediate: Refactoring a single large function**

### **Question**

A workshop produces wooden shelves.

Each shelf requires three boards. Every board has a specified material cost.

The workshop adds labour costs and a percentage markup to determine the selling price.

The following function works but combines several responsibilities.

```
function calculateSellingPrice(
  shelves,
  boardPrice,
  labourPerShelf,
  markup
) {
  const boards = shelves * 3;
  const materialCost = boards * boardPrice;
  const labourCost = shelves * labourPerShelf;
  const productionCost = materialCost + labourCost;
  const profit = productionCost * markup / 100;

  return productionCost + profit;
}
```

Refactor it into cooperating functions.

### **Decomposition**

```
Calculate selling price
    |
    +-- Calculate material cost
    |
    +-- Calculate labour cost
    |
    +-- Calculate production cost
    |
    +-- Apply markup
```

### **Solution**

```
function calculateMaterialCost(shelves, boardPrice) {
  const boards = shelves * 3;

  return boards * boardPrice;
}

function calculateLabourCost(shelves, labourPerShelf) {
  return shelves * labourPerShelf;
}

function calculateProductionCost(
  shelves,
  boardPrice,
  labourPerShelf
) {
  const materialCost = calculateMaterialCost(
    shelves,
    boardPrice
  );

  const labourCost = calculateLabourCost(
    shelves,
    labourPerShelf
  );

  return materialCost + labourCost;
}

function applyMarkup(cost, markup) {
  return cost + cost * markup / 100;
}

function calculateSellingPrice(
  shelves,
  boardPrice,
  labourPerShelf,
  markup
) {
  const productionCost = calculateProductionCost(
    shelves,
    boardPrice,
    labourPerShelf
  );

  return applyMarkup(productionCost, markup);
}

console.log(calculateSellingPrice(5, 400, 300, 20));
```

Output:

```
9000
```

### **Trace table**

| Operation        | Calculation     | Result |
| ---------------- | --------------- | ------ |
| Number of boards | 5 Ã— 3           | 15     |
| Material cost    | 15 Ã— 400        | 6000   |
| Labour cost      | 5 Ã— 300         | 1500   |
| Production cost  | 6000 + 1500     | 7500   |
| Markup           | 7500 Ã— 20 / 100 | 1500   |
| Selling price    | 7500 + 1500     | 9000   |

### **Is the decomposed version always better?**

Not necessarily.

The original function is relatively short and understandable.

Decomposition becomes valuable when operations need independent testing, reuse or modification.

Creating a separate function for every small expression can introduce unnecessary complexity.

The objective is meaningful decomposition, not the maximum possible number of functions.

## **Example 23 â€” Advanced: Finding the next available appointment**

### **Question**

A clinic offers appointments every 30 minutes.

Its operating schedule is:

- Opens at 09:00.
- Closes at 17:00.
- Lunch break is from 12:00 to 13:00.
- Appointments last 30 minutes.
- Appointment start times must be aligned to 30-minute intervals.

Given a requested time expressed as minutes after midnight, find the earliest valid appointment starting at or after that time.

Return `-1` if no appointment is available.

Assume all scheduled appointment slots are unoccupied.

### **Test cases**

| Requested time | Minutes | Expected appointment |
| -------------- | ------- | -------------------- |
| 08:20          | 500     | 09:00                |
| 09:10          | 550     | 09:30                |
| 11:45          | 705     | 13:00                |
| 12:15          | 735     | 13:00                |
| 16:30          | 990     | 16:30                |
| 16:40          | 1000    | No appointment       |

### **Problem analysis**

There are three separate questions:

1. Is a candidate time aligned to an appointment interval?
2. Can the complete appointment fit within working hours?
3. Does the appointment overlap the lunch break?

Once these rules are implemented, a searching function can find the first valid candidate.

### **Solution**

```
function isAlignedTime(time) {
  return time % 30 === 0;
}

function isWithinWorkingHours(start, duration) {
  const end = start + duration;

  return start >= 540 && end <= 1020;
}

function overlapsLunch(start, duration) {
  const end = start + duration;

  return start < 780 && end > 720;
}

function isValidAppointment(start) {
  const duration = 30;

  return isAlignedTime(start) &&
         isWithinWorkingHours(start, duration) &&
         !overlapsLunch(start, duration);
}

function findNextAppointment(requestedTime) {
  for (
    let time = requestedTime;
    time < 1020;
    time++
  ) {
    if (isValidAppointment(time)) {
      return time;
    }
  }

  return -1;
}

console.log(findNextAppointment(500));
console.log(findNextAppointment(550));
console.log(findNextAppointment(705));
console.log(findNextAppointment(735));
console.log(findNextAppointment(990));
console.log(findNextAppointment(1000));
```

Output:

```
540
570
780
780
990
-1
```

### **Expression decomposition**

```
time % 30 === 0
```

Checks whether the time is a multiple of 30 minutes.

```
start >= 540 && end <= 1020
```

Checks that the appointment begins no earlier than 09:00 and finishes no later than 17:00.

```
start < 780 && end > 720
```

Two intervals overlap when the first starts before the second ends and finishes after the second starts.

The lunch interval is 720â€“780 minutes.

```
!overlapsLunch(start, duration)
```

Requires the appointment not to overlap lunch.

### **Trace table**

Selected candidate times for `findNextAppointment(705)`:

| Candidate | Aligned? | Within hours? | Overlaps lunch? | Valid? |
| --------- | -------- | ------------- | --------------- | ------ |
| 705       | false    | Skipped       | Skipped         | false  |
| 719       | false    | Skipped       | Skipped         | false  |
| 720       | true     | true          | true            | false  |
| 750       | true     | true          | true            | false  |
| 779       | false    | Skipped       | Skipped         | false  |
| 780       | true     | true          | false           | true   |

The loop returns immediately when it finds 780.

### **Interactive appointment explorer**

Requested appointment time

## **11:45**

Regular slots

Lunch break

Selected slot

Earliest valid appointment

# **13:00**

### **Improving the solution**

The original loop examines every minute, including times that cannot be valid.

We can calculate the first aligned candidate and then advance in 30-minute increments.

```
function alignToNextSlot(time) {
  const remainder = time % 30;

  if (remainder === 0) {
    return time;
  }

  return time + (30 - remainder);
}

function findNextAppointment(requestedTime) {
  const firstSlot = alignToNextSlot(requestedTime);

  for (
    let time = firstSlot;
    time < 1020;
    time += 30
  ) {
    if (isValidAppointment(time)) {
      return time;
    }
  }

  return -1;
}
```

For a requested time of 705:

```
705 % 30 = 15
30 - 15 = 15
705 + 15 = 720
```

The optimized search examines:

```
720 â†’ 750 â†’ 780
```

Instead of checking every minute.

This demonstrates how mathematical reasoning can improve a loop without changing the program's result.

# **12. Function Responsibilities and Dependencies**

## **12.1 Single, meaningful responsibility**

A well-designed function should perform a clearly identifiable operation.

Consider:

```
function process(value) {
  const doubled = value * 2;

  console.log(doubled);

  return doubled > 100;
}
```

The function calculates a value, displays it and performs a comparison.

That may be appropriate in some contexts, but its name does not clearly communicate its responsibilities.

A clearer design might be:

```
function doubleValue(value) {
  return value * 2;
}

function exceedsLimit(value, limit) {
  return value > limit;
}

const doubled = doubleValue(60);

console.log(doubled);
console.log(exceedsLimit(doubled, 100));
```

Output:

```
120
true
```

## **12.2 Explicit and implicit dependencies**

An explicit dependency is visible through a function's parameters or clearly identified operations.

An implicit dependency may rely on external information not represented in its parameter list.

## **Example 24 â€” Intermediate: Comparing competing service providers**

### **Question**

Two internet service providers use different pricing policies.

Each charges a fixed subscription fee and an additional cost per gigabyte of usage.

Create a reusable function that compares the two providers without depending on external variables.

### **Solution**

```
function calculateInternetCost(
  subscription,
  usage,
  rate
) {
  return subscription + usage * rate;
}

function compareProviders(
  usage,
  subscriptionA,
  rateA,
  subscriptionB,
  rateB
) {
  const costA = calculateInternetCost(
    subscriptionA,
    usage,
    rateA
  );

  const costB = calculateInternetCost(
    subscriptionB,
    usage,
    rateB
  );

  if (costA < costB) {
    return "Provider A";
  }

  if (costB < costA) {
    return "Provider B";
  }

  return "Equal cost";
}

console.log(compareProviders(20, 1000, 50, 1600, 20));
console.log(compareProviders(40, 1000, 50, 1600, 20));
console.log(compareProviders(10, 1000, 50, 1600, 20));
```

Output:

```
Equal cost
Provider B
Provider A
```

### **Trace table**

| Usage | Provider A | Provider B | Result     |
| ----- | ---------- | ---------- | ---------- |
| 20 GB | 2000       | 2000       | Equal cost |
| 40 GB | 3000       | 2400       | Provider B |
| 10 GB | 1500       | 1800       | Provider A |

### **Comparing the pricing policies**

Provider AProvider B

KSh 750KSh 1.5KKSh 2.2KKSh 3KKSh 3.8K01020304050

### **Design reasoning**

The cost calculation does not need to know which provider is being evaluated.

Both providers follow the same mathematical structure, so a single reusable function is appropriate.

The comparison function coordinates two invocations and makes the final decision.

## **12.3 Avoiding unnecessary coupling**

Coupling describes how strongly components depend on one another.

A function that relies on many external variables can be difficult to reuse or test independently.

Functions with clear inputs, outputs and limited responsibilities are generally easier to combine.

However, cooperation necessarily introduces some dependencies. The objective is to make those dependencies understandable and manageable, not to eliminate all of them.

# **13. Integrated Problem-Solving**

## **Example 25 â€” Advanced: Designing a banknote dispensing system**

### **Question**

An ATM contains unlimited banknotes of the following denominations:

```
1000
500
200
100
```

Given a withdrawal amount, determine the minimum number of banknotes required.

Requirements:

- The withdrawal must be positive.
- The amount must be divisible by 100.
- Use larger denominations before smaller denominations.
- Return `-1` for an invalid withdrawal.
- Display the number of notes of each denomination.
- Return the total number of notes.

### **Test cases**

| Amount | Expected notes | Explanation                         |
| ------ | -------------- | ----------------------------------- |
| 3800   | 6              | 3 Ã— 1000, 1 Ã— 500, 1 Ã— 200, 1 Ã— 100 |
| 2700   | 4              | 2 Ã— 1000, 1 Ã— 500, 1 Ã— 200          |
| 900    | 3              | 1 Ã— 500, 2 Ã— 200                    |
| 100    | 1              | 1 Ã— 100                             |
| 1250   | -1             | Invalid denomination                |
| 0      | -1             | Invalid withdrawal                  |

## **13.1 Recognizing the programming patterns**

This problem involves validation, repeated subtraction, counting, remainder calculation, greedy selection and functional decomposition.

The greedy approach selects the largest available denomination before moving to smaller denominations.

For the specified denominations and unlimited note availability, this produces a minimum-note solution.

That is not necessarily true for arbitrary denomination systems.

## **13.2 Designing the functions**

```
Dispense banknotes
    |
    +-- Validate withdrawal
    |
    +-- Count 1000 notes
    |
    +-- Calculate remaining amount
    |
    +-- Count 500 notes
    |
    +-- Calculate remaining amount
    |
    +-- Count 200 notes
    |
    +-- Calculate remaining amount
    |
    +-- Count 100 notes
    |
    +-- Display breakdown
    |
    +-- Return total notes
```

## **13.3 Solution**

```
function isValidWithdrawal(amount) {
  return amount > 0 && amount % 100 === 0;
}

function countNotes(amount, denomination) {
  let count = 0;

  while (amount >= denomination) {
    amount -= denomination;

    count++;
  }

  return count;
}

function calculateRemaining(amount, denomination) {
  return amount % denomination;
}

function dispenseNotes(amount) {
  if (!isValidWithdrawal(amount)) {
    return -1;
  }

  let remaining = amount;

  const thousands = countNotes(remaining, 1000);

  remaining = calculateRemaining(remaining, 1000);

  const fiveHundreds = countNotes(remaining, 500);

  remaining = calculateRemaining(remaining, 500);

  const twoHundreds = countNotes(remaining, 200);

  remaining = calculateRemaining(remaining, 200);

  const hundreds = countNotes(remaining, 100);

  console.log("1000 notes:", thousands);
  console.log("500 notes:", fiveHundreds);
  console.log("200 notes:", twoHundreds);
  console.log("100 notes:", hundreds);

  return thousands + fiveHundreds +
         twoHundreds + hundreds;
}

console.log("Total notes:", dispenseNotes(3800));
```

Output:

```
1000 notes: 3
500 notes: 1
200 notes: 1
100 notes: 1
Total notes: 6
```

## **13.4 Detailed code explanation**

### **Validation function**

```
return amount > 0 && amount % 100 === 0;
```

Both conditions must be satisfied.

The second condition ensures the withdrawal can be represented using the available denominations.

### **Counting function**

```
let count = 0;
```

No notes have been selected initially.

```
while (amount >= denomination)
```

Continue while another note of the current denomination can be selected.

```
amount -= denomination;
```

Subtract the value of the selected note.

```
count++;
```

Record that another note has been selected.

### **Counting trace**

For `countNotes(3800, 1000)`:

| Iteration | Amount before | Subtract | Amount after | Count |
| --------- | ------------- | -------- | ------------ | ----- |
| 1         | 3800          | 1000     | 2800         | 1     |
| 2         | 2800          | 1000     | 1800         | 2     |
| 3         | 1800          | 1000     | 800          | 3     |

The next condition is:

```
800 >= 1000
```

It evaluates to false.

The function returns 3.

### **Why calculate the remaining amount separately?**

The parameter `amount` inside `countNotes()` is local to that invocation.

Changing it does not change the `remaining` variable in `dispenseNotes()`.

Therefore, the coordinating function must update its own state explicitly.

```
remaining = calculateRemaining(remaining, 1000);
```

For 3800:

```
3800 % 1000 = 800
```

## **13.5 Complete execution trace**

| Denomination | Remaining before | Notes selected | Remaining after |
| ------------ | ---------------- | -------------- | --------------- |
| 1000         | 3800             | 3              | 800             |
| 500          | 800              | 1              | 300             |
| 200          | 300              | 1              | 100             |
| 100          | 100              | 1              | 0               |

Total notes:

```
3 + 1 + 1 + 1 = 6
```

## **13.6 Interactive banknote dispenser**

### **ATM banknote simulator**

Withdrawal amount (KSh)

KSh

**1000**

3 notes

KSh 3,000

KSh

**500**

1 notes

KSh 500

KSh

**200**

1 notes

KSh 200

KSh

**100**

1 notes

KSh 100

Total banknotes

# **6**

## **13.7 Improving the implementation**

The repeated subtraction loop is useful for understanding counting and state changes.

However, the number of complete denominations can also be calculated mathematically.

```
function countNotes(amount, denomination) {
  const remainder = amount % denomination;

  return (amount - remainder) / denomination;
}
```

For 3800 and denomination 1000:

```
Remainder = 800

(3800 - 800) / 1000

3000 / 1000

3
```

The improved version eliminates repeated subtraction.

Both implementations satisfy the same function contract for valid nonnegative amounts and positive denominations.

This is an important benefit of functional decomposition: the internal implementation of a helper function can change without requiring changes to its callers, provided its expected behaviour remains the same.

# **14. Common Errors and Debugging**

## **Error 1 â€” Forgetting to invoke a helper function**

Incorrect:

```
function getValue() {
  return 20;
}

function calculate() {
  return getValue + 5;
}
```

`getValue` refers to the function itself, not its returned number.

Correct:

```
function calculate() {
  return getValue() + 5;
}
```

## **Error 2 â€” Forgetting to return the helper's result**

Incorrect:

```
function multiply(first, second) {
  return first * second;
}

function calculate(value) {
  multiply(value, 5);
}

console.log(calculate(10));
```

Output:

```
undefined
```

Correct:

```
function calculate(value) {
  return multiply(value, 5);
}
```

## **Error 3 â€” Passing arguments in the wrong order**

Incorrect:

```
function calculateRemaining(total, used) {
  return total - used;
}

function calculateAvailable() {
  return calculateRemaining(30, 100);
}
```

Result:

```
-70
```

Correct:

```
function calculateAvailable() {
  return calculateRemaining(100, 30);
}
```

Result:

```
70
```

## **Error 4 â€” Assuming the called function can access caller variables**

Incorrect:

```
function calculateDouble() {
  return amount * 2;
}

function process() {
  const amount = 50;

  return calculateDouble();
}
```

Assuming no other accessible `amount` binding exists, this produces a `ReferenceError`.

Correct:

```
function calculateDouble(amount) {
  return amount * 2;
}

function process() {
  const amount = 50;

  return calculateDouble(amount);
}
```

## **Error 5 â€” Ignoring a returned value**

Incorrect:

```
function deductFee(balance) {
  return balance - 100;
}

let balance = 1000;

deductFee(balance);

console.log(balance);
```

Output:

```
1000
```

Correct:

```
balance = deductFee(balance);
```

Output after logging:

```
900
```

## **Error 6 â€” Repeating expensive calculations unnecessarily**

Less efficient:

```
function calculate() {
  let total = 0;

  for (let i = 1; i <= 1000; i++) {
    total += i;
  }

  return total;
}

console.log(calculate() + calculate());
```

Improved:

```
const total = calculate();

console.log(total + total);
```

This improvement is appropriate because `calculate()` produces the same result without changing external state.

## **Error 7 â€” Incorrect composition order**

```
function subtractOffset(value) {
  return value - 10;
}

function divideReading(value) {
  return value / 2;
}
```

If the requirement is to subtract first and divide second:

Incorrect:

```
subtractOffset(divideReading(50));
```

Result:

```
15
```

Correct:

```
divideReading(subtractOffset(50));
```

Result:

```
20
```

## **Error 8 â€” Accidental circular function calls**

```
function first() {
  second();
}

function second() {
  first();
}

first();
```

Neither function reaches completion.

Each invocation creates another invocation.

```
first()
  second()
    first()
      second()
        first()
          ...
```

Eventually, the implementation's call stack limit is typically exceeded, producing an error such as:

```
RangeError: Maximum call stack size exceeded
```

Controlled recursive function calls are a separate topic. For now, recognize unintended circular calls as a potential error.

## **Error 9 â€” Using a display function as a calculation function**

Incorrect:

```
function calculateCost(quantity, price) {
  console.log(quantity * price);
}

function calculateTotal() {
  return calculateCost(5, 100) + 50;
}
```

The helper displays 500 but returns `undefined`.

The final result is `NaN`.

Correct:

```
function calculateCost(quantity, price) {
  return quantity * price;
}
```

## **Error 10 â€” Unnecessary function decomposition**

```
function getOne() {
  return 1;
}

function getTwo() {
  return 2;
}

function addNumbers() {
  return getOne() + getTwo();
}
```

If these functions have no other meaningful purpose, the simpler implementation is preferable.

```
function addNumbers() {
  return 1 + 2;
}
```

Do not introduce abstraction without a useful reason.

# **15. Independent Exercises and Solutions**

Attempt each question before reading its solution.

All solutions and explanations are included directly rather than hidden behind interactive controls.

## **Exercise 1 â€” Beginner: Predicting execution order**

### **Question**

Determine the exact output.

```
function prepare() {
  console.log("C");

  return 4;
}

function complete() {
  console.log("B");

  const value = prepare();

  console.log("D");

  return value * 3;
}

console.log("A");

console.log(complete());

console.log("E");
```

### **Answer**

```
A
B
C
D
12
E
```

### **Trace table**

| Step | Active operation              | Output |
| ---- | ----------------------------- | ------ |
| 1    | Script displays A             | A      |
| 2    | `complete()` begins           | B      |
| 3    | `prepare()` begins            | C      |
| 4    | `prepare()` returns 4         |        |
| 5    | `complete()` resumes          | D      |
| 6    | `complete()` returns 12       |        |
| 7    | Outer console displays result | 12     |
| 8    | Script resumes                | E      |

### **Explanation**

The outer `console.log()` must receive the result of `complete()` before it can display that result.

## **Exercise 2 â€” Beginner: Calculating a sound recording size**

### **Question**

An uncompressed audio recording has a specified sample rate, bit depth, number of channels and duration.

Calculate its size in bytes.

Use separate functions to calculate bits per second and total bytes.

\\[ bitsPerSecond=sampleRate\times bitDepth\times channels \\]

\\[ bytes=\frac{bitsPerSecond\times duration}{8} \\]

### **Test cases**

| Sample rate | Bit depth | Channels | Seconds | Bytes    |
| ----------- | --------- | -------- | ------- | -------- |
| 8000        | 8         | 1        | 10      | 80000    |
| 44100       | 16        | 2        | 60      | 10584000 |
| 16000       | 16        | 1        | 5       | 160000   |

### **Solution**

```
function calculateBitsPerSecond(
  sampleRate,
  bitDepth,
  channels
) {
  return sampleRate * bitDepth * channels;
}

function calculateAudioSize(
  sampleRate,
  bitDepth,
  channels,
  duration
) {
  const bitsPerSecond = calculateBitsPerSecond(
    sampleRate,
    bitDepth,
    channels
  );

  return bitsPerSecond * duration / 8;
}

console.log(calculateAudioSize(8000, 8, 1, 10));
console.log(calculateAudioSize(44100, 16, 2, 60));
console.log(calculateAudioSize(16000, 16, 1, 5));
```

Output:

```
80000
10584000
160000
```

### **Trace table**

For the second test case:

| Operation      | Result              |
| -------------- | ------------------- |
| 44100 Ã— 16 Ã— 2 | 1411200 bits/second |
| 1411200 Ã— 60   | 84672000 bits       |
| 84672000 / 8   | 10584000 bytes      |

### **Design reasoning**

The bits-per-second function can be reused independently when calculating audio transmission requirements.

## **Exercise 3 â€” Beginner: Correcting function interaction**

### **Question**

Identify and correct the errors.

```
function calculateTax(price, rate) {
  console.log(price * rate / 100);
}

function calculateFinalPrice(price, rate) {
  const tax = calculateTax(price);

  return price + tax;
}

console.log(calculateFinalPrice(2000, 16));
```

Expected output:

```
2320
```

### **Solution**

```
function calculateTax(price, rate) {
  return price * rate / 100;
}

function calculateFinalPrice(price, rate) {
  const tax = calculateTax(price, rate);

  return price + tax;
}

console.log(calculateFinalPrice(2000, 16));
```

### **Explanation**

The original program contains two errors.

First, `calculateTax()` displays its calculation instead of returning it.

Second, `calculateFinalPrice()` does not pass the `rate` argument.

### **Trace table**

| Operation   | Value |
| ----------- | ----- |
| Price       | 2000  |
| Rate        | 16    |
| Tax         | 320   |
| Final price | 2320  |

## **Exercise 4 â€” Intermediate: Finding the first triangular number above a target**

### **Question**

A triangular number is the sum of consecutive positive integers starting from 1.

```
1
1 + 2 = 3
1 + 2 + 3 = 6
1 + 2 + 3 + 4 = 10
```

Create a function that calculates the nth triangular number and another function that finds the first triangular number strictly greater than a target.

Return the position of that triangular number.

### **Test cases**

| Target | Expected position | Triangular number |
| ------ | ----------------- | ----------------- |
| 5      | 3                 | 6                 |
| 10     | 5                 | 15                |
| 20     | 6                 | 21                |
| 0      | 1                 | 1                 |

### **Solution**

```
function calculateTriangularNumber(position) {
  let total = 0;

  for (let i = 1; i <= position; i++) {
    total += i;
  }

  return total;
}

function findFirstAbove(target) {
  let position = 1;

  while (true) {
    const number = calculateTriangularNumber(position);

    if (number > target) {
      return position;
    }

    position++;
  }
}

console.log(findFirstAbove(5));
console.log(findFirstAbove(10));
console.log(findFirstAbove(20));
console.log(findFirstAbove(0));
```

Output:

```
3
5
6
1
```

### **Trace table**

For target 10:

| Position | Triangular number | Greater than 10? |
| -------- | ----------------- | ---------------- |
| 1        | 1                 | false            |
| 2        | 3                 | false            |
| 3        | 6                 | false            |
| 4        | 10                | false            |
| 5        | 15                | true             |

### **Expression decomposition**

```
while (true)
```

Creates a loop without a condition-based stopping point.

The loop terminates through:

```
return position;
```

For the intended range of ordinary nonnegative integer targets, triangular numbers eventually exceed the target.

### **Alternative implementation**

The triangular number formula is:

\\[ T_n=\frac{n(n+1)}{2} \\]

The helper can therefore be replaced with:

```
function calculateTriangularNumber(position) {
  return position * (position + 1) / 2;
}
```

The searching function does not need to change.

## **Exercise 5 â€” Intermediate: Validating a triangle**

### **Question**

Three lengths form a valid triangle when:

- All three lengths are positive.
- The sum of every pair of sides is greater than the remaining side.

Create functions that validate the triangle and classify it as:

- Equilateral.
- Isosceles.
- Scalene.
- Invalid triangle.

### **Test cases**

| Sides   | Expected result  |
| ------- | ---------------- |
| 5, 5, 5 | Equilateral      |
| 5, 5, 8 | Isosceles        |
| 3, 4, 5 | Scalene          |
| 2, 3, 5 | Invalid triangle |
| 0, 4, 4 | Invalid triangle |

### **Solution**

```
function isValidTriangle(a, b, c) {
  return a > 0 &&
         b > 0 &&
         c > 0 &&
         a + b > c &&
         a + c > b &&
         b + c > a;
}

function classifyTriangle(a, b, c) {
  if (!isValidTriangle(a, b, c)) {
    return "Invalid triangle";
  }

  if (a === b && b === c) {
    return "Equilateral";
  }

  if (a === b || a === c || b === c) {
    return "Isosceles";
  }

  return "Scalene";
}

console.log(classifyTriangle(5, 5, 5));
console.log(classifyTriangle(5, 5, 8));
console.log(classifyTriangle(3, 4, 5));
console.log(classifyTriangle(2, 3, 5));
console.log(classifyTriangle(0, 4, 4));
```

### **Expected output**

```
Equilateral
Isosceles
Scalene
Invalid triangle
Invalid triangle
```

### **Trace table**

| Sides   | Valid? | All equal? | Any pair equal? | Classification |
| ------- | ------ | ---------- | --------------- | -------------- |
| 5, 5, 5 | true   | true       | Skipped         | Equilateral    |
| 5, 5, 8 | true   | false      | true            | Isosceles      |
| 3, 4, 5 | true   | false      | false           | Scalene        |
| 2, 3, 5 | false  | Skipped    | Skipped         | Invalid        |

### **Design reasoning**

Validation must occur before classification.

Otherwise, three equal invalid lengths such as `0, 0, 0` could incorrectly be classified as equilateral.

The equilateral condition must also precede the isosceles condition because three equal sides satisfy the pair-equality test.

## **Exercise 6 â€” Intermediate: Counting perfect numbers**

### **Question**

A perfect number equals the sum of its positive divisors excluding itself.

For example:

```
6 = 1 + 2 + 3
28 = 1 + 2 + 4 + 7 + 14
```

Create three functions:

- Calculate the sum of proper divisors.
- Determine whether a number is perfect.
- Count perfect numbers up to a specified limit.

### **Test cases**

| Limit | Expected count |
| ----- | -------------- |
| 5     | 0              |
| 6     | 1              |
| 30    | 2              |
| 500   | 3              |

### **Solution**

```
function sumProperDivisors(number) {
  let sum = 0;

  for (
    let divisor = 1;
    divisor <= number / 2;
    divisor++
  ) {
    if (number % divisor === 0) {
      sum += divisor;
    }
  }

  return sum;
}

function isPerfectNumber(number) {
  return number > 1 &&
         sumProperDivisors(number) === number;
}

function countPerfectNumbers(limit) {
  let count = 0;

  for (let number = 1; number <= limit; number++) {
    if (isPerfectNumber(number)) {
      count++;
    }
  }

  return count;
}

console.log(countPerfectNumbers(5));
console.log(countPerfectNumbers(6));
console.log(countPerfectNumbers(30));
console.log(countPerfectNumbers(500));
```

Output:

```
0
1
2
3
```

### **Trace table**

For `sumProperDivisors(6)`:

| Divisor | Remainder | Qualifies? | Sum |
| ------- | --------- | ---------- | --- |
| 1       | 0         | true       | 1   |
| 2       | 0         | true       | 3   |
| 3       | 0         | true       | 6   |

### **Expression decomposition**

```
divisor <= number / 2
```

No positive proper divisor of a positive integer greater than 1 can exceed half of that integer.

```
sumProperDivisors(number) === number
```

Compares the sum returned by the helper function with the original number.

### **Function interaction**

```
countPerfectNumbers()
    |
    +-- isPerfectNumber()
            |
            +-- sumProperDivisors()
```

Each level has a distinct responsibility.

## **Exercise 7 â€” Intermediate: Calculating a product's check digit**

### **Question**

A simplified product identification system calculates a check digit using the sum of the digits of a positive integer.

The check digit is the remainder of that sum divided by 10.

For example:

```
Product number: 572

Digit sum: 5 + 7 + 2 = 14

Check digit: 14 % 10 = 4
```

Create functions that calculate the check digit and validate a supplied check digit.

Reuse the digit-sum pattern learned earlier.

### **Solution**

```
function calculateDigitSum(number) {
  let sum = 0;

  while (number > 0) {
    const digit = number % 10;

    sum += digit;

    number = (number - digit) / 10;
  }

  return sum;
}

function calculateCheckDigit(number) {
  return calculateDigitSum(number) % 10;
}

function validateCheckDigit(number, suppliedDigit) {
  return calculateCheckDigit(number) === suppliedDigit;
}

console.log(calculateCheckDigit(572));
console.log(validateCheckDigit(572, 4));
console.log(validateCheckDigit(572, 7));
console.log(validateCheckDigit(999, 7));
```

Output:

```
4
true
false
true
```

### **Trace table**

| Number | Digit sum | Check digit | Supplied digit | Valid? |
| ------ | --------- | ----------- | -------------- | ------ |
| 572    | 14        | 4           | 4              | true   |
| 572    | 14        | 4           | 7              | false  |
| 999    | 27        | 7           | 7              | true   |

### **Educational purpose**

This exercise deliberately reuses the digit-sum helper to demonstrate how an existing function can support a completely different application.

The original counting problem becomes a validation problem without changing the helper's implementation.

This is a simplified educational check-digit system, not an implementation of a commercial barcode standard.

## **Exercise 8 â€” Advanced: Finding a common event date**

### **Question**

Three community events occur at regular intervals:

- Event A occurs every 4 days.
- Event B occurs every 6 days.
- Event C occurs every 9 days.

All schedules begin on day 0.

Given a starting day, find the first day on or after it when all three events occur together.

Use a helper function that determines whether an event occurs on a particular day.

### **Test cases**

| Starting day | Expected day |
| ------------ | ------------ |
| 1            | 36           |
| 36           | 36           |
| 37           | 72           |
| 100          | 108          |

### **Solution**

```
function occursOnDay(day, interval) {
  return day % interval === 0;
}

function allEventsOccur(day, intervalA, intervalB, intervalC) {
  return occursOnDay(day, intervalA) &&
         occursOnDay(day, intervalB) &&
         occursOnDay(day, intervalC);
}

function findCommonDay(start, intervalA, intervalB, intervalC) {
  let day = start;

  while (true) {
    if (allEventsOccur(day, intervalA, intervalB, intervalC)) {
      return day;
    }

    day++;
  }
}

console.log(findCommonDay(1, 4, 6, 9));
console.log(findCommonDay(36, 4, 6, 9));
console.log(findCommonDay(37, 4, 6, 9));
console.log(findCommonDay(100, 4, 6, 9));
```

Output:

```
36
36
72
108
```

### **Selected trace**

| Day | Event A | Event B       | Event C       | All occur? |
| --- | ------- | ------------- | ------------- | ---------- |
| 12  | true    | true          | false         | false      |
| 18  | false   | Not evaluated | Not evaluated | false      |
| 24  | true    | true          | false         | false      |
| 32  | true    | false         | Not evaluated | false      |
| 36  | true    | true          | true          | true       |

### **Design reasoning**

The helper function represents a general recurring-event rule.

The second function combines three independent checks.

The searching function does not need to understand how those checks are implemented.

The solution assumes positive integer intervals and a nonnegative integer starting day.

## **Exercise 9 â€” Advanced: Comparing loan repayment schedules**

### **Question**

A simplified loan charges monthly interest on the outstanding balance.

At the end of each month, a fixed payment is deducted.

Create functions that:

- Calculate monthly interest.
- Calculate the balance after one payment.
- Determine the number of months required to repay the loan.

Return `-1` if the fixed payment cannot reduce the initial balance.

Assume a fixed nonnegative monthly interest rate, positive payments and no additional fees.

### **Test cases**

| Principal | Monthly interest | Payment | Expected months |
| --------- | ---------------- | ------- | --------------- |
| 1000      | 0%               | 250     | 4               |
| 1000      | 10%              | 300     | 5               |
| 1000      | 10%              | 100     | -1              |
| 0         | 10%              | 300     | 0               |

### **Solution**

```
function calculateInterest(balance, rate) {
  return balance * rate / 100;
}

function calculateNextBalance(balance, rate, payment) {
  const interest = calculateInterest(balance, rate);

  const nextBalance = balance + interest - payment;

  if (nextBalance < 0) {
    return 0;
  }

  return nextBalance;
}

function calculateRepaymentMonths(principal, rate, payment) {
  if (principal === 0) {
    return 0;
  }

  const initialInterest = calculateInterest(
    principal,
    rate
  );

  if (payment <= initialInterest) {
    return -1;
  }

  let balance = principal;
  let months = 0;

  while (balance > 0) {
    balance = calculateNextBalance(
      balance,
      rate,
      payment
    );

    months++;
  }

  return months;
}

console.log(calculateRepaymentMonths(1000, 0, 250));
console.log(calculateRepaymentMonths(1000, 10, 300));
console.log(calculateRepaymentMonths(1000, 10, 100));
console.log(calculateRepaymentMonths(0, 10, 300));
```

Output:

```
4
5
-1
0
```

### **Trace table**

For principal 1000, rate 10% and payment 300:

| Month | Opening balance | Interest | Payment   | Closing balance |
| ----- | --------------- | -------- | --------- | --------------- |
| 1     | 1000            | 100      | 300       | 800             |
| 2     | 800             | 80       | 300       | 580             |
| 3     | 580             | 58       | 300       | 338             |
| 4     | 338             | 33.8     | 300       | 71.8            |
| 5     | 71.8            | 7.18     | Up to 300 | 0               |

03006009001.2K012345

### **Expression decomposition**

```
if (payment <= initialInterest)
```

If the payment is equal to the interest, the initial balance cannot decrease.

If the payment is smaller than the interest, the balance increases.

The guard clause prevents a repayment loop that cannot achieve its goal.

### **Design reasoning**

This problem demonstrates how a helper function can represent a single state transition, while another function repeatedly applies that transition until a termination condition is reached.

Real financial applications require precise currency rounding and more extensive validation. Those concerns are excluded from this programming exercise.

## **Exercise 10 â€” Advanced: Finding the longest Collatz sequence**

### **Question**

The Collatz sequence follows these rules for a positive integer:

- If the number is even, divide it by 2.
- If the number is odd, multiply it by 3 and add 1.
- Continue until the number reaches 1.

For example:

```
6 â†’ 3 â†’ 10 â†’ 5 â†’ 16 â†’ 8 â†’ 4 â†’ 2 â†’ 1
```

This sequence requires 8 transitions.

Create functions that:

1. Calculate the next Collatz value.
2. Count the transitions required to reach 1.
3. Find the starting number between 1 and a specified limit that requires the greatest number of transitions.
4. Return the smaller starting number when two numbers have equal transition counts.

Use a maximum of 10,000 transitions per sequence and return `-1` if that limit is exceeded.

For the exercise, use small positive integer limits.

### **Test cases**

| Limit | Expected starting number |
| ----- | ------------------------ |
| 1     | 1                        |
| 5     | 3                        |
| 10    | 9                        |
| 20    | 18                       |

### **Problem decomposition**

```
Find longest sequence
    |
    +-- Visit each starting number
    |
    +-- Count its transitions
    |       |
    |       +-- Calculate next value
    |
    +-- Compare transition counts
    |
    +-- Update best starting number
```

### **Solution**

```
function calculateNextValue(number) {
  if (number % 2 === 0) {
    return number / 2;
  }

  return number * 3 + 1;
}

function countTransitions(number) {
  let count = 0;

  while (number !== 1 && count < 10000) {
    number = calculateNextValue(number);

    count++;
  }

  if (number !== 1) {
    return -1;
  }

  return count;
}

function findLongestSequence(limit) {
  let bestNumber = 1;
  let highestCount = -1;

  for (let number = 1; number <= limit; number++) {
    const transitions = countTransitions(number);

    if (transitions === -1) {
      return -1;
    }

    if (transitions > highestCount) {
      highestCount = transitions;
      bestNumber = number;
    }
  }

  return bestNumber;
}

console.log(findLongestSequence(1));
console.log(findLongestSequence(5));
console.log(findLongestSequence(10));
console.log(findLongestSequence(20));
```

Output:

```
1
3
9
18
```

### **Inner function trace**

For `countTransitions(6)`:

| Transition | Current value | Rule | Next value |
| ---------- | ------------- | ---- | ---------- |
| 1          | 6             | Even | 3          |
| 2          | 3             | Odd  | 10         |
| 3          | 10            | Even | 5          |
| 4          | 5             | Odd  | 16         |
| 5          | 16            | Even | 8          |
| 6          | 8             | Even | 4          |
| 7          | 4             | Even | 2          |
| 8          | 2             | Even | 1          |

### **Outer function trace**

For `findLongestSequence(10)`:

| Starting number | Transitions | Highest count | Best number |
| --------------- | ----------- | ------------- | ----------- |
| 1               | 0           | 0             | 1           |
| 2               | 1           | 1             | 2           |
| 3               | 7           | 7             | 3           |
| 4               | 2           | 7             | 3           |
| 5               | 5           | 7             | 3           |
| 6               | 8           | 8             | 6           |
| 7               | 16          | 16            | 7           |
| 8               | 3           | 16            | 7           |
| 9               | 19          | 19            | 9           |
| 10              | 6           | 19            | 9           |

### **Visual comparison**

0510152012345678910

### **Detailed design reasoning**

```
let highestCount = -1;
```

A valid sequence may require zero transitions.

Initializing the highest count to `-1` ensures that the first valid result is accepted.

```
if (transitions > highestCount)
```

The strict greater-than comparison preserves the earliest starting number when transition counts are equal.

```
while (number !== 1 && count < 10000)
```

The loop continues only while the sequence has not reached 1 and the transition limit has not been exceeded.

The transition limit is important because the general claim that every positive integer eventually reaches 1 is the unproven Collatz conjecture.

### **Concepts combined**

This exercise integrates function composition, conditional logic, repeated state transformation, counting, maximum searching, tie handling, termination conditions and functional decomposition.

# **16. Summary and Mastery Assessment**

## **16.1 Essential function interaction patterns**

### **Pattern 1 â€” Calling a helper function**

```
function main(value) {
  const result = helper(value);

  return result;
}
```

### **Pattern 2 â€” Directly returning a helper's result**

```
function main(value) {
  return helper(value);
}
```

### **Pattern 3 â€” Function composition**

```
function main(value) {
  return second(first(value));
}
```

### **Pattern 4 â€” Combining independent results**

```
function main(value) {
  const firstResult = first(value);
  const secondResult = second(value);

  return firstResult + secondResult;
}
```

### **Pattern 5 â€” Conditional function interaction**

```
function main(value) {
  if (!isValid(value)) {
    return -1;
  }

  return calculate(value);
}
```

### **Pattern 6 â€” Repeated function invocation**

```
function main(limit) {
  let total = 0;

  for (let i = 1; i <= limit; i++) {
    total += calculate(i);
  }

  return total;
}
```

### **Pattern 7 â€” Searching using a predicate function**

```
function main(limit) {
  for (let i = 1; i <= limit; i++) {
    if (qualifies(i)) {
      return i;
    }
  }

  return -1;
}
```

### **Pattern 8 â€” Repeated state transformation**

```
function main(value) {
  let count = 0;

  while (!isFinished(value)) {
    value = transform(value);

    count++;
  }

  return count;
}
```

### **Pattern 9 â€” Coordinating several responsibilities**

```
function main(value) {
  if (!validate(value)) {
    return -1;
  }

  const prepared = prepare(value);
  const processed = process(prepared);

  return finalize(processed);
}
```

## **16.2 Selecting the appropriate pattern**

| Problem characteristic                          | Appropriate pattern           |
| ----------------------------------------------- | ----------------------------- |
| One calculation depends on another              | Function composition          |
| Several calculations use the same input         | Independent helper calls      |
| Invalid inputs must be rejected                 | Validation and guard clauses  |
| The same operation repeats                      | Loop with function invocation |
| Find the first qualifying value                 | Search with predicate         |
| A value changes repeatedly                      | State transformation          |
| Multiple business rules                         | Functional decomposition      |
| Repeated calculations produce identical results | Calculate once and reuse      |
| Different operations need separate testing      | Independent helper functions  |

## **16.3 Problem-solving workflow**

## **16.4 Essential principles**

| Principle                                 | Meaning                                                                          |
| ----------------------------------------- | -------------------------------------------------------------------------------- |
| Invocation controls execution             | Declaring a function does not execute its body                                   |
| Synchronous calls transfer control        | The caller resumes after the called function completes                           |
| Each invocation has its own context       | Parameters and local bindings belong to individual calls                         |
| Call stack follows LIFO                   | The most recently active function completes first during normal nested execution |
| Scope differs from the call stack         | Invocation does not determine lexical variable accessibility                     |
| Arguments are evaluated before invocation | Nested argument calls must produce their results first                           |
| Composition order matters                 | Changing operation order can change results                                      |
| Return values communicate results         | Local calculations are not automatically shared                                  |
| Decomposition should be meaningful        | Separate responsibilities rather than arbitrary expressions                      |
| Explicit dependencies improve clarity     | Pass required information through parameters where appropriate                   |
| Helpers should be independently testable  | Verify smaller operations before combining them                                  |
| Reuse should preserve behaviour           | Internal improvements should respect the function's expected contract            |

## **16.5 Mastery checklist**

### **Unit 04 mastery assessment**

0/25

Check a skill only when you can demonstrate it without relying on the worked solution.

Explain function interaction

Distinguish callers from callees

Invoke functions from other functions

Trace control transfers between functions

Predict the order of console output

Explain execution contexts

Explain how the call stack works

Distinguish the call stack from lexical scope

Trace nested function invocations

Determine argument evaluation order

Transfer values through parameters and returns

Compose multiple functions

Explain why composition order matters

Reuse intermediate calculated values

Combine validation functions with guard clauses

Invoke functions repeatedly inside loops

Combine searching with predicate functions

Implement repeated state transformations

Combine multiple loop patterns using functions

Decompose a complex problem into smaller operations

Identify meaningful function responsibilities

Recognize explicit and implicit dependencies

Refactor a large function when beneficial

Debug function interaction errors

Solve integrated problems independently

0% self-assessed mastery

Revisit the worked examples and attempt the exercises independently.Reset assessment

## **Module progress**

## **JavaScript Functions**

**50%**

4 of 8 core teaching units covered

01\. Function Fundamentals

02\. Return Values and Function Outputs

03\. Scope and Variable Lifetime

04\. Function Interaction and Execution

Current unit

05\. Function Expressions and Arrow Functions

06\. Higher-Order Functions and Callbacks

07\. Closures

08\. Function Problem-Solving, Testing and Debugging

## **Navigation**

**Previous:** [Unit 03 â€” Scope and Variable Lifetime](03-scope-and-variable-lifetime.md)

**Current:** Unit 04 â€” Function Interaction and Execution

**Next:** [Unit 05 â€” Function Expressions and Arrow Functions](05-function-expressions-and-arrow-functions.md)

[Back to Table of Contents](#table-of-contents)

### **Teaching methodology applied**

This unit contains 25 worked examples and 10 independent exercises with complete, directly visible solutions.

The examples introduce different problem structures, including scheduling, geometric reasoning, mathematical encoding, banknote dispensing, validation, sequence generation and state transformation.

Previously learned patterns have been reused where they demonstrate meaningful function interaction, reuse or refactoring.

The execution context and call stack explanations use simplified conceptual models appropriate to this learning stage. Most examples assume valid inputs unless validation is part of the problem.

Arrays, objects, function expressions, arrow functions, callbacks, closures and asynchronous programming have intentionally been excluded from the teaching code until their appropriate units.

**Recommended Markdown filename:** `04-function-interaction-and-execution.md`
