# Module 2: JavaScript Functions

## Unit 07: Closures

In the previous units, we learned about function scope, lexical scope, variable lifetime, function expressions, higher-order functions and returning functions from other functions.

Closures bring these concepts together.

They allow functions to retain access to variables from their creation environment, even after the surrounding function has finished executing.

Understanding closures will help you develop reusable functions, preserve state, protect internal variables, configure operations and understand more advanced JavaScript programming patterns.

## Learning objectives

By the end of this unit, you should be able to:

- Understand how closures work and why they exist.

- Explain the relationship between lexical scope and closures.

- Understand how functions retain access to variables.

- Create functions that preserve state between invocations.

- Create independent function instances.

- Distinguish between captured variables and captured values.

- Create configurable functions using function factories.

- Encapsulate internal variables.

- Combine closures with callbacks, conditions and loops.

- Recognize, trace and debug closure-related problems.

- Determine when closures are appropriate.

[Previous: Unit 06 â€” Higher-Order Functions and Callbacks](06-higher-order-functions-and-callbacks.md) | [Next: Unit 08 â€” Function Problem-Solving, Testing and Debugging](08-function-problem-solving-testing-and-debugging.md)

## Table of Contents

1. [Introduction to Closures](#1-introduction-to-closures)
2. [Lexical Scope and Closures](#2-lexical-scope-and-closures)
3. [Returning Functions That Retain Variables](#3-returning-functions-that-retain-variables)
4. [Understanding Captured Variables](#4-understanding-captured-variables)
5. [Preserving State Between Function Calls](#5-preserving-state-between-function-calls)
6. [Independent Closure Instances](#6-independent-closure-instances)
7. [Function Factories](#7-function-factories)
8. [Configuring Functions Using Closures](#8-configuring-functions-using-closures)
9. [Data Encapsulation and Private State](#9-data-encapsulation-and-private-state)
10. [Closures and Callbacks](#10-closures-and-callbacks)
11. [Closures and Loops](#11-closures-and-loops)
12. [Closure Lifetime and Memory](#12-closure-lifetime-and-memory)
13. [Reusable Closure Patterns](#13-reusable-closure-patterns)
14. [Integrated Problem-Solving](#14-integrated-problem-solving)
15. [Common Errors and Debugging](#15-common-errors-and-debugging)
16. [Independent Exercises and Solutions](#16-independent-exercises-and-solutions)
17. [Summary and Mastery Assessment](#17-summary-and-mastery-assessment)

# 1. Introduction to Closures

## 1.1 Revisiting ordinary local variables

Consider the following function:

```javascript
function calculate() {
  const number = 10;

  return number * 2;
}

console.log(calculate());
```

Output:

```javascript
20
```

The variable number belongs to the local scope of calculate.

We cannot directly access it outside the function.

```javascript
console.log(number);
```

Result:

```javascript
ReferenceError
```

Now consider a function containing another function.

```javascript
function outer() {
  const number = 10;

  function inner() {
    return number * 2;
  }

  return inner();
}

console.log(outer());
```

Output:

```javascript
20
```

The inner function can access number because of lexical scope.

But what happens when we return the inner function itself instead of executing it?

```javascript
function outer() {
  const number = 10;

  function inner() {
    return number * 2;
  }

  return inner;
}

const operation = outer();

console.log(operation());
```

Output:

```javascript
20
```

This is the important difference.

The outer function has already finished executing when operation() is invoked.

However, the returned function can still access number.

This behaviour is made possible by closures.

## 1.2 What is a closure?

A closure is the combination of a function and the lexical environment in which that function was created.

That environment allows the function to access variables from its surrounding scopes.

A closure is not:

- A new function declaration syntax.

- A special JavaScript keyword.

- A separate type of function.

- Necessarily a function returned from another function.

JavaScript functions form closures when they are created. Returning an inner function simply makes the behaviour particularly noticeable.

## 1.3 Visualizing a closure

The returned function retains access to its surrounding lexical environment.

## Example 1 â€” Beginner: Understanding a retained message

### Question

Create a function containing a local message.

Return another function that displays that message after the outer function has finished executing.

### Solution

```javascript
function prepareMessage() {
  const message = "Exhibition opens tomorrow";

  function display() {
    console.log(message);
  }

  return display;
}

const announcement = prepareMessage();

announcement();
```

### Output

```javascript
Exhibition opens tomorrow
```

### Detailed code explanation

```javascript
const message = "Exhibition opens tomorrow";
```

Creates a local variable inside prepareMessage.

```javascript
function display() {
  console.log(message);
}
```

Creates an inner function that accesses the surrounding variable.

```javascript
return display;
```

Returns the function value without invoking it.

```javascript
const announcement = prepareMessage();
```

Executes the outer function and stores the returned inner function.

```javascript
announcement();
```

Executes the returned function.

Although prepareMessage has finished executing, the returned function retains access to message.

### Trace table

| **Step** | **Operation**           | **Result**                  |
|----------|-------------------------|-----------------------------|
| 1        | Invoke prepareMessage() | Outer function starts       |
| 2        | Initialize message      | Exhibition opens tomorrow   |
| 3        | Create display          | Access to surrounding scope |
| 4        | Return display          | Function value returned     |
| 5        | Initialize announcement | Holds returned function     |
| 6        | Invoke announcement()   | Reads retained message      |

# 2. Lexical Scope and Closures

## 2.1 Revisiting lexical scope

Lexical scope determines which variables a function can access according to where the function is defined in the source code.

```javascript
const globalValue = 100;

function outer() {
  const outerValue = 20;

  function inner() {
    const innerValue = 5;

    return globalValue + outerValue + innerValue;
  }

  return inner;
}

const calculate = outer();

console.log(calculate());
```

Output:

```javascript
125
```

The inner function accesses variables from three different scopes.

## 2.2 Lexical scope versus closures

| **Concept**       | **Responsibility**                                               |
|-------------------|------------------------------------------------------------------|
| Lexical scope     | Determines which surrounding variables are accessible            |
| Closure           | Allows a function to retain access to its lexical environment    |
| Scope chain       | Provides the path used to resolve variable references            |
| Variable lifetime | Describes how long a variable remains available during execution |

These concepts are related but are not interchangeable.

## Example 2 â€” Beginner: Resolving variables from multiple scopes

### Question

Predict the output.

```javascript
const adjustment = 5;

function prepare() {
  const base = 20;

  return function (measurement) {
    return measurement + base + adjustment;
  };
}

const calculate = prepare();

console.log(calculate(100));
console.log(calculate(200));
```

### Answer

```javascript
125
225
```

### Trace table

| **Invocation** | **Measurement** | **Retained base** | **Global adjustment** | **Result** |
|----------------|-----------------|-------------------|-----------------------|------------|
| calculate(100) | 100             | 20                | 5                     | 125        |
| calculate(200) | 200             | 20                | 5                     | 225        |

The parameter measurement is created separately for each invocation.

The variable base belongs to the retained environment created by prepare().

## Example 3 â€” Intermediate: Definition location versus invocation location

### Question

Predict the output.

```javascript
function createReader() {
  const reading = 75;

  return () => reading;
}

const read = createReader();

function inspect() {
  const reading = 200;

  return read();
}

console.log(inspect());
```

### Answer

```javascript
75
```

### Explanation

The returned function was created inside createReader.

Its lexical environment contains:

```javascript
const reading = 75;
```

Although read() is invoked inside inspect, it does not gain access to the local variables of inspect.

| **Variable**                | **Accessible to read?** |
|-----------------------------|-------------------------|
| reading inside createReader | Yes                     |
| reading inside inspect      | No                      |

### Important principle

A function's surrounding scope is determined by where it was created, not where it is subsequently invoked.

# 3. Returning Functions That Retain Variables

## 3.1 Returning functions with retained parameters

Parameters are also variables belonging to a function's environment.

Therefore, an inner function can retain access to an outer function's parameters.

```javascript
function createMultiplier(factor) {
  return function (number) {
    return number * factor;
  };
}

const triple = createMultiplier(3);

console.log(triple(10));
```

Output:

```javascript
30
```

### Expression decomposition

```javascript
createMultiplier(3)
```

Creates an invocation environment containing:

```javascript
factor = 3
```

The returned function retains access to that environment.

```javascript
triple(10)
```

Creates a new invocation of the returned function containing:

```javascript
number = 10
```

The calculation combines the two variables:

```javascript
number * factor

10 * 3

30
```

## Example 4 â€” Beginner: Creating a document prefix formatter

### Question

An organization uses different prefixes for document identifiers.

Create a function that receives a prefix and returns a function that formats numerical identifiers using that prefix.

### Solution

```javascript
function createFormatter(prefix) {
  return identifier => prefix + "-" + identifier;
}

const invoiceFormat = createFormatter("INV");

const receiptFormat = createFormatter("RCT");

console.log(invoiceFormat(305));
console.log(invoiceFormat(410));
console.log(receiptFormat(305));
```

### Output

```javascript
INV-305
INV-410
RCT-305
```

### Trace table

| **Returned function** | **Retained prefix** | **Identifier** | **Result** |
|-----------------------|---------------------|----------------|------------|
| invoiceFormat         | INV                 | 305            | INV-305    |
| invoiceFormat         | INV                 | 410            | INV-410    |
| receiptFormat         | RCT                 | 305            | RCT-305    |

### Design reasoning

The prefix is supplied once when creating the formatter.

Subsequent calls only need to supply the identifier.

## Example 5 â€” Intermediate: Creating a geographical coordinate converter

### Question

A mapping application represents positions relative to a fixed reference point.

Create a function that receives a reference coordinate and returns a function that converts a relative displacement into an absolute coordinate.

### Solution

```javascript
function createCoordinateConverter(origin) {
  return function (displacement) {
    return origin + displacement;
  };
}

const convertEast = createCoordinateConverter(5000);

const convertNorth = createCoordinateConverter(8000);

console.log(convertEast(120));
console.log(convertEast(-80));
console.log(convertNorth(250));
```

### Output

```javascript
5120
4920
8250
```

### Trace table

| **Converter** | **Retained origin** | **Displacement** | **Result** |
|---------------|---------------------|------------------|------------|
| East          | 5000                | 120              | 5120       |
| East          | 5000                | -80              | 4920       |
| North         | 8000                | 250              | 8250       |

### Design reasoning

The origin represents configuration that remains constant across several calculations.

The displacement represents information that changes with every invocation.

Closures allow these two kinds of information to be supplied at different times.

# 4. Understanding Captured Variables

## 4.1 Closures retain access to variable bindings

A common misunderstanding is that a closure stores a permanent copy of a variable's value when the function is created.

Consider:

```javascript
function createReader() {
  let number = 10;

  const read = () => number;

  number = 50;

  return read;
}

const reader = createReader();

console.log(reader());
```

Output:

```javascript
50
```

Why is the output not 10?

Because the function retains access to the variable binding, not a frozen copy of its initial value.

When number changes, the function subsequently reads the updated value.

### Trace table

| **Step** | **Value of number** | **Operation**            |
|----------|---------------------|--------------------------|
| 1        | 10                  | Initialize variable      |
| 2        | 10                  | Create read              |
| 3        | 50                  | Reassign variable        |
| 4        | 50                  | Return read              |
| 5        | 50                  | Invoke returned function |

## 4.2 Capturing a variable versus creating a snapshot

Sometimes we want a function to preserve a particular value rather than observe subsequent changes to another variable.

We can create a separate binding.

```javascript
function createSnapshot() {
  let reading = 100;

  const snapshot = reading;

  const read = () => snapshot;

  reading = 250;

  return read;
}

const reader = createSnapshot();

console.log(reader());
```

Output:

```javascript
100
```

Here, snapshot is a separate variable initialized with the primitive value of reading.

Reassigning reading does not change snapshot.

## Example 6 â€” Intermediate: Live reading versus recorded reading

### Question

A monitoring application initially records a measurement of 80.

The measurement later changes to 120.

Create two functions:

- One that returns the latest measurement.

- Another that returns the original recorded measurement.

### Solution

```javascript
function createReader(mode) {
  let measurement = 80;

  const original = measurement;

  const readLatest = () => measurement;

  const readOriginal = () => original;

  measurement = 120;

  if (mode === "latest") {
    return readLatest;
  }

  return readOriginal;
}

const latest = createReader("latest");

const recorded = createReader("original");

console.log(latest());
console.log(recorded());
```

### Output

```javascript
120
80
```

### Interactive exploration

Current measurement

## 120

Live variable

**120**

readLatest()

Separate snapshot

**80**

readOriginal()

The live reader observes the current binding. The snapshot reader accesses a separate constant.

### Design reasoning

The distinction between observing a changing variable and preserving a particular value is important when designing functions that execute later.

# 5. Preserving State Between Function Calls

## 5.1 Ordinary functions recreate local variables

```javascript
function increment() {
  let count = 0;

  count++;

  return count;
}

console.log(increment());
console.log(increment());
console.log(increment());
```

Output:

```javascript
1
1
1
```

Every invocation creates a new local count.

The previous invocation's value is not reused.

## 5.2 Preserving state using a closure

```javascript
function createCounter() {
  let count = 0;

  return function () {
    count++;

    return count;
  };
}

const increment = createCounter();

console.log(increment());
console.log(increment());
console.log(increment());
```

Output:

```javascript
1
2
3
```

The outer function executes once.

The returned function executes three times.

All three invocations access the same retained count binding.

### Trace table

| **Invocation** | **Count before** | **Operation** | **Count after** | **Return** |
|----------------|------------------|---------------|-----------------|------------|
| 1              | 0                | count++       | 1               | 1          |
| 2              | 1                | count++       | 2               | 2          |
| 3              | 2                | count++       | 3               | 3          |

### Interactive counter

Retained count

**0**

Inner function calls

**0**

Invoke increment()Create a new counterCreating a new counter initializes a new environment. Invoking the existing counter updates its retained variable.

## Example 7 â€” Beginner: Generating sequential registration numbers

### Question

A registration system must generate sequential registration numbers beginning at 1001.

Create a function that returns a registration number generator.

### Solution

```javascript
function createRegistrationGenerator(start) {
  let nextNumber = start;

  return function () {
    const issuedNumber = nextNumber;

    nextNumber++;

    return issuedNumber;
  };
}

const register = createRegistrationGenerator(1001);

console.log(register());
console.log(register());
console.log(register());
```

### Output

```javascript
1001
1002
1003
```

### Detailed expression decomposition

```javascript
const issuedNumber = nextNumber;
```

Preserves the number that should be issued during the current invocation.

```javascript
nextNumber++;
```

Prepares the retained variable for the next invocation.

```javascript
return issuedNumber;
```

Returns the original number rather than the incremented number.

### Trace table

| **Invocation** | **Next number before** | **Issued number** | **Next number after** |
|----------------|------------------------|-------------------|-----------------------|
| 1              | 1001                   | 1001              | 1002                  |
| 2              | 1002                   | 1002              | 1003                  |
| 3              | 1003                   | 1003              | 1004                  |

## Example 8 â€” Intermediate: Tracking cumulative water collection

### Question

A rainwater collection system receives different quantities of water during separate observations.

Create a function that:

- Receives an initial stored quantity.

- Returns a function that accepts additional water.

- Updates the stored quantity.

- Returns the new cumulative quantity.

- Rejects negative additions.

### Solution

```javascript
function createWaterTracker(initial) {
  let stored = initial;

  return function (amount) {
    if (amount < 0) {
      return null;
    }

    stored += amount;

    return stored;
  };
}

const collect = createWaterTracker(200);

console.log(collect(50));
console.log(collect(75));
console.log(collect(-20));
console.log(collect(25));
```

### Output

```javascript
250
325
null
350
```

### Trace table

| **Addition** | **Stored before** | **Accepted?** | **Stored after** | **Return** |
|--------------|-------------------|---------------|------------------|------------|
| 50           | 200               | Yes           | 250              | 250        |
| 75           | 250               | Yes           | 325              | 325        |
| -20          | 325               | No            | 325              | null       |
| 25           | 325               | Yes           | 350              | 350        |

### Design reasoning

Previously, accumulation was performed inside loops.

Here, accumulation occurs across separate function invocations.

The closure provides persistent state without requiring a global accumulator.

## Example 9 â€” Advanced: Tracking the highest observed measurement

### Question

A scientific monitoring application receives positive or negative measurements individually.

Create a function that returns another function capable of:

- Receiving each new measurement.

- Maintaining the highest measurement observed so far.

- Returning the highest measurement after every observation.

The first measurement must become the initial maximum.

### Solution

```javascript
function createMaximumTracker() {
  let highest;
  let hasReading = false;

  return function (measurement) {
    if (!hasReading) {
      highest = measurement;

      hasReading = true;
    } else if (measurement > highest) {
      highest = measurement;
    }

    return highest;
  };
}

const record = createMaximumTracker();

console.log(record(-12));
console.log(record(-20));
console.log(record(-5));
console.log(record(3));
console.log(record(1));
```

### Output

```javascript
-12
-12
-5
3
3
```

### Detailed code explanation

```javascript
let highest;
```

Declares a variable without assuming an initial maximum.

Initializing it to zero would produce incorrect results when all measurements are negative.

```javascript
let hasReading = false;
```

Records whether the tracker has received its first measurement.

```javascript
if (!hasReading)
```

Detects the first invocation.

```javascript
highest = measurement;
```

Uses the first actual measurement as the initial maximum.

```javascript
else if (measurement > highest)
```

Updates the maximum only when a larger measurement is observed.

### Trace table

| **Measurement** | **Highest before** | **First reading?** | **Highest after** |
|-----------------|--------------------|--------------------|-------------------|
| -12             | undefined          | Yes                | -12               |
| -20             | -12                | No                 | -12               |
| -5              | -12                | No                 | -5                |
| 3               | -5                 | No                 | 3                 |
| 1               | 3                  | No                 | 3                 |

### Pattern recognition

This example generalizes the maximum-finding pattern from the loops module.

The difference is that measurements arrive through separate calls rather than through iterations of one loop.

# 6. Independent Closure Instances

## 6.1 Every outer function invocation creates a separate environment

```javascript
function createCounter() {
  let count = 0;

  return () => ++count;
}

const first = createCounter();

const second = createCounter();

console.log(first());
console.log(first());
console.log(second());
console.log(first());
console.log(second());
```

Output:

```javascript
1
2
1
3
2
```

Both functions were created using the same source code.

However, each outer function invocation creates a separate local environment.

## 6.2 Copying a function reference does not create a new environment

```javascript
function createCounter() {
  let count = 0;

  return () => ++count;
}

const first = createCounter();

const second = first;

console.log(first());
console.log(second());
console.log(first());
```

Output:

```javascript
1
2
3
```

The two variables refer to the same function.

Therefore, they access the same retained environment.

| **Expression**                 | **Result**                            |
|--------------------------------|---------------------------------------|
| const second = createCounter() | Creates a new independent closure     |
| const second = first           | Copies an existing function reference |

## Example 10 â€” Intermediate: Independent prepaid printing allowances

### Question

A printing service allocates different printing allowances to two departments.

Create a function that:

- Receives an initial page allowance.

- Returns a function that accepts a printing request.

- Deducts the requested pages when sufficient allowance remains.

- Returns the remaining allowance.

- Returns -1 when the request cannot be fulfilled.

### Solution

```javascript
function createPrintingAllowance(initial) {
  let remaining = initial;

  return function (pages) {
    if (pages <= 0 || pages > remaining) {
      return -1;
    }

    remaining -= pages;

    return remaining;
  };
}

const finance = createPrintingAllowance(100);

const research = createPrintingAllowance(200);

console.log(finance(30));
console.log(research(80));
console.log(finance(90));
console.log(research(20));
console.log(finance(10));
```

### Output

```javascript
70
120
-1
100
60
```

### Trace table

| **Operation** | **Finance allowance** | **Research allowance** | **Return** |
|---------------|-----------------------|------------------------|------------|
| Initial       | 100                   | 200                    | â€”          |
| finance(30)   | 70                    | 200                    | 70         |
| research(80)  | 70                    | 120                    | 120        |
| finance(90)   | 70                    | 120                    | -1         |
| research(20)  | 70                    | 100                    | 100        |
| finance(10)   | 60                    | 100                    | 60         |

### Interactive exploration

Finance

**100**

Pages remaining

Print

Research

**200**

Pages remaining

Print

Requested pages

**30**

Select a department to submit a printing request.

Reset allowances

### Design reasoning

Each department maintains its own state.

There is no need to create separate printing algorithms for the departments.

The same factory function creates independent instances of the same behaviour.

# 7. Function Factories

## 7.1 What is a function factory?

A function factory is a function that creates and returns another function.

The returned function may be configured using parameters supplied to the factory.

```javascript
function createOperation(configuration) {
  return function (value) {
    return value * configuration;
  };
}
```

The outer function creates the behaviour.

The returned function performs that behaviour.

## 7.2 Factory parameters versus operational parameters

```javascript
const operation = createOperation(5);

console.log(operation(20));
```

| **Parameter** | **Supplied when**              | **Purpose**          |
|---------------|--------------------------------|----------------------|
| configuration | Creating the function          | Configure behaviour  |
| value         | Invoking the returned function | Supply current input |

## Example 11 â€” Beginner: Creating divisibility predicates

### Question

Create a function factory that receives a divisor and returns a Boolean function that determines whether a number is divisible by that divisor.

### Solution

```javascript
function createDivisibilityRule(divisor) {
  return number => number % divisor === 0;
}

const divisibleByThree = createDivisibilityRule(3);

const divisibleBySeven = createDivisibilityRule(7);

console.log(divisibleByThree(15));
console.log(divisibleByThree(16));
console.log(divisibleBySeven(21));
```

### Output

```javascript
true
false
true
```

### Trace table

| **Function**     | **Retained divisor** | **Number** | **Remainder** | **Return** |
|------------------|----------------------|------------|---------------|------------|
| divisibleByThree | 3                    | 15         | 0             | true       |
| divisibleByThree | 3                    | 16         | 1             | false      |
| divisibleBySeven | 7                    | 21         | 0             | true       |

The example assumes a positive integer divisor.

## Example 12 â€” Intermediate: Creating configurable grading boundaries

### Question

Different assessments use different passing and distinction marks.

Create a function factory that receives:

- A passing mark.

- A distinction mark.

The returned function should classify a student's mark as "Fail", "Pass" or "Distinction".

### Solution

```javascript
function createGradingRule(passMark, distinctionMark) {
  return function (mark) {
    if (mark >= distinctionMark) {
      return "Distinction";
    }

    if (mark >= passMark) {
      return "Pass";
    }

    return "Fail";
  };
}

const gradeTheory = createGradingRule(50, 75);

const gradePractical = createGradingRule(60, 85);

console.log(gradeTheory(55));
console.log(gradePractical(55));
console.log(gradeTheory(80));
console.log(gradePractical(80));
```

### Output

```javascript
Pass
Fail
Distinction
Pass
```

### Trace table

| **Assessment** | **Pass boundary** | **Distinction boundary** | **Mark** | **Result**  |
|----------------|-------------------|--------------------------|----------|-------------|
| Theory         | 50                | 75                       | 55       | Pass        |
| Practical      | 60                | 85                       | 55       | Fail        |
| Theory         | 50                | 75                       | 80       | Distinction |
| Practical      | 60                | 85                       | 80       | Pass        |

### Why the distinction condition comes first

A mark of 80 also satisfies:

```javascript
mark >= passMark
```

If the passing condition were checked first, the function would return "Pass" before reaching the distinction condition.

The more restrictive qualifying condition must be evaluated first.

## Example 13 â€” Advanced: Creating configurable image scaling functions

### Question

An image processing application uses different scaling factors and maximum output dimensions.

Create a function factory that receives:

- A scaling factor.

- A maximum permitted dimension.

The returned function should:

1.  Scale the supplied dimension.

2.  Restrict the result to the configured maximum.

3.  Reject negative dimensions.

### Solution

```javascript
function createDimensionScaler(factor, maximum) {
  return function (dimension) {
    if (dimension < 0) {
      return null;
    }

    const scaled = dimension * factor;

    if (scaled > maximum) {
      return maximum;
    }

    return scaled;
  };
}

const thumbnail = createDimensionScaler(0.25, 300);

const preview = createDimensionScaler(0.5, 1000);

console.log(thumbnail(800));
console.log(thumbnail(1600));
console.log(preview(1600));
console.log(preview(3000));
console.log(preview(-100));
```

### Output

```javascript
200
300
800
1000
null
```

### Trace table

| **Function** | **Input** | **Factor** | **Scaled value** | **Maximum** | **Return** |
|--------------|-----------|------------|------------------|-------------|------------|
| thumbnail    | 800       | 0.25       | 200              | 300         | 200        |
| thumbnail    | 1600      | 0.25       | 400              | 300         | 300        |
| preview      | 1600      | 0.5        | 800              | 1000        | 800        |
| preview      | 3000      | 0.5        | 1500             | 1000        | 1000       |
| preview      | -100      | 0.5        | â€”                | 1000        | null       |

### Design reasoning

The scaling factor and maximum are retained configuration.

The current dimension is operational input.

Unlike the stateful trackers, this closure does not modify its retained configuration.

Closures do not necessarily require mutable state.

# 8. Configuring Functions Using Closures

## 8.1 Supplying arguments in stages

Consider an ordinary function:

```javascript
function calculateCharge(quantity, rate, fixedFee) {
  return quantity * rate + fixedFee;
}
```

Every invocation requires all three arguments.

```javascript
calculateCharge(10, 50, 100);
calculateCharge(20, 50, 100);
calculateCharge(30, 50, 100);
```

If the rate and fixed fee remain unchanged, we can supply them once.

```javascript
function createChargeCalculator(rate, fixedFee) {
  return function (quantity) {
    return quantity * rate + fixedFee;
  };
}

const calculate = createChargeCalculator(50, 100);

console.log(calculate(10));
console.log(calculate(20));
console.log(calculate(30));
```

Output:

```javascript
600
1100
1600
```

This demonstrates a form of partial application: supplying some information in advance and obtaining a function that accepts the remaining information.

## Example 14 â€” Intermediate: Creating a geometric measurement converter

### Question

A drawing uses a scale of 1 centimetre to 25 actual metres.

Create a reusable conversion function that retains the drawing scale.

Use the function to convert several drawing measurements.

### Solution

```javascript
function createScaleConverter(scale) {
  return drawingLength => drawingLength * scale;
}

const convert = createScaleConverter(25);

console.log(convert(2.5));
console.log(convert(8));
console.log(convert(12));
```

### Output

```javascript
62.5
200
300
```

### Trace table

| **Drawing length** | **Retained scale** | **Actual length** |
|--------------------|--------------------|-------------------|
| 2.5                | 25                 | 62.5              |
| 8                  | 25                 | 200               |
| 12                 | 25                 | 300               |

## Example 15 â€” Advanced: Configuring a progressive electricity charge calculator

### Question

A simplified electricity tariff contains:

- A fixed service charge.

- A lower rate for consumption up to a specified threshold.

- A higher rate for consumption beyond that threshold.

Create a factory that retains the tariff configuration and returns a function that calculates the charge for a supplied consumption amount.

For one tariff:

```javascript
Fixed charge = 100
Threshold    = 50 units
Lower rate   = 12 per unit
Higher rate  = 18 per unit
```

### Solution

```javascript
function createTariff(
  fixedCharge,
  threshold,
  lowerRate,
  higherRate
) {
  return function (units) {
    if (units < 0) {
      return null;
    }

    if (units <= threshold) {
      return fixedCharge + units * lowerRate;
    }

    const lowerCost = threshold * lowerRate;

    const excessUnits = units - threshold;

    const excessCost = excessUnits * higherRate;

    return fixedCharge + lowerCost + excessCost;
  };
}

const calculateBill = createTariff(100, 50, 12, 18);

console.log(calculateBill(30));
console.log(calculateBill(50));
console.log(calculateBill(80));
```

### Output

```javascript
460
700
1240
```

### Detailed expression decomposition

For 80 units:

```javascript
const lowerCost = threshold * lowerRate;
```

Becomes:

```javascript
50 * 12 = 600
const excessUnits = units - threshold;
```

Becomes:

```javascript
80 - 50 = 30
const excessCost = excessUnits * higherRate;
```

Becomes:

```javascript
30 * 18 = 540
```

The final charge is:

```javascript
100 + 600 + 540 = 1240
```

### Trace table

| **Units** | **Lower-rate cost** | **Higher-rate cost** | **Fixed charge** | **Total** |
|-----------|---------------------|----------------------|------------------|-----------|
| 0         | 0                   | 0                    | 100              | 100       |
| 30        | 360                 | 0                    | 100              | 460       |
| 50        | 600                 | 0                    | 100              | 700       |
| 80        | 600                 | 540                  | 100              | 1240      |

### Interactive tariff explorer

Configured tariff: fixed charge 100, first 50 units at 12, additional units at 18.

Electricity consumption

**80 units**

Fixed charge

**100**

Lower-rate cost

**600**

Higher-rate cost

**540**

Total calculated charge

**1240**

### Design reasoning

The tariff configuration remains available without being repeatedly supplied.

The calculation function can be reused for different consumption amounts.

This is a simplified teaching tariff, not an actual utility billing schedule.

# 9. Data Encapsulation and Private State

## 9.1 Understanding encapsulation

Encapsulation involves keeping internal implementation details separate from the operations exposed to the caller.

Consider:

```javascript
let remaining = 10;

function consume() {
  remaining--;

  return remaining;
}
```

The variable remaining is globally accessible.

Other code can modify it directly.

```javascript
remaining = -500;
```

This may violate the intended rules.

A closure can keep the variable inside a surrounding function.

```javascript
function createConsumer() {
  let remaining = 10;

  return function () {
    if (remaining === 0) {
      return -1;
    }

    remaining--;

    return remaining;
  };
}

const consume = createConsumer();
```

The caller can use consume() but cannot directly access the local remaining variable through its name.

The caller interacts with the exposed function rather than directly modifying the retained variable.

## Example 16 â€” Intermediate: Creating a limited-use voucher

### Question

A voucher can be redeemed a specified number of times.

Create a function that returns a redemption function.

Each successful redemption should reduce the remaining uses by one.

When no uses remain, further redemption attempts must be rejected.

### Solution

```javascript
function createVoucher(allowedUses) {
  let remaining = allowedUses;

  return function () {
    if (remaining <= 0) {
      return "Voucher exhausted";
    }

    remaining--;

    return "Redeemed. Remaining: " + remaining;
  };
}

const redeem = createVoucher(3);

console.log(redeem());
console.log(redeem());
console.log(redeem());
console.log(redeem());
```

### Output

```javascript
Redeemed. Remaining: 2
Redeemed. Remaining: 1
Redeemed. Remaining: 0
Voucher exhausted
```

### Trace table

| **Attempt** | **Remaining before** | **Accepted?** | **Remaining after** |
|-------------|----------------------|---------------|---------------------|
| 1           | 3                    | Yes           | 2                   |
| 2           | 2                    | Yes           | 1                   |
| 3           | 1                    | Yes           | 0                   |
| 4           | 0                    | No            | 0                   |

### Design reasoning

The redemption function controls every modification of the retained state.

The caller cannot accidentally assign a new value directly to the internal variable.

## Example 17 â€” Advanced: Designing a controlled score manager

### Question

Create a score manager that:

- Maintains an internal score.

- Supports adding points.

- Supports deducting points.

- Supports reading the current score.

- Supports resetting the score.

- Prevents the score from becoming negative.

- Rejects unsupported operations.

Use a single returned function so that objects are not required.

### Solution

```javascript
function createScoreManager(initial) {
  let score = initial;

  return function (operation, amount = 0) {
    if (operation === "read") {
      return score;
    }

    if (operation === "reset") {
      score = initial;

      return score;
    }

    if (amount < 0) {
      return null;
    }

    if (operation === "add") {
      score += amount;

      return score;
    }

    if (operation === "deduct") {
      if (amount > score) {
        return null;
      }

      score -= amount;

      return score;
    }

    return null;
  };
}

const manage = createScoreManager(20);

console.log(manage("add", 15));
console.log(manage("deduct", 10));
console.log(manage("deduct", 50));
console.log(manage("read"));
console.log(manage("reset"));
```

### Output

```javascript
35
25
null
25
20
```

### Detailed code explanation

Two outer variables remain available:

```javascript
initial
score
```

The parameter initial preserves the starting configuration.

The variable score represents the changing state.

```javascript
score = initial;
```

Restores the original score without requiring the caller to remember its value.

### Trace table

| **Operation** | **Amount** | **Score before** | **Score after** | **Return** |
|---------------|------------|------------------|-----------------|------------|
| add           | 15         | 20               | 35              | 35         |
| deduct        | 10         | 35               | 25              | 25         |
| deduct        | 50         | 25               | 25              | null       |
| read          | â€”          | 25               | 25              | 25         |
| reset         | â€”          | 25               | 20              | 20         |

### Interactive score manager

Private retained score

**20**

Points

**15**

Add

Deduct

Read

Reset

Ready

### Design reasoning

The returned function provides controlled access to several operations.

When we study objects, we will learn how to expose separate named functions that share the same retained environment.

# 10. Closures and Callbacks

Closures and higher-order functions frequently work together.

A function factory can create a configured callback that is subsequently passed into another function.

## Example 18 â€” Intermediate: Creating configurable range predicates

### Question

Create a function factory that receives a minimum and maximum value.

The returned function should determine whether a number falls within the configured range.

Pass the returned predicate into a higher-order counting function.

### Solution

```javascript
function createRangeRule(minimum, maximum) {
  return number =>
    number >= minimum &&
    number <= maximum;
}

function countWhere(start, end, condition) {
  let count = 0;

  for (let number = start; number <= end; number++) {
    if (condition(number)) {
      count++;
    }
  }

  return count;
}

const qualifies = createRangeRule(4, 8);

console.log(countWhere(1, 10, qualifies));
```

### Output

```javascript
5
```

### Detailed expression decomposition

```javascript
const qualifies = createRangeRule(4, 8);
```

Creates a predicate retaining:

```javascript
minimum = 4
maximum = 8
countWhere(1, 10, qualifies)
```

Passes the configured predicate into the counting algorithm.

Inside the loop:

```javascript
condition(number)
```

Invokes the closure using the current number.

### Trace table

| **Number** | **Within configured range?** | **Count** |
|------------|------------------------------|-----------|
| 1          | false                        | 0         |
| 2          | false                        | 0         |
| 3          | false                        | 0         |
| 4          | true                         | 1         |
| 5          | true                         | 2         |
| 6          | true                         | 3         |
| 7          | true                         | 4         |
| 8          | true                         | 5         |
| 9          | false                        | 5         |
| 10         | false                        | 5         |

## Example 19 â€” Advanced: Creating a stateful reporting callback

### Question

A simulated manufacturing process produces 40 units per cycle.

Every fourth cycle produces only 20 units.

Create:

- A higher-order function that runs the production cycles.

- A callback factory that creates a reporting function.

- A reporting function that retains cumulative production.

- A notification when cumulative production first reaches a configured milestone.

### Solution

```javascript
function runProduction(cycles, report) {
  for (let cycle = 1; cycle <= cycles; cycle++) {
    let produced = 40;

    if (cycle % 4 === 0) {
      produced = 20;
    }

    report(cycle, produced);
  }
}

function createReporter(milestone) {
  let total = 0;
  let notified = false;

  return function (cycle, produced) {
    total += produced;

    console.log("Cycle:", cycle, "Total:", total);

    if (!notified && total >= milestone) {
      console.log("Milestone reached");

      notified = true;
    }
  };
}

const report = createReporter(150);

runProduction(6, report);
```

### Output

```javascript
Cycle: 1 Total: 40
Cycle: 2 Total: 80
Cycle: 3 Total: 120
Cycle: 4 Total: 140
Cycle: 5 Total: 180
Milestone reached
Cycle: 6 Total: 220
```

### Detailed code explanation

```javascript
let notified = false;
```

Preserves whether the milestone notification has already occurred.

```javascript
if (!notified && total >= milestone)
```

Requires both conditions:

- The notification has not occurred.

- The cumulative production has reached the milestone.

```javascript
notified = true;
```

Prevents subsequent invocations from displaying the same notification.

### Trace table

| **Cycle** | **Produced** | **Total** | **Notified before** | **Notification?** |
|-----------|--------------|-----------|---------------------|-------------------|
| 1         | 40           | 40        | false               | No                |
| 2         | 40           | 80        | false               | No                |
| 3         | 40           | 120       | false               | No                |
| 4         | 20           | 140       | false               | No                |
| 5         | 40           | 180       | false               | Yes               |
| 6         | 40           | 220       | true                | No                |

### Design reasoning

The production function controls the workflow.

The callback retains its own reporting state.

This allows reporting behaviour to change without modifying the production algorithm.

## Example 20 â€” Advanced: Creating a configured function pipeline

### Question

Create a higher-order function that receives two transformation functions and returns a new function that applies them sequentially.

The returned function should retain both supplied functions.

### Solution

```javascript
function compose(first, second) {
  return function (value) {
    const intermediate = first(value);

    return second(intermediate);
  };
}

const removeOffset = value => value - 10;

const scale = value => value * 0.5;

const calibrate = compose(removeOffset, scale);

console.log(calibrate(90));
console.log(calibrate(150));
```

### Output

```javascript
40
70
```

### Trace table

| **Input** | **First transformation** | **Intermediate** | **Second transformation** | **Result** |
|-----------|--------------------------|------------------|---------------------------|------------|
| 90        | Subtract 10              | 80               | Multiply by 0.5           | 40         |
| 150       | Subtract 10              | 140              | Multiply by 0.5           | 70         |

### Expression decomposition

```javascript
const calibrate = compose(removeOffset, scale);
```

The outer function retains two function-valued parameters:

```javascript
first  = removeOffset
second = scale
```

The returned function subsequently uses both retained function values.

### Important principle

Closures can retain access to variables containing functions, not just numbers, strings and Boolean values.

# 11. Closures and Loops

## 11.1 Understanding the var loop closure problem

Consider:

```javascript
function createReader() {
  let read;

  for (var i = 0; i < 3; i++) {
    read = () => i;
  }

  return read;
}

const reader = createReader();

console.log(reader());
```

Output:

```javascript
3
```

The loop uses one function-scoped i binding.

When the loop terminates, i is 3.

The returned function reads that same binding.

## 11.2 Using let in the loop initializer

```javascript
function createReader() {
  let read;

  for (let i = 0; i < 3; i++) {
    read = () => i;
  }

  return read;
}

const reader = createReader();

console.log(reader());
```

Output:

```javascript
2
```

A for loop declared with let in its initializer creates separate per-iteration bindings.

The final returned function retains access to the binding associated with the last iteration.

## Example 21 â€” Intermediate: Comparing multiple retained loop variables

### Question

Create two functions during different iterations of a loop.

Compare the results when the loop uses var and when it uses let.

### Version A â€” Using var

```javascript
let first;
let second;

for (var i = 0; i < 2; i++) {
  if (i === 0) {
    first = () => i;
  } else {
    second = () => i;
  }
}

console.log(first());
console.log(second());
```

### Output

```javascript
2
2
```

Both functions retain access to the same i binding.

### Version B â€” Using let

```javascript
let first;
let second;

for (let i = 0; i < 2; i++) {
  if (i === 0) {
    first = () => i;
  } else {
    second = () => i;
  }
}

console.log(first());
console.log(second());
```

### Output

```javascript
0
1
```

Each function retains access to a different iteration binding.

**Using var**

**Using let**

## 11.3 Declaring let outside the loop

Using let does not automatically create independent bindings in every situation.

```javascript
let first;
let second;

let i;

for (i = 0; i < 2; i++) {
  if (i === 0) {
    first = () => i;
  } else {
    second = () => i;
  }
}

console.log(first());
console.log(second());
```

Output:

```javascript
2
2
```

Here, i is declared outside the loop.

The loop repeatedly modifies the same existing binding.

### Comparison

| **Declaration placement** | **Binding behaviour**           |
|---------------------------|---------------------------------|
| for (var i = 0; ...)      | One shared binding              |
| for (let i = 0; ...)      | Separate per-iteration bindings |
| let i; for (i = 0; ...)   | One shared binding              |

## Example 22 â€” Advanced: Using a factory to preserve iteration values

### Question

Suppose a loop uses var.

Create a function factory that preserves the current iteration value independently.

### Solution

```javascript
function createReader(value) {
  return () => value;
}

let first;
let second;

for (var i = 0; i < 2; i++) {
  if (i === 0) {
    first = createReader(i);
  } else {
    second = createReader(i);
  }
}

console.log(first());
console.log(second());
```

### Output

```javascript
0
1
```

### Trace table

| **Iteration** | **Current i** | **Factory parameter**      | **Returned function** |
|---------------|---------------|----------------------------|-----------------------|
| 1             | 0             | 0                          | first                 |
| 2             | 1             | 1                          | second                |
| After loop    | 2             | Separate bindings retained | Both remain available |

### Design reasoning

Each invocation of createReader creates a separate parameter binding.

The returned functions capture those parameter bindings rather than the shared loop variable.

In modern JavaScript, declaring the loop variable with let is generally simpler when independent iteration bindings are required.

# 12. Closure Lifetime and Memory

## 12.1 Scope does not mean immediate destruction

A function finishing execution does not necessarily mean that every variable associated with it immediately becomes unavailable to all functions.

Consider:

```javascript
function createReader() {
  const number = 100;

  return () => number;
}

let read = createReader();

console.log(read());
```

Output:

```javascript
100
```

The returned function remains reachable through read.

The environment required by that function remains available.

## 12.2 Removing a function reference

```javascript
read = null;
```

If no other reachable reference to the returned function exists, the function and its otherwise unreachable retained environment can become eligible for garbage collection.

JavaScript manages garbage collection automatically.

We cannot assume that assigning null immediately releases memory.

## 12.3 Multiple references to the same closure

```javascript
function createReader() {
  const number = 100;

  return () => number;
}

let first = createReader();

const second = first;

first = null;

console.log(second());
```

Output:

```javascript
100
```

Although first no longer references the function, second still does.

The closure remains reachable.

## 12.4 Practical memory considerations

Closures are normal and useful JavaScript behaviour.

They do not inherently cause memory leaks.

However, long-lived functions can retain access to data that is no longer needed.

This becomes more important when working with large objects, DOM elements and long-lived event handlers.

We will revisit those practical memory considerations after learning those topics.

# 13. Reusable Closure Patterns

## 13.1 Configured operation pattern

Supply configuration once and use the resulting operation repeatedly.

```javascript
function createOperation(factor) {
  return value => value * factor;
}
```

## 13.2 Persistent counter pattern

```javascript
function createCounter(initial) {
  let count = initial;

  return () => ++count;
}
```

## 13.3 Persistent accumulation pattern

```javascript
function createAccumulator(initial) {
  let total = initial;

  return function (value) {
    total += value;

    return total;
  };
}
```

## 13.4 Limited invocation pattern

Restrict how many times an operation may execute.

```javascript
function limitCalls(limit, operation) {
  let calls = 0;

  return function (value) {
    if (calls >= limit) {
      return null;
    }

    calls++;

    return operation(value);
  };
}
```

Usage:

```javascript
const square = number => number * number;

const limitedSquare = limitCalls(2, square);

console.log(limitedSquare(5));
console.log(limitedSquare(6));
console.log(limitedSquare(7));
```

Output:

```javascript
25
36
null
```

## 13.5 Execute-once pattern

Execute a callback only during the first invocation.

```javascript
function once(operation) {
  let executed = false;

  return function () {
    if (executed) {
      return;
    }

    executed = true;

    return operation();
  };
}
```

Usage:

```javascript
const initialize = once(() => {
  console.log("Initialization complete");
});

initialize();
initialize();
initialize();
```

Output:

```javascript
Initialization complete
```

This implementation marks the operation as executed before invoking it. Therefore, it permits at most one attempt, even if the operation fails.

## Example 23 â€” Advanced: Retaining the previous input and result

### Question

A computational application repeatedly calculates the sum of integers from 1 to a supplied positive integer.

Consecutive requests sometimes contain the same input.

Create a closure that:

- Retains the previous input.

- Retains the previous result.

- Reuses the result when the next input matches.

- Recalculates when the input changes.

### Solution

```javascript
function createCachedCalculator(calculate) {
  let previousInput;
  let previousResult;
  let hasResult = false;

  return function (input) {
    if (hasResult && input === previousInput) {
      console.log("Reusing result");

      return previousResult;
    }

    const result = calculate(input);

    previousInput = input;
    previousResult = result;
    hasResult = true;

    console.log("Calculating result");

    return result;
  };
}

function sumIntegers(limit) {
  let total = 0;

  for (let number = 1; number <= limit; number++) {
    total += number;
  }

  return total;
}

const calculate = createCachedCalculator(sumIntegers);

console.log(calculate(5));
console.log(calculate(5));
console.log(calculate(8));
console.log(calculate(5));
```

### Output

```javascript
Calculating result
15
Reusing result
15
Calculating result
36
Calculating result
15
```

### Detailed code explanation

```javascript
let previousInput;
let previousResult;
let hasResult = false;
```

These three retained variables represent a simple one-entry cache.

```javascript
if (hasResult && input === previousInput)
```

Checks whether a previous result exists and whether the current input matches the previous input.

```javascript
return previousResult;
```

Returns the retained result without repeating the calculation.

```javascript
previousInput = input;
previousResult = result;
```

Replaces the previously retained information.

### Trace table

| **Input** | **Previous input** | **Reuse?** | **Result** | **Retained input** |
|-----------|--------------------|------------|------------|--------------------|
| 5         | undefined          | No         | 15         | 5                  |
| 5         | 5                  | Yes        | 15         | 5                  |
| 8         | 5                  | No         | 36         | 8                  |
| 5         | 8                  | No         | 15         | 5                  |

### Design reasoning

This pattern introduces the idea of caching.

The implementation retains only the most recent input and result.

It does not remember every previous calculation.

Caching is appropriate here because sumIntegers produces the same result for the same valid input and does not depend on changing external state.

The mathematical sum could also be calculated directly using a formula. The loop is retained here to demonstrate avoiding repeated computational work.

# 14. Integrated Problem-Solving

## Example 24 â€” Advanced: Designing an independent environmental monitoring station

### Question

A monitoring application manages several independent measurement stations.

Each station has:

- A calibration offset.

- A minimum acceptable reading.

- A maximum acceptable reading.

- Its own measurement history summary.

Create a function factory that returns a station controller.

The controller must support the following operations:

1.  "record" â€” calibrate and record a measurement.

2.  "average" â€” return the average calibrated measurement.

3.  "highest" â€” return the highest calibrated measurement.

4.  "violations" â€” return the number of readings outside the acceptable range.

5.  "count" â€” return the number of recorded measurements.

6.  "reset" â€” reset the station's recorded state.

The factory must also receive a callback that reports unacceptable measurements.

Different stations must operate independently.

## 14.1 Problem analysis

This problem combines configuration, persistent state, callbacks, conditional execution, accumulation, counting and maximum finding.

### Retained configuration

| **Variable** | **Responsibility**              |
|--------------|---------------------------------|
| offset       | Calibrate incoming measurements |
| minimum      | Lower acceptable boundary       |
| maximum      | Upper acceptable boundary       |
| onViolation  | Report unacceptable readings    |

### Retained state

| **Variable** | **Initial value** | **Responsibility**              |
|--------------|-------------------|---------------------------------|
| count        | 0                 | Number of readings              |
| total        | 0                 | Sum of calibrated readings      |
| highest      | undefined         | Highest recorded reading        |
| violations   | 0                 | Number of unacceptable readings |

## 14.2 Problem decomposition

```javascript
Create monitoring station
|
+-- Receive station configuration
+-- Initialize retained state
|
+-- Return station controller
    |
    +-- Record operation
    |   |
    |   +-- Calibrate reading
    |   +-- Update count
    |   +-- Update total
    |   +-- Update highest
    |   +-- Check acceptable boundaries
    |   +-- Report violation when necessary
    |
    +-- Average operation
    +-- Highest operation
    +-- Violations operation
    +-- Count operation
    +-- Reset operation
```

## 14.3 Complete solution

```javascript
function createStation(
  offset,
  minimum,
  maximum,
  onViolation
) {
  let count = 0;
  let total = 0;
  let highest;
  let violations = 0;

  return function (operation, rawReading) {
    if (operation === "record") {
      const reading = rawReading + offset;

      if (count === 0 || reading > highest) {
        highest = reading;
      }

      count++;
      total += reading;

      if (reading < minimum || reading > maximum) {
        violations++;

        onViolation(reading, count);
      }

      return reading;
    }

    if (operation === "average") {
      if (count === 0) {
        return null;
      }

      return total / count;
    }

    if (operation === "highest") {
      if (count === 0) {
        return null;
      }

      return highest;
    }

    if (operation === "violations") {
      return violations;
    }

    if (operation === "count") {
      return count;
    }

    if (operation === "reset") {
      count = 0;
      total = 0;
      highest = undefined;
      violations = 0;

      return true;
    }

    return null;
  };
}

function reportViolation(reading, count) {
  console.log(
    "Violation at reading",
    count,
    "Value:",
    reading
  );
}

const station = createStation(
  5,
  20,
  80,
  reportViolation
);

console.log(station("record", 25));
console.log(station("record", 50));
console.log(station("record", 80));
console.log(station("record", 10));

console.log("Average:", station("average"));
console.log("Highest:", station("highest"));
console.log("Violations:", station("violations"));
console.log("Count:", station("count"));
```

## 14.4 Output

```javascript
30
55
Violation at reading 3 Value: 85
85
Violation at reading 4 Value: 15
15
Average: 46.25
Highest: 85
Violations: 2
Count: 4
```

## 14.5 Detailed code explanation

### Calibrating the reading

```javascript
const reading = rawReading + offset;
```

The raw reading is supplied during each invocation.

The offset was supplied when creating the station.

For a raw reading of 25:

```javascript
25 + 5 = 30
```

### Initializing and updating the maximum

```javascript
if (count === 0 || reading > highest) {
  highest = reading;
}
```

The first condition detects the first measurement.

The second condition detects a new maximum.

The logical OR operator allows either condition to cause the update.

### Updating cumulative state

```javascript
count++;
total += reading;
```

The count and total persist between separate recording operations.

### Detecting unacceptable readings

```javascript
if (reading < minimum || reading > maximum)
```

A reading is unacceptable when it falls below the minimum or exceeds the maximum.

Values equal to either boundary are accepted.

### Invoking the reporting callback

```javascript
onViolation(reading, count);
```

Passes the calibrated reading and its sequence number to the retained callback.

The station does not need to know how the violation will be reported.

### Calculating the average

```javascript
return total / count;
```

Uses the retained accumulation and count.

There is no need to store every individual measurement.

### Resetting the state

```javascript
count = 0;
total = 0;
highest = undefined;
violations = 0;
```

Restores the recorded state to its initial condition.

The station configuration remains unchanged.

## 14.6 Complete trace table

| **Raw reading** | **Calibrated** | **Count** | **Total** | **Highest** | **Violations** |
|-----------------|----------------|-----------|-----------|-------------|----------------|
| Initial         | â€”              | 0         | 0         | undefined   | 0              |
| 25              | 30             | 1         | 30        | 30          | 0              |
| 50              | 55             | 2         | 85        | 55          | 0              |
| 80              | 85             | 3         | 170       | 85          | 1              |
| 10              | 15             | 4         | 185       | 85          | 2              |

Average:

\\ \frac{185}{4}=46.25 \\

<img src="unit07-assets/media/image1.png" style="width:3.50278in;height:4.50278in" alt="Chart" />

â–  Calibrated reading

â–  Upper boundary

â–  Lower boundary

## 14.7 Creating independent stations

```javascript
const northStation = createStation(
  5,
  20,
  80,
  reportViolation
);

const southStation = createStation(
  -3,
  10,
  60,
  reportViolation
);

northStation("record", 30);

southStation("record", 40);

northStation("record", 50);

console.log(northStation("average"));
console.log(southStation("average"));
```

Output:

```javascript
45
37
```

### Trace table

| **Operation**    | **North count** | **North total** | **South count** | **South total** |
|------------------|-----------------|-----------------|-----------------|-----------------|
| Initial          | 0               | 0               | 0               | 0               |
| North records 30 | 1               | 35              | 0               | 0               |
| South records 40 | 1               | 35              | 1               | 37              |
| North records 50 | 2               | 90              | 1               | 37              |

## 14.8 Interactive monitoring station

Station configuration: offset +5, acceptable range 20â€“80.

Raw measurement

## 25

Calibrated measurement

**30**

Acceptable

Record measurement

Count

**0**

Average

**null**

Highest

**null**

Violations

**0**

Reset station

## 14.9 Why this design matters

Without closures, the station's configuration and recorded state might be stored in globally accessible variables.

Creating multiple independent stations would require additional variables and duplicated logic.

The closure-based implementation provides:

- Independent station instances.

- Retained configuration.

- Controlled state modification.

- Reusable processing logic.

- Configurable reporting callbacks.

- Constant-size summary state, regardless of the number of recorded readings.

The example assumes valid numerical measurements, valid station configuration and compatible reporting callbacks. It is a programming simulation rather than a production monitoring system.

# 15. Common Errors and Debugging

## Error 1 â€” Returning a function result instead of the function

Incorrect:

```javascript
function createReader() {
  const number = 10;

  function read() {
    return number;
  }

  return read();
}

const reader = createReader();

console.log(reader());
```

The factory returns the number 10.

Attempting to invoke that number produces a TypeError.

Correct:

```javascript
return read;
```

## Error 2 â€” Recreating state during every invocation

Incorrect:

```javascript
function createCounter() {
  return function () {
    let count = 0;

    count++;

    return count;
  };
}
```

Every invocation returns 1.

Correct:

```javascript
function createCounter() {
  let count = 0;

  return function () {
    count++;

    return count;
  };
}
```

The variable must belong to the retained outer environment.

## Error 3 â€” Recreating the closure when existing state is needed

```javascript
console.log(createCounter()());
console.log(createCounter()());
console.log(createCounter()());
```

Output:

```javascript
1
1
1
```

Each expression creates a new counter before invoking it.

Correct:

```javascript
const count = createCounter();

console.log(count());
console.log(count());
console.log(count());
```

Output:

```javascript
1
2
3
```

## Error 4 â€” Assuming copied references have independent state

```javascript
const first = createCounter();

const second = first;
```

Both variables reference the same function.

To create independent state:

```javascript
const first = createCounter();

const second = createCounter();
```

## Error 5 â€” Accidentally shadowing retained variables

Incorrect:

```javascript
function createTracker() {
  let total = 0;

  return function (amount) {
    let total = amount;

    return total;
  };
}
```

The inner total shadows the retained outer variable.

Correct:

```javascript
function createTracker() {
  let total = 0;

  return function (amount) {
    total += amount;

    return total;
  };
}
```

## Error 6 â€” Attempting to modify a captured constant

```javascript
function createCounter() {
  const count = 0;

  return () => ++count;
}
```

Invoking the returned function produces a TypeError because count cannot be reassigned.

Correct:

```javascript
let count = 0;
```

## Error 7 â€” Confusing a retained binding with a snapshot

```javascript
function createReader() {
  let number = 10;

  const read = () => number;

  number = 50;

  return read;
}
```

The returned function produces 50, not 10.

To preserve the original primitive value:

```javascript
const original = number;

const read = () => original;
```

## Error 8 â€” Attempting to access private state directly

```javascript
const increment = createCounter();

console.log(count);
```

The retained variable is not directly accessible in the caller's scope.

If reading the state is required, the returned function must expose an appropriate operation.

## Error 9 â€” Incorrect loop variable capture

```javascript
for (var i = 0; i < 3; i++) {
  read = () => i;
}
```

Functions created during the loop can share the same i binding.

Use let in the loop initializer when separate per-iteration bindings are required.

## Error 10 â€” Losing the reference to a stateful function

```javascript
let counter = createCounter();

counter();
counter();

counter = createCounter();

console.log(counter());
```

Output:

```javascript
1
```

The original counter was replaced by a newly created counter.

The new closure has its own initial state.

## Error 11 â€” Using shared external state unintentionally

```javascript
let total = 0;

function createTracker() {
  return amount => {
    total += amount;

    return total;
  };
}
```

Every tracker accesses the same global total.

For independent state:

```javascript
function createTracker() {
  let total = 0;

  return amount => {
    total += amount;

    return total;
  };
}
```

## Error 12 â€” Caching a calculation that depends on changing state

```javascript
let rate = 10;

const calculate = amount => amount * rate;
```

If a cache stores the result for calculate(5) and rate later changes, reusing the cached result may be incorrect.

A cache must account for all information that affects the result.

Alternatively, avoid caching operations whose relevant dependencies change unpredictably.

# 16. Independent Exercises and Solutions

Attempt each exercise before reading its solution.

All answers, explanations and trace tables are provided directly.

## Exercise 1 â€” Beginner: Predicting closure output

### Question

Determine the exact output.

```javascript
function prepare(value) {
  let adjustment = 5;

  const calculate = number =>
    number + value + adjustment;

  adjustment = 10;

  return calculate;
}

const operation = prepare(20);

console.log(operation(5));
console.log(operation(15));
```

### Answer

```javascript
35
45
```

### Explanation

The returned function retains access to value and adjustment.

The retained adjustment is 10 when the returned function executes.

### Trace table

| **Number** | **Retained value** | **Retained adjustment** | **Result** |
|------------|--------------------|-------------------------|------------|
| 5          | 20                 | 10                      | 35         |
| 15         | 20                 | 10                      | 45         |

## Exercise 2 â€” Beginner: Creating a configurable temperature boundary

### Question

Create a function factory that receives a maximum permitted temperature.

The returned function should determine whether a supplied temperature exceeds that boundary.

### Test cases

| **Maximum** | **Temperature** | **Expected** |
|-------------|-----------------|--------------|
| 80          | 75              | false        |
| 80          | 80              | false        |
| 80          | 90              | true         |
| 50          | 60              | true         |

### Solution

```javascript
function createTemperatureRule(maximum) {
  return temperature => temperature > maximum;
}

const industrialRule = createTemperatureRule(80);

const storageRule = createTemperatureRule(50);

console.log(industrialRule(75));
console.log(industrialRule(80));
console.log(industrialRule(90));
console.log(storageRule(60));
```

### Output

```javascript
false
false
true
true
```

### Expression decomposition

```javascript
temperature > maximum
```

Compares the current input against the retained boundary.

The strict greater-than operator is appropriate because the requirement specifies exceeding the boundary, not reaching it.

## Exercise 3 â€” Beginner: Debugging a stateful function

### Question

The following function is intended to return successive odd numbers.

Identify and correct the error.

```javascript
function createOddGenerator() {
  return function () {
    let number = 1;

    const result = number;

    number += 2;

    return result;
  };
}

const next = createOddGenerator();

console.log(next());
console.log(next());
console.log(next());
```

### Original output

```javascript
1
1
1
```

### Corrected solution

```javascript
function createOddGenerator() {
  let number = 1;

  return function () {
    const result = number;

    number += 2;

    return result;
  };
}

const next = createOddGenerator();

console.log(next());
console.log(next());
console.log(next());
```

### Corrected output

```javascript
1
3
5
```

### Trace table

| **Invocation** | **Number before** | **Returned result** | **Number after** |
|----------------|-------------------|---------------------|------------------|
| 1              | 1                 | 1                   | 3                |
| 2              | 3                 | 3                   | 5                |
| 3              | 5                 | 5                   | 7                |

### Explanation

The original variable was recreated during every inner function invocation.

Moving it into the outer function allows the returned function to retain and update the same variable.

## Exercise 4 â€” Intermediate: Generating a repeating shift schedule

### Question

A workplace uses three shifts numbered 1, 2 and 3.

Create a function factory that receives the number of available shifts.

The returned function should generate the next shift number, returning to 1 after the final shift.

### Expected sequence

```javascript
1
2
3
1
2
3
1
```

### Solution

```javascript
function createShiftGenerator(shifts) {
  let nextShift = 1;

  return function () {
    const current = nextShift;

    nextShift++;

    if (nextShift > shifts) {
      nextShift = 1;
    }

    return current;
  };
}

const next = createShiftGenerator(3);

for (let i = 1; i <= 7; i++) {
  console.log(next());
}
```

### Output

```javascript
1
2
3
1
2
3
1
```

### Trace table

| **Invocation** | **Next shift before** | **Return** | **Next shift after** |
|----------------|-----------------------|------------|----------------------|
| 1              | 1                     | 1          | 2                    |
| 2              | 2                     | 2          | 3                    |
| 3              | 3                     | 3          | 1                    |
| 4              | 1                     | 1          | 2                    |
| 5              | 2                     | 2          | 3                    |
| 6              | 3                     | 3          | 1                    |
| 7              | 1                     | 1          | 2                    |

### Alternative expression

The next shift can also be calculated using:

```javascript
nextShift = nextShift % shifts + 1;
```

For three shifts:

```javascript
1 % 3 + 1 = 2

2 % 3 + 1 = 3

3 % 3 + 1 = 1
```

This example assumes a positive integer number of shifts.

## Exercise 5 â€” Intermediate: Calculating a running average

### Question

Create a function factory that returns a function capable of receiving individual numerical measurements.

After each measurement, return the average of all measurements received so far.

### Test sequence

```javascript
10
20
30
-20
```

### Expected averages

```javascript
10
15
20
10
```

### Solution

```javascript
function createAverageTracker() {
  let count = 0;
  let total = 0;

  return function (measurement) {
    count++;

    total += measurement;

    return total / count;
  };
}

const record = createAverageTracker();

console.log(record(10));
console.log(record(20));
console.log(record(30));
console.log(record(-20));
```

### Output

```javascript
10
15
20
10
```

### Trace table

| **Measurement** | **Count** | **Total** | **Average** |
|-----------------|-----------|-----------|-------------|
| 10              | 1         | 10        | 10          |
| 20              | 2         | 30        | 15          |
| 30              | 3         | 60        | 20          |
| -20             | 4         | 40        | 10          |

### Detailed explanation

```javascript
count++;
```

Updates the number of observations.

```javascript
total += measurement;
```

Adds the latest measurement to the retained total.

```javascript
return total / count;
```

Calculates the current average.

The function does not need to retain every individual measurement.

## Exercise 6 â€” Intermediate: Creating an alternating operation

### Question

Create a higher-order function that receives two callbacks.

The returned function must alternate between them on successive invocations.

The first invocation executes the first callback.

The second invocation executes the second callback.

The third invocation executes the first callback again.

### Solution

```javascript
function alternate(first, second) {
  let useFirst = true;

  return function (value) {
    let result;

    if (useFirst) {
      result = first(value);
    } else {
      result = second(value);
    }

    useFirst = !useFirst;

    return result;
  };
}

const addTen = number => number + 10;

const subtractFive = number => number - 5;

const operation = alternate(addTen, subtractFive);

console.log(operation(20));
console.log(operation(20));
console.log(operation(30));
console.log(operation(30));
```

### Output

```javascript
30
15
40
25
```

### Expression decomposition

```javascript
useFirst = !useFirst;
```

Reverses the retained Boolean value.

```javascript
true  becomes false
false becomes true
```

### Trace table

| **Input** | **useFirst before** | **Callback** | **Result** | **useFirst after** |
|-----------|---------------------|--------------|------------|--------------------|
| 20        | true                | addTen       | 30         | false              |
| 20        | false               | subtractFive | 15         | true               |
| 30        | true                | addTen       | 40         | false              |
| 30        | false               | subtractFive | 25         | true               |

### Design reasoning

The closure retains both supplied callbacks and the information required to select the next callback.

## Exercise 7 â€” Advanced: Detecting changes between observations

### Question

A monitoring application receives Boolean observations indicating whether a machine is active.

Create a function that returns:

- "Initial observation" for the first observation.

- "Started" when the state changes from false to true.

- "Stopped" when the state changes from true to false.

- "Unchanged" when the state remains the same.

### Solution

```javascript
function createChangeDetector() {
  let previous;
  let initialized = false;

  return function (current) {
    if (!initialized) {
      previous = current;

      initialized = true;

      return "Initial observation";
    }

    let result;

    if (current === previous) {
      result = "Unchanged";
    } else if (current) {
      result = "Started";
    } else {
      result = "Stopped";
    }

    previous = current;

    return result;
  };
}

const observe = createChangeDetector();

console.log(observe(false));
console.log(observe(false));
console.log(observe(true));
console.log(observe(true));
console.log(observe(false));
```

### Output

```javascript
Initial observation
Unchanged
Started
Unchanged
Stopped
```

### Trace table

| **Current** | **Previous** | **Result**          | **Retained previous** |
|-------------|--------------|---------------------|-----------------------|
| false       | undefined    | Initial observation | false                 |
| false       | false        | Unchanged           | false                 |
| true        | false        | Started             | true                  |
| true        | true         | Unchanged           | true                  |
| false       | true         | Stopped             | false                 |

### Design reasoning

The problem requires comparing observations across separate invocations.

The previous observation must therefore persist.

Updating previous before performing the comparison would incorrectly make every subsequent observation appear unchanged.

## Exercise 8 â€” Advanced: Implementing a numerical deadband

### Question

A measurement display should ignore small changes to prevent unnecessary updates.

Create a function factory that receives a minimum significant difference.

The returned function should:

- Accept the first measurement.

- Retain the last accepted measurement.

- Accept subsequent measurements only when the absolute difference reaches or exceeds the configured boundary.

- Return the currently accepted measurement.

For a boundary of 5, process:

```javascript
100, 103, 106, 104, 99, 97
```

### Solution

```javascript
function createStableReader(boundary) {
  let accepted;
  let initialized = false;

  return function (measurement) {
    if (!initialized) {
      accepted = measurement;

      initialized = true;

      return accepted;
    }

    let difference = measurement - accepted;

    if (difference < 0) {
      difference = -difference;
    }

    if (difference >= boundary) {
      accepted = measurement;
    }

    return accepted;
  };
}

const read = createStableReader(5);

console.log(read(100));
console.log(read(103));
console.log(read(106));
console.log(read(104));
console.log(read(99));
console.log(read(97));
```

### Output

```javascript
100
100
106
106
99
99
```

### Detailed expression decomposition

```javascript
let difference = measurement - accepted;
```

Calculates the difference between the incoming measurement and the last accepted measurement.

```javascript
if (difference < 0) {
  difference = -difference;
}
```

Converts a negative difference into its positive magnitude.

```javascript
if (difference >= boundary)
```

Determines whether the change is significant enough to accept.

### Trace table

| **Incoming** | **Previously accepted** | **Absolute difference** | **Accept?** | **Return** |
|--------------|-------------------------|-------------------------|-------------|------------|
| 100          | undefined               | â€”                       | Yes         | 100        |
| 103          | 100                     | 3                       | No          | 100        |
| 106          | 100                     | 6                       | Yes         | 106        |
| 104          | 106                     | 2                       | No          | 106        |
| 99           | 106                     | 7                       | Yes         | 99         |
| 97           | 99                      | 2                       | No          | 99         |

<img src="unit07-assets/media/image2.png" style="width:3.50278in;height:4.50278in" alt="Chart" />

â–  Incoming measurement

â–  Accepted measurement

### Design reasoning

This is different from simply comparing consecutive incoming measurements.

Rejected measurements do not replace the retained accepted measurement.

The algorithm deliberately compares against the last accepted value.

## Exercise 9 â€” Advanced: Creating an independent failure-streak detector

### Question

A simulated inspection process receives a Boolean result for each inspection.

Create a function factory that receives a failure threshold and an alert callback.

The returned function should:

- Count consecutive failed inspections.

- Reset the count after a successful inspection.

- Execute the alert callback when the failure count first reaches the threshold.

- Avoid repeating the alert during the same failure streak.

- Return the current failure count.

### Solution

```javascript
function createFailureDetector(threshold, alert) {
  let failures = 0;

  return function (passed) {
    if (passed) {
      failures = 0;

      return failures;
    }

    failures++;

    if (failures === threshold) {
      alert(failures);
    }

    return failures;
  };
}

const notify = failures => {
  console.log("Alert:", failures, "consecutive failures");
};

const inspect = createFailureDetector(3, notify);

console.log(inspect(false));
console.log(inspect(false));
console.log(inspect(false));
console.log(inspect(false));
console.log(inspect(true));
console.log(inspect(false));
console.log(inspect(false));
console.log(inspect(false));
```

### Output

```javascript
1
2
Alert: 3 consecutive failures
3
4
0
1
2
Alert: 3 consecutive failures
3
```

### Trace table

| **Inspection** | **Failure count before** | **Failure count after** | **Alert?** |
|----------------|--------------------------|-------------------------|------------|
| Failed         | 0                        | 1                       | No         |
| Failed         | 1                        | 2                       | No         |
| Failed         | 2                        | 3                       | Yes        |
| Failed         | 3                        | 4                       | No         |
| Passed         | 4                        | 0                       | No         |
| Failed         | 0                        | 1                       | No         |
| Failed         | 1                        | 2                       | No         |
| Failed         | 2                        | 3                       | Yes        |

### Why use strict equality?

```javascript
failures === threshold
```

The count increases by exactly one for every failed inspection.

Therefore, equality detects the first arrival at the threshold.

Using:

```javascript
failures >= threshold
```

Would repeatedly invoke the alert during every subsequent failure.

### Design reasoning

This solution combines the streak pattern with retained state and a configurable callback.

It does not require a separate notification flag because the failure count increases predictably by one.

The example assumes a positive integer threshold.

## Exercise 10 â€” Advanced: Designing a configurable numerical sequence engine

### Question

Create a function factory that receives:

- An initial numerical state.

- A transition callback.

- A stopping-condition callback.

The returned function should support three operations:

- "next" â€” calculate and return the next state.

- "read" â€” return the current state.

- "reset" â€” restore the initial state.

The transition callback should receive the current state and the next step number.

The stopping callback should determine whether the current state has reached a terminal condition.

Once the stopping condition is satisfied, further "next" operations should return null without changing the state.

For the first sequence:

```javascript
Initial state = 2

Transition:
Odd-numbered step  -> add 3
Even-numbered step -> multiply by 2

Stopping condition:
State >= 40
```

### Problem decomposition

```javascript
Create sequence engine
|
+-- Retain initial state
+-- Retain transition callback
+-- Retain stopping callback
|
+-- Initialize current state
+-- Initialize step counter
|
+-- Return controller
    |
    +-- Read operation
    |
    +-- Reset operation
    |
    +-- Next operation
        |
        +-- Check stopping condition
        +-- Calculate next step number
        +-- Invoke transition callback
        +-- Update state
        +-- Return new state
```

### Solution

```javascript
function createSequence(
  initial,
  transition,
  shouldStop
) {
  let state = initial;
  let step = 0;

  return function (operation) {
    if (operation === "read") {
      return state;
    }

    if (operation === "reset") {
      state = initial;
      step = 0;

      return state;
    }

    if (operation === "next") {
      if (shouldStop(state)) {
        return null;
      }

      step++;

      state = transition(state, step);

      return state;
    }

    return null;
  };
}

function changeState(state, step) {
  if (step % 2 === 0) {
    return state * 2;
  }

  return state + 3;
}

const reachedLimit = state => state >= 40;

const sequence = createSequence(
  2,
  changeState,
  reachedLimit
);

console.log(sequence("next"));
console.log(sequence("next"));
console.log(sequence("next"));
console.log(sequence("next"));
console.log(sequence("next"));
console.log(sequence("next"));
console.log(sequence("next"));

console.log(sequence("read"));
console.log(sequence("reset"));
console.log(sequence("next"));
```

### Output

```javascript
5
10
13
26
29
58
null
58
2
5
```

### Detailed code explanation

#### Retaining configuration

```javascript
function createSequence(
  initial,
  transition,
  shouldStop
)
```

The returned controller retains access to all three parameters.

The transition callback defines how the state changes.

The stopping callback defines when further transitions are prohibited.

#### Retaining operational state

```javascript
let state = initial;
let step = 0;
```

The state and step counter must survive across invocations.

They are declared in the outer function rather than inside the returned controller.

#### Checking the terminal condition

```javascript
if (shouldStop(state)) {
  return null;
}
```

Checks the current state before performing another transition.

This permits the sequence to reach or exceed the terminal boundary during a successful transition.

Subsequent transitions are rejected.

#### Updating the step

```javascript
step++;
```

The first transition uses step 1.

The second transition uses step 2.

This is important because the transition behaviour depends on whether the step is odd or even.

#### Updating the state

```javascript
state = transition(state, step);
```

For step 4:

```javascript
state = 13
step  = 4
```

The callback evaluates:

```javascript
4 % 2 = 0
```

The step is even.

Therefore:

```javascript
13 * 2 = 26
```

The returned value becomes the new retained state.

#### Resetting the sequence

```javascript
state = initial;
step = 0;
```

Both variables must be reset.

Resetting only the state could cause the next transition to use the wrong step number.

### Complete trace table

| **Operation** | **Step** | **State before** | **Transition** | **State after** | **Return** |
|---------------|----------|------------------|----------------|-----------------|------------|
| Initial       | 0        | â€”                | â€”              | 2               | â€”          |
| next          | 1        | 2                | Add 3          | 5               | 5          |
| next          | 2        | 5                | Multiply by 2  | 10              | 10         |
| next          | 3        | 10               | Add 3          | 13              | 13         |
| next          | 4        | 13               | Multiply by 2  | 26              | 26         |
| next          | 5        | 26               | Add 3          | 29              | 29         |
| next          | 6        | 29               | Multiply by 2  | 58              | 58         |
| next          | 6        | 58               | Rejected       | 58              | null       |
| read          | 6        | 58               | None           | 58              | 58         |
| reset         | 0        | 58               | Restore        | 2               | 2          |
| next          | 1        | 2                | Add 3          | 5               | 5          |

### Interactive sequence engine

Retained state

**2**

Retained step

**0**

Stopping condition: state â‰¥ 40

Active

Next transition: Add 3sequence("next")

Read

Reset

Ready

### Reusing the engine for a different sequence

We can create another sequence without modifying the engine.

```javascript
const countdown = createSequence(
  20,
  state => state - 5,
  state => state <= 0
);

console.log(countdown("next"));
console.log(countdown("next"));
console.log(countdown("next"));
console.log(countdown("next"));
console.log(countdown("next"));
```

Output:

```javascript
15
10
5
0
null
```

### Design reasoning

The engine controls state preservation, step tracking, reset behaviour and termination.

The callbacks define the mathematical transition and stopping rule.

This demonstrates the combined power of closures and higher-order functions.

The algorithm is reusable without requiring objects, arrays or asynchronous operations.

# 17. Summary and Mastery Assessment

## 17.1 Essential programming patterns

### Pattern 1 â€” Returning a closure

```javascript
function outer() {
  const value = 10;

  return () => value;
}
```

### Pattern 2 â€” Retaining configuration

```javascript
function createOperation(factor) {
  return value => value * factor;
}
```

### Pattern 3 â€” Retaining mutable state

```javascript
function createCounter() {
  let count = 0;

  return () => ++count;
}
```

### Pattern 4 â€” Creating independent instances

```javascript
const first = createCounter();

const second = createCounter();
```

### Pattern 5 â€” Sharing a closure reference

```javascript
const first = createCounter();

const second = first;
```

### Pattern 6 â€” Persistent accumulation

```javascript
total += value;
```

The accumulator belongs to the retained outer environment.

### Pattern 7 â€” Retaining callbacks

```javascript
function configure(operation) {
  return value => operation(value);
}
```

### Pattern 8 â€” Retaining previous information

```javascript
let previous;

return function (current) {
  // Compare current and previous.

  previous = current;
};
```

### Pattern 9 â€” Resetting retained state

```javascript
state = initial;
```

### Pattern 10 â€” Creating independent iteration bindings

```javascript
for (let i = 0; i < limit; i++) {
  // Functions created here can capture
  // the current iteration's binding.
}
```

## 17.2 Selecting the appropriate pattern

| **Problem characteristic**               | **Appropriate pattern**       |
|------------------------------------------|-------------------------------|
| Repeatedly use fixed configuration       | Function factory              |
| Preserve a counter across calls          | Stateful closure              |
| Maintain cumulative information          | Persistent accumulator        |
| Track the previous observation           | Retained previous value       |
| Protect internal variables               | Encapsulation                 |
| Create several independent processors    | Independent closure instances |
| Execute an operation only once           | Execute-once wrapper          |
| Restrict invocation count                | Limited invocation wrapper    |
| Avoid repeating an identical calculation | Cache                         |
| Customize a reusable callback            | Callback factory              |
| Restore initial conditions               | Resettable closure            |
| Combine several configured operations    | Function composition          |

## 17.3 Determining where variables should be declared

## 17.4 Ordinary functions versus stateful closures

| **Characteristic**                    | **Ordinary local variable**     | **Retained closure variable**              |
|---------------------------------------|---------------------------------|--------------------------------------------|
| Initialization                        | During each invocation          | During creation of surrounding environment |
| Persistence across operational calls  | No, when not otherwise retained | Yes                                        |
| Independent instances                 | Separate invocations            | Separate factory invocations               |
| Suitable for temporary calculations   | Yes                             | Usually unnecessary                        |
| Suitable for persistent counters      | No                              | Yes                                        |
| Suitable for reusable configuration   | Possible through parameters     | Yes                                        |
| Suitable for controlled private state | Limited to current invocation   | Yes                                        |

## 17.5 Essential principles

| **Principle**                                    | **Meaning**                                                    |
|--------------------------------------------------|----------------------------------------------------------------|
| Closures retain lexical environments             | Functions can access surrounding variables                     |
| Creation location matters                        | Invocation location does not redefine lexical scope            |
| Outer parameters can be retained                 | Configuration can be supplied in advance                       |
| Closures access bindings                         | Later changes can be observed                                  |
| Separate bindings preserve primitive snapshots   | Reassigning the original variable does not change the snapshot |
| State can persist                                | Variables need not be recreated during every operational call  |
| Factory calls create independent environments    | Separate instances can maintain separate state                 |
| Copying a function reference shares the function | It does not create a new environment                           |
| Closures can retain callbacks                    | Behaviour can be configured dynamically                        |
| Closures do not require mutation                 | Fixed configuration is also useful                             |
| Closures support encapsulation                   | Internal state can be modified through controlled operations   |
| Reachability affects lifetime                    | Retained environments can remain available                     |
| Closures are not inherently memory leaks         | Memory problems depend on unwanted retention                   |

## 17.6 Mastery checklist

Check each skill when you can demonstrate it independently without copying a solution.

### Unit 07 mastery assessment

## 0/27

- [ ] Define a closure

- [ ] Explain lexical environments

- [ ] Distinguish lexical scope from closure behaviour

- [ ] Explain why returned functions can access outer variables

- [ ] Return a function instead of its result

- [ ] Retain outer function parameters

- [ ] Distinguish retained bindings from primitive snapshots

- [ ] Trace changing captured variables

- [ ] Preserve state across separate invocations

- [ ] Create persistent counters

- [ ] Create persistent accumulators

- [ ] Track previous observations

- [ ] Create independent closure instances

- [ ] Distinguish independent instances from copied references

- [ ] Create function factories

- [ ] Configure functions using retained parameters

- [ ] Implement private state

- [ ] Implement resettable state

- [ ] Retain and invoke callbacks

- [ ] Combine closures with higher-order functions

- [ ] Explain var loop closure behaviour

- [ ] Explain let per-iteration bindings

- [ ] Explain closure lifetime and reachability

- [ ] Implement a limited-use function

- [ ] Implement a simple result cache

- [ ] Debug closure-related errors

- [ ] Design a closure-based solution independently

0% self-assessed mastery

Reset assessment

## Module progress

### JavaScript Functions

**87.5%**

7 of 8 core teaching units covered

01\. Function Fundamentals

02\. Return Values and Function Outputs

03\. Scope and Variable Lifetime

04\. Function Interaction and Execution

05\. Function Expressions and Arrow Functions

06\. Higher-Order Functions and Callbacks

07\. Closures

Current unit

08\. Function Problem-Solving, Testing and Debugging

## Navigation

[Previous: Unit 06 â€” Higher-Order Functions and Callbacks](06-higher-order-functions-and-callbacks.md)

**Current:** Unit 07 â€” Closures

[Next: Unit 08 â€” Function Problem-Solving, Testing and Debugging](08-function-problem-solving-testing-and-debugging.md)

[Back to Table of Contents](#table-of-contents)

## Teaching methodology applied

This unit contains:

- 17 structured teaching sections.

- 24 progressively developed worked examples.

- 10 independent exercises with complete, directly visible solutions.

- 12 common errors and debugging explanations.

- Detailed expression decomposition.

- Trace tables and visual explanations.

- Interactive simulations.

- 27 mastery assessment criteria.

Previously learned counting, accumulation, maximum finding, callbacks and streak patterns have been deliberately revisited to demonstrate how closures preserve their state across separate function invocations.

New logical challenges include alternating callbacks, snapshot preservation, repeating schedules, change detection, numerical deadbands, caching, independent monitoring stations and configurable sequence engines.

Most examples assume valid input types and compatible callbacks unless validation is specifically part of the problem. Objects, arrays, DOM operations and asynchronous JavaScript have intentionally been excluded from the teaching code to preserve our progressive learning sequence. Multiple-operation controllers use a single returned function; we will improve their interfaces when we study objects.

**Recommended Markdown filename:** 07-closures.md
