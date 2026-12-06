# **Module 2: JavaScript Functions**

## **Unit 03: Scope and Variable Lifetime**

In the previous two units, we learned how functions receive information through parameters, perform operations and communicate results through return values.

We will now learn how JavaScript determines where variables can be accessed, how long they exist, how functions access variables declared elsewhere, and why the placement of variable declarations matters.

Understanding scope is particularly important when designing functions, working with loops, managing changing values and debugging programs.

We will continue using fresh, diverse real-world problems, with beginner, intermediate and advanced examples. The number of examples will depend on the complexity and importance of each concept.

## **Learning objectives**

By the end of this unit, you should be able to:

- Understand scope and variable accessibility.
- Distinguish global, function and block scope.
- Understand variable lifetime.
- Determine where to declare variables.
- Understand the scope of parameters.
- Understand lexical scope and scope chains.
- Access variables from outer scopes.
- Understand variable shadowing.
- Distinguish variable declaration, initialization and assignment.
- Understand the scoping behaviour of `let`, `const` and `var`.
- Understand hoisting and the temporal dead zone.
- Recognize unintended dependencies between functions.
- Prevent accidental modification of external variables.
- Understand variable lifetime across function invocations and loop iterations.
- Design independent and predictable functions.
- Identify and debug scope-related errors.

## **Table of Contents**

1. [Introduction to Scope](#1-introduction-to-scope)
2. [Global Scope](#2-global-scope)
3. [Function Scope](#3-function-scope)
4. [Block Scope](#4-block-scope)
5. [Parameter Scope](#5-parameter-scope)
6. [Lexical Scope and Scope Chains](#6-lexical-scope-and-scope-chains)
7. [Variable Shadowing](#7-variable-shadowing)
8. [Variable Lifetime](#8-variable-lifetime)
9. [Variable Placement in Functions and Loops](#9-variable-placement-in-functions-and-loops)
10. [Understanding let, const and var](#10-understanding-let-const-and-var)
11. [Hoisting and the Temporal Dead Zone](#11-hoisting-and-the-temporal-dead-zone)
12. [External State and Function Independence](#12-external-state-and-function-independence)
13. [Integrated Problem-Solving](#13-integrated-problem-solving)
14. [Common Errors and Debugging](#14-common-errors-and-debugging)
15. [Independent Exercises and Solutions](#15-independent-exercises-and-solutions)
16. [Summary and Mastery Assessment](#16-summary-and-mastery-assessment)

# **1. Introduction to Scope**

## **1.1 Understanding scope**

**Scope is the region of a program in which a particular variable or binding can be accessed by its name.**

Consider:

```javascript
let temperature = 25;

function displayTemperature() {
  let message = "Current temperature";

  console.log(message);
  console.log(temperature);
}

displayTemperature();

console.log(temperature);
```

Output:

```text
Current temperature
25
25
```

However, if we add:

```javascript
console.log(message);
```

JavaScript produces a `ReferenceError`, assuming no other accessible variable named `message` exists.

Why?

Because `message` was declared inside the function, whereas `temperature` was declared in an enclosing scope.

#### **Outer scope**

`temperature = 25`

#### **displayTemperature() scope**

`message = â€œCurrent temperatureâ€`

Can access message

Can access temperature

Outer scope cannot access message

Inner scopes can access accessible outer bindings, but outer scopes cannot directly access bindings declared exclusively inside inner scopes.

## **1.2 Why scope is necessary**

Imagine a large program containing hundreds of functions.

Different functions may need variables named:

```javascript
let total;
let count;
let result;
let status;
```

Without separate scopes, these variables could interfere with one another.

Scope allows us to organize programs into independent regions, reuse variable names, protect temporary calculations and control access to information.

## **1.3 Scope versus variable lifetime**

These concepts are related but different.

| Concept        | Meaning                                              |
| --- | --- |
| Scope          | Where a variable can be accessed                     |
| Lifetime       | How long a particular binding or stored state exists |
| Value          | The information currently associated with a variable |
| Declaration    | Introduces a binding                                 |
| Initialization | Gives a binding its initial value                    |
| Assignment     | Sets or changes the value of an existing binding     |

Consider:

```javascript
function calculateDistance(speed, time) {
  let distance = speed * time;

  return distance;
}
```

The scope of `distance` is the function bodyâ€™s lexical region.

A fresh local binding is created for each invocation. In this example, it is no longer needed after the invocation finishes.

## **Beginner Example 1: Independent calculations**

### **Question**

A surveying company needs two functions:

- One calculates the perimeter of a rectangular plot.
- Another calculates the perimeter of a triangular plot.

Both functions should use a local variable named `perimeter`.

Determine whether the variables interfere with each other.

### **Solution**

```javascript
function calculateRectanglePerimeter(length, width) {
  let perimeter = 2 * (length + width);

  return perimeter;
}

function calculateTrianglePerimeter(a, b, c) {
  let perimeter = a + b + c;

  return perimeter;
}

console.log(calculateRectanglePerimeter(20, 10));
console.log(calculateTrianglePerimeter(8, 10, 12));
```

Output:

```text
60
30
```

### **Detailed explanation**

```javascript
let perimeter = 2 * (length + width);
```

Creates a local variable belonging to the rectangular perimeter function.

```javascript
let perimeter = a + b + c;
```

Creates a different local variable belonging to the triangular perimeter function.

Although both variables have the same name, they are separate bindings.

### **Trace table**

| Function                              | Local perimeter | Returned value |
| ------------------------------------- | --------------- | -------------- |
| calculateRectanglePerimeter(20, 10)   | 60              | 60             |
| calculateTrianglePerimeter(8, 10, 12) | 30              | 30             |

**Design principle:** Variables that are needed exclusively by a function should normally be declared inside that function.

# **2. Global Scope**

## **2.1 Understanding global scope**

Global scope is the outermost scope of a JavaScript execution environment.

Variables declared in global scope can generally be accessed from functions and blocks within that environment, unless another declaration shadows them.

For the following examples, assume JavaScript is running as an ordinary script rather than an ES module.

```javascript
let organisation = "Green Energy";

function displayOrganisation() {
  console.log(organisation);
}

displayOrganisation();

console.log(organisation);
```

Output:

```text
Green Energy
Green Energy
```

The function accesses a variable declared outside itself.

## **2.2 Reading and modifying global variables**

A function can read an accessible global variable.

It can also modify it if the binding permits reassignment.

```javascript
let availableSeats = 50;

function reserveSeat() {
  availableSeats--;
}

reserveSeat();
reserveSeat();

console.log(availableSeats);
```

Output:

```text
48
```

The function does not create its own `availableSeats` variable.

It modifies the existing outer variable.

## **Beginner Example 1: Shared conversion constant**

### **Question**

A laboratory records liquid volumes in litres but reports them in millilitres.

Create a shared conversion constant that can be used by different functions.

### **Solution**

```javascript
const MILLILITRES_PER_LITRE = 1000;

function convertToMillilitres(litres) {
  return litres * MILLILITRES_PER_LITRE;
}

function convertToLitres(millilitres) {
  return millilitres / MILLILITRES_PER_LITRE;
}

console.log(convertToMillilitres(2.5));
console.log(convertToLitres(750));
```

Output:

```text
2500
0.75
```

### **Detailed explanation**

```javascript
const MILLILITRES_PER_LITRE = 1000;
```

Declares a shared constant.

Both functions can access it because their scopes are enclosed by the scope containing the constant.

| Function invocation       | Calculation | Result |
| ------------------------- | ----------- | ------ |
| convertToMillilitres(2.5) | 2.5 \* 1000 | 2500   |
| convertToLitres(750)      | 750 / 1000  | 0.75   |

A shared constant is appropriate here because the conversion factor is fixed and meaningful to both functions.

## **Intermediate Example 2: Managing theatre reservations**

### **Question**

A theatre has 120 available seats.

Write a function that:

- Receives the number of requested seats.
- Rejects non-positive requests.
- Rejects requests exceeding the available seats.
- Reduces the available seats when a reservation succeeds.
- Returns whether the reservation succeeded.

Assume requests contain whole numbers.

### **Solution**

```javascript
let availableSeats = 120;

function reserveSeats(requested) {
  if (requested <= 0) {
    return false;
  }

  if (requested > availableSeats) {
    return false;
  }

  availableSeats -= requested;

  return true;
}

console.log(reserveSeats(35));
console.log(reserveSeats(50));
console.log(reserveSeats(40));
console.log(reserveSeats(10));

console.log(availableSeats);
```

Output:

```text
True
True
False
True
25
```

### **Expression decomposition**

```javascript
availableSeats -= requested;
```

Equivalent to:

```javascript
availableSeats = availableSeats - requested;
```

For the first invocation:

```javascript
availableSeats = 120 - 35;
```

The outer variable becomes 85.

The next invocation starts with 85 rather than 120.

### **Trace table**

| Request | Seats before | Accepted? | Seats after |
| ------- | ------------ | --------- | ----------- |
| 35      | 120          | true      | 85          |
| 50      | 85           | true      | 35          |
| 40      | 35           | false     | 35          |
| 10      | 35           | true      | 25          |

### **Interactive reservation simulation**

Available seats

# **120**

Reserved seats

# **0**

Requested seats

reserveSeats()Reset

No reservation attempted

Notice how each invocation uses the updated external variable.

### **Design reasoning**

External state is appropriate when several operations intentionally work with the same changing information.

However, unnecessary global variables can make functions difficult to test and understand.

We will examine alternatives later in this unit.

# **3. Function Scope**

## **3.1 Understanding local variables**

Variables declared within a function are generally inaccessible from outside that function.

```javascript
function calculateVolume(length, width, height) {
  let volume = length * width * height;

  return volume;
}

let result = calculateVolume(4, 3, 2);

console.log(result);
```

Output:

```text
24
```

However:

```javascript
console.log(volume);
```

Produces a `ReferenceError`.

Returning the value of a local variable does not make the variable itself accessible outside the function.

The value is returned, not the local variable binding.

## **3.2 Independent function scopes**

Consider:

```javascript
function first() {
  let number = 10;

  console.log(number);
}

function second() {
  let number = 50;

  console.log(number);
}

First();
Second();
First();
```

Output:

```text
10
50
10
```

Each function has its own local binding named `number`.

## **Beginner Example 1: Accessing a local calculation**

### **Question**

A printing company charges a fixed amount per printed page.

A programmer writes:

```javascript
function calculatePrintingCost(pages, rate) {
  let cost = pages * rate;
}

calculatePrintingCost(80, 5);

console.log(cost);
```

Explain why this program fails and correct it.

### **Solution**

```javascript
function calculatePrintingCost(pages, rate) {
  let cost = pages * rate;

  return cost;
}

let printingCost = calculatePrintingCost(80, 5);

console.log(printingCost);
```

Output:

```text
400
```

### **Explanation**

The original function calculates the correct value, but `cost` belongs to the functionâ€™s local scope.

The corrected function returns the value, allowing the caller to store it in a separate variable.

## **Intermediate Example 2: Communication between independent functions**

### **Question**

A radio station calculates the duration of a broadcast and then determines the remaining airtime.

A programmer writes:

```javascript
function calculateBroadcastDuration() {
  let duration = 45 + 20;
}

function calculateRemainingTime() {
  return 120 - duration;
}

calculateBroadcastDuration();

console.log(calculateRemainingTime());
```

Why does the second function fail?

### **Problem analysis**

The programmer assumes that executing the first function makes its local variables accessible to the second function.

However, calling a function does not transfer its local bindings into another function.

### **Corrected solution**

```javascript
function calculateBroadcastDuration(music, discussion) {
  let duration = music + discussion;

  return duration;
}

function calculateRemainingTime(totalTime, usedTime) {
  return totalTime - usedTime;
}

let broadcastDuration = calculateBroadcastDuration(45, 20);

let remainingTime = calculateRemainingTime(
  120,
  broadcastDuration
);

console.log(remainingTime);
```

Output:

```text
55
```

### **Trace table**

| Step | Operation                                  | Result |
| --- | --- | --- |
| 1    | calculateBroadcastDuration(45, 20)         | 65     |
| 2    | Assign returned value to broadcastDuration | 65     |
| 3    | calculateRemainingTime(120, 65)            | 55     |
| 4    | Assign returned value to remainingTime     | 55     |

**Design principle:** Functions should normally exchange calculated information through parameters, arguments and return values rather than attempting to access one anotherâ€™s local variables.

# **4. Block Scope**

## **4.1 Understanding blocks**

A block is a group of statements enclosed in curly braces.

```javascript
{
  let number = 10;

  console.log(number);
}
```

Variables declared using `let` and `const` inside a block belong to that blockâ€™s scope.

```javascript
{
  let number = 10;
}

console.log(number);
```

Produces a `ReferenceError`.

Blocks commonly appear in:

```javascript
if (condition) {
  // Block
}
```

```javascript
for (let i = 0; i < 5; i++) {
  // Block
}
```

```javascript
while (condition) {
  // Block
}
```

## **4.2 Nested blocks**

```javascript
function demonstrate() {
  let outer = 10;

  if (outer > 5) {
    let inner = 20;

    console.log(outer);
    console.log(inner);
  }

  console.log(outer);
}

Demonstrate();
```

Output:

```text
10
20
10
```

The inner block can access `outer`.

The surrounding function body cannot directly access `inner`.

#### **Function body scope**

`outer = 10`

#### **if block scope**

`inner = 20`

Outer is accessible

Inner is accessible

Inner is not accessible here

## **Beginner Example 1: Calculating a courier surcharge**

### **Question**

A courier company charges an additional 150 units when a package requires express delivery.

The following function fails:

```javascript
function calculateDeliveryFee(express) {
  if (express === true) {
    let surcharge = 150;
  } else {
    let surcharge = 0;
  }

  return 300 + surcharge;
}
```

Explain and correct the problem.

### **Problem analysis**

The function declares two separate variables named `surcharge`.

Each variable belongs to a different conditional block.

Neither is accessible at the final return statement.

### **Solution**

```javascript
function calculateDeliveryFee(express) {
  let surcharge = 0;

  if (express === true) {
    Surcharge = 150;
  }

  return 300 + surcharge;
}

console.log(calculateDeliveryFee(true));
console.log(calculateDeliveryFee(false));
```

Output:

```text
450
300
```

### **Detailed explanation**

```javascript
let surcharge = 0;
```

The variable is declared in the function body because it is required both inside and after the conditional block.

```javascript
Surcharge = 150;
```

This modifies the existing variable.

It does not declare a new variable.

### **Trace table**

| Express | Initial surcharge | Updated surcharge | Returned fee |
| ------- | ----------------- | ----------------- | ------------ |
| true    | 0                 | 150               | 450          |
| false   | 0                 | 0                 | 300          |

### **Alternative implementation**

Using conditional returns:

```javascript
function calculateDeliveryFee(express) {
  if (express === true) {
    return 450;
  }

  return 300;
}
```

This deliberately revisits conditional returns from Unit 02 to demonstrate how they can eliminate unnecessary shared variables.

## **Intermediate Example 2: Processing a scientific measurement**

### **Question**

A scientific instrument produces a measurement that must be corrected when calibration is enabled.

The correction is calculated using:

```text
Correction = measured value Ã— calibration percentage / 100
```

Write a function that returns the corrected measurement.

The correction variable should only exist when calibration is enabled.

### **Solution**

```javascript
function correctMeasurement(
  measuredValue,
  calibrationPercentage,
  calibrationEnabled
) {
  let finalValue = measuredValue;

  if (calibrationEnabled === true) {
    let correction =
      measuredValue * calibrationPercentage / 100;

    finalValue += correction;
  }

  return finalValue;
}

console.log(correctMeasurement(200, 5, true));
console.log(correctMeasurement(200, 5, false));
```

Output:

```text
210
200
```

### **Why declare the variables in different places?**

```javascript
let finalValue = measuredValue;
```

This variable is needed throughout the function and at the return statement.

```javascript
let correction =
  measuredValue * calibrationPercentage / 100;
```

This variable is only needed during calibration.

Therefore, it can be declared inside the conditional block.

### **Trace table**

| Operation          | Calibration enabled | Calibration disabled |
| ------------------ | ------------------- | -------------------- |
| Initial finalValue | 200                 | 200                  |
| correction         | 10                  | Not created          |
| Updated finalValue | 210                 | 200                  |
| Returned value     | 210                 | 200                  |

## **4.3 Choosing the appropriate scope**

| Variable requirement                      | Declaration location        |
| ----------------------------------------- | --------------------------- |
| Needed throughout a function              | Function body               |
| Needed only inside a conditional          | Conditional block           |
| Needed only during one loop iteration     | Loop body                   |
| Needed across loop iterations             | Outside the loop            |
| Intentionally shared by several functions | Appropriate enclosing scope |

The general principle is to declare a variable in the smallest scope that satisfies its intended purpose.

# **5. Parameter Scope**

## **5.1 Parameters as local bindings**

Function parameters behave like local bindings initialized with argument values when the function is invoked.

Consider:

```javascript
function calculateMass(density, volume) {
  let mass = density * volume;

  return mass;
}

console.log(calculateMass(8, 5));
```

Output:

```text
40
```

The function has access to three local bindings:

```text
Density = 8
Volume = 5
Mass = 40
```

However:

```javascript
console.log(density);
```

Produces a `ReferenceError` if no other accessible variable named `density` exists.

## **5.2 Parameters and external variables**

A parameter can have the same name as a variable declared outside the function.

```javascript
let distance = 100;

function displayDistance(distance) {
  console.log(distance);
}

displayDistance(40);

console.log(distance);
```

Output:

```text
40
100
```

The parameter and the outer variable are separate bindings.

## **Beginner Example 1: Adjusting a camera setting**

### **Question**

A camera has an exposure setting of 50.

Write a function that receives an exposure value, increases it by 10 and returns the adjusted value.

Determine whether modifying the parameter automatically changes the original variable.

### **Solution**

```javascript
let exposure = 50;

function adjustExposure(exposure) {
  Exposure += 10;

  return exposure;
}

let adjustedExposure = adjustExposure(exposure);

console.log(exposure);
console.log(adjustedExposure);
```

Output:

```text
50
60
```

### **Detailed code explanation**

```javascript
let exposure = 50;
```

Creates an outer variable.

```javascript
adjustExposure(exposure);
```

Evaluates the outer variable and passes its primitive value, 50, to the function.

```javascript
function adjustExposure(exposure)
```

Creates a local parameter named `exposure`, initialized with 50.

```javascript
Exposure += 10;
```

Equivalent to:

```javascript
Exposure = exposure + 10;
```

This changes the local parameter to 60.

It does not change the outer variable.

### **Trace table**

| Stage                | Outer exposure | Parameter exposure   |
| -------------------- | -------------- | -------------------- |
| Before invocation    | 50             | Not created          |
| Function begins      | 50             | 50                   |
| Parameter adjustment | 50             | 60                   |
| Function returns     | 50             | 60                   |
| After invocation     | 50             | No longer accessible |

If the intention is to update the original variable, use:

```javascript
Exposure = adjustExposure(exposure);
```

The returned value is explicitly assigned to the outer variable.

## **Intermediate Example 2: Comparing different operating settings**

### **Question**

A laboratory instrument normally operates at a pressure setting of 80 units.

An engineer wants to evaluate two temporary settings:

- Increase the pressure by 15%.
- Decrease the pressure by 20%.

The original pressure setting must remain unchanged.

Write a reusable function that calculates the adjusted pressure.

### **Solution**

```javascript
let standardPressure = 80;

function adjustPressure(pressure, percentage) {
  let adjustment = pressure * percentage / 100;

  Pressure += adjustment;

  return pressure;
}

let increasedPressure = adjustPressure(
  standardPressure,
  15
);

let decreasedPressure = adjustPressure(
  standardPressure,
  -20
);

console.log(standardPressure);
console.log(increasedPressure);
console.log(decreasedPressure);
```

Output:

```text
80
92
64
```

### **Expression decomposition**

For the first invocation:

```javascript
let adjustment = pressure * percentage / 100;
```

Substitute the parameter values:

```javascript
let adjustment = 80 * 15 / 100;
```

Therefore:

```javascript
let adjustment = 12;
```

The next operation:

```javascript
Pressure += adjustment;
```

Becomes:

```javascript
Pressure = 80 + 12;
```

The function returns 92.

For the second invocation:

```javascript
let adjustment = 80 * -20 / 100;
```

Produces -16.

Therefore:

```javascript
Pressure = 80 + (-16);
```

Produces 64.

### **Trace table**

| Variable           | First invocation | Second invocation |
| ------------------ | ---------------- | ----------------- |
| standardPressure   | 80               | 80                |
| pressure initially | 80               | 80                |
| percentage         | 15               | -20               |
| adjustment         | 12               | -16               |
| pressure finally   | 92               | 64                |
| Returned value     | 92               | 64                |

Each invocation creates its own parameter bindings.

## **5.3 Redeclaring parameters**

Consider:

```javascript
function calculate(number) {
  let number = 20;

  return number;
}
```

This produces a `SyntaxError`.

The parameter already introduces a binding named `number`, and a `let` declaration with the same name in the function body conflicts with it.

However, reassignment is permitted:

```javascript
function calculate(number) {
  Number = 20;

  return number;
}
```

A nested block may also introduce a separate binding:

```javascript
function calculate(number) {
  if (number > 0) {
    let number = 20;

    console.log(number);
  }

  console.log(number);
}

Calculate(5);
```

Output:

```text
20
5
```

This introduces an important concept called variable shadowing, which we will examine shortly.

# **6. Lexical Scope and Scope Chains**

## **6.1 Understanding lexical scope**

JavaScript uses **lexical scope**.

Lexical scope means that the accessibility of variables is determined by where functions and blocks are written in the source code.

It is not determined by which function happens to call another function.

Consider:

```javascript
let rate = 10;

function calculate(amount) {
  return amount * rate;
}

console.log(calculate(5));
```

Output:

```text
50
```

The function can access `rate` because it was defined within the scope containing `rate`.

## **6.2 Understanding scope chains**

When JavaScript encounters a variable name, it searches for the corresponding binding.

Conceptually, it:

1. Searches the current scope.
2. Searches the immediately enclosing scope.
3. Continues searching enclosing scopes.
4. Stops when it finds the binding.
5. Produces a `ReferenceError` if an ordinary variable read cannot find the binding.

Consider:

```javascript
let a = 10;

function outer() {
  let b = 20;

  function inner() {
    let c = 30;

    console.log(a + b + c);
  }

  Inner();
}

Outer();
```

Output:

```text
60
```

### **Scope chain**

#### **Global scope**

A = 10

#### **outer() scope**

B = 20

#### **inner() scope**

`c = 30`\
`console.log(a + b + c)`

Search enclosing scope

Continue outward if necessary

Search for c

**Inner scope**

Search for b

**Outer function**

Search for a

**Global scope**

### **Variable resolution table**

| Variable | Inner scope | Outer function | Global scope | Value |
| -------- | ----------- | -------------- | ------------ | ----- |
| c        | Found       | Not searched   | Not searched | 30    |
| b        | Not found   | Found          | Not searched | 20    |
| a        | Not found   | Not found      | Found        | 10    |

## **Beginner Example 1: Shared workshop information**

### **Question**

A workshop has a standard operating duration of eight hours.

A function receives the hourly electricity consumption of a machine.

Inside that function, define another function that calculates daily electricity consumption.

The inner function should access both the hourly consumption and the standard operating duration.

### **Solution**

```javascript
const operatingHours = 8;

function evaluateMachine(hourlyConsumption) {
  function calculateDailyConsumption() {
    return hourlyConsumption * operatingHours;
  }

  return calculateDailyConsumption();
}

console.log(evaluateMachine(12));
console.log(evaluateMachine(18));
```

Output:

```text
96
144
```

### **Detailed explanation**

```javascript
function evaluateMachine(hourlyConsumption)
```

Introduces the parameter in the outer functionâ€™s scope.

```javascript
function calculateDailyConsumption()
```

Declares a function inside that outer function.

```javascript
return hourlyConsumption * operatingHours;
```

The inner function searches for:

- `hourlyConsumption` in its enclosing function.
- `operatingHours` in the global scope.

### **Trace table**

| Variable          | Declared in     | First invocation | Second invocation |
| ----------------- | --------------- | ---------------- | ----------------- |
| operatingHours    | Global scope    | 8                | 8                 |
| hourlyConsumption | evaluateMachine | 12               | 18                |
| Returned result   | Inner function  | 96               | 144               |

## **Intermediate Example 2: Definition location versus invocation location**

### **Question**

Predict the output of the following program.

```javascript
let signalStrength = 80;

function readSignal() {
  return signalStrength;
}

function testReceiver() {
  let signalStrength = 35;

  return readSignal();
}

console.log(testReceiver());
```

Will the result be 35 or 80?

### **Answer**

```text
80
```

### **Explanation**

Although `readSignal()` is called from inside `testReceiver()`, it was not defined inside `testReceiver()`.

Its lexical enclosing scope is the global scope.

Lexical variable lookup

Function invocation

### **Trace table**

| Step | Operation                         | Result            |
| ---- | --------------------------------- | ----------------- |
| 1    | Global signalStrength initialized | 80                |
| 2    | testReceiver() invoked            | Enters function   |
| 3    | Local signalStrength initialized  | 35                |
| 4    | readSignal() invoked              | Enters readSignal |
| 5    | Resolve signalStrength            | Global binding    |
| 6    | readSignal() returns              | 80                |
| 7    | testReceiver() returns            | 80                |

**Important principle:** The scope chain is determined by lexical nesting, not the order in which functions call one another.

## **Advanced Example 3: Resolving variables across multiple nested scopes**

### **Question**

A research facility applies a standard calibration offset of 5 units.

An instrument receives a raw measurement and applies a device-specific adjustment.

If the adjusted measurement exceeds 100, an additional correction of 3 units is applied.

Use nested scopes to organize the calculation.

### **Solution**

```javascript
const standardOffset = 5;

function processReading(rawReading) {
  let deviceAdjustment = 10;

  function calibrate() {
    let calibrated =
      rawReading + deviceAdjustment + standardOffset;

    if (calibrated > 100) {
      let additionalCorrection = 3;

      calibrated -= additionalCorrection;
    }

    return calibrated;
  }

  return calibrate();
}

console.log(processReading(90));
console.log(processReading(70));
```

Output:

```text
102
85
```

### **Detailed expression decomposition**

```javascript
let calibrated =
  rawReading + deviceAdjustment + standardOffset;
```

For the first invocation:

```javascript
let calibrated = 90 + 10 + 5;
```

Produces 105.

The condition:

```text
Calibrated > 100
```

Becomes:

```text
105 > 100
```

Which is true.

The additional correction is applied:

```javascript
Calibrated -= additionalCorrection;
```

Equivalent to:

```javascript
Calibrated = 105 - 3;
```

Produces 102.

### **Scope analysis**

| Variable             | Scope containing declaration   |
| -------------------- | ------------------------------ |
| standardOffset       | Global scope                   |
| rawReading           | processReading parameter scope |
| deviceAdjustment     | processReading body            |
| calibrated           | calibrate body                 |
| additionalCorrection | Conditional block              |

### **Trace table**

| Operation                | Reading 90 | Reading 70  |
| ------------------------ | ---------- | ----------- |
| Raw reading              | 90         | 70          |
| Device adjustment        | 10         | 10          |
| Standard offset          | 5          | 5           |
| Initial calibrated value | 105        | 85          |
| Exceeds 100?             | true       | false       |
| Additional correction    | 3          | Not created |
| Returned value           | 102        | 85          |

Nested functions are used here to demonstrate lexical scope. In a simple calculation like this, a single function would also be a reasonable design.

# **7. Variable Shadowing**

## **7.1 Understanding shadowing**

Variable shadowing occurs when an inner scope declares a variable with the same name as a variable in an enclosing scope.

The inner declaration temporarily hides the outer binding from ordinary name lookup within that inner scope.

```javascript
let number = 10;

function demonstrate() {
  let number = 50;

  console.log(number);
}

Demonstrate();

console.log(number);
```

Output:

```text
50
10
```

The inner variable does not overwrite the outer variable.

It shadows it.

#### **Outer scope**

`number`

## **10**

#### **Inner scope**

`number`

## **50**

Name lookup stops at the inner declaration.

The outer variable still contains 10.

## **7.2 Shadowing versus reassignment**

### **Shadowing**

```javascript
let score = 20;

function update() {
  let score = 80;
}

Update();

console.log(score);
```

Output:

```text
20
```

### **Reassignment**

```javascript
let score = 20;

function update() {
  Score = 80;
}

Update();

console.log(score);
```

Output:

```text
80
```

### **Comparison**

| Operation                     | Shadowing | Reassignment         |
| ----------------------------- | --------- | -------------------- |
| Introduces a new binding      | Yes       | No                   |
| Changes the outer variable    | No        | Yes, in this example |
| Uses declaration keyword      | Yes       | No                   |
| Outer value remains unchanged | Yes       | No                   |

## **Beginner Example 1: Temporary display brightness**

### **Question**

A display normally uses a brightness setting of 70.

During a demonstration, a temporary brightness of 100 is required.

Predict the output.

```javascript
let brightness = 70;

function demonstrateDisplay() {
  let brightness = 100;

  console.log(brightness);
}

console.log(brightness);

demonstrateDisplay();

console.log(brightness);
```

### **Answer**

```text
70
100
70
```

### **Trace table**

| Operation           | Outer brightness | Inner brightness | Output |
| ------------------- | ---------------- | ---------------- | ------ |
| Initial declaration | 70               | â€”                | â€”      |
| First console.log   | 70               | â€”                | 70     |
| Function begins     | 70               | 100              | â€”      |
| Inner console.log   | 70               | 100              | 100    |
| Function finishes   | 70               | â€”                | â€”      |
| Final console.log   | 70               | â€”                | 70     |

## **Intermediate Example 2: Debugging a fundraising target**

### **Question**

A fundraising system maintains a shared donation total.

The following function should add a donation to the total.

```javascript
let totalDonations = 5000;

function recordDonation(amount) {
  let totalDonations = amount;

  totalDonations += amount;

  return totalDonations;
}

console.log(recordDonation(1000));
console.log(totalDonations);
```

The expected donation total is 6000.

Determine the actual output and correct the problem.

### **Actual output**

```text
2000
5000
```

### **Problem analysis**

```javascript
let totalDonations = amount;
```

Creates a new local variable containing 1000.

It does not refer to the existing outer variable containing 5000.

```javascript
totalDonations += amount;
```

Therefore becomes:

```javascript
totalDonations = 1000 + 1000;
```

The function returns 2000.

The outer variable remains unchanged.

### **Corrected solution**

```javascript
let totalDonations = 5000;

function recordDonation(amount) {
  totalDonations += amount;

  return totalDonations;
}

console.log(recordDonation(1000));
console.log(totalDonations);
```

Output:

```text
6000
6000
```

### **Trace comparison**

| Operation             | Incorrect version | Correct version |
| --------------------- | ----------------- | --------------- |
| Outer total initially | 5000              | 5000            |
| Local total created   | 1000              | No              |
| Addition              | 1000 + 1000       | 5000 + 1000     |
| Returned value        | 2000              | 6000            |
| Outer total finally   | 5000              | 6000            |

## **Advanced Example 3: Shadowing at multiple levels**

### **Question**

Predict every output of the following program.

```javascript
let level = 1;

function inspect(level) {
  console.log(level);

  if (level > 2) {
    let level = 10;

    console.log(level);

    {
      let level = 20;

      Level++;

      console.log(level);
    }

    console.log(level);
  }

  console.log(level);
}

Inspect(5);

console.log(level);
```

### **Answer**

```text
5
10
21
10
5
1
```

### **Scope structure**

**Global scope**

`level = 1`

**inspect(5)**

`level = 5`

**if block**

`level = 10`

**Innermost block**

`level = 20`

`level++`

`level = 21`

### **Trace table**

| Output statement     | Accessible nearest level | Output |
| -------------------- | ------------------------ | ------ |
| First inside inspect | Parameter                | 5      |
| First inside if      | Conditional block        | 10     |
| Inside nested block  | Innermost block          | 21     |
| After nested block   | Conditional block        | 10     |
| After if block       | Parameter                | 5      |
| Outside function     | Global variable          | 1      |

### **Why does the increment only affect 20?**

```javascript
Level++;
```

JavaScript resolves `level` to the nearest binding.

That binding belongs to the innermost block.

The other three bindings are unaffected.

### **Design principle**

Shadowing is permitted and sometimes useful. However, unnecessary shadowing can make programs difficult to understand.

Descriptive variable names often make the intended relationship clearer.

# **8. Variable Lifetime**

## **8.1 Understanding variable lifetime**

Variable lifetime concerns how long a particular binding or stored state exists.

Consider:

```javascript
function demonstrate() {
  let count = 0;

  Count++;

  return count;
}

console.log(demonstrate());
console.log(demonstrate());
console.log(demonstrate());
```

Output:

```text
1
1
1
```

Why not?

```text
1
2
3
```

Because each invocation creates a fresh local `count` binding and initializes it to zero.

The next invocation does not automatically continue from the previous invocationâ€™s local value.

## **8.2 Lifetime across function invocations**

#### **Invocation 1**

Initialize

# **0**

Increment

# **1**

Return

# **1**

#### **Invocation 2**

Initialize

# **0**

Increment

# **1**

Return

# **1**

#### **Invocation 3**

Initialize

# **0**

Increment

# **1**

Return

# **1**

Each invocation has a fresh local binding.

## **8.3 Local state versus persistent external state**

Compare the following functions.

### **Local state**

```javascript
function generateNumber() {
  let number = 0;

  Number++;

  return number;
}
```

### **External state**

```javascript
let number = 0;

function generateNumber() {
  Number++;

  return number;
}
```

Repeated invocations produce different behaviour.

| Invocation | Local variable version | External variable version |
| ---------- | ---------------------- | ------------------------- |
| 1          | 1                      | 1                         |
| 2          | 1                      | 2                         |
| 3          | 1                      | 3                         |
| 4          | 1                      | 4                         |

### **Interactive variable lifetime comparison**

**Local variable**

Invocations: 0

# **â€”**

Returned valueInvoke

**External variable**

Invocations: 0

# **â€”**

Returned valueInvoke

Reset both

## **Beginner Example 1: Generating queue ticket numbers**

### **Question**

A service centre needs sequential ticket numbers beginning at 101.

Every time a customer requests a ticket, the function should return the next ticket number.

The programmer writes:

```javascript
function generateTicket() {
  let ticket = 100;

  Ticket++;

  return ticket;
}

console.log(generateTicket());
console.log(generateTicket());
console.log(generateTicket());
```

Explain the problem and correct it.

### **Actual output**

```text
101
101
101
```

### **Corrected solution**

```javascript
let ticket = 100;

function generateTicket() {
  Ticket++;

  return ticket;
}

console.log(generateTicket());
console.log(generateTicket());
console.log(generateTicket());
```

Output:

```text
101
102
103
```

### **Design reasoning**

The ticket number must persist between function invocations.

Declaring it inside the function causes it to be initialized again on every invocation.

### **Trace table**

| Invocation | Ticket before | Ticket after | Returned value |
| ---------- | ------------- | ------------ | -------------- |
| 1          | 100           | 101          | 101            |
| 2          | 101           | 102          | 102            |
| 3          | 102           | 103          | 103            |

## **Intermediate Example 2: Calculating independent tournament results**

### **Question**

A sports competition awards:

- Three points for each win.
- One point for each draw.
- Zero points for each loss.

Write a function that calculates a teamâ€™s points.

The function will be invoked for three different teams. Each calculation must remain independent.

### **Solution**

```javascript
function calculateTeamPoints(wins, draws) {
  let points = 0;

  Points += wins * 3;

  Points += draws;

  return points;
}

console.log(calculateTeamPoints(5, 2));
console.log(calculateTeamPoints(3, 4));
console.log(calculateTeamPoints(7, 1));
```

Output:

```text
17
13
22
```

### **Trace table**

| Operation         | Team A | Team B | Team C |
| ----------------- | ------ | ------ | ------ |
| Initial points    | 0      | 0      | 0      |
| Win contribution  | 15     | 9      | 21     |
| Draw contribution | 2      | 4      | 1      |
| Returned points   | 17     | 13     | 22     |

### **What if points were declared outside the function?**

```javascript
let points = 0;

function calculateTeamPoints(wins, draws) {
  Points += wins * 3;

  Points += draws;

  return points;
}
```

The same invocations would return:

```text
17
30
52
```

The function would incorrectly accumulate points from different teams.

### **Comparison with ticket generation**

| Requirement                 | Ticket generator | Team points   |
| --------------------------- | ---------------- | ------------- |
| Preserve previous state     | Yes              | No            |
| Start fresh each invocation | No               | Yes           |
| Suitable variable location  | Enclosing scope  | Function body |

The correct declaration location depends on the problemâ€™s requirements.

## **8.4 Lifetime and memory**

When an ordinary function finishes, its local bindings are no longer directly accessible from the caller.

In our current examples, their associated storage can become eligible for reclamation when it is no longer needed.

However, it would be inaccurate to say that every local variable is always immediately destroyed when a function returns.

JavaScript can preserve access to an enclosing functionâ€™s bindings through nested functions. We will study this properly in the closures unit.

For now, distinguish:

- Whether a variable can be accessed.
- Whether its state must persist.
- Whether its storage is still needed.

# **9. Variable Placement in Functions and Loops**

This section combines scope, lifetime and the plain loop patterns we have already learned.

Variable placement is not simply a matter of syntax. It determines how information is initialized, preserved, updated and reset.

## **9.1 Variables declared outside a loop**

Declare a variable outside a loop when its value must carry across iterations.

```javascript
function calculateTotal(days) {
  let total = 0;

  for (let day = 1; day <= days; day++) {
    Total += day;
  }

  return total;
}
```

The accumulator must preserve its previous value.

## **9.2 Variables declared inside a loop**

Declare a variable inside a loop when it represents information specific to the current iteration.

```javascript
function displaySquares(limit) {
  for (let number = 1; number <= limit; number++) {
    let square = number * number;

    console.log(square);
  }
}

displaySquares(4);
```

Output:

```text
1
4
9
16
```

The variable `square` is initialized during each iteration.

## **9.3 Declaration versus repeated assignment**

Compare:

```javascript
let result;

for (let i = 1; i <= 3; i++) {
  Result = i * 10;
}
```

And:

```javascript
for (let i = 1; i <= 3; i++) {
  let result = i * 10;
}
```

Both calculate the same values during the iterations.

However, only the first version makes `result` accessible after the loop.

## **Beginner Example 1: Calculating the length of a staircase**

### **Question**

A decorative staircase contains four steps.

The first step requires 30 centimetres of material.

Every subsequent step requires 10 centimetres more than the preceding step.

Write a function that returns the total material required.

### **Problem analysis**

We need to maintain two changing values:

- The material required by the current step.
- The accumulated material required by all steps.

Both must preserve their values across iterations.

### **Solution**

```javascript
function calculateStaircaseMaterial(steps) {
  let total = 0;

  let currentLength = 30;

  for (let step = 1; step <= steps; step++) {
    Total += currentLength;

    currentLength += 10;
  }

  return total;
}

console.log(calculateStaircaseMaterial(4));
```

Output:

```text
180
```

### **Detailed explanation**

```javascript
let total = 0;
```

The accumulator starts at zero because no steps have been processed.

```javascript
let currentLength = 30;
```

The first step requires 30 centimetres.

This variable must be outside the loop because its value changes progressively.

```javascript
Total += currentLength;
```

Adds the material required by the current step.

```javascript
currentLength += 10;
```

Prepares the length required by the next step.

### **Trace table**

| Step | Current length | Total before | Total after | Next length |
| ---- | -------------- | ------------ | ----------- | ----------- |
| 1    | 30             | 0            | 30          | 40          |
| 2    | 40             | 30           | 70          | 50          |
| 3    | 50             | 70           | 120         | 60          |
| 4    | 60             | 120          | 180         | 70          |

### **Incorrect variable placement**

```javascript
function calculateStaircaseMaterial(steps) {
  let total = 0;

  for (let step = 1; step <= steps; step++) {
    let currentLength = 30;

    Total += currentLength;

    currentLength += 10;
  }

  return total;
}
```

Output for four steps:

```text
120
```

Every iteration initializes `currentLength` to 30.

The increment to 40 is lost when the next iteration creates a fresh binding initialized to 30.

## **Intermediate Example 2: Calculating progressive shipping charges**

### **Question**

A shipping company charges customers according to the weight of a shipment.

The rules are:

- The first five kilograms cost 100 units per kilogram.
- The next five kilograms cost 80 units per kilogram.
- Every additional kilogram costs 60 units.

Write a function that calculates the total charge for a shipment weighing a whole number of kilograms.

Calculate the charge for 12 kilograms.

### **Problem analysis**

The total charge must accumulate across kilograms.

The rate, however, must be determined separately for each kilogram.

### **Solution**

```javascript
function calculateShippingCharge(weight) {
  let totalCharge = 0;

  for (let kg = 1; kg <= weight; kg++) {
    let rate;

    if (kg <= 5) {
      Rate = 100;
    } else if (kg <= 10) {
      Rate = 80;
    } else {
      Rate = 60;
    }

    totalCharge += rate;
  }

  return totalCharge;
}

console.log(calculateShippingCharge(12));
```

Output:

```text
1020
```

### **Detailed variable placement**

```javascript
let totalCharge = 0;
```

Declared outside the loop because the charge accumulates.

```javascript
let rate;
```

Declared inside the loop because each kilogram requires its own rate determination.

However, it is declared outside the conditional blocks because it must be accessed after those blocks.

```javascript
totalCharge += rate;
```

Adds the current kilogramâ€™s charge to the accumulated total.

### **Trace table**

| Kilogram | Rate | Total charge |
| --- | --- | --- |
| 1        | 100  | 100          |
| 2        | 100  | 200          |
| 3        | 100  | 300          |
| 4        | 100  | 400          |
| 5        | 100  | 500          |
| 6        | 80   | 580          |
| 7        | 80   | 660          |
| 8        | 80   | 740          |
| 9        | 80   | 820          |
| 10       | 80   | 900          |
| 11       | 60   | 960          |
| 12       | 60   | 1020         |

### **Progressive shipping charge**

Shipment weight

**12 kg**

First 5 kg

5 Ã— 100 = 500

Next 5 kg

5 Ã— 80 = 400

Additional weight

2 Ã— 60 = 120

Returned total charge

# **1,020**

calculateShippingCharge(12)

## **9.4 Variable placement in nested loops**

Nested loops introduce several levels of repeated execution.

Consider:

```javascript
function demonstrate() {
  let grandTotal = 0;

  for (let row = 1; row <= 3; row++) {
    let rowTotal = 0;

    for (let column = 1; column <= 4; column++) {
      let value = row * column;

      rowTotal += value;
    }

    grandTotal += rowTotal;
  }

  return grandTotal;
}
```

There are three distinct lifetimes.

#### **Function body**

`grandTotal`

Initialized once per function invocation.

#### **Outer loop body**

`rowTotal`

Initialized once per outer iteration.

#### **Inner loop body**

`value`

Initialized once per inner iteration.

## **Advanced Example 3: Inspecting a greenhouse layout**

### **Question**

A greenhouse contains four rows of plants, with six planting positions in each row.

A planting position is unavailable when the sum of its row number and position number is divisible by five.

Write a function that determines the largest number of usable planting positions in any single row.

### **Expected layout**

Usable

Unavailable

### **Problem analysis**

We need to:

- Examine every row.
- Count usable positions within the current row.
- Compare the current rowâ€™s count with the largest count found so far.
- Return the maximum.

This combines nested iteration, conditional counting, maximum tracking and variable lifetime management.

### **Solution**

```javascript
function findLargestUsableRow(rows, positions) {
  let largestCount = 0;

  for (let row = 1; row <= rows; row++) {
    let usableCount = 0;

    for (
      let position = 1;
      Position <= positions;
      Position++
    ) {
      let combinedNumber = row + position;

      if (combinedNumber % 5 !== 0) {
        usableCount++;
      }
    }

    if (usableCount > largestCount) {
      largestCount = usableCount;
    }
  }

  return largestCount;
}

console.log(findLargestUsableRow(4, 6));
```

Output:

```text
5
```

### **Detailed code explanation**

```javascript
let largestCount = 0;
```

This variable tracks the best result across all rows.

It must be initialized outside both loops.

```javascript
let usableCount = 0;
```

This variable counts usable positions within one row.

It must reset whenever a new row begins.

Therefore, it belongs inside the outer loop but outside the inner loop.

```javascript
let combinedNumber = row + position;
```

This value depends on the current planting position.

It belongs inside the inner loop.

```text
If (combinedNumber % 5 !== 0)
```

A position is usable when the combined number is not divisible by five.

For row 1, position 4:

```text
(1 + 4) % 5 !== 0
```

Becomes:

```text
0 !== 0
```

Which is false.

The position is unavailable, so the counter does not increase.

```javascript
if (usableCount > largestCount) {
  largestCount = usableCount;
}
```

This comparison occurs after the inner loop because we need the complete count for the current row.

### **Inner loop trace: Row 1**

| Position | Row + position | Remainder | Usable? | usableCount |
| -------- | -------------- | --------- | ------- | ----------- |
| 1        | 2              | 2         | Yes     | 1           |
| 2        | 3              | 3         | Yes     | 2           |
| 3        | 4              | 4         | Yes     | 3           |
| 4        | 5              | 0         | No      | 3           |
| 5        | 6              | 1         | Yes     | 4           |
| 6        | 7              | 2         | Yes     | 5           |

### **Outer loop trace**

| Row | Initial usableCount | Final usableCount | largestCount |
| --- | ------------------- | ----------------- | ------------ |
| 1   | 0                   | 5                 | 5            |
| 2   | 0                   | 5                 | 5            |
| 3   | 0                   | 5                 | 5            |
| 4   | 0                   | 4                 | 5            |

### **What happens if usableCount is declared outside both loops?**

```javascript
let largestCount = 0;
let usableCount = 0;

for (let row = 1; row <= rows; row++) {
  // Inner loop
}
```

The counter would accumulate usable positions across all rows instead of resetting for each row.

| Row | Correct row count | Incorrect cumulative count |
| --- | ----------------- | -------------------------- |
| 1   | 5                 | 5                          |
| 2   | 5                 | 10                         |
| 3   | 5                 | 15                         |
| 4   | 4                 | 19                         |

The function would incorrectly return 19.

## **9.5 A systematic method for choosing variable placement**

Before declaring a variable, ask:

| Question                                      | Implication                                           |
| --- | --- |
| Must it persist between function invocations? | Consider an enclosing scope or explicit state passing |
| Must it persist across all loop iterations?   | Declare outside the loop                              |
| Must it reset for each outer iteration?       | Declare inside the outer loop                         |
| Does it represent one inner iteration?        | Declare inside the inner loop                         |
| Is it required after a conditional block?     | Declare before that block                             |
| Is it only required inside a conditional?     | Declare inside that block                             |
| Is it a fixed value?                          | Consider const                                        |

These questions are more useful than memorizing declaration positions without understanding their purpose.

# **10. Understanding let, const and var**

## **10.1 Declaration keywords**

JavaScript provides three traditional variable declaration keywords:

```javascript
let
const
var
```

They differ in scope, initialization and reassignment behaviour.

| Feature                                       | let           | const         | var               |
| --------------------------------------------- | ------------- | ------------- | ----------------- |
| Block scoped                                  | Yes           | Yes           | No                |
| Can be reassigned                             | Yes           | No            | Yes               |
| Initializer required in ordinary declarations | No            | Yes           | No                |
| Same-scope redeclaration                      | Not permitted | Not permitted | Often permitted   |
| Accessible before declaration executes        | No            | No            | Usually undefined |
| Recommended for changing local values         | Yes           | No            | Generally avoid   |

## **10.2 Understanding let**

Use `let` when the binding needs to be reassigned.

```javascript
let remainingTime = 60;

remainingTime -= 15;

console.log(remainingTime);
```

Output:

```text
45
```

Typical uses include counters, accumulators, changing state, boolean flags and maximum or minimum tracking.

## **10.3 Understanding const**

Use `const` when the binding does not need to be reassigned.

```javascript
const conversionRate = 1000;
```

Attempting:

```javascript
conversionRate = 2000;
```

Produces a `TypeError`.

A `const` variable does not have to contain a value known before the program runs.

```javascript
function calculateDiameter(radius) {
  const diameter = radius * 2;

  return diameter;
}

console.log(calculateDiameter(5));
console.log(calculateDiameter(12));
```

Output:

```text
10
24
```

Each invocation initializes a new `diameter` binding.

The value can differ between invocations, even though each individual binding cannot be reassigned.

## **Beginner Example 1: Selecting declaration keywords**

### **Question**

A bakery calculates the cost of producing a specified number of loaves.

Each loaf requires 250 grams of flour.

Flour costs 0.12 units per gram.

Choose appropriate declaration keywords.

### **Solution**

```javascript
function calculateFlourCost(loaves) {
  const flourPerLoaf = 250;

  const pricePerGram = 0.12;

  const requiredFlour = loaves * flourPerLoaf;

  const cost = requiredFlour * pricePerGram;

  return cost;
}

console.log(calculateFlourCost(20));
```

Output:

```text
600
```

### **Why use const for every local variable?**

None of the local bindings needs to be reassigned.

| Variable      | Initial value | Reassigned? |
| ------------- | ------------- | ----------- |
| flourPerLoaf  | 250           | No          |
| pricePerGram  | 0.12          | No          |
| requiredFlour | 5000          | No          |
| cost          | 600           | No          |

A calculated value can be declared using `const`.

## **Intermediate Example 2: Mixing let and const**

### **Question**

A technician winds wire around a set of cylindrical components.

The first component requires 40 centimetres of wire.

Each subsequent component requires 15% more wire than the previous component.

Write a function that returns the total wire required for a specified number of components.

### **Solution**

```javascript
function calculateWire(components) {
  const growthRate = 0.15;

  let currentLength = 40;

  let totalLength = 0;

  for (
    let component = 1;
    Component <= components;
    Component++
  ) {
    totalLength += currentLength;

    const increase = currentLength * growthRate;

    currentLength += increase;
  }

  return totalLength;
}

console.log(calculateWire(3));
```

Output:

```text
138.9
```

### **Detailed explanation**

```javascript
const growthRate = 0.15;
```

The growth rate remains unchanged.

```javascript
let currentLength = 40;
```

The current length changes after each component.

```javascript
let totalLength = 0;
```

The accumulated length changes during each iteration.

```javascript
const increase = currentLength * growthRate;
```

A new `increase` binding is initialized during each iteration.

Although the calculated value differs between iterations, the binding is not reassigned within an iteration.

Therefore, `const` is appropriate.

### **Trace table**

| Component | Current length | Increase | Total length |
| --------- | -------------- | -------- | ------------ |
| 1         | 40             | 6        | 40           |
| 2         | 46             | 6.9      | 86           |
| 3         | 52.9           | 7.935    | 138.9        |

JavaScript floating-point arithmetic can introduce small representation differences in decimal calculations. The table shows the intended mathematical values.

## **10.4 Understanding var**

Unlike `let` and `const`, `var` is not scoped to ordinary conditional or loop blocks.

Consider:

```javascript
function demonstrate() {
  if (true) {
    var number = 10;
  }

  console.log(number);
}

Demonstrate();
```

Output:

```text
10
```

Compare:

```javascript
function demonstrate() {
  if (true) {
    let number = 10;
  }

  console.log(number);
}
```

This produces a `ReferenceError` when invoked.

## **Intermediate Example 3: Investigating loop counter accessibility**

### **Question**

Predict the output of both programs.

### **Program A**

```javascript
function inspectLoop() {
  for (var i = 1; i <= 3; i++) {
    console.log(i);
  }

  console.log(i);
}

inspectLoop();
```

Output:

```text
1
2
3
4
```

### **Program B**

```javascript
function inspectLoop() {
  for (let i = 1; i <= 3; i++) {
    console.log(i);
  }

  console.log(i);
}

inspectLoop();
```

Output before the error:

```text
1
2
3
```

The final statement produces a `ReferenceError`.

### **Trace table**

| Stage            | var i      | let i        |
| ---------------- | ---------- | ------------ |
| First iteration  | 1          | 1            |
| Second iteration | 2          | 2            |
| Third iteration  | 3          | 3            |
| Failed condition | 4          | 4            |
| After loop       | Accessible | Inaccessible |

### **Why prefer let?**

The loop counter is only required by the loop.

Keeping it within the loopâ€™s scope prevents accidental use elsewhere.

## **10.5 Redeclaration behaviour**

```javascript
var quantity = 10;

var quantity = 20;

console.log(quantity);
```

Output:

```text
20
```

However:

```javascript
let quantity = 10;

let quantity = 20;
```

Produces a `SyntaxError`.

The restriction helps detect accidental duplicate declarations.

### **Recommended practice**

Use `const` by default when a binding does not need reassignment.

Use `let` when it does.

Understand `var` because you will encounter it in older JavaScript code, but prefer modern block-scoped declarations in new programs.

# **11. Hoisting and the Temporal Dead Zone**

## **11.1 Understanding declaration processing**

JavaScript prepares bindings before executing the statements within a scope.

The observable behaviour associated with this preparation is commonly described as **hoisting**.

However, JavaScript does not literally move your written statements to different positions in the source code.

Different declaration types behave differently.

## **11.2 Hoisting with var**

Consider:

```javascript
console.log(number);

var number = 50;

console.log(number);
```

Output:

```text
Undefined
50
```

Conceptually, the behaviour resembles:

```javascript
var number;

console.log(number);

Number = 50;

console.log(number);
```

The binding exists and is initialized with `undefined` before the assignment executes.

## **11.3 Hoisting with let**

```javascript
console.log(number);

let number = 50;
```

Produces a `ReferenceError`.

The binding exists in the scope, but it has not yet been initialized.

## **11.4 Temporal dead zone**

The temporal dead zone, commonly abbreviated as TDZ, is the period between entering a scope and initializing a particular lexical binding.

During this period, accessing that binding produces a `ReferenceError`.

### **Declaration and initialization timeline**

Let number = 50

Scope enteredInitializationScope ends

Temporal dead zone

Binding exists but cannot be accessed.

Initialized

Binding can be accessed normally.

Var number = 50

**undefined**

Before assignment

**50**

After assignment

The same temporal dead zone principle applies to `const`.

## **Beginner Example 1: Debugging an initialization error**

### **Question**

A programmer writes:

```javascript
function calculatePressure(force, area) {
  const pressure = force / surfaceArea;

  const surfaceArea = area;

  return pressure;
}

console.log(calculatePressure(100, 5));
```

Explain why this function fails.

### **Answer**

The function attempts to access `surfaceArea` before its declaration has initialized it.

```javascript
const pressure = force / surfaceArea;
```

At this point, `surfaceArea` is in its temporal dead zone.

### **Corrected solution**

```javascript
function calculatePressure(force, area) {
  const surfaceArea = area;

  const pressure = force / surfaceArea;

  return pressure;
}

console.log(calculatePressure(100, 5));
```

Output:

```text
20
```

### **Trace table**

| Step | Operation               | Result                |
| ---- | ----------------------- | --------------------- |
| 1    | Parameters initialized  | force = 100, area = 5 |
| 2    | surfaceArea initialized | 5                     |
| 3    | pressure initialized    | 20                    |
| 4    | Return pressure         | 20                    |

## **Intermediate Example 2: Shadowing and the temporal dead zone**

### **Question**

Predict the behaviour.

```javascript
let speed = 60;

function inspectSpeed() {
  console.log(speed);

  let speed = 80;

  console.log(speed);
}

inspectSpeed();
```

Will the first statement display 60?

### **Answer**

No.

It produces a `ReferenceError`.

### **Detailed explanation**

The local declaration:

```javascript
let speed = 80;
```

Introduces a binding within the function bodyâ€™s scope.

That local binding shadows the global `speed` throughout its scope, including before its initialization.

When JavaScript executes:

```javascript
console.log(speed);
```

It finds the local binding first.

However, the binding is still in its temporal dead zone.

JavaScript does not continue searching the outer scope merely because the local binding is uninitialized.

### **Corrected version**

```javascript
let speed = 60;

function inspectSpeed() {
  console.log(speed);

  let adjustedSpeed = 80;

  console.log(adjustedSpeed);
}

inspectSpeed();
```

Output:

```text
60
80
```

## **Intermediate Example 3: Conditional initialization using var**

### **Question**

Predict the output.

```javascript
function determineBonus(qualified) {
  if (qualified === true) {
    var bonus = 500;
  }

  return bonus;
}

console.log(determineBonus(true));
console.log(determineBonus(false));
```

### **Answer**

```text
500
Undefined
```

### **Explanation**

The `var` binding exists throughout the function invocation.

However, the assignment to 500 only occurs when the condition is true.

### **Trace table**

| Stage               | qualified = true  | qualified = false |
| ------------------- | ----------------- | ----------------- |
| Function begins     | bonus = undefined | bonus = undefined |
| Condition evaluated | true              | false             |
| Assignment executes | bonus = 500       | Skipped           |
| Returned value      | 500               | undefined         |

### **Improved solution**

```javascript
function determineBonus(qualified) {
  let bonus = 0;

  if (qualified === true) {
    Bonus = 500;
  }

  return bonus;
}
```

Now the function deliberately returns zero when the person does not qualify.

## **11.5 Function declaration hoisting**

Ordinary function declarations can generally be invoked before their written declaration within the same scope.

```javascript
console.log(calculateCube(3));

function calculateCube(number) {
  return number * number * number;
}
```

Output:

```text
27
```

The function declaration is initialized during scope preparation.

This differs from variables declared using `let` and `const`.

We will examine the differences between function declarations and function expressions more fully in Unit 05.

## **11.6 Error comparison**

| Situation                                                            | Result              |
| -------------------------------------------------------------------- | ------------------- |
| Read var before its assignment                                       | undefined           |
| Read let before initialization                                       | ReferenceError      |
| Read const before initialization                                     | ReferenceError      |
| Read a nonexistent variable                                          | ReferenceError      |
| Reassign an initialized const                                        | TypeError           |
| Duplicate let declaration in same scope                              | SyntaxError         |
| Call an ordinary function declaration before its written declaration | Generally permitted |

# **12. External State and Function Independence**

## **12.1 Understanding external dependencies**

A function has an external dependency when it relies on information outside its own parameters and local declarations.

Consider:

```javascript
let exchangeRate = 130;

function convertCurrency(amount) {
  return amount * exchangeRate;
}
```

The function depends on `exchangeRate`.

If the external variable changes, the same argument can produce a different result.

```javascript
console.log(convertCurrency(10));

exchangeRate = 140;

console.log(convertCurrency(10));
```

Output:

```text
1300
1400
```

This is a programming illustration using hypothetical exchange rates, not current financial data.

## **12.2 Making dependencies explicit**

Instead of relying on a changing external variable, pass the required information as an argument.

```javascript
function convertCurrency(amount, exchangeRate) {
  return amount * exchangeRate;
}

console.log(convertCurrency(10, 130));
console.log(convertCurrency(10, 140));
```

Now the information required by the calculation is explicit.

## **12.3 Understanding side effects**

A side effect is an observable effect beyond simply returning a calculated result.

Examples include modifying an external variable and displaying information using `console.log()`.

```javascript
let total = 0;

function addAmount(amount) {
  Total += amount;

  return total;
}
```

The function both returns a value and modifies external state.

Side effects are not inherently wrong. Many useful programs require them.

The important issue is whether the effect is intentional, predictable and appropriate.

## **Beginner Example 1: Independent fuel calculations**

### **Question**

A transport company estimates fuel consumption using:

```text
Fuel required = distance / efficiency
```

Different vehicles have different fuel efficiencies.

Design a function that calculates fuel requirements without depending on a changing external efficiency variable.

### **Solution**

```javascript
function calculateFuel(distance, efficiency) {
  return distance / efficiency;
}

console.log(calculateFuel(240, 12));
console.log(calculateFuel(240, 15));
console.log(calculateFuel(240, 20));
```

Output:

```text
20
16
12
```

### **Why use parameters?**

The functionâ€™s dependencies are visible in its parameter list.

```text
calculateFuel(240, 15)
```

Provides all the information required for the calculation.

### **Trace table**

| Distance | Efficiency | Returned fuel |
| -------- | ---------- | ------------- |
| 240      | 12         | 20            |
| 240      | 15         | 16            |
| 240      | 20         | 12            |

## **Intermediate Example 2: Separating calculation from state modification**

### **Question**

A community centre maintains a record of available equipment.

It initially has 40 pieces of equipment.

Write a function that calculates the remaining quantity after a proposed allocation.

The function should not automatically modify the stored quantity.

The caller must decide whether to confirm the allocation.

### **Solution**

```javascript
let availableEquipment = 40;

function calculateRemaining(available, requested) {
  if (requested <= 0 || requested > available) {
    return -1;
  }

  return available - requested;
}

let proposedRemaining = calculateRemaining(
  availableEquipment,
  12
);

console.log(proposedRemaining);
console.log(availableEquipment);
```

Output:

```text
28
40
```

The calculation determines what would remain, but does not modify the actual quantity.

To confirm the allocation:

```javascript
if (proposedRemaining !== -1) {
  availableEquipment = proposedRemaining;
}

console.log(availableEquipment);
```

Output:

```text
28
```

### **Detailed explanation**

```javascript
return available - requested;
```

Returns a proposed new state.

```javascript
availableEquipment = proposedRemaining;
```

Explicitly applies that state.

The function responsible for calculating the result is separate from the decision to update the stored information.

### **Trace table**

| Stage                | Actual quantity | Proposed quantity |
| -------------------- | --------------- | ----------------- |
| Initial state        | 40              | â€”                 |
| Function invoked     | 40              | â€”                 |
| Calculation returned | 40              | 28                |
| Before confirmation  | 40              | 28                |
| After confirmation   | 28              | 28                |

## **Advanced Example 3: Comparing two independent pricing policies**

### **Question**

A training institution wants to compare two proposed course pricing policies.

The price depends on:

- The standard course fee.
- A percentage discount.
- A fixed administration charge.

Policy A offers a 15% discount and a 500-unit administration charge.

Policy B offers a 10% discount and a 100-unit administration charge.

Determine which policy produces the lower final price for a course costing 8,000 units.

The calculations must not modify shared pricing variables.

### **Solution**

```javascript
function calculateCoursePrice(
  standardFee,
  discountPercentage,
  administrationCharge
) {
  const discount =
    standardFee * discountPercentage / 100;

  const discountedFee = standardFee - discount;

  return discountedFee + administrationCharge;
}

const standardFee = 8000;

const priceA = calculateCoursePrice(
  standardFee,
  15,
  500
);

const priceB = calculateCoursePrice(
  standardFee,
  10,
  100
);

if (priceA < priceB) {
  console.log("Policy A is cheaper");
  console.log("Difference:", priceB - priceA);
} else if (priceB < priceA) {
  console.log("Policy B is cheaper");
  console.log("Difference:", priceA - priceB);
} else {
  console.log("Both policies cost the same");
}
```

Output:

```text
Both policies cost the same
```

### **Trace table**

| Calculation           | Policy A | Policy B |
| --------------------- | -------- | -------- |
| Standard fee          | 8000     | 8000     |
| Discount percentage   | 15%      | 10%      |
| Discount amount       | 1200     | 800      |
| Discounted fee        | 6800     | 7200     |
| Administration charge | 500      | 100      |
| Final price           | 7300     | 7300     |

### **Pricing policy comparison**

Standard course fee

**8,000**

Policy A

# **7,300**

15% discount + 500

Policy B

# **7,300**

10% discount + 100

Both policies cost the same

### **Why is this function independent?**

The calculation does not depend on changing external variables.

It does not modify external state.

For the intended numeric inputs, identical arguments produce identical results.

A function with these properties is commonly described as a **pure function**.

## **12.4 When should you use external variables?**

| Situation                                  | Appropriate approach                  |
| --- | --- |
| Fixed shared conversion constant           | Shared const may be appropriate       |
| Temporary calculation                      | Local variable                        |
| Input that varies between calls            | Parameter                             |
| Calculated result needed elsewhere         | Return value                          |
| Intentionally persistent application state | Controlled external state             |
| Independent reusable calculation           | Explicit parameters and return values |

Avoid treating global variables as either universally good or universally bad. Their suitability depends on the intended responsibility and lifetime of the information.

# **13. Integrated Problem-Solving**

## **Advanced Integrated Example: Evaluating a multi-stage examination competition**

### **Question**

A competition consists of several rounds.

Each round contains a specified number of questions.

Questions are numbered from one within each round.

The scoring rules are:

- Every question normally earns two points.
- Questions whose number is divisible by three earn four points instead.
- Questions for which the sum of the round number and question number is divisible by five are cancelled and earn zero points.
- Cancellation takes priority over other scoring rules.

Write a program that calculates:

1. The score of an individual round.
2. The combined score of all rounds.
3. The highest score achieved in a single round.
4. The first round that achieves a specified target score.

Use four rounds with six questions per round.

For the search operation, use a target of 13 points.

### **Problem decomposition**

We need four related operations.

**calculateRoundScore()**

Calculates one round independently.

calculateTotalScore()

Accumulation

findHighestScore()

Maximum tracking

findFirstTargetRound()

Searching

Each of the three larger operations can reuse the individual round calculation.

## **Function 1: Calculate the score of a round**

```javascript
function calculateRoundScore(round, questions) {
  let roundScore = 0;

  for (
    let question = 1;
    Question <= questions;
    Question++
  ) {
    let points;

    if ((round + question) % 5 === 0) {
      Points = 0;
    } else if (question % 3 === 0) {
      Points = 4;
    } else {
      Points = 2;
    }

    roundScore += points;
  }

  return roundScore;
}
```

### **Detailed variable placement**

```javascript
let roundScore = 0;
```

The round score accumulates across questions.

It must be declared outside the question loop.

However, it belongs inside the function because each round must start with a fresh score.

```javascript
let points;
```

This variable represents the score of a particular question.

It belongs inside the loop but outside the conditional blocks.

```text
If ((round + question) % 5 === 0)
```

The cancellation rule is checked first.

If a question is cancelled, its score is zero regardless of whether it would otherwise qualify for four points.

```javascript
roundScore += points;
```

Adds the current questionâ€™s score to the accumulated round score.

### **Trace table: Round 1**

| Question | Round + question | Cancelled? | Points | Round score |
| -------- | ---------------- | ---------- | ------ | ----------- |
| 1        | 2                | No         | 2      | 2           |
| 2        | 3                | No         | 2      | 4           |
| 3        | 4                | No         | 4      | 8           |
| 4        | 5                | Yes        | 0      | 8           |
| 5        | 6                | No         | 2      | 10          |
| 6        | 7                | No         | 4      | 14          |

The function returns 14.

## **Function 2: Calculate the combined score**

```javascript
function calculateTotalScore(rounds, questions) {
  let totalScore = 0;

  for (let round = 1; round <= rounds; round++) {
    const score = calculateRoundScore(
      Round,
      Questions
    );

    totalScore += score;
  }

  return totalScore;
}
```

### **Expression decomposition**

```javascript
const score = calculateRoundScore(round, questions);
```

During the first iteration:

```javascript
const score = calculateRoundScore(1, 6);
```

The function returns 14.

Therefore:

```javascript
const score = 14;
```

The accumulator operation:

```javascript
totalScore += score;
```

Becomes:

```javascript
totalScore = 0 + 14;
```

## **Function 3: Find the highest round score**

```javascript
function findHighestScore(rounds, questions) {
  let highestScore = 0;

  for (let round = 1; round <= rounds; round++) {
    const score = calculateRoundScore(
      Round,
      Questions
    );

    if (score > highestScore) {
      highestScore = score;
    }
  }

  return highestScore;
}
```

The maximum tracker is initialized to zero because scores cannot be negative under the specified rules.

## **Function 4: Find the first qualifying round**

```javascript
function findFirstTargetRound(
  Rounds,
  Questions,
  Target
) {
  for (let round = 1; round <= rounds; round++) {
    const score = calculateRoundScore(
      Round,
      Questions
    );

    if (score >= target) {
      return round;
    }
  }

  return -1;
}
```

The function returns immediately when it finds the first qualifying round.

## **Main program**

```javascript
const rounds = 4;

const questions = 6;

console.log(
  "Combined score:",
  calculateTotalScore(rounds, questions)
);

console.log(
  "Highest round score:",
  findHighestScore(rounds, questions)
);

console.log(
  "First qualifying round:",
  findFirstTargetRound(rounds, questions, 13)
);
```

Output:

```text
Combined score: 50
Highest round score: 14
First qualifying round: 1
```

## **Complete scoring trace**

| Round | Q1 | Q2 | Q3 | Q4 | Q5 | Q6 | Score |
| ----- | -- | -- | -- | -- | -- | -- | ----- |
| 1     | 2  | 2  | 4  | 0  | 2  | 4  | 14    |
| 2     | 2  | 2  | 0  | 2  | 2  | 4  | 12    |
| 3     | 2  | 0  | 4  | 2  | 2  | 4  | 14    |
| 4     | 0  | 2  | 4  | 2  | 2  | 0  | 10    |

## **Accumulation and maximum trace**

| Round | Returned score | Combined score | Highest score |
| ----- | -------------- | -------------- | ------------- |
| 1     | 14             | 14             | 14            |
| 2     | 12             | 26             | 14            |
| 3     | 14             | 40             | 14            |
| 4     | 10             | 50             | 14            |

0 points4 points8 points12 points16 pointsRound 1Round 2Round 3Round 4

## **Interactive exploration**

Number of rounds

**4**

Questions per round

**6**

Target score

**13**

Round 1

14

Round 2

12

Round 3

14

Round 4

10

Combined score

# **50**

Highest score

# **14**

First qualifying round

# **1**

## **Why variable lifetime is essential in this problem**

| Variable     | Declaration location      | Reason                            |
| ------------ | ------------------------- | --------------------------------- |
| roundScore   | Individual round function | Reset for every round calculation |
| points       | Question loop body        | Represents one question           |
| totalScore   | Combined score function   | Accumulate across rounds          |
| highestScore | Maximum search function   | Preserve the best score           |
| score        | Round loop body           | Represents the current round      |
| round        | Loop header               | Controls iteration                |

The important achievement is not merely obtaining the correct answer.

It is organizing information so that every variable exists in the appropriate scope, resets at the correct time and preserves its value only for as long as required.

# **14. Common Errors and Debugging**

## **Error 1: Accessing a local variable from outside a function**

Incorrect:

```javascript
function calculate() {
  let result = 100;
}

Calculate();

console.log(result);
```

Correct:

```javascript
function calculate() {
  let result = 100;

  return result;
}

let result = calculate();

console.log(result);
```

The returned value is captured in an accessible outer binding.

## **Error 2: Declaring a variable inside the wrong block**

Incorrect:

```javascript
function determineCharge(qualified) {
  if (qualified) {
    let charge = 50;
  } else {
    let charge = 100;
  }

  return charge;
}
```

Correct:

```javascript
function determineCharge(qualified) {
  let charge;

  if (qualified) {
    Charge = 50;
  } else {
    Charge = 100;
  }

  return charge;
}
```

The variable must be accessible after the conditional.

## **Error 3: Resetting an accumulator during every iteration**

Incorrect:

```javascript
function calculateTotal(limit) {
  for (let i = 1; i <= limit; i++) {
    let total = 0;

    Total += i;
  }

  return total;
}
```

This has two problems:

- The accumulator resets during every iteration.
- The accumulator is inaccessible at the return statement.

Correct:

```javascript
function calculateTotal(limit) {
  let total = 0;

  for (let i = 1; i <= limit; i++) {
    Total += i;
  }

  return total;
}
```

## **Error 4: Failing to reset temporary state**

Incorrect:

```javascript
function displayRowTotals(rows, columns) {
  let rowTotal = 0;

  for (let row = 1; row <= rows; row++) {
    for (
      let column = 1;
      Column <= columns;
      Column++
    ) {
      rowTotal += column;
    }

    console.log(rowTotal);
  }
}

displayRowTotals(3, 3);
```

Output:

```text
6
12
18
```

Expected:

```text
6
6
6
```

Correct:

```javascript
function displayRowTotals(rows, columns) {
  for (let row = 1; row <= rows; row++) {
    let rowTotal = 0;

    for (
      let column = 1;
      Column <= columns;
      Column++
    ) {
      rowTotal += column;
    }

    console.log(rowTotal);
  }
}
```

## **Error 5: Accidentally shadowing a variable**

Incorrect:

```javascript
function calculateAmount() {
  let amount = 100;

  if (true) {
    let amount = 200;
  }

  return amount;
}
```

Returns 100.

Correct, if the intention is to modify the existing variable:

```javascript
function calculateAmount() {
  let amount = 100;

  if (true) {
    Amount = 200;
  }

  return amount;
}
```

Returns 200.

## **Error 6: Accidentally creating or assigning an undeclared variable**

Incorrect:

```javascript
function calculate() {
  Result = 50;

  return result;
}
```

If no accessible `result` binding exists, this can create an unintended global property in non-strict scripts. In strict mode, it produces a `ReferenceError`.

Correct:

```javascript
function calculate() {
  const result = 50;

  return result;
}
```

Always declare your variables intentionally.

## **Error 7: Accessing a lexical variable before initialization**

Incorrect:

```javascript
function calculate() {
  let total = amount * 2;

  let amount = 50;

  return total;
}
```

Correct:

```javascript
function calculate() {
  let amount = 50;

  let total = amount * 2;

  return total;
}
```

## **Error 8: Reassigning a const binding**

Incorrect:

```javascript
const count = 0;

Count++;
```

Correct:

```javascript
let count = 0;

Count++;
```

The increment operation requires reassignment.

## **Error 9: Assuming function calls determine lexical scope**

Incorrect assumption:

```javascript
function display() {
  console.log(message);
}

function run() {
  let message = "Ready";

  Display();
}

Run();
```

The function `display()` cannot access the callerâ€™s local `message`.

Correct:

```javascript
function display(message) {
  console.log(message);
}

function run() {
  let message = "Ready";

  Display(message);
}

Run();
```

## **Error 10: Unintentionally sharing state between calculations**

Incorrect:

```javascript
let result = 0;

function calculate(number) {
  Result += number * 2;

  return result;
}

console.log(calculate(5));
console.log(calculate(8));
```

Output:

```text
10
26
```

If the intended results are 10 and 16, the calculation must be independent.

Correct:

```javascript
function calculate(number) {
  return number * 2;
}
```

## **Error 11: Confusing a returned value with an accessible binding**

Incorrect:

```javascript
function calculate() {
  let answer = 25;

  return answer;
}

Calculate();

console.log(answer);
```

Correct:

```javascript
let answer = calculate();

console.log(answer);
```

Returning a value does not export the local variable itself.

# **15. Independent Exercises and Solutions**

Attempt each question independently before reading its solution.

The exercises are designed to test code prediction, debugging, scope analysis, variable placement, state management and integrated problem-solving.

All solutions are fully included rather than hidden behind interactive controls, making them easier to preserve in Markdown notes.

## **Beginner Exercise 1: Predicting variable accessibility**

### **Question**

Predict the output.

```javascript
let quantity = 15;

function inspect() {
  let quantity = 30;

  if (quantity > 20) {
    let quantity = 45;

    console.log(quantity);
  }

  console.log(quantity);
}

Inspect();

console.log(quantity);
```

### **Solution**

```text
45
30
15
```

### **Explanation**

The conditional block contains the nearest binding during the first output.

After leaving that block, the functionâ€™s local binding becomes the nearest accessible binding.

Outside the function, the global binding is used.

| Output location   | Resolved binding  | Value |
| ----------------- | ----------------- | ----- |
| Conditional block | Block variable    | 45    |
| Function body     | Function variable | 30    |
| Global scope      | Global variable   | 15    |

## **Beginner Exercise 2: Correcting a scope error**

### **Question**

A parking facility charges 200 units for standard parking and 350 units for covered parking.

Correct the following function.

```javascript
function calculateParkingFee(covered) {
  if (covered) {
    const fee = 350;
  } else {
    const fee = 200;
  }

  return fee;
}
```

### **Solution**

```javascript
function calculateParkingFee(covered) {
  let fee;

  if (covered) {
    Fee = 350;
  } else {
    Fee = 200;
  }

  return fee;
}

console.log(calculateParkingFee(true));
console.log(calculateParkingFee(false));
```

Output:

```text
350
200
```

### **Explanation**

The variable is required after the conditional, so it must be declared in the surrounding function body.

An alternative is to return directly from each conditional path.

```javascript
function calculateParkingFee(covered) {
  if (covered) {
    return 350;
  }

  return 200;
}
```

## **Beginner Exercise 3: Selecting let or const**

### **Question**

A photographer calculates the number of photographs remaining on a memory card.

The card has a capacity of 500 photographs.

A specified number has already been taken.

The photographer then takes another 20 photographs.

Choose appropriate declaration keywords and return the remaining capacity.

### **Solution**

```javascript
function calculateRemainingPhotos(taken) {
  const capacity = 500;

  const additionalPhotos = 20;

  let remaining = capacity - taken;

  Remaining -= additionalPhotos;

  return remaining;
}

console.log(calculateRemainingPhotos(150));
```

Output:

```text
330
```

### **Trace table**

| Operation              | Value |
| --- | --- |
| Capacity               | 500   |
| Already taken          | 150   |
| Initial remaining      | 350   |
| Additional photographs | 20    |
| Final remaining        | 330   |

The two fixed values use `const`. The changing remaining capacity uses `let`.

## **Intermediate Exercise 4: Preserving state between invocations**

### **Question**

An electronic voting demonstration maintains separate counts for affirmative and negative votes.

Write a function that receives a boolean vote.

A true vote increases the affirmative count. A false vote increases the negative count.

The function should return the total number of votes recorded.

### **Solution**

```javascript
let affirmative = 0;

let negative = 0;

function recordVote(vote) {
  if (vote === true) {
    Affirmative++;
  } else if (vote === false) {
    Negative++;
  }

  return affirmative + negative;
}

console.log(recordVote(true));
console.log(recordVote(false));
console.log(recordVote(true));
console.log(recordVote(true));

console.log(affirmative);
console.log(negative);
```

Output:

```text
1
2
3
4
3
1
```

### **Trace table**

| Vote  | Affirmative | Negative | Total |
| ----- | ----------- | -------- | ----- |
| true  | 1           | 0        | 1     |
| false | 1           | 1        | 2     |
| true  | 2           | 1        | 3     |
| true  | 3           | 1        | 4     |

### **Explanation**

The two counters must persist across invocations, so they are declared outside the function.

This is a simplified state-management exercise, not a production voting system.

## **Intermediate Exercise 5: Calculating a progressively decreasing signal**

### **Question**

A communication signal starts at a specified strength.

After each transmission stage, its strength decreases by 10%.

Write a function that returns the remaining signal strength after a specified number of stages.

| Initial strength | Stages | Expected result |
| ---------------- | ------ | --------------- |
| 100              | 1      | 90              |
| 100              | 2      | 81              |
| 200              | 3      | 145.8           |
| 100              | 0      | 100             |

### **Solution**

```javascript
function calculateRemainingSignal(
  initialStrength,
  stages
) {
  let strength = initialStrength;

  const lossRate = 0.10;

  for (let stage = 1; stage <= stages; stage++) {
    const loss = strength * lossRate;

    Strength -= loss;
  }

  return strength;
}

console.log(calculateRemainingSignal(200, 3));
```

Output:

```text
145.8
```

### **Detailed explanation**

```javascript
let strength = initialStrength;
```

Must persist across transmission stages.

```javascript
const loss = strength * lossRate;
```

Is calculated independently for each stage using the current strength.

```javascript
Strength -= loss;
```

Updates the state for the following stage.

### **Trace table**

| Stage | Starting strength | Loss | Remaining strength |
| ----- | ----------------- | ---- | ------------------ |
| 1     | 200               | 20   | 180                |
| 2     | 180               | 18   | 162                |
| 3     | 162               | 16.2 | 145.8              |

## **Intermediate Exercise 6: Debugging lexical scope**

### **Question**

Predict the result and explain the reason.

```javascript
let rate = 5;

function calculate(amount) {
  return amount * rate;
}

function evaluate() {
  let rate = 10;

  return calculate(20);
}

console.log(evaluate());
```

Modify the program so that it returns 200 without changing the global rate.

### **Solution**

The original output is:

```text
100
```

The function `calculate()` resolves `rate` using its lexical enclosing scope, not its callerâ€™s local scope.

Corrected program:

```javascript
let rate = 5;

function calculate(amount, rate) {
  return amount * rate;
}

function evaluate() {
  let rate = 10;

  return calculate(20, rate);
}

console.log(evaluate());
console.log(rate);
```

Output:

```text
200
5
```

Passing the local rate as an argument makes the intended dependency explicit.

## **Intermediate Exercise 7: Identifying the temporal dead zone**

### **Question**

Explain the error in this program.

```javascript
let threshold = 50;

function inspectThreshold() {
  let result = threshold + 10;

  let threshold = 100;

  return result;
}

console.log(inspectThreshold());
```

Correct it so that the function returns 110.

### **Solution**

The local `threshold` shadows the outer binding, but has not been initialized when the first statement accesses it.

Corrected program:

```javascript
let threshold = 50;

function inspectThreshold() {
  let threshold = 100;

  let result = threshold + 10;

  return result;
}

console.log(inspectThreshold());
```

Output:

```text
110
```

The local variable is now initialized before being accessed.

## **Advanced Exercise 8: Finding the row with the greatest number of qualifying numbers**

### **Question**

A number grid contains a specified number of rows and columns.

Each cellâ€™s value is calculated as:

```text
Row * column
```

A cell qualifies if its value is divisible by six.

Write a function that returns the number of the row containing the greatest number of qualifying cells.

If several rows have the same maximum count, return the earliest row.

Assume at least one row and one column.

### **Test cases**

| Rows | Columns | Expected row |
| --- | --- | --- |
| 6    | 6       | 6            |
| 4    | 6       | 3            |
| 3    | 3       | 2            |
| 1    | 1       | 1            |

### **Solution**

```javascript
function findBestRow(rows, columns) {
  let bestRow = 1;

  let highestCount = -1;

  for (let row = 1; row <= rows; row++) {
    let count = 0;

    for (
      let column = 1;
      Column <= columns;
      Column++
    ) {
      const value = row * column;

      if (value % 6 === 0) {
        Count++;
      }
    }

    if (count > highestCount) {
      highestCount = count;

      bestRow = row;
    }
  }

  return bestRow;
}

console.log(findBestRow(6, 6));
```

Output:

```text
6
```

### **Why initialize highestCount to -1?**

A row can legitimately contain zero qualifying cells.

Initializing the maximum to -1 guarantees that the first examined row establishes an initial result.

### **Why use a strict greater-than comparison?**

```text
Count > highestCount
```

Only replaces the current best row when a strictly better count is found.

If another row has the same count, the earlier row remains selected.

### **Trace table**

| Row | Qualifying cells | Highest count | Best row |
| --- | ---------------- | ------------- | -------- |
| 1   | 1                | 1             | 1        |
| 2   | 2                | 2             | 2        |
| 3   | 3                | 3             | 3        |
| 4   | 2                | 3             | 3        |
| 5   | 1                | 3             | 3        |
| 6   | 6                | 6             | 6        |

### **Variable placement**

`highestCount` and `bestRow` persist across rows.

`count` resets for every row.

`value` belongs to the current cell.

## **Advanced Exercise 9: Evaluating independent energy-saving proposals**

### **Question**

A building consumes 1,000 units of electricity each month.

Two proposed energy-saving plans are being evaluated independently.

Plan A reduces consumption by 10% each month.

Plan B reduces consumption by 15% each month.

Write a reusable function that calculates the remaining monthly consumption after a specified number of reductions.

Compare both plans after three reductions.

The original consumption value must remain unchanged.

### **Solution**

```javascript
function calculateConsumption(
  initialConsumption,
  reductionPercentage,
  months
) {
  let consumption = initialConsumption;

  const reductionRate =
    reductionPercentage / 100;

  for (let month = 1; month <= months; month++) {
    const reduction =
      consumption * reductionRate;

    consumption -= reduction;
  }

  return consumption;
}

const initialConsumption = 1000;

const planA = calculateConsumption(
  initialConsumption,
  10,
  3
);

const planB = calculateConsumption(
  initialConsumption,
  15,
  3
);

console.log(planA);
console.log(planB);
console.log(initialConsumption);
```

Expected mathematical output:

```text
729
614.125
1000
```

### **Trace table**

| Stage   | Plan A | Plan B  |
| --- | --- | --- |
| Initial | 1000   | 1000    |
| Month 1 | 900    | 850     |
| Month 2 | 810    | 722.5   |
| Month 3 | 729    | 614.125 |

### **Explanation**

The consumption variable is local to each invocation.

Consequently, evaluating Plan A does not affect the starting value used by Plan B.

This exercise reinforces the earlier changing-state pattern while introducing independent scenario evaluation.

## **Advanced Exercise 10: Designing a reusable tournament ranking calculation**

### **Question**

A tournament has a specified number of teams.

Each team participates in a specified number of rounds.

For this programming exercise, the score of a team in a round is calculated using:

```text
(team * round) % 7 + 1
```

Write two functions:

1. Calculate the total score of an individual team.
2. Return the team number with the highest total score.

If teams have equal scores, select the earliest team.

Assume at least one team and one round.

### **Solution**

```javascript
function calculateTeamScore(team, rounds) {
  let totalScore = 0;

  for (let round = 1; round <= rounds; round++) {
    const score = (team * round) % 7 + 1;

    totalScore += score;
  }

  return totalScore;
}

function findWinningTeam(teams, rounds) {
  let winningTeam = 1;

  let highestScore = -1;

  for (let team = 1; team <= teams; team++) {
    const total = calculateTeamScore(
      Team,
      Rounds
    );

    if (total > highestScore) {
      highestScore = total;

      winningTeam = team;
    }
  }

  return winningTeam;
}

console.log(findWinningTeam(4, 3));
```

Output:

```text
2
```

### **Detailed expression decomposition**

```javascript
const score = (team * round) % 7 + 1;
```

For Team 2, Round 3:

```javascript
const score = (2 * 3) % 7 + 1;
```

Becomes:

```javascript
const score = 6 % 7 + 1;
```

Produces:

```javascript
const score = 7;
```

### **Complete trace table**

| Team | Round 1 | Round 2 | Round 3 | Total |
| ---- | ------- | ------- | ------- | ----- |
| 1    | 2       | 3       | 4       | 9     |
| 2    | 3       | 5       | 7       | 15    |
| 3    | 4       | 7       | 3       | 14    |
| 4    | 5       | 2       | 6       | 13    |

### **Search trace**

| Team | Total | Highest score | Winning team |
| ---- | ----- | ------------- | ------------ |
| 1    | 9     | 9             | 1            |
| 2    | 15    | 15            | 2            |
| 3    | 14    | 15            | 2            |
| 4    | 13    | 15            | 2            |

The function returns Team 2.

### **Concepts combined**

| Concept              | Application                           |
| --- | --- |
| Function scope       | Independent team calculations         |
| Variable lifetime    | Reset total for each team             |
| Accumulation         | Calculate round totals                |
| Maximum tracking     | Identify highest score                |
| Parameters           | Configure teams and rounds            |
| Return values        | Communicate calculated scores         |
| Function cooperation | Reuse the individual team calculation |
| Block scope          | Limit temporary variables             |

# **16. Summary and Mastery Assessment**

## **16.1 Essential scope patterns**

### **Global or enclosing variable**

```javascript
let value = 10;

function display() {
  console.log(value);
}
```

### **Local variable**

```javascript
function calculate() {
  let result = 50;

  return result;
}
```

### **Block-scoped variable**

```javascript
if (condition) {
  let temporary = 10;
}
```

### **Parameter binding**

```javascript
function calculate(number) {
  return number * 2;
}
```

### **Shadowing**

```javascript
let number = 10;

function demonstrate() {
  let number = 20;
}
```

### **Persistent external state**

```javascript
let count = 0;

function increment() {
  Count++;

  return count;
}
```

### **Independent local state**

```javascript
function calculate() {
  let count = 0;

  Count++;

  return count;
}
```

### **State preserved across loop iterations**

```javascript
let total = 0;

for (let i = 1; i <= 5; i++) {
  Total += i;
}
```

### **State reset for every iteration**

```javascript
for (let i = 1; i <= 5; i++) {
  const square = i * i;

  console.log(square);
}
```

## **16.2 Essential principles**

| Principle                                          | Explanation                                             |
| -------------------------------------------------- | ------------------------------------------------------- |
| Scope controls accessibility                       | A binding can only be resolved from appropriate regions |
| Inner scopes can access outer bindings             | Lookup proceeds through lexical enclosing scopes        |
| Outer scopes cannot directly access inner bindings | Local declarations remain within their scope            |
| Functions use lexical scope                        | Definition location determines enclosing scopes         |
| Parameters introduce local bindings                | Arguments initialize them during invocation             |
| Shadowing creates a separate binding               | It does not automatically modify the outer variable     |
| Local bindings are fresh per invocation            | Independent calculations can start from fresh state     |
| External state can persist                         | Repeated invocations can modify shared information      |
| let and const are block scoped                     | They respect ordinary block boundaries                  |
| var is not block scoped                            | Its scope differs from modern declarations              |
| const prevents reassignment                        | It can still hold a newly calculated value              |
| Initialization order matters                       | Accessing uninitialized lexical bindings causes errors  |
| Variable placement determines reset behaviour      | Declarations must match the required lifetime           |
| Return communicates values                         | It does not expose local variable bindings              |
| Explicit dependencies improve predictability       | Parameters make required inputs visible                 |

## **16.3 Selecting the appropriate variable placement**

**What is the variableâ€™s responsibility?**

Must its state persist between function invocations?

Yes

Use controlled enclosing state or explicitly pass and return state.

No

Declare within the function.

Must its value persist across loop iterations?

Yes

Declare outside the relevant loop.

No

Declare inside the relevant loop or block.

Does the binding require reassignment?

Yes

`let`

No

`const`

## **16.4 Mastery checklist**

You should be able to complete these tasks independently before progressing.

### **Unit 03 mastery**

## **0/25**

Explain scope and variable lifetime.

Distinguish global, function and block scope.

Identify accessible and inaccessible variables.

Explain why local variables cannot be directly accessed outside a function.

Understand parameters as local bindings.

Trace variable lookup through nested scopes.

Explain lexical scope.

Distinguish definition location from invocation location.

Recognize variable shadowing.

Distinguish shadowing from reassignment.

Explain why local variables reset between invocations.

Preserve state between function invocations when required.

Choose appropriate variable placement in loops.

Choose appropriate variable placement in nested loops.

Distinguish persistent and temporary loop state.

Select between let and const.

Understand the scope behaviour of var.

Explain hoisting without assuming code is literally moved.

Understand the temporal dead zone.

Identify initialization-related ReferenceErrors.

Recognize unintended external dependencies.

Separate calculation from state modification.

Design independent reusable functions.

Debug scope-related errors.

Solve unfamiliar integrated problems using appropriate variable placement.

25 objectives remaining.

## **16.5 What you should understand beyond syntax**

The objective of learning scope is not merely understanding the difference between:

```javascript
let
const
var
```

It is developing the ability to determine:

- Where information belongs.
- Which operations require access to it.
- When its value should be initialized.
- When its value should reset.
- How long its state should persist.
- Whether different calculations should share information.
- Whether a function should modify external state.
- How variables can be organized to make a program predictable.

Correct variable placement is a fundamental problem-solving skill.

As programs become larger, understanding scope becomes increasingly important for designing functions that cooperate without accidentally interfering with one another.

## **Module Progress**

### **JavaScript Functions**

3 of 8 core units

Unit 01

Function Fundamentals, Parameters and Arguments

Unit 02

Return Values and Function Outputs

Unit 03

Scope and Variable Lifetime

Current

Unit 04

Function Interaction and Execution

Next

Unit 05

Function Expressions and Arrow Functions

Unit 06

Higher-Order Functions and Callbacks

Unit 07

Closures

Unit 08

Function Problem-Solving, Testing and Debugging

**Previous:** Unit 02 â€” Return Values and Function Outputs.

**Next:** Unit 04 â€” Function Interaction and Execution.

[Back to Table of Contents](#table-of-contents)

### **Teaching methodology applied**

This unit introduces new problem structures involving lexical variable resolution, temporary configuration, persistent state, progressive charging, nested-loop variable placement, independent scenario evaluation and initialization errors.

Earlier concepts have been deliberately reused where they support understanding of scope and lifetime. The number of examples varies according to the importance and complexity of each concept.

All independent exercise solutions have been expanded directly into the notes to prevent their omission during Markdown conversion.

Most examples assume valid inputs of the specified types unless validation is explicitly required. The teaching code deliberately avoids arrays, objects, function expressions, callbacks and closures until their respective units.
