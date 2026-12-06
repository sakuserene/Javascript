# Module 2: JavaScript Functions

## Unit 05: Function Expressions and Arrow Functions

In the previous units, we learned how to declare functions, pass arguments, return values, manage variable scope and coordinate multiple functions.

Until now, we have primarily created functions using function declarations.

```javascript
function calculateArea(width, height) {
  return width * height;
}
```

However, JavaScript functions are also values. They can be assigned to variables, selected conditionally and created using different syntactic forms.

Understanding this characteristic is essential for learning callbacks, higher-order functions, array methods, event handling and asynchronous JavaScript later.

The primary objective of this unit is to understand **functions as values, alternative function syntax and the practical selection of function forms.**

## Learning objectives

By the end of this unit, you should be able to:

- Understand functions as values.

- Create and invoke function expressions.

- Distinguish function references from function invocations.

- Understand anonymous and named function expressions.

- Assign functions to variables.

- Copy and reassign function references.

- Select functions conditionally.

- Understand function expression initialization and hoisting.

- Create arrow functions using different syntactic forms.

- Understand explicit and implicit returns.

- Convert between function declarations, function expressions and arrow functions.

- Combine function expressions with previously learned programming patterns.

- Recognize and debug common function expression errors.

- Select appropriate function syntax independently.

## Table of Contents

1. [Functions as Values](#1-functions-as-values)
2. [Function Expressions](#2-function-expressions)
3. [Function References and Invocations](#3-function-references-and-invocations)
4. [Anonymous and Named Function Expressions](#4-anonymous-and-named-function-expressions)
5. [Assigning and Reassigning Functions](#5-assigning-and-reassigning-functions)
6. [Conditional Function Selection](#6-conditional-function-selection)
7. [Function Expressions and Hoisting](#7-function-expressions-and-hoisting)
8. [Introduction to Arrow Functions](#8-introduction-to-arrow-functions)
9. [Arrow Function Parameters](#9-arrow-function-parameters)
10. [Explicit and Implicit Returns](#10-explicit-and-implicit-returns)
11. [Combining Function Forms With Previous Concepts](#11-combining-function-forms-with-previous-concepts)
12. [Selecting the Appropriate Function Form](#12-selecting-the-appropriate-function-form)
13. [Integrated Problem-Solving](#13-integrated-problem-solving)
14. [Common Errors and Debugging](#14-common-errors-and-debugging)
15. [Independent Exercises and Solutions](#15-independent-exercises-and-solutions)
16. [Summary and Mastery Assessment](#16-summary-and-mastery-assessment)

[Previous: Unit 04 â€” Function Interaction and Execution](04-function-interaction-and-execution.md) | [Next: Unit 06 â€” Higher-Order Functions and Callbacks](06-higher-order-functions-and-callbacks.md)

# 1. Functions as Values

## 1.1 Understanding values

Previously, we assigned different kinds of values to variables.

```javascript
const temperature = 25;
const location = "Nairobi";
const isAvailable = true;
```

| **Variable** | **Stored value** | **Type** |
|--------------|------------------|----------|
| temperature  | 25               | Number   |
| location     | Nairobi          | String   |
| isAvailable  | true             | Boolean  |

JavaScript also allows a variable to hold a function value.

```javascript
const greet = function () {
  console.log("Welcome");
};
```

The variable greet holds a callable function.

We can invoke that function using:

```javascript
greet();
```

Output:

```javascript
Welcome
```

Unlike a number or string, a function value can be invoked to perform an operation.

## 1.2 Functions as first-class values

JavaScript treats functions as first-class values.

This means functions can be:

- Assigned to variables.

- Assigned to other variables.

- Selected according to conditions.

- Passed to other functions.

- Returned from other functions.

We will study the first three capabilities in this unit. Passing and returning functions will be covered in Unit 06.

## 1.3 Creating a function versus executing a function

Consider:

```javascript
const calculate = function () {
  return 50 + 20;
};
```

At this point, JavaScript has created a function and initialized the variable calculate with that function value.

The calculation inside the function has not yet been performed.

```javascript
const result = calculate();
```

Now the function executes and returns 70.

Function creation

**calculate**

Variable

function () {

return 50 + 20;

}

Function invocation

calculate()

50 + 20

# 70

Creating a function and invoking a function are two separate operations.

## Example 1 â€” Beginner: Creating a reusable announcement

### Question

A railway station needs to display the same safety announcement whenever passengers approach a platform.

Create a function value, assign it to a variable and invoke it twice.

### Solution

```javascript
const announceSafety = function () {
  console.log("Stand behind the yellow line.");
};

announceSafety();
announceSafety();
```

Output:

```javascript
Stand behind the yellow line.
Stand behind the yellow line.
```

### Detailed code explanation

```javascript
const announceSafety = function () {
```

- const declares a variable that cannot be reassigned.

- announceSafety is the variable name.

- function () begins a function expression.

- The empty parentheses indicate that no parameters are required.

```javascript
console.log("Stand behind the yellow line.");
```

This statement belongs to the function body. It executes only when the function is invoked.

```javascript
};
```

The closing brace ends the function body. The semicolon terminates the variable declaration statement.

```javascript
announceSafety();
```

The parentheses invoke the function held by announceSafety.

### Trace table

| **Step** | **Operation**             | **Result**                   |
|----------|---------------------------|------------------------------|
| 1        | Create function           | Function value created       |
| 2        | Initialize announceSafety | Function stored in binding   |
| 3        | First invocation          | Announcement displayed       |
| 4        | Second invocation         | Announcement displayed again |

## Example 2 â€” Beginner: Examining function values

### Question

Determine the type of a function value and the type of its returned value.

### Solution

```javascript
const getBuildingHeight = function () {
  return 45;
};

console.log(typeof getBuildingHeight);
console.log(typeof getBuildingHeight());
```

Output:

```javascript
function
number
```

### Expression decomposition

```javascript
typeof getBuildingHeight
```

JavaScript examines the function value itself.

The result is:

```javascript
function
```

However:

```javascript
typeof getBuildingHeight()
```

JavaScript first invokes the function.

The function returns 45.

The expression effectively becomes:

```javascript
typeof 45
```

The result is:

```javascript
number
```

### Important distinction

| **Expression**             | **Represents** |
|----------------------------|----------------|
| getBuildingHeight          | Function value |
| getBuildingHeight()        | Returned value |
| typeof getBuildingHeight   | "function"     |
| typeof getBuildingHeight() | "number"       |

# 2. Function Expressions

## 2.1 What is a function expression?

A function expression is an expression that produces a function value.

General syntax:

```javascript
const functionName = function (parameters) {
  // Function body
};
```

Compare this with a function declaration.

```javascript
function functionName(parameters) {
  // Function body
}
```

Both forms can create callable functions.

## 2.2 Function anatomy

## Example 3 â€” Beginner: Calculating a map's actual distance

### Question

A printed map uses a scale of 1:50,000.

Create a function expression that receives a distance measured in centimetres on the map and returns the actual distance in kilometres.

One kilometre equals 100,000 centimetres.

### Test cases

| **Map distance** | **Scale** | **Actual distance** |
|------------------|-----------|---------------------|
| 4 cm             | 50,000    | 2 km                |
| 7.5 cm           | 50,000    | 3.75 km             |
| 10 cm            | 25,000    | 2.5 km              |

### Problem analysis

The actual distance in centimetres is:

\\ \text{Actual distance}=\text{map distance}\times\text{scale} \\

Convert centimetres into kilometres:

\\ \text{Kilometres}=\frac{\text{actual centimetres}}{100000} \\

### Solution

```javascript
const calculateActualDistance = function (mapDistance, scale) {
  const actualCentimetres = mapDistance * scale;

  return actualCentimetres / 100000;
};

console.log(calculateActualDistance(4, 50000));
console.log(calculateActualDistance(7.5, 50000));
console.log(calculateActualDistance(10, 25000));
```

Output:

```javascript
2
3.75
2.5
```

### Detailed explanation

```javascript
const calculateActualDistance = function (mapDistance, scale)
```

The variable holds a function that requires two inputs.

```javascript
const actualCentimetres = mapDistance * scale;
```

Calculates the corresponding real-world distance before converting units.

```javascript
return actualCentimetres / 100000;
```

Returns the distance in kilometres.

### Trace table

| **Map distance** | **Scale** | **Actual centimetres** | **Returned kilometres** |
|------------------|-----------|------------------------|-------------------------|
| 4                | 50000     | 200000                 | 2                       |
| 7.5              | 50000     | 375000                 | 3.75                    |
| 10               | 25000     | 250000                 | 2.5                     |

### Design reasoning

The scale is a parameter rather than a fixed value because different maps may use different scales.

The function expression therefore remains reusable.

## Example 4 â€” Intermediate: Determining a camera's field of view coverage

### Question

A security camera monitors a rectangular area.

The camera's monitored width increases by 1.5 metres for every metre of distance from its mounting position.

Given a distance and the depth of the monitored area, calculate the coverage area.

Use two function expressions.

### Solution

```javascript
const calculateWidth = function (distance) {
  return distance * 1.5;
};

const calculateCoverage = function (distance, depth) {
  const width = calculateWidth(distance);

  return width * depth;
};

console.log(calculateCoverage(8, 5));
console.log(calculateCoverage(12, 6));
```

Output:

```javascript
60
108
```

### Trace table

| **Distance** | **Calculated width** | **Depth** | **Coverage** |
|--------------|----------------------|-----------|--------------|
| 8            | 12                   | 5         | 60           |
| 12           | 18                   | 6         | 108          |

### Design reasoning

Function expressions cooperate in the same way as function declarations.

Changing how a function is created does not change the basic principles of parameters, returns and synchronous execution learned previously.

The camera model is deliberately simplified for this programming exercise.

# 3. Function References and Invocations

## 3.1 Understanding function references

A function reference allows us to access an existing function value without executing it.

```javascript
function calculateSquare(number) {
  return number * number;
}
```

The expression:

```javascript
calculateSquare
```

Accesses the function value.

The expression:

```javascript
calculateSquare(5)
```

Invokes the function and returns 25.

## 3.2 Assigning a function reference

```javascript
const operation = calculateSquare;
```

The function is not executed.

Instead, operation now holds the same function value.

```javascript
console.log(operation(5));
```

Output:

```javascript
25
```

Two variable bindings refer to the same function value. The function body is not duplicated.

## Example 5 â€” Beginner: Providing an alternative operation name

### Question

A weather monitoring system has a function that converts Celsius into Fahrenheit.

Assign the function to another variable named convertTemperature without invoking it.

Use both names to convert different temperatures.

### Solution

```javascript
const celsiusToFahrenheit = function (celsius) {
  return celsius * 9 / 5 + 32;
};

const convertTemperature = celsiusToFahrenheit;

console.log(celsiusToFahrenheit(0));
console.log(convertTemperature(25));
console.log(celsiusToFahrenheit === convertTemperature);
```

Output:

```javascript
32
77
true
```

### Detailed explanation

```javascript
const convertTemperature = celsiusToFahrenheit;
```

The right-hand side evaluates to the existing function value.

The new variable receives that same value.

```javascript
celsiusToFahrenheit === convertTemperature
```

Checks whether both variables hold the same function value.

They do, so the comparison returns true.

### Trace table

| **Expression**         | **Result**          |
|------------------------|---------------------|
| celsiusToFahrenheit    | Function value      |
| convertTemperature     | Same function value |
| celsiusToFahrenheit(0) | 32                  |
| convertTemperature(25) | 77                  |
| Equality comparison    | true                |

## Example 6 â€” Intermediate: Comparing separately created functions

### Question

Predict the output.

```javascript
const first = function (number) {
  return number * 2;
};

const second = function (number) {
  return number * 2;
};

const third = first;

console.log(first(10) === second(10));
console.log(first === second);
console.log(first === third);
```

### Answer

```javascript
true
false
true
```

### Explanation

```javascript
first(10) === second(10)
```

Compares two returned numbers.

```javascript
20 === 20
```

Result: true.

```javascript
first === second
```

Compares two separately created function values.

Although their bodies contain identical code, they are different functions.

Result: false.

```javascript
first === third
```

Both variables hold the same function value.

Result: true.

### Trace table

| **Comparison**           | **Left operand** | **Right operand** | **Result** |
|--------------------------|------------------|-------------------|------------|
| first(10) === second(10) | 20               | 20                | true       |
| first === second         | Function A       | Function B        | false      |
| first === third          | Function A       | Function A        | true       |

## Example 7 â€” Intermediate: Function reference or calculated result?

### Question

Predict what happens in the following program.

```javascript
const calculatePressure = function (force, area) {
  return force / area;
};

const operation = calculatePressure;
const reading = calculatePressure(200, 10);

console.log(typeof operation);
console.log(typeof reading);
console.log(operation(300, 5));
console.log(reading);
```

### Answer

```javascript
function
number
60
20
```

### Trace table

| **Variable**      | **Assigned expression**    | **Stored value** |
|-------------------|----------------------------|------------------|
| calculatePressure | Function expression        | Function         |
| operation         | calculatePressure          | Function         |
| reading           | calculatePressure(200, 10) | 20               |

### Important principle

Before assigning a function-related expression to a variable, determine whether you need:

- The operation itself for later execution.

- The result produced by executing that operation now.

# 4. Anonymous and Named Function Expressions

## 4.1 Anonymous function expressions

A function expression without an explicit function name is syntactically anonymous.

```javascript
const calculate = function (value) {
  return value * 5;
};
```

There is no name between the function keyword and the parameter list.

The function can still be invoked through the variable calculate.

JavaScript can also infer a function's name from the surrounding assignment. Therefore, an anonymous function expression does not necessarily have an empty inferred name.

## 4.2 Named function expressions

A function expression may include an explicit name.

```javascript
const calculate = function multiplyByFive(value) {
  return value * 5;
};
```

Here:

| **Identifier** | **Responsibility**                     |
|----------------|----------------------------------------|
| calculate      | External variable holding the function |
| multiplyByFive | Explicit internal function name        |
| value          | Parameter                              |

The function is invoked externally using:

```javascript
console.log(calculate(8));
```

Output:

```javascript
40
```

The explicit internal function name is available inside the function itself.

It does not create an ordinary external binding named multiplyByFive.

## Example 8 â€” Beginner: Calculating rainfall volume

### Question

One millimetre of rainfall falling on one square metre of surface produces approximately one litre of water.

Create a named function expression that calculates the theoretical volume of rainfall collected by a roof.

### Solution

```javascript
const estimateRainwater = function calculateVolume(
  roofArea,
  rainfall
) {
  return roofArea * rainfall;
};

console.log(estimateRainwater(120, 15));
```

Output:

```javascript
1800
```

### Explanation

```javascript
const estimateRainwater = function calculateVolume(
```

The external variable is estimateRainwater.

The explicit internal function name is calculateVolume.

Attempting the following outside the function:

```javascript
calculateVolume(120, 15);
```

Produces a ReferenceError, assuming no other accessible binding with that name exists.

## Example 9 â€” Intermediate: Understanding internal function names

### Question

Predict the output.

```javascript
const inspect = function inspectReading() {
  console.log(typeof inspectReading);
};

inspect();

console.log(typeof inspectReading);
```

### Answer

```javascript
function
undefined
```

### Explanation

Inside the function, the internal name inspectReading is accessible.

Outside the function, that name is not accessible.

The typeof operator has special behaviour when applied to an undeclared identifier: it returns "undefined" instead of throwing a ReferenceError.

Directly invoking the unavailable identifier would still produce a ReferenceError.

### Scope comparison

| **Identifier** | **Inside function** | **Outside function** |
|----------------|---------------------|----------------------|
| inspect        | Accessible          | Accessible           |
| inspectReading | Accessible          | Not accessible       |

### When are named function expressions useful?

They can provide descriptive names for debugging and allow a function to refer to itself through its internal name.

Self-invocation will be covered separately when studying recursion.

# 5. Assigning and Reassigning Functions

## 5.1 Using const

```javascript
const operation = function (value) {
  return value + 10;
};
```

The function can be invoked repeatedly.

However, the variable cannot be reassigned to another function.

```javascript
operation = function (value) {
  return value - 10;
};
```

This produces a TypeError.

## 5.2 Using let

A variable declared using let can be reassigned.

```javascript
let operation = function (value) {
  return value + 10;
};

console.log(operation(20));

operation = function (value) {
  return value - 10;
};

console.log(operation(20));
```

Output:

```javascript
30
10
```

The variable initially holds one function and later holds a different function.

## Example 10 â€” Beginner: Changing a text processing operation

### Question

A labeling machine has two operating modes:

- Prefix mode adds "ITEM-" before an identification number.

- Suffix mode adds "-VERIFIED" after an identification number.

Use a reassignable function variable to demonstrate both modes.

### Solution

```javascript
let formatLabel = function (number) {
  return "ITEM-" + number;
};

console.log(formatLabel(205));

formatLabel = function (number) {
  return number + "-VERIFIED";
};

console.log(formatLabel(205));
```

Output:

```javascript
ITEM-205
205-VERIFIED
```

### Trace table

| **Stage**          | **Function held by formatLabel** | **Input** | **Output**   |
|--------------------|----------------------------------|-----------|--------------|
| Initial assignment | Prefix operation                 | 205       | ITEM-205     |
| Reassignment       | Suffix operation                 | 205       | 205-VERIFIED |

### Design reasoning

The function variable represents the currently selected behaviour.

The caller can continue using the same invocation syntax even when the operation changes.

## Example 11 â€” Intermediate: Preserving an original function

### Question

A machine initially converts a measurement by multiplying it by 2.

The machine is later recalibrated to multiply measurements by 3.

Preserve the original operation so that old and new measurements can be compared.

### Solution

```javascript
let convertReading = function (value) {
  return value * 2;
};

const originalConversion = convertReading;

convertReading = function (value) {
  return value * 3;
};

console.log(originalConversion(12));
console.log(convertReading(12));
```

Output:

```javascript
24
36
```

### Detailed explanation

```javascript
const originalConversion = convertReading;
```

Stores the original function value.

```javascript
convertReading = function (value) {
  return value * 3;
};
```

Creates another function and assigns it to convertReading.

It does not modify the original function.

**Before reassignment**

**After reassignment**

### Trace table

| **Stage**           | **convertReading** | **originalConversion** |
|---------------------|--------------------|------------------------|
| Initial declaration | Function A         | Not initialized        |
| Copy reference      | Function A         | Function A             |
| Reassignment        | Function B         | Function A             |
| Invocation with 12  | 36                 | 24                     |

### Important principle

Copying a function reference does not permanently connect two variable bindings.

Reassigning one variable does not automatically reassign the other.

# 6. Conditional Function Selection

## 6.1 Selecting behaviour instead of selecting a result

Previously, we used conditions to select values.

```javascript
let price;

if (isMember) {
  price = 500;
} else {
  price = 800;
}
```

We can also use conditions to select functions.

```javascript
let operation;

if (condition) {
  operation = function (value) {
    return value * 2;
  };
} else {
  operation = function (value) {
    return value * 3;
  };
}

console.log(operation(10));
```

The condition determines which operation will be performed when the function is subsequently invoked.

## Example 12 â€” Beginner: Selecting a distance conversion

### Question

A navigation application allows users to convert kilometres into either metres or centimetres.

Select the appropriate conversion function according to the requested unit.

### Solution

```javascript
const unit = "metres";

let convertDistance;

if (unit === "metres") {
  convertDistance = function (kilometres) {
    return kilometres * 1000;
  };
} else {
  convertDistance = function (kilometres) {
    return kilometres * 100000;
  };
}

console.log(convertDistance(2.5));
```

Output:

```javascript
2500
```

### Trace table

| **Requested unit** | **Selected operation** | **Input** | **Result** |
|--------------------|------------------------|-----------|------------|
| metres             | Multiply by 1000       | 2.5       | 2500       |
| centimetres        | Multiply by 100000     | 2.5       | 250000     |

### Expression decomposition

```javascript
let convertDistance;
```

Declares the variable before the conditional block so that it remains accessible afterward.

```javascript
convertDistance = function (kilometres) {
  return kilometres * 1000;
};
```

Assigns a function value rather than a calculated distance.

```javascript
convertDistance(2.5)
```

Executes whichever operation was selected.

This example assumes that the requested unit is one of the two supported units.

## Example 13 â€” Intermediate: Selecting an image resizing policy

### Question

A simplified image processing application has three resizing modes:

- Thumbnail: reduce the width to 25% of its original size.

- Preview: reduce the width to 50%.

- Full: retain the original width.

Select the appropriate function and apply it to widths of 800, 1200 and 1600 pixels.

### Solution

```javascript
const mode = "preview";

const thumbnail = function (width) {
  return width * 0.25;
};

const preview = function (width) {
  return width * 0.5;
};

const full = function (width) {
  return width;
};

let resize;

if (mode === "thumbnail") {
  resize = thumbnail;
} else if (mode === "preview") {
  resize = preview;
} else {
  resize = full;
}

for (let width = 800; width <= 1600; width += 400) {
  console.log(width, resize(width));
}
```

Output:

```javascript
800 400
1200 600
1600 800
```

### Trace table

| **Iteration** | **Original width** | **Selected function** | **Returned width** |
|---------------|--------------------|-----------------------|--------------------|
| 1             | 800                | preview               | 400                |
| 2             | 1200               | preview               | 600                |
| 3             | 1600               | preview               | 800                |

### Interactive exploration

ThumbnailPreviewFull

Selected operation: preview(width)

800 pixels

**400 pixels**

1200 pixels

**600 pixels**

1600 pixels

**800 pixels**

The selected function changes, but the loop and invocation remain unchanged.

### Design reasoning

The mode is selected once before the loop.

There is no need to repeat the mode-selection condition during every iteration.

This is useful when the same selected behaviour must be applied repeatedly.

## Example 14 â€” Advanced: Selecting a numerical transformation policy

### Question

A mathematical analysis program processes integers from a specified starting number to an ending number.

It supports three operations:

- "square": calculate the square of each number.

- "cube": calculate the cube of each number.

- "absolute": convert negative numbers into positive numbers while leaving nonnegative numbers unchanged.

Calculate the sum of all transformed values.

Return null for an unsupported operation.

### Test cases

| **Start** | **End** | **Operation** | **Expected result** |
|-----------|---------|---------------|---------------------|
| 1         | 3       | square        | 14                  |
| 1         | 3       | cube          | 36                  |
| -3        | 2       | absolute      | 9                   |
| 1         | 5       | unknown       | null                |

### Problem decomposition

```javascript
Calculate transformed total
    |
    +-- Select transformation function
    |
    +-- Reject unsupported operation
    |
    +-- Visit each number
    |
    +-- Apply selected function
    |
    +-- Accumulate transformed result
    |
    +-- Return total
```

### Solution

```javascript
const square = function (number) {
  return number * number;
};

const cube = function (number) {
  return number * number * number;
};

const absolute = function (number) {
  if (number < 0) {
    return -number;
  }

  return number;
};

function calculateTransformedTotal(start, end, mode) {
  let transform;

  if (mode === "square") {
    transform = square;
  } else if (mode === "cube") {
    transform = cube;
  } else if (mode === "absolute") {
    transform = absolute;
  } else {
    return null;
  }

  let total = 0;

  for (let number = start; number <= end; number++) {
    const transformed = transform(number);

    total += transformed;
  }

  return total;
}

console.log(calculateTransformedTotal(1, 3, "square"));
console.log(calculateTransformedTotal(1, 3, "cube"));
console.log(calculateTransformedTotal(-3, 2, "absolute"));
console.log(calculateTransformedTotal(1, 5, "unknown"));
```

Output:

```javascript
14
36
9
null
```

### Detailed code explanation

```javascript
let transform;
```

The variable must be reassignable because different conditions may assign different functions.

```javascript
transform = square;
```

Assigns the square function itself.

It does not calculate a square yet.

```javascript
const transformed = transform(number);
```

Invokes the selected operation using the current loop value.

```javascript
total += transformed;
```

Equivalent to:

```javascript
total = total + transformed;
```

The accumulation logic is independent of the selected transformation.

### Trace table

For calculateTransformedTotal(-3, 2, "absolute"):

| **Number** | **Transformed value** | **Total before** | **Total after** |
|------------|-----------------------|------------------|-----------------|
| -3         | 3                     | 0                | 3               |
| -2         | 2                     | 3                | 5               |
| -1         | 1                     | 5                | 6               |
| 0          | 0                     | 6                | 6               |
| 1          | 1                     | 6                | 7               |
| 2          | 2                     | 7                | 9               |

### Design reasoning

This problem separates two responsibilities:

1.  Selecting how each number should be transformed.

2.  Traversing the range and accumulating results.

The second responsibility does not need to change when a new transformation is introduced.

This is an important foundation for higher-order functions.

# 7. Function Expressions and Hoisting

## 7.1 Function declarations

Ordinary function declarations can generally be invoked before their textual declaration within the relevant scope.

```javascript
console.log(calculate(5));

function calculate(number) {
  return number * 4;
}
```

Output:

```javascript
20
```

The function declaration is initialized during the appropriate declaration-instantiation process.

## 7.2 Function expressions with const

```javascript
console.log(calculate(5));

const calculate = function (number) {
  return number * 4;
};
```

This produces a ReferenceError.

The variable binding exists but has not yet been initialized.

It is in the temporal dead zone.

## 7.3 Function expressions with let

The same initialization restriction applies to let.

```javascript
calculate(5);

let calculate = function (number) {
  return number * 4;
};
```

Result:

```javascript
ReferenceError
```

## 7.4 Function expressions with var

```javascript
calculate(5);

var calculate = function (number) {
  return number * 4;
};
```

Result:

```javascript
TypeError
```

The var binding is initially undefined.

JavaScript attempts to invoke undefined as a function.

## 7.5 Comparing initialization behaviour

Before the declaration statement is evaluated

| Function declaration | Callable function   |
|----------------------|---------------------|
| const expression     | Uninitialized (TDZ) |
| let expression       | Uninitialized (TDZ) |
| var expression       | undefined           |

**After initialization**

All four forms can hold callable functions.

It is misleading to say that function expressions are simply not hoisted.

The variable declaration's behaviour depends on whether it uses let, const or var. The function expression itself is evaluated when execution reaches it.

## Example 15 â€” Intermediate: Debugging initialization order

### Question

Identify why this program fails.

```javascript
const result = calculateDensity(500, 25);

const calculateDensity = function (mass, volume) {
  return mass / volume;
};

console.log(result);
```

### Explanation

The invocation occurs before calculateDensity has been initialized.

The result is a ReferenceError.

### Solution 1 â€” Reorder the statements

```javascript
const calculateDensity = function (mass, volume) {
  return mass / volume;
};

const result = calculateDensity(500, 25);

console.log(result);
```

### Solution 2 â€” Use a function declaration

```javascript
const result = calculateDensity(500, 25);

function calculateDensity(mass, volume) {
  return mass / volume;
}

console.log(result);
```

Both corrected programs display:

```javascript
20
```

## Example 16 â€” Advanced: Dependencies initialized at different times

### Question

Will this program execute successfully?

```javascript
const calculateTotal = function (quantity, price) {
  return calculateSubtotal(quantity, price) + 100;
};

const calculateSubtotal = function (quantity, price) {
  return quantity * price;
};

console.log(calculateTotal(5, 200));
```

### Answer

Yes.

Output:

```javascript
1100
```

### Explanation

When calculateTotal is created, its body does not execute.

The reference to calculateSubtotal inside its body is evaluated only when calculateTotal() is invoked.

By that time, calculateSubtotal has been initialized.

### Trace table

| **Step** | **Operation**                    | **State**          |
|----------|----------------------------------|--------------------|
| 1        | Initialize calculateTotal        | Function available |
| 2        | Initialize calculateSubtotal     | Function available |
| 3        | Invoke calculateTotal(5, 200)    | Body begins        |
| 4        | Invoke calculateSubtotal(5, 200) | Returns 1000       |
| 5        | Add 100                          | Returns 1100       |

However, this arrangement fails:

```javascript
const calculateTotal = function (quantity, price) {
  return calculateSubtotal(quantity, price) + 100;
};

console.log(calculateTotal(5, 200));

const calculateSubtotal = function (quantity, price) {
  return quantity * price;
};
```

The helper is still uninitialized when the main function attempts to invoke it.

### Important principle

Distinguish between:

- When a function is created.

- When its body executes.

- Whether its dependencies are initialized when they are accessed.

# 8. Introduction to Arrow Functions

## 8.1 What is an arrow function?

An arrow function is a function expression that uses the =\> syntax.

Ordinary function expression:

```javascript
const double = function (number) {
  return number * 2;
};
```

Equivalent arrow function for this calculation:

```javascript
const double = (number) => {
  return number * 2;
};
```

A shorter version is:

```javascript
const double = number => number * 2;
```

All three versions return the same result for the intended inputs.

## 8.2 Arrow function anatomy

## Example 17 â€” Beginner: Calculating a bicycle's gear ratio

### Question

A bicycle has a front chainring and a rear sprocket.

Calculate the gear ratio by dividing the number of front teeth by the number of rear teeth.

Write the solution using all three function forms.

### Function declaration

```javascript
function calculateGearRatio(front, rear) {
  return front / rear;
}
```

### Function expression

```javascript
const calculateGearRatio = function (front, rear) {
  return front / rear;
};
```

### Arrow function

```javascript
const calculateGearRatio = (front, rear) => front / rear;
```

Run each version separately.

```javascript
console.log(calculateGearRatio(48, 16));
console.log(calculateGearRatio(42, 21));
```

Output:

```javascript
3
2
```

### Trace table

| **Front teeth** | **Rear teeth** | **Calculation** | **Result** |
|-----------------|----------------|-----------------|------------|
| 48              | 16             | 48 / 16         | 3          |
| 42              | 21             | 42 / 21         | 2          |

### Design reasoning

The operation consists of one straightforward expression.

An expression-bodied arrow function communicates that calculation concisely.

## Example 18 â€” Intermediate: Converting a multi-statement function

### Question

A circular water tank has a radius and height.

Calculate its volume in litres, assuming dimensions are measured in metres.

Use 3.14159 for pi and 1000 litres per cubic metre.

### Ordinary function expression

```javascript
const calculateTankVolume = function (radius, height) {
  const baseArea = 3.14159 * radius * radius;

  const cubicMetres = baseArea * height;

  return cubicMetres * 1000;
};
```

### Arrow function

```javascript
const calculateTankVolume = (radius, height) => {
  const baseArea = 3.14159 * radius * radius;

  const cubicMetres = baseArea * height;

  return cubicMetres * 1000;
};

console.log(calculateTankVolume(2, 3));
```

Approximate output:

```javascript
37699.08
```

### Trace table

| **Operation**       | **Result**  |
|---------------------|-------------|
| Calculate base area | 12.56636 mÂ² |
| Multiply by height  | 37.69908 mÂ³ |
| Convert to litres   | 37699.08 L  |

### Design reasoning

The block-bodied arrow function retains meaningful intermediate variables.

Using an arrow function does not require compressing every operation into one line.

# 9. Arrow Function Parameters

## 9.1 No parameters

When an arrow function has no parameters, empty parentheses are required.

```javascript
const getStatus = () => "Ready";

console.log(getStatus());
```

Output:

```javascript
Ready
```

## 9.2 One parameter

Parentheses are optional for one simple identifier parameter.

```javascript
const square = number => number * number;
```

Also valid:

```javascript
const square = (number) => number * number;
```

## 9.3 Multiple parameters

Parentheses are required.

```javascript
const multiply = (first, second) => first * second;
```

## 9.4 Default parameters

Parentheses are required when using default parameters.

```javascript
const increase = (value, amount = 10) => value + amount;

console.log(increase(50));
console.log(increase(50, 20));
```

Output:

```javascript
60
70
```

### Syntax comparison

| **Parameters**       | **Valid syntax**    |
|----------------------|---------------------|
| None                 | () =\> 10           |
| One                  | x =\> x \* 2        |
| One with parentheses | \(x\) =\> x \* 2    |
| Multiple             | (x, y) =\> x + y    |
| Default parameter    | (x = 10) =\> x \* 2 |

## Example 19 â€” Beginner: Monitoring a countdown

### Question

Create three arrow functions:

- A function returning a fixed countdown starting value of 10.

- A function decreasing a supplied number by 1.

- A function checking whether a supplied number has reached zero.

### Solution

```javascript
const getStartingValue = () => 10;

const decrease = value => value - 1;

const hasFinished = value => value === 0;

let remaining = getStartingValue();

while (!hasFinished(remaining)) {
  console.log(remaining);

  remaining = decrease(remaining);
}

console.log("Finished");
```

Output:

```javascript
10
9
8
7
6
5
4
3
2
1
Finished
```

### Selected trace table

| **Remaining before** | **hasFinished()** | **Loop executes?** | **Remaining after** |
|----------------------|-------------------|--------------------|---------------------|
| 10                   | false             | Yes                | 9                   |
| 9                    | false             | Yes                | 8                   |
| 2                    | false             | Yes                | 1                   |
| 1                    | false             | Yes                | 0                   |
| 0                    | true              | No                 | 0                   |

### Expression decomposition

```javascript
while (!hasFinished(remaining))
```

First, JavaScript invokes hasFinished().

When remaining is 10:

```javascript
10 === 0
```

Returns false.

The logical NOT operator converts it to true, allowing the loop to execute.

## Example 20 â€” Intermediate: Calculating a laboratory dilution

### Question

A laboratory needs to calculate the volume of a concentrated solution required to prepare a diluted solution.

Use the relationship:

\\ C_1V_1=C_2V_2 \\

The stock concentration defaults to 100 units per litre.

Create an arrow function that receives the target concentration, final volume and optional stock concentration.

### Solution

```javascript
const calculateStockVolume = (
  targetConcentration,
  finalVolume,
  stockConcentration = 100
) => targetConcentration * finalVolume / stockConcentration;

console.log(calculateStockVolume(20, 500));
console.log(calculateStockVolume(10, 200, 50));
```

Output:

```javascript
100
40
```

### Trace table

| **Target concentration** | **Final volume** | **Stock concentration** | **Required volume** |
|--------------------------|------------------|-------------------------|---------------------|
| 20                       | 500              | 100                     | 100                 |
| 10                       | 200              | 50                      | 40                  |

### Design reasoning

The default parameter represents the usual stock concentration.

Providing another concentration overrides the default without requiring a separate function.

This is a mathematical programming example, not a laboratory preparation protocol.

# 10. Explicit and Implicit Returns

## 10.1 Explicit return

A block-bodied arrow function uses curly braces.

```javascript
const calculate = number => {
  return number * 5;
};
```

The return keyword explicitly returns a value.

## 10.2 Implicit return

An expression-bodied arrow function automatically returns the result of its expression.

```javascript
const calculate = number => number * 5;
```

There are no function-body curly braces and no return keyword.

## 10.3 Missing return

Consider:

```javascript
const calculate = number => {
  number * 5;
};

console.log(calculate(10));
```

Output:

```javascript
undefined
```

The multiplication executes, but its result is not returned.

### Comparison

| **Function body**                  | **Returned value for 10** |
|------------------------------------|---------------------------|
| number =\> number \* 5             | 50                        |
| number =\> { return number \* 5; } | 50                        |
| number =\> { number \* 5; }        | undefined                 |

## Example 21 â€” Beginner: Calculating a rectangle's diagonal squared

### Question

The square of a rectangle's diagonal equals the sum of the squares of its width and height.

Write both explicit-return and implicit-return arrow functions.

### Solution

```javascript
const diagonalSquaredExplicit = (width, height) => {
  return width * width + height * height;
};

const diagonalSquaredImplicit = (width, height) =>
  width * width + height * height;

console.log(diagonalSquaredExplicit(3, 4));
console.log(diagonalSquaredImplicit(3, 4));
```

Output:

```javascript
25
25
```

### Expression decomposition

```javascript
width * width + height * height
```

For width 3 and height 4:

```javascript
3 Ã— 3 + 4 Ã— 4
= 9 + 16
= 25
```

Multiplication is evaluated before addition.

Both functions return the same result.

## Example 22 â€” Intermediate: Returning a conditional expression

### Question

An elevator can carry a maximum of 800 kilograms.

Return "Overloaded" when the supplied weight exceeds the maximum. Otherwise, return "Safe".

### Block-bodied solution

```javascript
const checkLoad = weight => {
  if (weight > 800) {
    return "Overloaded";
  }

  return "Safe";
};
```

### Expression-bodied solution

```javascript
const checkLoad = weight =>
  weight > 800 ? "Overloaded" : "Safe";
```

Run either version separately.

```javascript
console.log(checkLoad(750));
console.log(checkLoad(800));
console.log(checkLoad(850));
```

Output:

```javascript
Safe
Safe
Overloaded
```

### Understanding the conditional operator

The conditional operator, also called the ternary operator, has this structure:

```javascript
condition ? valueIfTrue : valueIfFalse
```

For this example:

```javascript
weight > 800 ? "Overloaded" : "Safe"
```

First evaluates the comparison.

If it is true, the expression evaluates to "Overloaded".

Otherwise, it evaluates to "Safe".

### Trace table

| **Weight** | **Condition** | **Selected expression** | **Returned value** |
|------------|---------------|-------------------------|--------------------|
| 750        | false         | "Safe"                  | Safe               |
| 800        | false         | "Safe"                  | Safe               |
| 850        | true          | "Overloaded"            | Overloaded         |

### Interactive exploration

Elevator load

# 750 kg

0

800 kg

1200

weight \> 800

false

Returned value

### Safe

### Design reasoning

The conditional operator is appropriate here because the function chooses between two simple values.

Complex decisions are often clearer using if statements and explicit returns.

## Example 23 â€” Intermediate: Returning a multiline expression

### Question

A photographer needs to calculate the remaining storage capacity after recording several photographs.

Each photograph consumes a specified amount of storage.

Create an expression-bodied arrow function with a multiline returned expression.

### Solution

```javascript
const calculateRemainingStorage = (
  capacity,
  photographs,
  sizePerPhoto
) => (
  capacity - photographs * sizePerPhoto
);

console.log(calculateRemainingStorage(5000, 120, 15));
```

Output:

```javascript
3200
```

### Expression decomposition

```javascript
photographs * sizePerPhoto
```

Calculates the total storage consumed.

```javascript
120 Ã— 15 = 1800
```

Then:

```javascript
capacity - photographs * sizePerPhoto
```

Calculates the remaining capacity.

```javascript
5000 - 1800 = 3200
```

The parentheses surrounding the returned expression allow it to be grouped clearly across multiple lines.

They do not create a function body.

## 10.4 Expression versus statement

An expression produces a value.

Examples:

```javascript
number * 2
number > 10
calculateArea(5, 8)
```

A statement performs or controls an operation.

Examples:

```javascript
let total = 0;
if (number > 10) {
  console.log(number);
}
for (let i = 1; i <= 5; i++) {
  console.log(i);
}
```

An expression-bodied arrow function requires an expression.

If the function needs variable declarations, loops or ordinary if statements, use a block body.

# 11. Combining Function Forms With Previous Concepts

The fundamental principles of programming remain unchanged when using arrow functions and function expressions.

We can still combine:

- Parameters and return values.

- Conditional logic.

- Loops and accumulators.

- Searching and counting.

- Function composition.

- Functional decomposition.

## Example 24 â€” Intermediate: Counting usable printing pages

### Question

A booklet printing machine requires pages to be arranged in groups of four.

Given a document's page count, calculate:

1.  Whether the page count is already divisible by four.

2.  How many blank pages must be added.

3.  The final printable page count.

### Test cases

| **Original pages** | **Blank pages** | **Final pages** |
|--------------------|-----------------|-----------------|
| 12                 | 0               | 12              |
| 13                 | 3               | 16              |
| 14                 | 2               | 16              |
| 15                 | 1               | 16              |

### Solution

```javascript
const isPrintable = pages => pages % 4 === 0;

const calculateBlankPages = pages => {
  if (isPrintable(pages)) {
    return 0;
  }

  return 4 - pages % 4;
};

const calculateFinalPages = pages =>
  pages + calculateBlankPages(pages);

for (let pages = 12; pages <= 15; pages++) {
  console.log(
    pages,
    calculateBlankPages(pages),
    calculateFinalPages(pages)
  );
}
```

Output:

```javascript
12 0 12
13 3 16
14 2 16
15 1 16
```

### Detailed expression decomposition

```javascript
pages % 4
```

Determines the number of pages remaining after forming complete groups of four.

For 13 pages:

```javascript
13 % 4 = 1
```

Therefore:

```javascript
4 - pages % 4
```

Becomes:

```javascript
4 - 1 = 3
```

Three blank pages are required.

### Trace table

\| Pages \| Remainder \| Already printable? \| Blank pages \| Final pages \| \|---\|---\|---\|---\|---\|---\| \| 12 \| 0 \| true \| 0 \| 12 \| \| 13 \| 1 \| false \| 3 \| 16 \| \| 14 \| 2 \| false \| 2 \| 16 \| \| 15 \| 3 \| false \| 1 \| 16 \|

### Alternative expression-bodied solution

```javascript
const calculateBlankPages = pages =>
  (4 - pages % 4) % 4;
```

The final remainder operation ensures that an already divisible page count produces zero instead of four.

For 12 pages:

```javascript
(4 - 12 % 4) % 4
= (4 - 0) % 4
= 4 % 4
= 0
```

This demonstrates how mathematical reasoning can simplify conditional logic.

## Example 25 â€” Advanced: Finding the first valid identification number

### Question

A manufacturing system generates three-digit identification numbers.

A valid number must satisfy these conditions:

- Its first and last digits must be different.

- Its middle digit must be even.

- The sum of its first and last digits must equal 10.

Given a starting number between 100 and 999, find the first valid identification number at or after it.

Return -1 if none exists.

### Test cases

| **Starting number** | **Expected result** |
|---------------------|---------------------|
| 100                 | 109                 |
| 110                 | 129                 |
| 500                 | 604                 |
| 982                 | 982                 |
| 990                 | -1                  |

### Problem analysis

We need to extract three digits independently.

For the number 347:

```javascript
First digit  = 3
Middle digit = 4
Last digit   = 7
```

The last digit is obtained using % 10.

The first digit can be obtained by removing the remainder after division by 100.

The middle digit can be obtained by removing the first and last digits.

### Solution

```javascript
const getFirstDigit = number =>
  (number - number % 100) / 100;

const getLastDigit = number => number % 10;

const getMiddleDigit = number =>
  (number % 100 - number % 10) / 10;

const isEven = number => number % 2 === 0;

const isValidIdentification = number => {
  const first = getFirstDigit(number);
  const middle = getMiddleDigit(number);
  const last = getLastDigit(number);

  return first !== last &&
         isEven(middle) &&
         first + last === 10;
};

const findIdentification = start => {
  for (let number = start; number <= 999; number++) {
    if (isValidIdentification(number)) {
      return number;
    }
  }

  return -1;
};

console.log(findIdentification(100));
console.log(findIdentification(110));
console.log(findIdentification(500));
console.log(findIdentification(982));
console.log(findIdentification(990));
```

Output:

```javascript
109
129
604
-1
-1
```

### Test case correction

The initial expected result for starting number 982 is incorrect.

Although its middle digit is even, its first and last digits sum to 11 rather than 10.

The last qualifying number is 981. Therefore, searching from 982 correctly returns -1.

This illustrates why test expectations must also be verified rather than assuming that every disagreement indicates a code error.

### Detailed expression decomposition

```javascript
(number - number % 100) / 100
```

For 347:

```javascript
347 % 100 = 47

347 - 47 = 300

300 / 100 = 3
(number % 100 - number % 10) / 10
```

For 347:

```javascript
347 % 100 = 47

347 % 10 = 7

47 - 7 = 40

40 / 10 = 4
first !== last &&
isEven(middle) &&
first + last === 10
```

For 347:

```javascript
3 !== 7        â†’ true
4 % 2 === 0    â†’ true
3 + 7 === 10   â†’ true
```

Therefore, 347 is valid.

### Selected trace table

| **Number** | **First** | **Middle** | **Last** | **Valid?** |
|------------|-----------|------------|----------|------------|
| 107        | 1         | 0          | 7        | false      |
| 108        | 1         | 0          | 8        | false      |
| 109        | 1         | 0          | 9        | true       |
| 119        | 1         | 1          | 9        | false      |
| 129        | 1         | 2          | 9        | true       |
| 555        | 5         | 5          | 5        | false      |
| 604        | 6         | 0          | 4        | true       |
| 981        | 9         | 8          | 1        | true       |
| 982        | 9         | 8          | 2        | false      |

### Design reasoning

Short mathematical operations are expressed using concise arrow functions.

Validation and searching require multiple operations, so block-bodied arrow functions are more suitable.

# 12. Selecting the Appropriate Function Form

## 12.1 Comparing the three forms

| **Characteristic**                       | **Declaration**           | **Function expression**   | **Arrow function**        |
|------------------------------------------|---------------------------|---------------------------|---------------------------|
| Uses function keyword                    | Yes                       | Yes                       | No                        |
| Produces a callable function             | Yes                       | Yes                       | Yes                       |
| Can be assigned to a variable            | Yes, by reference         | Yes                       | Yes                       |
| Can use parameters                       | Yes                       | Yes                       | Yes                       |
| Can use explicit return                  | Yes                       | Yes                       | Yes                       |
| Supports expression-body implicit return | No                        | No                        | Yes                       |
| Callable before textual declaration      | Generally yes             | Depends on initialization | Depends on initialization |
| Has its own this binding                 | Yes                       | Yes                       | No                        |
| Can be used as a constructor             | Ordinary declarations can | Ordinary expressions can  | No                        |

The differences involving this, constructors and the arguments object will be explained when their prerequisite concepts have been covered.

Arrow functions are not universally interchangeable with ordinary functions.

## 12.2 When to use function declarations

Function declarations are often appropriate for clearly named, standalone operations.

```javascript
function calculateTotalRevenue(units, price) {
  return units * price;
}
```

They are especially useful when organizing larger functions and clearly identifying their responsibilities.

## 12.3 When to use function expressions

Function expressions are useful when function creation is part of an assignment or when a variable must represent a selected operation.

```javascript
let calculate = function (value) {
  return value * 2;
};
```

## 12.4 When to use arrow functions

Arrow functions are useful for concise operations.

```javascript
const isPositive = number => number > 0;
```

They can also contain substantial function bodies.

```javascript
const countMultiples = (limit, divisor) => {
  let count = 0;

  for (let number = 1; number <= limit; number++) {
    if (number % divisor === 0) {
      count++;
    }
  }

  return count;
};
```

The use of arrow syntax does not mean a function must be short.

## 12.5 Avoiding unnecessary compression

Consider:

```javascript
const classify = n => n < 0 ? "Negative" : n === 0 ? "Zero" : "Positive";
```

This is valid JavaScript.

However, the following version may be easier to understand.

```javascript
const classify = number => {
  if (number < 0) {
    return "Negative";
  }

  if (number === 0) {
    return "Zero";
  }

  return "Positive";
};
```

The objective is readable and maintainable code, not the smallest possible number of characters.

# 13. Integrated Problem-Solving

## Example 26 â€” Advanced: Designing a configurable numerical report generator

### Question

A scientific analysis program generates reports from consecutive integer measurements.

The program must support three independent analysis modes.

**Mode 1 â€” Square analysis**

- Accept every measurement.

- Transform each measurement into its square.

**Mode 2 â€” Positive analysis**

- Accept only positive measurements.

- Transform each accepted measurement by multiplying it by 10.

**Mode 3 â€” Odd analysis**

- Accept only odd measurements.

- Transform each accepted measurement into its absolute value.

For the selected mode, calculate:

- The number of accepted measurements.

- The total of transformed measurements.

- The average transformed measurement.

- The highest transformed measurement.

Display the report and return the average.

Return null if the mode is unsupported or no measurements qualify.

### Test cases

| **Range** | **Mode** | **Count** | **Total** | **Average** | **Highest**   |
|-----------|----------|-----------|-----------|-------------|---------------|
| 1 to 4    | square   | 4         | 30        | 7.5         | 16            |
| -2 to 3   | positive | 3         | 60        | 20          | 30            |
| -3 to 3   | odd      | 4         | 8         | 2           | 3             |
| -5 to 0   | positive | 0         | 0         | null        | Not available |

## 13.1 Recognizing the programming patterns

This problem combines conditional function selection with filtering, transformation, counting, accumulation, maximum searching and average calculation.

The important design challenge is that both the acceptance rule and transformation rule can change.

We need two independently selected function variables.

```javascript
Generate numerical report
    |
    +-- Select acceptance function
    |
    +-- Select transformation function
    |
    +-- Traverse measurements
    |       |
    |       +-- Check acceptance
    |       |
    |       +-- Transform accepted measurement
    |       |
    |       +-- Update count
    |       |
    |       +-- Update total
    |       |
    |       +-- Update highest value
    |
    +-- Handle empty result
    |
    +-- Calculate average
    |
    +-- Display report
```

## 13.2 Designing the reusable functions

```javascript
const acceptAll = () => true;

const isPositive = number => number > 0;

const isOdd = number => number % 2 !== 0;

const square = number => number * number;

const multiplyByTen = number => number * 10;

const absolute = number =>
  number < 0 ? -number : number;
```

Each function has one clearly identifiable responsibility.

Notice:

```javascript
const acceptAll = () => true;
```

This function always returns true.

Even if the caller supplies an argument, the function does not need to use it.

## 13.3 Complete solution

```javascript
const acceptAll = () => true;

const isPositive = number => number > 0;

const isOdd = number => number % 2 !== 0;

const square = number => number * number;

const multiplyByTen = number => number * 10;

const absolute = number =>
  number < 0 ? -number : number;

function generateReport(start, end, mode) {
  let accepts;
  let transform;

  if (mode === "square") {
    accepts = acceptAll;
    transform = square;
  } else if (mode === "positive") {
    accepts = isPositive;
    transform = multiplyByTen;
  } else if (mode === "odd") {
    accepts = isOdd;
    transform = absolute;
  } else {
    return null;
  }

  let count = 0;
  let total = 0;
  let highest = null;

  for (let number = start; number <= end; number++) {
    if (!accepts(number)) {
      continue;
    }

    const transformed = transform(number);

    count++;
    total += transformed;

    if (highest === null || transformed > highest) {
      highest = transformed;
    }
  }

  if (count === 0) {
    console.log("No qualifying measurements");

    return null;
  }

  const average = total / count;

  console.log("Count:", count);
  console.log("Total:", total);
  console.log("Average:", average);
  console.log("Highest:", highest);

  return average;
}

generateReport(-3, 3, "odd");
```

Output:

```javascript
Count: 4
Total: 8
Average: 2
Highest: 3
```

## 13.4 Detailed code explanation

### Selecting the acceptance function

```javascript
accepts = isOdd;
```

Assigns the function responsible for deciding whether a measurement qualifies.

### Selecting the transformation function

```javascript
transform = absolute;
```

Assigns the operation that will be applied to qualifying measurements.

### Rejecting measurements

```javascript
if (!accepts(number)) {
  continue;
}
```

For an even number:

```javascript
accepts(2)
```

Returns false.

The logical NOT operator converts it to true.

The continue statement skips the remaining operations in that iteration.

Consequently, rejected measurements do not affect the count, total or highest value.

### Transforming accepted measurements

```javascript
const transformed = transform(number);
```

For odd analysis and number -3:

```javascript
absolute(-3)
```

Returns 3.

### Counting and accumulation

```javascript
count++;
total += transformed;
```

The counter records how many measurements qualify.

The accumulator records their combined transformed value.

### Maximum searching

```javascript
let highest = null;
```

Initially, no qualifying measurement has been encountered.

Using null explicitly represents the absence of a highest value.

```javascript
if (highest === null || transformed > highest)
```

There are two reasons to update the highest value:

- No previous qualifying measurement exists.

- The current transformed value exceeds the previous maximum.

The first condition also allows the first qualifying value to be accepted regardless of its sign.

### Preventing invalid average calculations

```javascript
if (count === 0) {
  return null;
}
```

Without this guard clause, the program could attempt to calculate:

```javascript
0 / 0
```

Which produces NaN.

## 13.5 Complete trace table

For generateReport(-3, 3, "odd"):

| **Number** | **Accepted?** | **Transformed** | **Count** | **Total** | **Highest** |
|------------|---------------|-----------------|-----------|-----------|-------------|
| -3         | true          | 3               | 1         | 3         | 3           |
| -2         | false         | Skipped         | 1         | 3         | 3           |
| -1         | true          | 1               | 2         | 4         | 3           |
| 0          | false         | Skipped         | 2         | 4         | 3           |
| 1          | true          | 1               | 3         | 5         | 3           |
| 2          | false         | Skipped         | 3         | 5         | 3           |
| 3          | true          | 3               | 4         | 8         | 3           |

Final average:

\\ \frac{8}{4}=2 \\

## 13.6 Interactive report generator

SquarePositiveOdd

Starting number: -3

Ending number: 3

Accepted count

# 4

Total

# 8

Average

# 2

Highest

# 3

| Measurement | Accepted? | Transformed |
|-------------|-----------|-------------|
| -3          | true      | 3           |
| -2          | false     | Skipped     |
| -1          | true      | 1           |
| 0           | false     | Skipped     |
| 1           | true      | 1           |
| 2           | false     | Skipped     |
| 3           | true      | 3           |

## 13.7 Why this design is important

Without function selection, the loop might contain separate conditional branches for every analysis mode.

As more modes are introduced, the loop would become increasingly complicated.

In the current implementation, the loop performs the same general operations regardless of the selected mode.

Only the acceptance and transformation functions change.

This prepares us for the next unit, where we will learn how to supply functions directly as arguments to other functions.

# 14. Common Errors and Debugging

## Error 1 â€” Confusing a function with its returned value

Incorrect:

```javascript
const calculate = number => number * 2;

const operation = calculate(10);

console.log(operation(5));
```

The variable operation contains the number 20, not a function.

Attempting to invoke it produces a TypeError.

Correct:

```javascript
const operation = calculate;

console.log(operation(5));
```

Output:

```javascript
10
```

## Error 2 â€” Missing return in a block-bodied arrow function

Incorrect:

```javascript
const calculate = number => {
  number * 3;
};
```

Correct:

```javascript
const calculate = number => {
  return number * 3;
};
```

Or:

```javascript
const calculate = number => number * 3;
```

## Error 3 â€” Using return without a block body

Incorrect:

```javascript
const calculate = number => return number * 3;
```

This produces a SyntaxError.

Correct:

```javascript
const calculate = number => number * 3;
```

## Error 4 â€” Omitting parentheses around multiple parameters

Incorrect:

```javascript
const add = first, second => first + second;
```

Correct:

```javascript
const add = (first, second) => first + second;
```

## Error 5 â€” Omitting empty parentheses

Incorrect:

```javascript
const getValue = => 100;
```

Correct:

```javascript
const getValue = () => 100;
```

## Error 6 â€” Reassigning a const function variable

Incorrect:

```javascript
const operation = number => number + 5;

operation = number => number - 5;
```

This produces a TypeError.

If reassignment is intentional:

```javascript
let operation = number => number + 5;

operation = number => number - 5;
```

## Error 7 â€” Selecting a function by accidentally invoking it

Incorrect:

```javascript
const square = number => number * number;

let transform;

transform = square();
```

Because no argument is supplied, number becomes undefined.

The multiplication produces NaN, which is assigned to transform.

Correct:

```javascript
transform = square;

console.log(transform(5));
```

Output:

```javascript
25
```

## Error 8 â€” Leaving a function variable uninitialized

Incorrect:

```javascript
const mode = "unknown";

let operation;

if (mode === "double") {
  operation = number => number * 2;
}

console.log(operation(10));
```

The variable remains undefined.

Invoking it produces a TypeError.

Correct:

```javascript
if (typeof operation === "function") {
  console.log(operation(10));
} else {
  console.log("Unsupported operation");
}
```

## Error 9 â€” Declaring a selected function inside a block

Incorrect:

```javascript
if (true) {
  const operation = number => number * 2;
}

console.log(operation(5));
```

The variable is block-scoped.

Correct:

```javascript
let operation;

if (true) {
  operation = number => number * 2;
}

console.log(operation(5));
```

## Error 10 â€” Attempting to use an internal function name externally

Incorrect:

```javascript
const calculate = function multiply(number) {
  return number * 2;
};

console.log(multiply(5));
```

Correct:

```javascript
console.log(calculate(5));
```

## Error 11 â€” Invoking a function expression before initialization

Incorrect:

```javascript
console.log(calculate(10));

const calculate = number => number * 2;
```

Correct:

```javascript
const calculate = number => number * 2;

console.log(calculate(10));
```

## Error 12 â€” Placing a line break before the arrow

Incorrect:

```javascript
const calculate = (number)
  => number * 2;
```

A line terminator is not permitted between the arrow function's parameter list and the arrow.

Correct:

```javascript
const calculate = (number) =>
  number * 2;
```

## Error 13 â€” Assuming reassignment changes copied references

```javascript
let operation = number => number + 1;

const saved = operation;

operation = number => number + 10;

console.log(saved(5));
```

Output:

```javascript
6
```

Not 15.

The variable saved still holds the original function value.

# 15. Independent Exercises and Solutions

Attempt each exercise independently before reading its solution.

All answers, code explanations and trace tables are provided directly.

## Exercise 1 â€” Beginner: Predicting function reference behaviour

### Question

Determine the exact output.

```javascript
const calculate = value => value - 3;

const first = calculate;
const second = calculate(10);

console.log(typeof first);
console.log(typeof second);
console.log(first(20));
console.log(second);
console.log(first === calculate);
```

### Answer

```javascript
function
number
17
7
true
```

### Trace table

| **Operation**             | **Result**     |
|---------------------------|----------------|
| Assign calculate to first | Function value |
| Invoke calculate(10)      | 7              |
| Initialize second         | 7              |
| typeof first              | function       |
| typeof second             | number         |
| first(20)                 | 17             |
| first === calculate       | true           |

### Explanation

The variable first receives a function reference.

The variable second receives the result of invoking that function.

The equality comparison is true because first and calculate refer to the same function.

## Exercise 2 â€” Beginner: Calculating wind travel distance

### Question

A wind speed is measured in metres per second.

Calculate the distance travelled in kilometres over a specified number of minutes.

Create:

1.  A function expression that converts minutes into seconds.

2.  An arrow function that calculates the distance in kilometres.

### Test cases

| **Speed** | **Minutes** | **Distance** |
|-----------|-------------|--------------|
| 10 m/s    | 5           | 3 km         |
| 20 m/s    | 2           | 2.4 km       |
| 5 m/s     | 10          | 3 km         |

### Solution

```javascript
const convertToSeconds = function (minutes) {
  return minutes * 60;
};

const calculateDistance = (speed, minutes) =>
  speed * convertToSeconds(minutes) / 1000;

console.log(calculateDistance(10, 5));
console.log(calculateDistance(20, 2));
console.log(calculateDistance(5, 10));
```

Output:

```javascript
3
2.4
3
```

### Expression decomposition

```javascript
speed * convertToSeconds(minutes) / 1000
```

For speed 10 and duration 5:

```javascript
convertToSeconds(5) = 300

10 Ã— 300 = 3000 metres

3000 / 1000 = 3 kilometres
```

### Trace table

| **Speed** | **Minutes** | **Seconds** | **Metres** | **Kilometres** |
|-----------|-------------|-------------|------------|----------------|
| 10        | 5           | 300         | 3000       | 3              |
| 20        | 2           | 120         | 2400       | 2.4            |
| 5         | 10          | 600         | 3000       | 3              |

## Exercise 3 â€” Beginner: Correcting arrow function syntax

### Question

Identify and correct the errors in each independent function.

```javascript
const first = x => {
  x + 10;
};

const second = (x, y) => return x * y;

const third = => 50;

const fourth = (x = 5) => {
  x * 2;
};
```

### Solution

```javascript
const first = x => x + 10;

const second = (x, y) => x * y;

const third = () => 50;

const fourth = (x = 5) => x * 2;

console.log(first(10));
console.log(second(4, 5));
console.log(third());
console.log(fourth());
```

Output:

```javascript
20
20
50
10
```

### Explanation

| **Function** | **Original problem**         | **Correction**      |
|--------------|------------------------------|---------------------|
| first        | Missing explicit return      | Use expression body |
| second       | return outside block body    | Remove return       |
| third        | Missing empty parameter list | Add ()              |
| fourth       | Missing explicit return      | Use expression body |

The original first and fourth functions are syntactically valid but return undefined.

The original second and third contain syntax errors.

## Exercise 4 â€” Intermediate: Tracking reassigned functions

### Question

Predict the exact output.

```javascript
let operation = number => number * 2;

const first = operation;

operation = number => number + 5;

const second = operation;

operation = number => number - 3;

console.log(first(10));
console.log(second(10));
console.log(operation(10));

console.log(first === second);
console.log(second === operation);
```

### Answer

```javascript
20
15
7
false
false
```

### Trace table

| **Stage**           | **operation** | **first**     | **second** |
|---------------------|---------------|---------------|------------|
| Initial assignment  | Multiply by 2 | â€”             | â€”          |
| Assign first        | Multiply by 2 | Multiply by 2 | â€”          |
| First reassignment  | Add 5         | Multiply by 2 | â€”          |
| Assign second       | Add 5         | Multiply by 2 | Add 5      |
| Second reassignment | Subtract 3    | Multiply by 2 | Add 5      |

### Explanation

Each reassignment changes only the binding named operation.

The other variables continue referring to their previously assigned function values.

## Exercise 5 â€” Intermediate: Selecting a rounding operation

### Question

A warehouse packages products in groups of 12.

Create two arrow functions:

- Round a product count down to the nearest complete group of 12.

- Round a product count up to the nearest multiple of 12.

Select the appropriate function using a mode variable.

Assume product counts are nonnegative integers.

### Test cases

| **Quantity** | **Mode** | **Result** |
|--------------|----------|------------|
| 29           | down     | 24         |
| 29           | up       | 36         |
| 36           | up       | 36         |
| 5            | down     | 0          |

### Solution

```javascript
const roundDown = quantity =>
  quantity - quantity % 12;

const roundUp = quantity => {
  const remainder = quantity % 12;

  if (remainder === 0) {
    return quantity;
  }

  return quantity + 12 - remainder;
};

function adjustQuantity(quantity, mode) {
  let operation;

  if (mode === "down") {
    operation = roundDown;
  } else if (mode === "up") {
    operation = roundUp;
  } else {
    return null;
  }

  return operation(quantity);
}

console.log(adjustQuantity(29, "down"));
console.log(adjustQuantity(29, "up"));
console.log(adjustQuantity(36, "up"));
console.log(adjustQuantity(5, "down"));
```

Output:

```javascript
24
36
36
0
```

### Expression decomposition

For rounding down:

```javascript
quantity - quantity % 12
```

For 29:

```javascript
29 % 12 = 5

29 - 5 = 24
```

For rounding up:

```javascript
quantity + 12 - remainder
```

For 29:

```javascript
29 + 12 - 5 = 36
```

The guard clause prevents adding another group when the quantity is already divisible by 12.

### Trace table

| **Quantity** | **Remainder** | **Selected function** | **Result** |
|--------------|---------------|-----------------------|------------|
| 29           | 5             | roundDown             | 24         |
| 29           | 5             | roundUp               | 36         |
| 36           | 0             | roundUp               | 36         |
| 5            | 5             | roundDown             | 0          |

## Exercise 6 â€” Intermediate: Understanding dependency initialization

### Question

Explain why the following program fails and correct it without converting either function into a function declaration.

```javascript
const calculate = value => {
  return adjust(value) * 2;
};

console.log(calculate(10));

const adjust = value => value + 5;
```

### Solution

```javascript
const calculate = value => {
  return adjust(value) * 2;
};

const adjust = value => value + 5;

console.log(calculate(10));
```

Output:

```javascript
30
```

### Explanation

The original program successfully creates the calculate function.

However, its invocation occurs before adjust has been initialized.

The error occurs when execution reaches:

```javascript
adjust(value)
```

Moving the invocation after both initializations solves the problem.

### Trace table

| **Step** | **Operation**        | **Result**         |
|----------|----------------------|--------------------|
| 1        | Initialize calculate | Function available |
| 2        | Initialize adjust    | Function available |
| 3        | Invoke calculate(10) | Body executes      |
| 4        | Invoke adjust(10)    | 15                 |
| 5        | Multiply by 2        | 30                 |

## Exercise 7 â€” Intermediate: Counting digit occurrences

### Question

Create an arrow function that counts how many times a specified digit occurs in a nonnegative integer.

Use a second arrow function to determine whether the number contains that digit at least twice.

Do not convert the number into a string.

### Test cases

| **Number** | **Digit** | **Occurrences** | **At least twice?** |
|------------|-----------|-----------------|---------------------|
| 12232      | 2         | 3               | true                |
| 50605      | 0         | 2               | true                |
| 12345      | 7         | 0               | false               |
| 0          | 0         | 1               | false               |

### Solution

```javascript
const countDigit = (number, target) => {
  if (number === 0) {
    return target === 0 ? 1 : 0;
  }

  let count = 0;

  while (number > 0) {
    const digit = number % 10;

    if (digit === target) {
      count++;
    }

    number = (number - digit) / 10;
  }

  return count;
};

const containsRepeatedDigit = (number, target) =>
  countDigit(number, target) >= 2;

console.log(countDigit(12232, 2));
console.log(containsRepeatedDigit(12232, 2));

console.log(countDigit(50605, 0));
console.log(containsRepeatedDigit(50605, 0));

console.log(countDigit(12345, 7));
console.log(countDigit(0, 0));
```

Output:

```javascript
3
true
2
true
0
1
```

### Trace table

For countDigit(12232, 2):

| **Number before** | **Extracted digit** | **Matches?** | **Count** | **Number after** |
|-------------------|---------------------|--------------|-----------|------------------|
| 12232             | 2                   | true         | 1         | 1223             |
| 1223              | 3                   | false        | 1         | 122              |
| 122               | 2                   | true         | 2         | 12               |
| 12                | 2                   | true         | 3         | 1                |
| 1                 | 1                   | false        | 3         | 0                |

### Expression decomposition

```javascript
number = (number - digit) / 10;
```

Removes the extracted digit.

For 12232:

```javascript
(12232 - 2) / 10
= 12230 / 10
= 1223
```

### Design reasoning

This deliberately revisits the digit-extraction pattern learned previously.

Instead of calculating a digit sum, the helper now performs occurrence counting and supports a Boolean predicate.

## Exercise 8 â€” Advanced: Selecting a production inspection rule

### Question

A factory assigns consecutive identification numbers to manufactured products.

It has three inspection policies:

- "routine": inspect every fifth product.

- "strict": inspect products divisible by either 3 or 5.

- "special": inspect products divisible by 3 but not by 5.

Given the number of products manufactured, count how many require inspection.

Select the inspection function before beginning the loop.

### Test cases

| **Products** | **Policy** | **Expected count** |
|--------------|------------|--------------------|
| 15           | routine    | 3                  |
| 15           | strict     | 7                  |
| 15           | special    | 4                  |
| 2            | strict     | 0                  |

### Solution

```javascript
const routineInspection = number =>
  number % 5 === 0;

const strictInspection = number =>
  number % 3 === 0 || number % 5 === 0;

const specialInspection = number =>
  number % 3 === 0 && number % 5 !== 0;

function countInspections(products, policy) {
  let requiresInspection;

  if (policy === "routine") {
    requiresInspection = routineInspection;
  } else if (policy === "strict") {
    requiresInspection = strictInspection;
  } else if (policy === "special") {
    requiresInspection = specialInspection;
  } else {
    return null;
  }

  let count = 0;

  for (let number = 1; number <= products; number++) {
    if (requiresInspection(number)) {
      count++;
    }
  }

  return count;
}

console.log(countInspections(15, "routine"));
console.log(countInspections(15, "strict"));
console.log(countInspections(15, "special"));
console.log(countInspections(2, "strict"));
```

Output:

```javascript
3
7
4
0
```

### Selected trace table

| **Product** | **Routine** | **Strict** | **Special** |
|-------------|-------------|------------|-------------|
| 3           | false       | true       | true        |
| 5           | true        | true       | false       |
| 6           | false       | true       | true        |
| 9           | false       | true       | true        |
| 10          | true        | true       | false       |
| 12          | false       | true       | true        |
| 15          | true        | true       | false       |

### Detailed explanation

```javascript
number % 3 === 0 || number % 5 === 0
```

Accepts numbers satisfying at least one condition.

Number 15 satisfies both conditions, but the Boolean expression still produces one true result.

Therefore, it is counted only once.

```javascript
number % 3 === 0 && number % 5 !== 0
```

Accepts multiples of 3 while excluding multiples of 5.

### Design reasoning

The loop performs counting independently of the selected inspection policy.

The function variable allows the rule to change without rewriting the traversal logic.

## Exercise 9 â€” Advanced: Finding the best machine configuration

### Question

A machine operates at integer speeds between 1 and a specified maximum.

Two operating models are available.

Model A:

```javascript
Useful output = 12 Ã— speed - speedÂ²
```

Model B:

```javascript
Useful output = 20 Ã— speed - 2 Ã— speedÂ²
```

Create separate arrow functions representing the two models.

Select the requested model and find the speed that produces the highest output.

If several speeds produce the same highest output, return the smallest speed.

Return -1 for an unsupported model or a maximum speed below 1.

### Test cases

| **Maximum speed** | **Model** | **Expected speed** |
|-------------------|-----------|--------------------|
| 10                | A         | 6                  |
| 10                | B         | 5                  |
| 4                 | A         | 4                  |
| 3                 | B         | 3                  |
| 0                 | A         | -1                 |

### Solution

```javascript
const modelA = speed =>
  12 * speed - speed * speed;

const modelB = speed =>
  20 * speed - 2 * speed * speed;

function findBestSpeed(maximumSpeed, model) {
  if (maximumSpeed < 1) {
    return -1;
  }

  let calculateOutput;

  if (model === "A") {
    calculateOutput = modelA;
  } else if (model === "B") {
    calculateOutput = modelB;
  } else {
    return -1;
  }

  let bestSpeed = 1;
  let highestOutput = calculateOutput(1);

  for (let speed = 2; speed <= maximumSpeed; speed++) {
    const output = calculateOutput(speed);

    if (output > highestOutput) {
      highestOutput = output;
      bestSpeed = speed;
    }
  }

  return bestSpeed;
}

console.log(findBestSpeed(10, "A"));
console.log(findBestSpeed(10, "B"));
console.log(findBestSpeed(4, "A"));
console.log(findBestSpeed(3, "B"));
console.log(findBestSpeed(0, "A"));
```

Output:

```javascript
6
5
4
3
-1
```

### Trace table

For Model A with maximum speed 10:

| **Speed** | **Output** | **Highest output** | **Best speed** |
|-----------|------------|--------------------|----------------|
| 1         | 11         | 11                 | 1              |
| 2         | 20         | 20                 | 2              |
| 3         | 27         | 27                 | 3              |
| 4         | 32         | 32                 | 4              |
| 5         | 35         | 35                 | 5              |
| 6         | 36         | 36                 | 6              |
| 7         | 35         | 36                 | 6              |
| 8         | 32         | 36                 | 6              |
| 9         | 27         | 36                 | 6              |
| 10        | 20         | 36                 | 6              |

### Visual comparison

<img src="unit05-assets/media/image1.png" style="width:3.50278in;height:4.50278in" alt="Chart" />

â–  Model A

â–  Model B

### Detailed design reasoning

```javascript
let highestOutput = calculateOutput(1);
```

Initializes the maximum using the first valid candidate.

This is more reliable than assuming the maximum must be greater than zero.

```javascript
for (let speed = 2; speed <= maximumSpeed; speed++)
```

Starts from 2 because speed 1 has already been evaluated.

```javascript
if (output > highestOutput)
```

Uses strict greater-than comparison.

If another speed produces an equal output, the earlier and smaller speed remains selected.

This problem combines conditional function selection with mathematical optimization through exhaustive searching.

## Exercise 10 â€” Advanced: Designing a configurable sequence generator

### Question

A numerical program generates sequences using one of three transformation rules.

- "double": multiply the current value by 2.

- "linear": add 7 to the current value.

- "mixed": divide even values by 2 and transform odd values using number \* 2 + 1.

Given an initial nonnegative integer and a number of transformations:

1.  Select the appropriate transformation function.

2.  Display the initial value.

3.  Repeatedly apply the selected transformation.

4.  Display every generated value.

5.  Return the sum of the initial value and all generated values.

Return null for an unsupported mode or a negative transformation count.

### Test cases

| **Initial value** | **Transformations** | **Mode** | **Sequence**    | **Sum** |
|-------------------|---------------------|----------|-----------------|---------|
| 2                 | 3                   | double   | 2, 4, 8, 16     | 30      |
| 5                 | 3                   | linear   | 5, 12, 19, 26   | 62      |
| 6                 | 4                   | mixed    | 6, 3, 7, 15, 31 | 62      |
| 10                | 0                   | double   | 10              | 10      |

### Problem decomposition

```javascript
Generate sequence
    |
    +-- Validate transformation count
    |
    +-- Select transformation
    |
    +-- Initialize current value
    |
    +-- Initialize total
    |
    +-- Repeat requested number of times
    |       |
    |       +-- Calculate next value
    |       |
    |       +-- Accumulate value
    |       |
    |       +-- Display value
    |
    +-- Return total
```

### Solution

```javascript
const double = number => number * 2;

const linear = number => number + 7;

const mixed = number =>
  number % 2 === 0
    ? number / 2
    : number * 2 + 1;

function generateSequence(initial, steps, mode) {
  if (steps < 0) {
    return null;
  }

  let transform;

  if (mode === "double") {
    transform = double;
  } else if (mode === "linear") {
    transform = linear;
  } else if (mode === "mixed") {
    transform = mixed;
  } else {
    return null;
  }

  let current = initial;
  let total = initial;

  console.log(current);

  for (let step = 1; step <= steps; step++) {
    current = transform(current);

    total += current;

    console.log(current);
  }

  return total;
}

console.log("Total:", generateSequence(6, 4, "mixed"));
```

Output:

```javascript
6
3
7
15
31
Total: 62
```

### Detailed expression decomposition

```javascript
const mixed = number =>
  number % 2 === 0
    ? number / 2
    : number * 2 + 1;
```

First, the function determines whether the supplied number is even.

For 6:

```javascript
6 % 2 === 0 â†’ true

6 / 2 = 3
```

For 3:

```javascript
3 % 2 === 0 â†’ false

3 Ã— 2 + 1 = 7
```

### Why initialize total with initial?

```javascript
let total = initial;
```

The requirements state that the sum must include the initial value.

If total started at zero, the initial value would be omitted unless added separately.

### Why assign the returned value back to current?

```javascript
current = transform(current);
```

Each transformation must use the result of the preceding transformation.

For the mixed sequence:

```javascript
6 â†’ 3 â†’ 7 â†’ 15 â†’ 31
```

If the returned value were ignored, current would remain unchanged.

### Trace table

| **Step** | **Current before** | **Transformation**   | **Current after** | **Total** |
|----------|--------------------|----------------------|-------------------|-----------|
| Initial  | â€”                  | â€”                    | 6                 | 6         |
| 1        | 6                  | Divide by 2          | 3                 | 9         |
| 2        | 3                  | Multiply by 2, add 1 | 7                 | 16        |
| 3        | 7                  | Multiply by 2, add 1 | 15                | 31        |
| 4        | 15                 | Multiply by 2, add 1 | 31                | 62        |

### Concepts combined

This exercise integrates function values, arrow functions, conditional expressions, function selection, repeated state transformation, accumulation, loop boundaries and return-value handling.

# 16. Summary and Mastery Assessment

## 16.1 Essential function forms

### Pattern 1 â€” Function declaration

```javascript
function calculate(value) {
  return value * 2;
}
```

### Pattern 2 â€” Anonymous function expression

```javascript
const calculate = function (value) {
  return value * 2;
};
```

### Pattern 3 â€” Named function expression

```javascript
const calculate = function doubleValue(value) {
  return value * 2;
};
```

### Pattern 4 â€” Block-bodied arrow function

```javascript
const calculate = value => {
  return value * 2;
};
```

### Pattern 5 â€” Expression-bodied arrow function

```javascript
const calculate = value => value * 2;
```

### Pattern 6 â€” Copying a function reference

```javascript
const operation = calculate;
```

### Pattern 7 â€” Capturing a returned value

```javascript
const result = calculate(10);
```

### Pattern 8 â€” Reassigning a function

```javascript
let operation = value => value + 5;

operation = value => value - 5;
```

### Pattern 9 â€” Selecting a function conditionally

```javascript
let operation;

if (condition) {
  operation = first;
} else {
  operation = second;
}

const result = operation(value);
```

### Pattern 10 â€” Repeatedly applying a selected function

```javascript
for (let i = 1; i <= limit; i++) {
  const result = operation(i);

  console.log(result);
}
```

## 16.2 Selecting the appropriate pattern

| **Problem characteristic**                           | **Appropriate pattern**        |
|------------------------------------------------------|--------------------------------|
| Standalone named operation                           | Function declaration           |
| Function created during assignment                   | Function expression            |
| Simple returned expression                           | Expression-bodied arrow        |
| Multiple statements required                         | Block-bodied function          |
| Operation needed for later execution                 | Function reference             |
| Calculated result needed immediately                 | Function invocation            |
| Operation changes during execution                   | Reassignable function variable |
| Different behaviours share the same processing logic | Conditional function selection |
| Same selected operation must repeat                  | Loop with selected function    |
| Several responsibilities must cooperate              | Functional decomposition       |

## 16.3 Function selection decision process

This is a readability guideline, not a mandatory JavaScript rule. Ordinary functions may be required when arrow functions lack the necessary behaviour.

## 16.4 Essential principles

| **Principle**                          | **Meaning**                                             |
|----------------------------------------|---------------------------------------------------------|
| Functions are values                   | They can be stored and selected                         |
| Creation differs from invocation       | Creating a function does not execute its body           |
| References differ from results         | calculate differs from calculate()                      |
| Function identity matters              | Identical bodies do not imply identical function values |
| Copying preserves the function value   | It does not create a new function                       |
| Reassignment changes a binding         | Other copied references remain unchanged                |
| const prevents reassignment            | It does not prevent function invocation                 |
| Initialization order matters           | Expressions must be initialized before use              |
| Arrow functions are expressions        | They produce callable function values                   |
| Expression bodies return implicitly    | No explicit return is required                          |
| Block bodies require explicit returns  | Calculations are not automatically returned             |
| Function selection separates behaviour | Processing logic can remain unchanged                   |
| Readability matters                    | Shorter syntax is not always better                     |

## 16.5 Mastery checklist

**Unit 05 mastery assessment**

## 0/25

Check a skill only when you can demonstrate it independently without relying on the worked solutions.

Explain functions as first-class values

Distinguish function creation from invocation

Create anonymous function expressions

Create named function expressions

Explain internal function name scope

Distinguish references from returned values

Copy function references

Compare function identity

Reassign function variables

Explain const and let function bindings

Select functions conditionally

Explain function expression initialization

Distinguish ReferenceError from TypeError in initialization examples

Create arrow functions with no parameters

Create arrow functions with one parameter

Create arrow functions with multiple parameters

Use default parameters in arrow functions

Distinguish explicit and implicit returns

Convert between function forms

Use conditional expressions appropriately

Combine arrow functions with loops

Combine function selection with searching

Combine function selection with accumulation

Debug function expression and arrow function errors

Select appropriate function syntax independently

0% self-assessed mastery

Reset assessment

## Module progress

### JavaScript Functions

# 62.5%

5 of 8 core teaching units covered

01\. Function Fundamentals

02\. Return Values and Function Outputs

03\. Scope and Variable Lifetime

04\. Function Interaction and Execution

05\. Function Expressions and Arrow Functions

Current unit

06\. Higher-Order Functions and Callbacks

07\. Closures

08\. Function Problem-Solving, Testing and Debugging

## Navigation

**Previous:** [Unit 04 â€” Function Interaction and Execution](04-function-interaction-and-execution.md)

**Current:** Unit 05 â€” Function Expressions and Arrow Functions

**Next:** [Unit 06 â€” Higher-Order Functions and Callbacks](06-higher-order-functions-and-callbacks.md)

[Back to Table of Contents](#table-of-contents)

### Teaching methodology applied

This unit contains 26 worked examples and 10 independent exercises with complete, directly visible solutions.

The examples progressively develop function references, function identity, reassignment, conditional function selection, initialization, arrow syntax and configurable programming behaviour.

Previously learned programming patterns have been reused where they reinforce a new concept, rather than simply repeating earlier calculations. Most examples assume valid inputs unless validation is part of the problem.

The conditional operator has been introduced because it is particularly useful with expression-bodied arrow functions. The incorrect initial test expectation in Example 25 has been explicitly identified and corrected.

Arrays, objects, higher-order functions, callbacks, closures and asynchronous programming have intentionally been excluded from the teaching code. The more advanced differences involving this and constructors have been deferred until their appropriate topics.

**Recommended Markdown filename:** 05-function-expressions-and-arrow-functions.md
