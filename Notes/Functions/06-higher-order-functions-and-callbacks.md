# Module 2: JavaScript Functions

## Unit 06: Higher-Order Functions and Callbacks

In the previous unit, we learned that JavaScript functions are values. We assigned functions to variables, copied function references, selected functions conditionally and created arrow functions.

We will now extend that knowledge by learning how to:

- Pass functions as arguments to other functions.

- Receive functions through parameters.

- Execute functions received as arguments.

- Return functions from other functions.

- Design reusable processing operations.

- Separate processing logic from processing behaviour.

Higher-order functions and callbacks are particularly important because they form the foundation for array methods, event handling and asynchronous JavaScript.

We will concentrate on synchronous callbacks using ordinary variables, conditions, loops and functions, without introducing array methods or DOM operations prematurely.

[Previous: Unit 05 - Function Expressions and Arrow Functions](05-function-expressions-and-arrow-functions.md) | [Next: Unit 07 - Closures](07-closures.md)

## Table of Contents

1. [Introduction to Higher-Order Functions](#1-introduction-to-higher-order-functions)
2. [Passing Functions as Arguments](#2-passing-functions-as-arguments)
3. [Understanding Callbacks](#3-understanding-callbacks)
4. [Callback Parameters and Arguments](#4-callback-parameters-and-arguments)
5. [Callback Return Values](#5-callback-return-values)
6. [Inline Callbacks](#6-inline-callbacks)
7. [Executing Callbacks Conditionally](#7-executing-callbacks-conditionally)
8. [Executing Callbacks Repeatedly](#8-executing-callbacks-repeatedly)
9. [Multiple Callback Functions](#9-multiple-callback-functions)
10. [Returning Functions](#10-returning-functions)
11. [Reusable Higher-Order Function Patterns](#11-reusable-higher-order-function-patterns)
12. [Integrated Problem-Solving](#12-integrated-problem-solving)
13. [Common Errors and Debugging](#13-common-errors-and-debugging)
14. [Independent Exercises and Solutions](#14-independent-exercises-and-solutions)
15. [Summary and Mastery Assessment](#15-summary-and-mastery-assessment)

# 1. Introduction to Higher-Order Functions

## 1.1 Understanding higher-order functions

A higher-order function is a function that:

- Receives one or more functions as arguments.

- Returns a function.

- Or performs both operations.

Consider an ordinary function:

```javascript
function double(number) {
  return number * 2;
}

console.log(double(5));
```

Output:

```text
10
```

The function receives a number and returns a number.

Now consider:

```javascript
function execute(operation) {
  return operation(5);
}

function double(number) {
  return number * 2;
}

console.log(execute(double));
```

Output:

```text
10
```

The function execute receives another function as its argument.

Therefore, execute is a higher-order function.

## 1.2 Why higher-order functions are useful

Suppose we have three functions.

```javascript
function processSquare(number) {
  console.log("Processing started");
  console.log(number * number);
  console.log("Processing finished");
}

function processCube(number) {
  console.log("Processing started");
  console.log(number * number * number);
  console.log("Processing finished");
}

function processDouble(number) {
  console.log("Processing started");
  console.log(number * 2);
  console.log("Processing finished");
}
```

Notice that the processing structure is repeated.

Only the calculation changes.

We can separate the common processing structure from the calculation.

```javascript
function processNumber(number, operation) {
  console.log("Processing started");

  console.log(operation(number));

  console.log("Processing finished");
}

const square = number => number * number;

const cube = number => number * number * number;

const double = number => number * 2;

processNumber(5, square);
processNumber(5, cube);
processNumber(5, double);
```

Output:

```text
Processing started
25
Processing finished
Processing started
125
Processing finished
Processing started
10
Processing finished
```

The processing function remains unchanged even when the calculation changes.

This is one of the most important benefits of higher-order functions.

## 1.3 Processing structure versus processing behaviour

| **Responsibility**            | **Function**  |
|-------------------------------|---------------|
| Organize the processing steps | processNumber |
| Calculate a square            | square        |
| Calculate a cube              | cube          |
| Double a number               | double        |

The higher-order function controls the general workflow.

The supplied function controls a particular operation within that workflow.

# 2. Passing Functions as Arguments

## 2.1 Functions as ordinary argument values

Previously, we passed primitive values as arguments.

```javascript
function display(value) {
  console.log(value);
}

display(50);
display("Hello");
display(true);
```

A function value can also be passed as an argument.

```javascript
function inspect(value) {
  console.log(typeof value);
}

const calculate = number => number * 2;

inspect(calculate);
```

Output:

```javascript
function
```

The parameter value receives the function itself.

## 2.2 Receiving and invoking a function

```javascript
function perform(operation) {
  operation();
}

function announce() {
  console.log("System ready");
}

perform(announce);
```

Output:

```text
System ready
```

### Expression decomposition

```text
perform(announce);
```

The argument announce evaluates to a function value.

```javascript
function perform(operation)
```

The parameter operation receives that function value.

```text
operation();
```

Invokes the received function.

In this particular invocation, it executes announce.

### Trace table

| **Step** | **Operation**            | **Result**            |
|----------|--------------------------|-----------------------|
| 1        | Create announce          | Function available    |
| 2        | Invoke perform(announce) | Function passed       |
| 3        | Initialize operation     | Holds announce        |
| 4        | Invoke operation()       | Executes announce     |
| 5        | Execute function body    | Displays System ready |

## Example 1 â€” Beginner: Museum announcement system

### Question

A museum has two announcements:

- A welcome announcement.

- A closing announcement.

Create a higher-order function that receives an announcement function and executes it between opening and closing separator lines.

### Solution

```javascript
function broadcast(announcement) {
  console.log("----------------");

  announcement();

  console.log("----------------");
}

function welcomeVisitors() {
  console.log("Welcome to the museum.");
}

function announceClosing() {
  console.log("The museum closes in 15 minutes.");
}

broadcast(welcomeVisitors);
broadcast(announceClosing);
```

### Output

```text
----------------
Welcome to the museum.
----------------
----------------
The museum closes in 15 minutes.
----------------
```

### Detailed code explanation

```javascript
function broadcast(announcement)
```

The parameter announcement represents a function that will be supplied by the caller.

```text
announcement();
```

Executes whichever announcement was supplied.

The higher-order function does not need to know the announcement's actual message.

### Trace table

| **Invocation**             | **Parameter receives** | **Executed function** |
|----------------------------|------------------------|-----------------------|
| broadcast(welcomeVisitors) | Welcome function       | welcomeVisitors()     |
| broadcast(announceClosing) | Closing function       | announceClosing()     |

### Design reasoning

The separator formatting belongs to the broadcasting workflow.

The actual message belongs to the supplied announcement function.

Separating these responsibilities allows new announcements to be introduced without modifying broadcast.

## Example 2 â€” Intermediate: Comparing engineering measurement formulas

### Question

An engineering application calculates either:

- Mechanical work: force multiplied by distance.

- Pressure: force divided by area.

Create a higher-order function that receives two numerical values and a calculation function.

Display and return the calculated result.

### Solution

```javascript
const calculateWork = (force, distance) =>
  force * distance;

const calculatePressure = (force, area) =>
  force / area;

function evaluate(first, second, calculation) {
  const result = calculation(first, second);

  console.log("Result:", result);

  return result;
}

evaluate(200, 5, calculateWork);

evaluate(200, 5, calculatePressure);
```

### Output

```text
Result: 1000
Result: 40
```

### Expression decomposition

```text
calculation(first, second)
```

For the first invocation:

```text
evaluate(200, 5, calculateWork);
```

The parameters receive:

```text
first       = 200
second      = 5
calculation = calculateWork
```

Consequently:

```text
calculation(first, second)
```

Executes the equivalent operation:

```text
calculateWork(200, 5)
```

Which returns:

```text
200 * 5 = 1000
```

### Trace table

| **First** | **Second** | **Calculation**   | **Returned result** |
|-----------|------------|-------------------|---------------------|
| 200       | 5          | calculateWork     | 1000                |
| 200       | 5          | calculatePressure | 40                  |

### Design reasoning

The higher-order function is responsible for executing and reporting a calculation.

The supplied functions determine the mathematical relationship and the meaning of the result.

In a real engineering application, units would also need to be communicated clearly.

# 3. Understanding Callbacks

## 3.1 What is a callback?

A callback is a function supplied to another function so that the receiving function can invoke it as part of its operation.

```javascript
function greet(callback) {
  callback();
}

function displayMessage() {
  console.log("Good morning");
}

greet(displayMessage);
```

Here:

| **Function**   | **Role**                       |
|----------------|--------------------------------|
| greet          | Higher-order function          |
| displayMessage | Callback function              |
| callback       | Parameter holding the callback |
| callback()     | Callback invocation            |

A callback is not a special JavaScript syntax.

Ordinary function declarations, function expressions and arrow functions can all be used as callbacks.

## 3.2 Higher-order function versus callback

```javascript
function process(value, operation) {
  return operation(value);
}

const triple = value => value * 3;

process(10, triple);
```

process is the higher-order function.

triple is the callback supplied during this invocation.

## 3.3 Synchronous callbacks

A synchronous callback executes during the execution of the receiving function.

```javascript
function execute(callback) {
  console.log("B");

  callback();

  console.log("D");
}

console.log("A");

execute(() => console.log("C"));

console.log("E");
```

Output:

```text
A
B
C
D
E
```

The callback completes before the higher-order function continues to its next statement.

Callbacks do not automatically make JavaScript asynchronous.

We will study asynchronous callbacks in the asynchronous JavaScript module.

## Example 3 â€” Beginner: Tracing callback execution

### Question

Predict the exact output.

```javascript
function prepare(callback) {
  console.log("Preparing");

  callback();

  console.log("Preparation complete");
}

function inspect() {
  console.log("Inspecting equipment");
}

console.log("Start");

prepare(inspect);

console.log("End");
```

### Answer

```text
Start
Preparing
Inspecting equipment
Preparation complete
End
```

### Trace table

| **Step** | **Active execution** | **Output**           |
|----------|----------------------|----------------------|
| 1        | Main program         | Start                |
| 2        | prepare              | Preparing            |
| 3        | inspect              | Inspecting equipment |
| 4        | prepare resumes      | Preparation complete |
| 5        | Main program resumes | End                  |

## Example 4 â€” Intermediate: Controlled equipment operation

### Question

A testing station must perform an operation between two safety messages.

Different equipment requires different testing operations.

Create a reusable testing workflow that accepts the required operation.

### Solution

```javascript
function runTest(test) {
  console.log("Safety checks complete");

  test();

  console.log("Testing station secured");
}

const testMotor = () => {
  console.log("Checking motor rotation");
};

const testSensor = () => {
  console.log("Checking sensor response");
};

runTest(testMotor);

runTest(testSensor);
```

### Output

```text
Safety checks complete
Checking motor rotation
Testing station secured
Safety checks complete
Checking sensor response
Testing station secured
```

### Design reasoning

The workflow controls when the callback executes.

The callback controls what operation is performed.

This is a simulated programming workflow, not an actual equipment safety procedure.

# 4. Callback Parameters and Arguments

## 4.1 Passing information into callbacks

A callback can receive arguments just like any other function.

```javascript
function process(value, callback) {
  callback(value);
}

function displayReading(reading) {
  console.log("Reading:", reading);
}

process(75, displayReading);
```

Output:

```text
Reading: 75
```

Notice that there are two separate parameter relationships.

```text
process(75, displayReading)
    |
    +-- value = 75
    +-- callback = displayReading
              |
              +-- callback(value)
                        |
                        +-- reading = 75
```

The caller supplies information to the higher-order function.

The higher-order function decides which information to pass into the callback.

## 4.2 Parameter names do not need to match

```javascript
function execute(amount, operation) {
  return operation(amount);
}

const calculate = number => number * 4;

console.log(execute(20, calculate));
```

Output:

```text
80
```

The parameter amount belongs to execute.

The parameter number belongs to calculate.

Their names do not need to match because arguments are matched by position.

## Example 5 â€” Beginner: Formatting archive identifiers

### Question

An archive stores numerical document identifiers.

Different departments use different identifier formats.

Create a higher-order function that receives an identifier and a formatting callback.

### Solution

```javascript
function formatIdentifier(identifier, formatter) {
  return formatter(identifier);
}

const historicalFormat = number =>
  "HIST-" + number;

const legalFormat = number =>
  "LEGAL-" + number;

console.log(formatIdentifier(305, historicalFormat));

console.log(formatIdentifier(812, legalFormat));
```

### Output

```text
HIST-305
LEGAL-812
```

### Trace table

| **Identifier** | **Formatter**    | **Returned value** |
|----------------|------------------|--------------------|
| 305            | historicalFormat | HIST-305           |
| 812            | legalFormat      | LEGAL-812          |

## Example 6 â€” Intermediate: Providing additional information to callbacks

### Question

A sports training application calculates the performance of an athlete over several laps.

Create a higher-order function that supplies:

- The current lap number.

- The distance covered per lap.

- The cumulative distance covered.

The callback should display the supplied information.

### Solution

```javascript
function trackLaps(laps, distancePerLap, report) {
  let totalDistance = 0;

  for (let lap = 1; lap <= laps; lap++) {
    totalDistance += distancePerLap;

    report(lap, distancePerLap, totalDistance);
  }
}

function displayProgress(lap, distance, total) {
  console.log(
    "Lap:", lap,
    "Distance:", distance,
    "Total:", total
  );
}

trackLaps(4, 400, displayProgress);
```

### Output

```text
Lap: 1 Distance: 400 Total: 400
Lap: 2 Distance: 400 Total: 800
Lap: 3 Distance: 400 Total: 1200
Lap: 4 Distance: 400 Total: 1600
```

### Detailed code explanation

```javascript
let totalDistance = 0;
```

The accumulator is declared outside the loop because the cumulative distance must survive across iterations.

```text
totalDistance += distancePerLap;
```

Adds the distance covered during the current lap.

```text
report(lap, distancePerLap, totalDistance);
```

Passes three separate arguments to the callback.

The callback does not calculate the cumulative distance. It receives the already calculated value.

### Trace table

| **Lap** | **Total before** | **Distance added** | **Total after** | **Callback arguments** |
|---------|------------------|--------------------|-----------------|------------------------|
| 1       | 0                | 400                | 400             | 1, 400, 400            |
| 2       | 400              | 400                | 800             | 2, 400, 800            |
| 3       | 800              | 400                | 1200            | 3, 400, 1200           |
| 4       | 1200             | 400                | 1600            | 4, 400, 1600           |

### Design reasoning

The higher-order function owns the tracking logic.

The callback owns the reporting logic.

This allows the reporting format to change independently of the tracking calculation.

## 4.3 Callbacks may ignore supplied arguments

```javascript
function execute(callback) {
  callback(10, 20, 30);
}

execute(first => console.log(first));
```

Output:

```text
10
```

The callback declares only one parameter.

The additional arguments are not used by this callback.

This behaviour will become particularly important when studying array methods.

# 5. Callback Return Values

## 5.1 Receiving a callback's returned value

A callback may return a value to the higher-order function.

```javascript
function calculate(value, operation) {
  const result = operation(value);

  return result;
}

const square = number => number * number;

console.log(calculate(6, square));
```

Output:

```text
36
```

There are two separate return operations.

```javascript
square(6)
    |
    +-- Returns 36 to calculate
                    |
                    +-- calculate returns 36
                                    |
                                    +-- console.log displays 36
```

## 5.2 Returning from a callback does not return from its caller

```javascript
function execute(callback) {
  callback();

  console.log("Still executing");

  return 100;
}

function operation() {
  return 50;
}

console.log(execute(operation));
```

Output:

```text
Still executing
100
```

The callback's return 50 terminates the callback.

It does not terminate execute.

Furthermore, execute ignores the returned value of 50.

## Example 7 â€” Beginner: Correcting a missing return

### Question

Why does this program display undefined?

```javascript
function calculate(value, operation) {
  operation(value);
}

const convert = value => value * 60;

console.log(calculate(5, convert));
```

### Explanation

The callback returns 300.

However, the higher-order function does not return that value.

### Corrected solution

```javascript
function calculate(value, operation) {
  return operation(value);
}

const convert = value => value * 60;

console.log(calculate(5, convert));
```

### Output

```text
300
```

### Trace table

| **Operation**         | **Original program** | **Corrected program** |
|-----------------------|----------------------|-----------------------|
| Callback invocation   | Returns 300          | Returns 300           |
| Higher-order function | Ignores 300          | Returns 300           |
| Final output          | undefined            | 300                   |

## Example 8 â€” Intermediate: Measuring improvement between two observations

### Question

A performance analysis application compares an earlier measurement with a later measurement.

Different reports require different comparison operations:

- Absolute difference.

- Percentage change.

Create a higher-order function that executes the requested comparison and returns its result.

### Solution

```javascript
const difference = (before, after) =>
  after - before;

const percentageChange = (before, after) => {
  if (before === 0) {
    return null;
  }

  return (after - before) / before * 100;
};

function compareMeasurements(before, after, compare) {
  return compare(before, after);
}

console.log(compareMeasurements(80, 100, difference));

console.log(
  compareMeasurements(80, 100, percentageChange)
);

console.log(
  compareMeasurements(0, 100, percentageChange)
);
```

### Output

```text
20
25
null
```

### Expression decomposition

```text
(after - before) / before * 100
```

For the values 80 and 100:

```text
100 - 80 = 20

20 / 80 = 0.25

0.25 * 100 = 25
```

The result represents a 25% increase.

### Trace table

| **Before** | **After** | **Comparison**    | **Result** |
|------------|-----------|-------------------|------------|
| 80         | 100       | Difference        | 20         |
| 80         | 100       | Percentage change | 25         |
| 0          | 100       | Percentage change | null       |

### Design reasoning

The comparison callback determines the mathematical formula.

The higher-order function coordinates the comparison without needing to know the formula.

The percentage callback also handles its own invalid denominator.

## Example 9 â€” Advanced: Combining callback results with subsequent calculations

### Question

A document digitization service calculates a processing duration in minutes.

Different document types require different processing rates.

After calculating the processing duration, the application adds a fixed preparation time of 10 minutes and converts the complete duration into seconds.

Create a reusable higher-order function.

### Solution

```javascript
const processText = pages => pages * 2;

const processIllustrations = pages => pages * 5;

function calculateDuration(pages, estimate) {
  const processingMinutes = estimate(pages);

  const totalMinutes = processingMinutes + 10;

  return totalMinutes * 60;
}

console.log(calculateDuration(12, processText));

console.log(calculateDuration(12, processIllustrations));
```

### Output

```text
2040
4200
```

### Trace table

| **Pages** | **Processing callback** | **Processing minutes** | **Total minutes** | **Seconds** |
|-----------|-------------------------|------------------------|-------------------|-------------|
| 12        | processText             | 24                     | 34                | 2040        |
| 12        | processIllustrations    | 60                     | 70                | 4200        |

### Important principle

A higher-order function does not have to return the callback's result immediately.

It can store, transform, compare, accumulate or otherwise use that result.

# 6. Inline Callbacks

## 6.1 Passing a function declaration by reference

```javascript
function execute(number, callback) {
  return callback(number);
}

function double(number) {
  return number * 2;
}

console.log(execute(10, double));
```

## 6.2 Passing an inline function expression

```javascript
function execute(number, callback) {
  return callback(number);
}

console.log(
  execute(10, function (number) {
    return number * 2;
  })
);
```

## 6.3 Passing an inline arrow function

```javascript
function execute(number, callback) {
  return callback(number);
}

console.log(
  execute(10, number => number * 2)
);
```

All three programs display:

```text
20
```

The difference concerns where and how the callback is created.

| **Callback form**          | **Main characteristic**                       |
|----------------------------|-----------------------------------------------|
| Function reference         | Existing function supplied                    |
| Inline function expression | Function created in the argument list         |
| Inline arrow function      | Concise function created in the argument list |

## Example 10 â€” Beginner: Applying one-time mathematical operations

### Question

Create a higher-order function that accepts a numerical value and an operation.

Use inline arrow functions to calculate:

- Half the value.

- The value increased by 15.

- The remainder after division by 7.

### Solution

```javascript
function apply(value, operation) {
  return operation(value);
}

console.log(apply(50, number => number / 2));

console.log(apply(50, number => number + 15));

console.log(apply(50, number => number % 7));
```

### Output

```text
25
65
1
```

### Expression decomposition

```javascript
apply(50, number => number % 7)
```

The first argument is the number 50.

The second argument is a newly created function.

Inside apply:

```text
operation(value)
```

Invokes that function with 50.

The callback returns:

```text
50 % 7 = 1
```

## Example 11 â€” Intermediate: Creating an inline validation callback

### Question

A registration system needs to determine whether a proposed identification number satisfies a supplied validation rule.

Create a reusable validation function.

Use an inline callback to accept only identification numbers between 1000 and 9999 that are divisible by 7.

### Solution

```javascript
function validate(value, rule) {
  if (rule(value)) {
    return "Accepted";
  }

  return "Rejected";
}

const result = validate(1022, number => {
  if (number < 1000 || number > 9999) {
    return false;
  }

  return number % 7 === 0;
});

console.log(result);
```

### Output

```text
Accepted
```

### Trace table

| **Operation**                | **Result** |
|------------------------------|------------|
| 1022 \< 1000                 | false      |
| 1022 \> 9999                 | false      |
| 1022 % 7                     | 0          |
| Callback return              | true       |
| Higher-order function return | Accepted   |

### Design reasoning

An inline callback is suitable when the validation rule is used only for this particular invocation.

If the same rule is required in several places, a separately named function may be clearer.

# 7. Executing Callbacks Conditionally

A higher-order function can decide whether a callback should execute.

Passing a callback does not guarantee that it will be invoked.

```javascript
function executeIf(condition, callback) {
  if (condition) {
    callback();
  }
}
```

## Example 12 â€” Beginner: Authorized report generation

### Question

A report generation system should execute its report callback only when authorization has been granted.

### Solution

```javascript
function generateIfAuthorized(authorized, generate) {
  if (!authorized) {
    console.log("Access denied");

    return;
  }

  generate();
}

const generateReport = () => {
  console.log("Report generated");
};

generateIfAuthorized(false, generateReport);

generateIfAuthorized(true, generateReport);
```

### Output

```text
Access denied
Report generated
```

### Trace table

| **Authorized** | **Guard clause executes?** | **Callback executes?** |
|----------------|----------------------------|------------------------|
| false          | Yes                        | No                     |
| true           | No                         | Yes                    |

## Example 13 â€” Intermediate: Selecting success and failure callbacks

### Question

A simplified parcel collection system verifies a supplied collection code.

When the supplied code matches the expected code:

\- Execute a success callback.

Otherwise:

\- Execute a failure callback.

### Solution

```javascript
function verifyCode(
  suppliedCode,
  expectedCode,
  onSuccess,
  onFailure
) {
  if (suppliedCode === expectedCode) {
    onSuccess();
  } else {
    onFailure();
  }
}

const collectionApproved = () => {
  console.log("Collection approved");
};

const collectionRejected = () => {
  console.log("Invalid collection code");
};

verifyCode(
  4821,
  4821,
  collectionApproved,
  collectionRejected
);

verifyCode(
  1234,
  4821,
  collectionApproved,
  collectionRejected
);
```

### Output

```text
Collection approved
Invalid collection code
```

### Detailed code explanation

```text
onSuccess
```

Receives the function responsible for handling successful verification.

```text
onFailure
```

Receives the function responsible for handling unsuccessful verification.

```text
if (suppliedCode === expectedCode)
```

Determines which callback executes.

### Interactive exploration

Expected collection code: 4821Supplied code

Comparison result

true

Executed callback

## onSuccess()

Collection approved

### Design reasoning

The verification function controls the decision.

The callbacks control the responses to that decision.

This is a teaching example rather than a secure authentication implementation.

## Example 14 â€” Advanced: Reporting threshold crossings

### Question

A simulated environmental monitoring system measures a quantity at regular intervals.

The initial reading is 40 units. Each interval increases the reading by 15 units.

Create a function that:

1.  Calculates each reading.

2.  Invokes an alert callback only when the reading crosses from below 80 to 80 or above.

3.  Passes the previous reading, current reading and interval number to the callback.

4.  Returns the final reading.

### Solution

```javascript
function monitor(
  initial,
  increase,
  intervals,
  threshold,
  onCrossing
) {
  let current = initial;

  for (let interval = 1; interval <= intervals; interval++) {
    const previous = current;

    current += increase;

    if (
      previous < threshold &&
      current >= threshold
    ) {
      onCrossing(previous, current, interval);
    }
  }

  return current;
}

function displayAlert(previous, current, interval) {
  console.log(
    "Threshold crossed:",
    previous,
    "to",
    current,
    "at interval",
    interval
  );
}

const finalReading = monitor(
  40,
  15,
  5,
  80,
  displayAlert
);

console.log("Final reading:", finalReading);
```

### Output

```text
Threshold crossed: 70 to 85 at interval 3
Final reading: 115
```

### Expression decomposition

```text
previous < threshold &&
current >= threshold
```

Both conditions must be true.

The first condition ensures that the previous reading was below the threshold.

The second condition ensures that the current reading has reached or exceeded the threshold.

This detects a transition rather than merely detecting a high reading.

### Trace table

| **Interval** | **Previous** | **Current** | **Crossing?** | **Callback executes?** |
|--------------|--------------|-------------|---------------|------------------------|
| 1            | 40           | 55          | false         | No                     |
| 2            | 55           | 70          | false         | No                     |
| 3            | 70           | 85          | true          | Yes                    |
| 4            | 85           | 100         | false         | No                     |
| 5            | 100          | 115         | false         | No                     |

### Design reasoning

Using only:

```text
current >= threshold
```

Would execute the callback during intervals 3, 4 and 5.

The requirements specify a threshold crossing, not repeated notification while above the threshold.

The previous value is therefore necessary.

# 8. Executing Callbacks Repeatedly

## 8.1 Combining callbacks with loops

A higher-order function can invoke a callback multiple times.

```javascript
function repeat(times, callback) {
  for (let i = 1; i <= times; i++) {
    callback(i);
  }
}

repeat(3, number => console.log(number));
```

Output:

```text
1
2
3
```

The higher-order function controls repetition.

The callback controls what happens during each repetition.

## Example 15 â€” Beginner: Generating numbered exhibition labels

### Question

An exhibition needs numbered labels for its display stands.

Create a higher-order function that visits consecutive numbers and invokes a supplied callback for each number.

### Solution

```javascript
function visitRange(start, end, visit) {
  for (let number = start; number <= end; number++) {
    visit(number);
  }
}

visitRange(101, 105, number => {
  console.log("Stand-" + number);
});
```

### Output

```text
Stand-101
Stand-102
Stand-103
Stand-104
Stand-105
```

### Trace table

| **Iteration** | **Number** | **Callback output** |
|---------------|------------|---------------------|
| 1             | 101        | Stand-101           |
| 2             | 102        | Stand-102           |
| 3             | 103        | Stand-103           |
| 4             | 104        | Stand-104           |
| 5             | 105        | Stand-105           |

## Example 16 â€” Intermediate: Generating a repayment progress report

### Question

A simplified interest-free repayment plan begins with an outstanding balance.

A fixed amount is deducted during each payment period.

Create a higher-order function that:

- Continues until the balance reaches zero.

- Prevents the final payment from exceeding the outstanding balance.

- Invokes a callback after every payment.

- Supplies the period, actual payment and remaining balance.

- Returns the number of payment periods.

### Solution

```javascript
function simulateRepayment(balance, payment, report) {
  if (payment <= 0 || balance < 0) {
    return null;
  }

  let period = 0;

  while (balance > 0) {
    let actualPayment = payment;

    if (actualPayment > balance) {
      actualPayment = balance;
    }

    balance -= actualPayment;

    period++;

    report(period, actualPayment, balance);
  }

  return period;
}

const displayPayment = (period, payment, balance) => {
  console.log(period, payment, balance);
};

const periods = simulateRepayment(
  950,
  300,
  displayPayment
);

console.log("Periods:", periods);
```

### Output

```text
1 300 650
2 300 350
3 300 50
4 50 0
Periods: 4
```

### Detailed code explanation

```text
while (balance > 0)
```

The number of repetitions depends on the remaining balance.

A while loop is appropriate because the termination condition is expressed directly through that balance.

```javascript
let actualPayment = payment;
```

Creates a new payment value for each iteration.

```text
if (actualPayment > balance) {
  actualPayment = balance;
}
```

Prevents overpayment during the final period.

```text
report(period, actualPayment, balance);
```

Allows the caller to determine how each payment is reported.

### Trace table

| **Period** | **Balance before** | **Actual payment** | **Balance after** |
|------------|--------------------|--------------------|-------------------|
| 1          | 950                | 300                | 650               |
| 2          | 650                | 300                | 350               |
| 3          | 350                | 300                | 50                |
| 4          | 50                 | 50                 | 0                 |

## Example 17 â€” Advanced: Stopping repetition according to a callback

### Question

A numerical testing program examines consecutive integers.

The supplied callback determines whether a number satisfies a stopping condition.

Create a higher-order function that returns the first number satisfying the condition.

Return -1 if no number qualifies.

### Solution

```javascript
function findFirst(start, end, condition) {
  for (let number = start; number <= end; number++) {
    if (condition(number)) {
      return number;
    }
  }

  return -1;
}

const isMultipleOfSeven = number =>
  number % 7 === 0;

const isSpecialNumber = number =>
  number % 4 === 0 &&
  number % 6 === 0;

console.log(findFirst(15, 30, isMultipleOfSeven));

console.log(findFirst(13, 30, isSpecialNumber));

console.log(findFirst(1, 5, isMultipleOfSeven));
```

### Output

```text
21
24
-1
```

### Trace table

For findFirst(15, 30, isMultipleOfSeven):

| **Number** | **Remainder after division by 7** | **Callback return** | **Action** |
|------------|-----------------------------------|---------------------|------------|
| 15         | 1                                 | false               | Continue   |
| 16         | 2                                 | false               | Continue   |
| 17         | 3                                 | false               | Continue   |
| 18         | 4                                 | false               | Continue   |
| 19         | 5                                 | false               | Continue   |
| 20         | 6                                 | false               | Continue   |
| 21         | 0                                 | true                | Return 21  |

### Design reasoning

This function generalizes the searching pattern learned in the loops module.

Previously, the search condition was written directly inside the loop.

Now the search condition is supplied by the caller.

The searching algorithm can therefore be reused for many different conditions.

# 9. Multiple Callback Functions

A higher-order function can receive more than one callback.

Each callback can represent a different responsibility.

## Example 18 â€” Beginner: Combining two transformations

### Question

Create a higher-order function that applies one transformation to a value and then applies a second transformation to the first result.

### Solution

```javascript
function transformTwice(value, first, second) {
  const intermediate = first(value);

  return second(intermediate);
}

const double = number => number * 2;

const addFive = number => number + 5;

console.log(transformTwice(10, double, addFive));

console.log(transformTwice(10, addFive, double));
```

### Output

```text
25
30
```

### Trace table

| **Initial** | **First callback** | **Intermediate** | **Second callback** | **Final** |
|-------------|--------------------|------------------|---------------------|-----------|
| 10          | Double             | 20               | Add five            | 25        |
| 10          | Add five           | 15               | Double              | 30        |

### Interactive exploration

Initial value

## 10

Double firstAdd five first

# 10

first(value): Multiply by 2

# 20

second(intermediate): Add 5

# 25

### Important principle

The order in which callbacks execute can affect the final result.

## Example 19 â€” Intermediate: Validating and formatting an accession number

### Question

A library archive accepts accession numbers between 100 and 999.

Create a higher-order function that:

1.  Receives a validation callback.

2.  Receives a formatting callback.

3.  Validates the supplied number.

4.  Returns null if validation fails.

5.  Otherwise, returns the formatted identifier.

### Solution

```javascript
function processIdentifier(number, validate, format) {
  if (!validate(number)) {
    return null;
  }

  return format(number);
}

const isValidIdentifier = number =>
  number >= 100 && number <= 999;

const formatIdentifier = number =>
  "ARCHIVE-" + number;

console.log(
  processIdentifier(
    450,
    isValidIdentifier,
    formatIdentifier
  )
);

console.log(
  processIdentifier(
    25,
    isValidIdentifier,
    formatIdentifier
  )
);
```

### Output

```text
ARCHIVE-450
null
```

### Trace table

| **Number** | **Validation return** | **Formatter executes?** | **Final result** |
|------------|-----------------------|-------------------------|------------------|
| 450        | true                  | Yes                     | ARCHIVE-450      |
| 25         | false                 | No                      | null             |

### Design reasoning

Validation and formatting are separate responsibilities.

A rejected number never reaches the formatting operation.

## Example 20 â€” Advanced: Comparing competing evaluation strategies

### Question

A research application evaluates a candidate numerical value using two different scoring formulas.

The program must:

- Calculate both scores.

- Return "First" if the first score is higher.

- Return "Second" if the second score is higher.

- Return "Equal" when both scores match.

The scoring formulas must be supplied as callbacks.

### Solution

```javascript
function compareStrategies(value, first, second) {
  const firstScore = first(value);

  const secondScore = second(value);

  if (firstScore > secondScore) {
    return "First";
  }

  if (secondScore > firstScore) {
    return "Second";
  }

  return "Equal";
}

const linearScore = value => value * 5;

const quadraticScore = value => value * value;

console.log(
  compareStrategies(3, linearScore, quadraticScore)
);

console.log(
  compareStrategies(5, linearScore, quadraticScore)
);

console.log(
  compareStrategies(8, linearScore, quadraticScore)
);
```

### Output

```text
First
Equal
Second
```

### Trace table

| **Value** | **Linear score** | **Quadratic score** | **Returned result** |
|-----------|------------------|---------------------|---------------------|
| 3         | 15               | 9                   | First               |
| 5         | 25               | 25                  | Equal               |
| 8         | 40               | 64                  | Second              |

### Design reasoning

The comparison algorithm does not depend on either scoring formula.

Any compatible scoring function can be supplied without rewriting the comparison.

# 10. Returning Functions

## 10.1 Returning a function value

Because functions are values, a function can return another function.

```javascript
function getOperation() {
  return function (number) {
    return number * 2;
  };
}

const operation = getOperation();

console.log(operation(10));
```

Output:

```text
20
```

### Expression decomposition

```text
getOperation()
```

Invokes the outer function.

The outer function returns a function value.

```javascript
const operation = getOperation();
```

Stores the returned function.

```text
operation(10)
```

Invokes the returned function with the argument 10.

## 10.2 Returning a function versus returning its result

```javascript
const double = number => number * 2;

function getFunction() {
  return double;
}

function getResult() {
  return double(10);
}
```

| **Invocation** | **Returned value** |
|----------------|--------------------|
| getFunction()  | Function value     |
| getResult()    | Number 20          |

## Example 21 â€” Beginner: Returning a selected formatting function

### Question

A communication application supports two message formats:

- "warning" adds "WARNING: " before a message.

- "notice" adds "NOTICE: " before a message.

Create a function that returns the appropriate formatting function.

### Solution

```javascript
const warning = message =>
  "WARNING: " + message;

const notice = message =>
  "NOTICE: " + message;

function getFormatter(mode) {
  if (mode === "warning") {
    return warning;
  }

  if (mode === "notice") {
    return notice;
  }

  return null;
}

const format = getFormatter("warning");

if (format !== null) {
  console.log(format("Storage almost full"));
}
```

### Output

```text
WARNING: Storage almost full
```

### Trace table

| **Operation**                 | **Result**               |
|-------------------------------|--------------------------|
| getFormatter("warning")       | Returns warning function |
| Initialize format             | Holds warning            |
| format !== null               | true                     |
| format("Storage almost full") | Formatted message        |

## Example 22 â€” Intermediate: Selecting a numerical processing rule

### Question

A mathematical program supports three rules:

- "successor" returns the next integer.

- "predecessor" returns the previous integer.

- "opposite" reverses the sign of a number.

Create a function that returns the requested operation.

Use the returned operation repeatedly.

### Solution

```javascript
const successor = number => number + 1;

const predecessor = number => number - 1;

const opposite = number => -number;

function selectOperation(mode) {
  if (mode === "successor") {
    return successor;
  }

  if (mode === "predecessor") {
    return predecessor;
  }

  if (mode === "opposite") {
    return opposite;
  }

  return null;
}

const operation = selectOperation("opposite");

if (operation !== null) {
  for (let number = -2; number <= 2; number++) {
    console.log(number, operation(number));
  }
}
```

### Output

```text
-2 2
-1 1
0 -0
1 -1
2 -2
```

JavaScript supports negative zero, so negating zero produces -0, although some display environments may represent it as 0.

### Trace table

| **Number** | **Selected function** | **Returned value** |
|------------|-----------------------|--------------------|
| -2         | opposite              | 2                  |
| -1         | opposite              | 1                  |
| 0          | opposite              | -0                 |
| 1          | opposite              | -1                 |
| 2          | opposite              | -2                 |

### Design reasoning

The function-selection responsibility has been extracted into a separate function.

Other parts of the application can request an operation without implementing their own selection conditions.

## 10.3 Invoking a returned function immediately

```javascript
function getOperation() {
  return number => number * 3;
}

console.log(getOperation()(5));
```

Output:

```text
15
```

### Expression decomposition

```text
getOperation()(5)
```

The first pair of parentheses invokes getOperation.

The returned value is a function.

The second pair of parentheses invokes that returned function with 5.

The expression is equivalent to:

```javascript
const operation = getOperation();

console.log(operation(5));
```

Returning functions that retain access to variables from their creation environment will be studied in Unit 07: Closures.

# 11. Reusable Higher-Order Function Patterns

This section is particularly important for developing practical programming proficiency.

We will generalize previously learned loop patterns by supplying their variable behaviour through callbacks.

## 11.1 Traversal pattern

Visit every value and perform an operation.

```javascript
function forEachNumber(start, end, action) {
  for (let number = start; number <= end; number++) {
    action(number);
  }
}
```

Usage:

```javascript
forEachNumber(1, 4, number => {
  console.log(number * number);
});
```

Output:

```text
1
4
9
16
```

The callback's returned value is not used.

## 11.2 Counting pattern

Count values satisfying a supplied condition.

```javascript
function countWhere(start, end, condition) {
  let count = 0;

  for (let number = start; number <= end; number++) {
    if (condition(number)) {
      count++;
    }
  }

  return count;
}
```

Usage:

```javascript
console.log(
  countWhere(1, 20, number => number % 3 === 0)
);
```

Output:

```text
6
```

### Expression decomposition

```text
if (condition(number))
```

The callback evaluates the current number.

If its returned value is truthy, the counter increases.

For these teaching examples, our condition callbacks return actual Boolean values.

## 11.3 Transformation and accumulation pattern

```javascript
function sumTransformed(start, end, transform) {
  let total = 0;

  for (let number = start; number <= end; number++) {
    total += transform(number);
  }

  return total;
}
```

Usage:

```javascript
console.log(
  sumTransformed(1, 4, number => number * number)
);
```

Output:

```text
30
```

### Trace table

| **Number** | **Transformed value** | **Total before** | **Total after** |
|------------|-----------------------|------------------|-----------------|
| 1          | 1                     | 0                | 1               |
| 2          | 4                     | 1                | 5               |
| 3          | 9                     | 5                | 14              |
| 4          | 16                    | 14               | 30              |

## 11.4 Any-match pattern

Determine whether at least one value satisfies a condition.

```javascript
function anyMatch(start, end, condition) {
  for (let number = start; number <= end; number++) {
    if (condition(number)) {
      return true;
    }
  }

  return false;
}
```

Usage:

```javascript
console.log(
  anyMatch(10, 15, number => number % 7 === 0)
);

console.log(
  anyMatch(1, 5, number => number % 7 === 0)
);
```

Output:

```text
true
false
```

The function stops as soon as a qualifying value is found.

## 11.5 All-match pattern

Determine whether every value satisfies a condition.

```javascript
function allMatch(start, end, condition) {
  for (let number = start; number <= end; number++) {
    if (!condition(number)) {
      return false;
    }
  }

  return true;
}
```

Usage:

```javascript
console.log(
  allMatch(10, 15, number => number > 5)
);

console.log(
  allMatch(10, 15, number => number < 13)
);
```

Output:

```text
true
false
```

### Comparing any-match and all-match

| **Characteristic**  | **Any-match**      | **All-match**       |
|---------------------|--------------------|---------------------|
| Success requirement | At least one match | Every value matches |
| Early return        | true               | false               |
| Return after loop   | false              | true                |
| Empty range         | false              | true                |

An empty range contains no matching value and also contains no value that violates the all-match condition.

## Example 23 â€” Advanced: Generalizing accumulation

### Question

Create a higher-order function that processes consecutive integers and updates an accumulated result using a callback.

The callback must receive:

- The current accumulated result.

- The current number.

The caller should also supply the initial accumulated result.

Use the function to calculate:

1.  The sum of integers from 1 to 5.

2.  The product of integers from 1 to 5.

3.  The sum of squared integers from 1 to 5.

### Solution

```javascript
function accumulate(start, end, initial, combine) {
  let result = initial;

  for (let number = start; number <= end; number++) {
    result = combine(result, number);
  }

  return result;
}

const add = (total, number) =>
  total + number;

const multiply = (product, number) =>
  product * number;

const addSquare = (total, number) =>
  total + number * number;

console.log(accumulate(1, 5, 0, add));

console.log(accumulate(1, 5, 1, multiply));

console.log(accumulate(1, 5, 0, addSquare));
```

### Output

```text
15
120
55
```

### Detailed expression decomposition

```text
result = combine(result, number);
```

This statement performs three operations:

1.  Passes the existing accumulated result into the callback.

2.  Passes the current number into the callback.

3.  Stores the callback's returned value as the new accumulated result.

For multiplication:

```text
accumulate(1, 5, 1, multiply)
```

The first iteration executes:

```text
result = multiply(1, 1);
```

The second iteration executes:

```text
result = multiply(1, 2);
```

The third iteration executes:

```text
result = multiply(2, 3);
```

### Trace table

| **Number** | **Sum** | **Product** | **Sum of squares** |
|------------|---------|-------------|--------------------|
| Initial    | 0       | 1           | 0                  |
| 1          | 1       | 1           | 1                  |
| 2          | 3       | 2           | 5                  |
| 3          | 6       | 6           | 14                 |
| 4          | 10      | 24          | 30                 |
| 5          | 15      | 120         | 55                 |

### Why the initial value matters

For addition, zero is appropriate.

```text
0 + number = number
```

For multiplication, one is appropriate.

```text
1 * number = number
```

Starting a product at zero would cause every subsequent result to remain zero.

### Interactive accumulation explorer

SumProductSum of squares

Ending number

**5**

Initial accumulator: 0

| Number | Before | Callback result |
|--------|--------|-----------------|
| 1      | 0      | 1               |
| 2      | 1      | 3               |
| 3      | 3      | 6               |
| 4      | 6      | 10              |
| 5      | 10     | 15              |

Final returned result

# 15

### Design reasoning

This is a significant generalization of ordinary accumulation.

The higher-order function controls traversal and state updates.

The callback determines how the state changes.

This prepares us for understanding the array method reduce() later.

## 11.6 Relationship to future array methods

| **Current higher-order pattern** | **Related future array method** |
|----------------------------------|---------------------------------|
| Traversal                        | forEach()                       |
| Transformation                   | map()                           |
| Conditional selection            | filter()                        |
| Searching                        | find()                          |
| Any-match                        | some()                          |
| All-match                        | every()                         |
| General accumulation             | reduce()                        |

We are learning the underlying programming logic now, rather than memorizing array method syntax before understanding callbacks.

# 12. Integrated Problem-Solving

## Example 24 â€” Advanced: Designing a configurable experimental sampling system

### Question

A research facility conducts experiments over a sequence of numbered trials.

Different experiments require different:

- Trial selection rules.

- Measurement calculations.

- Reporting formats.

Create a reusable higher-order function that:

1.  Visits trials from 1 to a specified limit.

2.  Uses a callback to determine whether a trial should be sampled.

3.  Uses another callback to calculate its measurement.

4.  Invokes a reporting callback for each sampled trial.

5.  Calculates the average measurement.

6.  Returns null if no trials are sampled.

For the first experiment:

- Sample trials divisible by 3.

- Calculate the measurement using trial \* trial + 10.

- Display each sampled trial and its measurement.

### Expected results

| **Trial** | **Sampled?** | **Measurement** |
|-----------|--------------|-----------------|
| 1         | No           | â€”               |
| 2         | No           | â€”               |
| 3         | Yes          | 19              |
| 4         | No           | â€”               |
| 5         | No           | â€”               |
| 6         | Yes          | 46              |
| 7         | No           | â€”               |
| 8         | No           | â€”               |
| 9         | Yes          | 91              |

The expected average is 52.

## 12.1 Problem decomposition

```text
Run experiment
|
+-- Receive trial limit
|
+-- Receive sampling rule
|
+-- Receive measurement calculation
|
+-- Receive reporting operation
|
+-- Initialize count and total
|
+-- Visit each trial
|   |
|   +-- Check sampling rule
|   |
|   +-- Skip rejected trial
|   |
|   +-- Calculate measurement
|   |
|   +-- Update count
|   |
|   +-- Update total
|   |
|   +-- Report sampled trial
|
+-- Handle empty result
|
+-- Return average
```

## 12.2 Designing the callbacks

### Sampling callback

```javascript
const selectThirdTrial = trial =>
  trial % 3 === 0;
```

### Measurement callback

```javascript
const calculateMeasurement = trial =>
  trial * trial + 10;
```

### Reporting callback

```javascript
function displaySample(trial, measurement) {
  console.log(
    "Trial:", trial,
    "Measurement:", measurement
  );
}
```

Each callback has a separate responsibility.

## 12.3 Complete solution

```javascript
function runExperiment(
  trials,
  shouldSample,
  measure,
  report
) {
  let count = 0;
  let total = 0;

  for (let trial = 1; trial <= trials; trial++) {
    if (!shouldSample(trial)) {
      continue;
    }

    const measurement = measure(trial);

    count++;
    total += measurement;

    report(trial, measurement);
  }

  if (count === 0) {
    return null;
  }

  return total / count;
}

const selectThirdTrial = trial =>
  trial % 3 === 0;

const calculateMeasurement = trial =>
  trial * trial + 10;

function displaySample(trial, measurement) {
  console.log(
    "Trial:", trial,
    "Measurement:", measurement
  );
}

const average = runExperiment(
  9,
  selectThirdTrial,
  calculateMeasurement,
  displaySample
);

console.log("Average:", average);
```

### Output

```text
Trial: 3 Measurement: 19
Trial: 6 Measurement: 46
Trial: 9 Measurement: 91
Average: 52
```

## 12.4 Detailed code explanation

### Receiving multiple callbacks

```javascript
function runExperiment(
  trials,
  shouldSample,
  measure,
  report
)
```

The first parameter receives a numerical value.

The remaining three parameters receive function values.

| **Parameter** | **Responsibility**    | **Expected callback result** |
|---------------|-----------------------|------------------------------|
| shouldSample  | Determine eligibility | Boolean                      |
| measure       | Calculate measurement | Number                       |
| report        | Report information    | Return value not used        |

### Rejecting trials

```text
if (!shouldSample(trial)) {
  continue;
}
```

For trial 2:

```text
shouldSample(2)
```

Invokes:

```text
selectThirdTrial(2)
```

The callback returns false because:

```text
2 % 3 = 2
```

The logical NOT operator converts false into true.

The continue statement skips the remaining operations in that iteration.

### Calculating measurements

```javascript
const measurement = measure(trial);
```

For trial 3:

```text
calculateMeasurement(3)
```

Returns:

```text
3 * 3 + 10 = 19
```

### Updating the processing state

```text
count++;

total += measurement;
```

Only accepted trials contribute to the counter and accumulator.

### Reporting

```text
report(trial, measurement);
```

The reporting callback receives the original trial number and its calculated measurement.

It does not need to repeat the measurement calculation.

### Returning the average

```javascript
if (count === 0) {
  return null;
}

return total / count;
```

The guard clause prevents division by zero when no trial qualifies.

## 12.5 Complete trace table

| **Trial** | **Sample?** | **Measurement** | **Count** | **Total** |
|-----------|-------------|-----------------|-----------|-----------|
| 1         | false       | Skipped         | 0         | 0         |
| 2         | false       | Skipped         | 0         | 0         |
| 3         | true        | 19              | 1         | 19        |
| 4         | false       | Skipped         | 1         | 19        |
| 5         | false       | Skipped         | 1         | 19        |
| 6         | true        | 46              | 2         | 65        |
| 7         | false       | Skipped         | 2         | 65        |
| 8         | false       | Skipped         | 2         | 65        |
| 9         | true        | 91              | 3         | 156       |

Final average:

\\ \frac{156}{3}=52 \\

## 12.6 Changing the experiment without changing the workflow

Suppose a second experiment requires:

- Sampling even-numbered trials.

- Calculating each measurement by multiplying the trial by 4.

- Displaying a different reporting format.

We do not modify runExperiment.

```javascript
const average = runExperiment(
  8,
  trial => trial % 2 === 0,
  trial => trial * 4,
  (trial, measurement) => {
    console.log("Sample-" + trial + ": " + measurement);
  }
);

console.log("Average:", average);
```

Output:

```text
Sample-2: 8
Sample-4: 16
Sample-6: 24
Sample-8: 32
Average: 20
```

## 12.7 Interactive experiment simulator

Number of trials

**9**

Sampling callback

Every third trial

Even-numbered trials

All trials

Measurement callback

trial \* trial + 10

trial \* 4

Samples

# 3

Total

# 156

Average

# 52

Sampled

Skipped

| Trial | Accepted? | Measurement |
|-------|-----------|-------------|
| 1     | false     | Skipped     |
| 2     | false     | Skipped     |
| 3     | true      | 19          |
| 4     | false     | Skipped     |
| 5     | false     | Skipped     |
| 6     | true      | 46          |
| 7     | false     | Skipped     |
| 8     | false     | Skipped     |
| 9     | true      | 91          |

## 12.8 Why this design matters

In Unit 05, we selected functions using conditions inside the processing function.

In this unit, the caller supplies those functions directly.

This means the higher-order function does not need to maintain a list of supported experimental modes.

New behaviour can be introduced without modifying the general processing algorithm.

This is the primary architectural improvement demonstrated by this example.

# 13. Common Errors and Debugging

## Error 1 â€” Invoking a callback instead of passing it

Incorrect:

```javascript
const double = number => number * 2;

function execute(value, operation) {
  return operation(value);
}

execute(10, double(5));
```

The expression double(5) returns 10.

Consequently, operation receives a number rather than a function.

Attempting to invoke it produces a TypeError.

Correct:

```text
execute(10, double);
```

## Error 2 â€” Receiving a callback without invoking it

Incorrect:

```javascript
function execute(callback) {
  callback;
}
```

The expression accesses the function value but does not execute it.

Correct:

```javascript
function execute(callback) {
  callback();
}
```

## Error 3 â€” Forgetting to pass required callback arguments

Incorrect:

```javascript
function execute(number, callback) {
  return callback();
}

const double = number => number * 2;

console.log(execute(10, double));
```

Output:

```text
NaN
```

The callback receives undefined.

Correct:

```javascript
function execute(number, callback) {
  return callback(number);
}
```

## Error 4 â€” Passing callback arguments in the wrong order

```javascript
function calculate(first, second, operation) {
  return operation(second, first);
}

const subtract = (a, b) => a - b;

console.log(calculate(20, 5, subtract));
```

Output:

```text
-15
```

If the intended calculation is 20 minus 5, the correct invocation is:

```javascript
return operation(first, second);
```

## Error 5 â€” Ignoring a required callback return value

Incorrect:

```javascript
function transform(value, operation) {
  operation(value);

  return value;
}
```

Correct:

```javascript
function transform(value, operation) {
  return operation(value);
}
```

## Error 6 â€” Using a reporting callback where a numerical callback is required

```javascript
function calculate(value, operation) {
  return operation(value) + 10;
}

const display = number => {
  console.log(number);
};

console.log(calculate(5, display));
```

Output:

```text
5
NaN
```

The callback displays a value but returns undefined.

The higher-order function expects a numerical return value.

Correct:

```javascript
const double = number => number * 2;

console.log(calculate(5, double));
```

Output:

```text
20
```

## Error 7 â€” Returning too early during callback-based searching

Incorrect:

```javascript
function findFirst(start, end, condition) {
  for (let number = start; number <= end; number++) {
    if (condition(number)) {
      return number;
    }

    return -1;
  }
}
```

The function returns -1 immediately after the first unsuccessful comparison.

Correct:

```javascript
function findFirst(start, end, condition) {
  for (let number = start; number <= end; number++) {
    if (condition(number)) {
      return number;
    }
  }

  return -1;
}
```

## Error 8 â€” Assuming a callback's return terminates the higher-order function

```javascript
function repeat(callback) {
  for (let i = 1; i <= 3; i++) {
    callback(i);
  }
}

repeat(number => {
  if (number === 2) {
    return;
  }

  console.log(number);
});
```

Output:

```text
1
3
```

Returning from the callback at number 2 does not terminate the outer loop.

The higher-order function must explicitly implement a stopping mechanism if one is required.

## Error 9 â€” Attempting to invoke an invalid callback

```javascript
function execute(callback) {
  callback();
}

execute(50);
```

This produces a TypeError.

A possible defensive implementation is:

```javascript
function execute(callback) {
  if (typeof callback !== "function") {
    return null;
  }

  return callback();
}
```

Whether to return a sentinel value or throw an error depends on the function's intended contract.

## Error 10 â€” Creating a callback without a required return

Incorrect:

```javascript
const isEven = number => {
  number % 2 === 0;
};
```

The callback returns undefined.

Correct:

```javascript
const isEven = number => number % 2 === 0;
```

Or:

```javascript
const isEven = number => {
  return number % 2 === 0;
};
```

## Error 11 â€” Assuming callbacks always execute

```javascript
function executeIf(condition, callback) {
  if (condition) {
    callback();
  }
}

executeIf(false, () => {
  console.log("Executed");
});
```

There is no output.

The higher-order function determines whether and when the callback executes.

## Error 12 â€” Using an incompatible callback contract

```javascript
function process(value, transform) {
  return transform(value) * 2;
}

const format = value => "ITEM-" + value;

console.log(process(10, format));
```

Output:

```text
NaN
```

Although format is a valid function, its returned string is incompatible with the intended numerical processing.

A callback must satisfy more than the requirement of being callable.

It must also satisfy the expected argument and return-value relationship.

# 14. Independent Exercises and Solutions

Attempt each exercise independently before reading its solution.

All solutions are provided directly, including explanations and trace tables.

## Exercise 1 â€” Beginner: Predicting callback execution

### Question

Determine the exact output.

```javascript
function execute(value, callback) {
  console.log("Before");

  const result = callback(value);

  console.log("After");

  return result;
}

const calculate = number => {
  console.log(number);

  return number + 5;
};

console.log(execute(10, calculate));
```

### Answer

```text
Before
10
After
15
```

### Trace table

| **Step** | **Operation**           | **Output or result** |
|----------|-------------------------|----------------------|
| 1        | Enter execute           | Before               |
| 2        | Invoke callback with 10 | 10                   |
| 3        | Callback returns        | 15                   |
| 4        | Resume execute          | After                |
| 5        | execute returns         | 15                   |
| 6        | Outer console.log       | 15                   |

### Explanation

The outer console.log cannot display its argument until execute finishes and returns a value.

The callback completes before execute displays "After".

## Exercise 2 â€” Beginner: Designing a unit conversion executor

### Question

Create a higher-order function that receives a numerical measurement and a conversion callback.

Use it to perform these conversions:

- Revolutions into degrees: multiply by 360.

- Degrees into revolutions: divide by 360.

### Test cases

| **Input** | **Conversion**         | **Expected** |
|-----------|------------------------|--------------|
| 2.5       | Revolutions to degrees | 900          |
| 180       | Degrees to revolutions | 0.5          |
| 720       | Degrees to revolutions | 2            |

### Solution

```javascript
function convert(value, operation) {
  return operation(value);
}

const toDegrees = revolutions =>
  revolutions * 360;

const toRevolutions = degrees =>
  degrees / 360;

console.log(convert(2.5, toDegrees));

console.log(convert(180, toRevolutions));

console.log(convert(720, toRevolutions));
```

### Output

```text
900
0.5
2
```

### Trace table

| **Input** | **Callback**  | **Calculation** | **Result** |
|-----------|---------------|-----------------|------------|
| 2.5       | toDegrees     | 2.5 \* 360      | 900        |
| 180       | toRevolutions | 180 / 360       | 0.5        |
| 720       | toRevolutions | 720 / 360       | 2          |

### Explanation

The higher-order function handles callback invocation.

The callback defines the conversion formula.

## Exercise 3 â€” Beginner: Correcting callback references

### Question

Identify and correct the error.

```javascript
function perform(value, operation) {
  return operation(value);
}

const calculate = number => number + 20;

console.log(perform(15, calculate(5)));
```

### Solution

```javascript
function perform(value, operation) {
  return operation(value);
}

const calculate = number => number + 20;

console.log(perform(15, calculate));
```

### Output

```text
35
```

### Explanation

The original expression:

```text
calculate(5)
```

Returns 25 before perform executes.

The parameter operation therefore receives 25.

The corrected expression passes the function itself.

| **Version** | **Argument supplied** | **Result** |
|-------------|-----------------------|------------|
| Incorrect   | Number 25             | TypeError  |
| Correct     | Function value        | 35         |

## Exercise 4 â€” Intermediate: Finding the last matching value

### Question

Create a higher-order function that searches consecutive integers and returns the last number satisfying a supplied condition.

Return -1 if none qualifies.

Use the function to find:

- The last multiple of 7 between 1 and 30.

- The last number divisible by both 4 and 6 between 1 and 50.

- The last multiple of 10 between 1 and 5.

### Solution

```javascript
function findLast(start, end, condition) {
  for (let number = end; number >= start; number--) {
    if (condition(number)) {
      return number;
    }
  }

  return -1;
}

console.log(
  findLast(1, 30, number => number % 7 === 0)
);

console.log(
  findLast(1, 50, number =>
    number % 4 === 0 && number % 6 === 0
  )
);

console.log(
  findLast(1, 5, number => number % 10 === 0)
);
```

### Output

```text
28
48
-1
```

### Trace table

For the first invocation:

| **Number** | **Remainder** | **Callback return** |
|------------|---------------|---------------------|
| 30         | 2             | false               |
| 29         | 1             | false               |
| 28         | 0             | true                |

### Design reasoning

Searching backward allows the function to return immediately after finding the last qualifying value.

This is more efficient than traversing the entire range while repeatedly updating a stored match when a backward search is possible.

## Exercise 5 â€” Intermediate: Counting successful attempts

### Question

A training simulation runs a specified number of attempts.

A callback receives each attempt number and returns whether that attempt succeeds.

Create a higher-order function that returns the percentage of successful attempts.

Return null when the number of attempts is zero or negative.

Use a success rule that accepts attempt numbers divisible by 3 or 4.

### Solution

```javascript
function calculateSuccessRate(attempts, succeeds) {
  if (attempts <= 0) {
    return null;
  }

  let successful = 0;

  for (let attempt = 1; attempt <= attempts; attempt++) {
    if (succeeds(attempt)) {
      successful++;
    }
  }

  return successful / attempts * 100;
}

const successRule = attempt =>
  attempt % 3 === 0 ||
  attempt % 4 === 0;

console.log(calculateSuccessRate(12, successRule));

console.log(calculateSuccessRate(4, successRule));

console.log(calculateSuccessRate(0, successRule));
```

### Output

```text
50
50
null
```

### Trace table

For 12 attempts:

| **Attempt** | **Successful?** | **Count** |
|-------------|-----------------|-----------|
| 1           | false           | 0         |
| 2           | false           | 0         |
| 3           | true            | 1         |
| 4           | true            | 2         |
| 5           | false           | 2         |
| 6           | true            | 3         |
| 7           | false           | 3         |
| 8           | true            | 4         |
| 9           | true            | 5         |
| 10          | false           | 5         |
| 11          | false           | 5         |
| 12          | true            | 6         |

### Expression decomposition

```text
successful / attempts * 100
```

Becomes:

```text
6 / 12 * 100

= 0.5 * 100

= 50
```

The callback controls the definition of success.

The higher-order function controls counting and percentage calculation.

## Exercise 6 â€” Intermediate: Designing a callback-based state transition

### Question

A simplified simulation begins with a numerical state.

A callback determines how that state changes during each step.

The callback receives both the current state and the step number.

Create a higher-order function that returns the final state after the requested number of steps.

For one simulation:

- During odd-numbered steps, increase the state by the step number.

- During even-numbered steps, multiply the state by 2.

### Test cases

| **Initial state** | **Steps** | **Expected** |
|-------------------|-----------|--------------|
| 10                | 4         | 50           |
| 5                 | 3         | 15           |
| 20                | 0         | 20           |

### Solution

```javascript
function simulate(initial, steps, transition) {
  let state = initial;

  for (let step = 1; step <= steps; step++) {
    state = transition(state, step);
  }

  return state;
}

const changeState = (state, step) => {
  if (step % 2 === 0) {
    return state * 2;
  }

  return state + step;
};

console.log(simulate(10, 4, changeState));

console.log(simulate(5, 3, changeState));

console.log(simulate(20, 0, changeState));
```

### Output

```text
50
15
20
```

### Trace table

For the first invocation:

| **Step** | **State before** | **Operation** | **State after** |
|----------|------------------|---------------|-----------------|
| 1        | 10               | Add 1         | 11              |
| 2        | 11               | Multiply by 2 | 22              |
| 3        | 22               | Add 3         | 25              |
| 4        | 25               | Multiply by 2 | 50              |

### Detailed explanation

```text
state = transition(state, step);
```

The callback receives the existing state and the current step.

Its returned value becomes the next state.

Unlike a callback that depends only on the current number, this callback can vary its behaviour according to the iteration number.

## Exercise 7 â€” Intermediate: Returning a function from a selector

### Question

A simplified audio application supports three numerical volume operations:

- "increase" adds 10.

- "decrease" subtracts 10.

- "mute" returns zero.

Create a function that returns the selected operation.

Prevent the resulting volume from exceeding 100 or falling below zero.

Return null for an unsupported operation.

### Solution

```javascript
const increase = volume => volume + 10;

const decrease = volume => volume - 10;

const mute = () => 0;

function selectVolumeOperation(mode) {
  if (mode === "increase") {
    return increase;
  }

  if (mode === "decrease") {
    return decrease;
  }

  if (mode === "mute") {
    return mute;
  }

  return null;
}

function adjustVolume(volume, mode) {
  const operation = selectVolumeOperation(mode);

  if (operation === null) {
    return null;
  }

  const result = operation(volume);

  if (result > 100) {
    return 100;
  }

  if (result < 0) {
    return 0;
  }

  return result;
}

console.log(adjustVolume(95, "increase"));

console.log(adjustVolume(5, "decrease"));

console.log(adjustVolume(70, "mute"));

console.log(adjustVolume(50, "unknown"));
```

### Output

```text
100
0
0
null
```

### Trace table

| **Volume** | **Mode** | **Callback result** | **Final result** |
|------------|----------|---------------------|------------------|
| 95         | increase | 105                 | 100              |
| 5          | decrease | -5                  | 0                |
| 70         | mute     | 0                   | 0                |
| 50         | unknown  | Not invoked         | null             |

### Design reasoning

The selector chooses the operation.

The volume adjustment function enforces the common boundaries.

The individual callbacks do not need to duplicate those boundary checks.

## Exercise 8 â€” Advanced: Comparing two rules across a range

### Question

Create a higher-order function that compares two Boolean callbacks across a range of integers.

Return the number of values for which the callbacks disagree.

For example:

- The first callback accepts even numbers.

- The second callback accepts multiples of 3.

A disagreement occurs when exactly one callback returns true.

### Solution

```javascript
function countDisagreements(start, end, first, second) {
  let count = 0;

  for (let number = start; number <= end; number++) {
    const firstResult = first(number);

    const secondResult = second(number);

    if (firstResult !== secondResult) {
      count++;
    }
  }

  return count;
}

const isEven = number => number % 2 === 0;

const isMultipleOfThree = number =>
  number % 3 === 0;

console.log(
  countDisagreements(
    1,
    12,
    isEven,
    isMultipleOfThree
  )
);
```

### Output

```text
6
```

### Trace table

| **Number** | **Even?** | **Multiple of 3?** | **Disagreement?** |
|------------|-----------|--------------------|-------------------|
| 1          | false     | false              | No                |
| 2          | true      | false              | Yes               |
| 3          | false     | true               | Yes               |
| 4          | true      | false              | Yes               |
| 5          | false     | false              | No                |
| 6          | true      | true               | No                |
| 7          | false     | false              | No                |
| 8          | true      | false              | Yes               |
| 9          | false     | true               | Yes               |
| 10         | true      | false              | Yes               |
| 11         | false     | false              | No                |
| 12         | true      | true               | No                |

### Expression decomposition

```text
firstResult !== secondResult
```

When both callback results are Boolean values, strict inequality is true only when exactly one is true.

| **First** | **Second** | **Inequality** |
|-----------|------------|----------------|
| false     | false      | false          |
| false     | true       | true           |
| true      | false      | true           |
| true      | true       | false          |

### Design reasoning

This problem introduces a different use of multiple callbacks.

Instead of applying them sequentially, the program compares their decisions for the same input.

## Exercise 9 â€” Advanced: Finding the longest qualifying streak

### Question

Create a higher-order function that returns the longest consecutive sequence of integers satisfying a supplied condition.

For the range 1 to 15, suppose the condition accepts numbers that are not divisible by 4 or 6.

### Problem analysis

Two different state variables are required:

- The length of the current qualifying streak.

- The longest qualifying streak encountered so far.

When a value fails the callback condition, the current streak must reset to zero.

### Solution

```javascript
function longestStreak(start, end, condition) {
  let current = 0;
  let longest = 0;

  for (let number = start; number <= end; number++) {
    if (condition(number)) {
      current++;

      if (current > longest) {
        longest = current;
      }
    } else {
      current = 0;
    }
  }

  return longest;
}

const qualifies = number =>
  number % 4 !== 0 &&
  number % 6 !== 0;

console.log(longestStreak(1, 15, qualifies));

console.log(longestStreak(1, 5, () => true));

console.log(longestStreak(1, 5, () => false));
```

### Output

```text
3
5
0
```

### Trace table

| **Number** | **Qualifies?** | **Current streak** | **Longest streak** |
|------------|----------------|--------------------|--------------------|
| 1          | true           | 1                  | 1                  |
| 2          | true           | 2                  | 2                  |
| 3          | true           | 3                  | 3                  |
| 4          | false          | 0                  | 3                  |
| 5          | true           | 1                  | 3                  |
| 6          | false          | 0                  | 3                  |
| 7          | true           | 1                  | 3                  |
| 8          | false          | 0                  | 3                  |
| 9          | true           | 1                  | 3                  |
| 10         | true           | 2                  | 3                  |
| 11         | true           | 3                  | 3                  |
| 12         | false          | 0                  | 3                  |
| 13         | true           | 1                  | 3                  |
| 14         | true           | 2                  | 3                  |
| 15         | true           | 3                  | 3                  |

### Detailed code explanation

```javascript
let current = 0;
```

Tracks only the streak currently being examined.

```javascript
let longest = 0;
```

Preserves the highest streak encountered anywhere in the range.

```text
current = 0;
```

Resets the current streak after a failed condition.

It does not reset the historical maximum.

### Design reasoning

This deliberately revisits the streak pattern from Unit 02.

The improvement is that the streak algorithm no longer depends on a particular maintenance or qualification rule.

Any compatible predicate can be supplied.

|     |
|-----|
|     |

|     |     |
|-----|-----|
|     |     |

|     |     |
|-----|-----|
|     |     |


## Exercise 10 â€” Advanced: Designing a callback-controlled numerical integration approximation

### Question

A mathematical application estimates the area beneath a nonnegative curve using rectangles.

The caller supplies a function representing the height of the curve at a particular position.

Create a higher-order function that:

1. Receives a starting position.
2. Receives a rectangle width.
3. Receives the number of rectangles.
4. Receives a height calculation callback.
5. Calculates each rectangleâ€™s area using its left-edge height.
6. Returns the combined estimated area.

For the first calculation:

```text
Starting position = 0
Rectangle width   = 1
Rectangles        = 4
Height formula    = position * position
```

### Understanding the problem

The area of a rectangle is calculated using:

\\[ Area = width \times height \\]

However, the height of the curve changes depending on the position.

Instead of calculating the entire area directly, we divide it into smaller rectangles, calculate their individual areas and accumulate the results.

Estimated area

Actual curve

### Problem decomposition

```javascript
Estimate area
|
+-- Receive starting position
+-- Receive rectangle width
+-- Receive number of rectangles
+-- Receive height calculation callback
|
+-- Initialize total area
|
+-- Repeat for each rectangle
|   +-- Calculate left-edge position
|   +-- Invoke height callback
|   +-- Calculate rectangle area
|   +-- Accumulate area
|
+-- Return total area
```

### Pattern recognition

This problem combines several previously learned programming patterns.

| Requirement              | Programming pattern      |
| --- | --- |
| Visit each rectangle     | Repetition               |
| Calculate each position  | Sequence generation      |
| Calculate the height     | Transformation callback  |
| Calculate rectangle area | Mathematical calculation |
| Combine rectangle areas  | Accumulation             |
| Return estimated area    | Function return value    |
| Support different curves | Higher-order function    |

### Solution

```javascript
Function estimateArea(start, width, rectangles, height) {
  If (width <= 0 || rectangles < 0) {
    Return null;
  }

  Let total = 0;

  For (let index = 0; index < rectangles; index++) {
    Const position = start + index * width;

    Const rectangleHeight = height(position);

    Const area = rectangleHeight * width;

    Total += area;
  }

  Return total;
}

Const squareHeight = position =>
  Position * position;

Const linearHeight = position =>
  Position * 2;

Console.log(
  estimateArea(0, 1, 4, squareHeight)
);

Console.log(
  estimateArea(0, 0.5, 4, squareHeight)
);

Console.log(
  estimateArea(1, 1, 3, linearHeight)
);
```

### Output

```text
14
1.75
12
```

### Detailed code explanation and expression decomposition

#### 1. Receiving the parameters

```javascript
Function estimateArea(start, width, rectangles, height)
```

| Parameter    | Responsibility                      |
| ------------ | ----------------------------------- |
| `start`      | Starting position                   |
| `width`      | Width of each rectangle             |
| `rectangles` | Number of rectangles                |
| `height`     | Function that calculates the height |

The first three parameters receive numerical values.

The fourth parameter receives a function value.

#### 2. Validating the inputs

```javascript
If (width <= 0 || rectangles < 0) {
  Return null;
}
```

A rectangle must have a positive width.

The number of rectangles cannot be negative.

The guard clause terminates the function before processing invalid values.

This example assumes that the number of rectangles is an integer and that the supplied callback returns valid nonnegative heights.

#### 3. Initializing the accumulator

```javascript
Let total = 0;
```

The variable `total` stores the accumulated area.

It is initialized to zero because no rectangle areas have been calculated yet.

It is declared outside the loop because its value must persist across iterations.

#### 4. Controlling the repetition

```javascript
For (let index = 0; index < rectangles; index++)
```

The loop executes once for every rectangle.

For four rectangles:

```text
Index = 0
Index = 1
Index = 2
Index = 3
```

Starting from zero is appropriate because the first rectangle begins at the supplied starting position.

#### 5. Calculating the rectangle position

```javascript
Const position = start + index * width;
```

The expression consists of two operations:

```text
Index * width
```

Calculates the distance from the starting position.

```text
Start + index * width
```

Adds that distance to the starting position.

For rectangle index 2:

```text
Start = 0
Index = 2
Width = 1

Position = 0 + 2 * 1
Position = 2
```

Consider a different starting position and width:

```text
Start = 5
Width = 2
```

| Index | Expression | Position |
| ----- | ---------- | -------- |
| 0     | 5 + 0 \* 2 | 5        |
| 1     | 5 + 1 \* 2 | 7        |
| 2     | 5 + 2 \* 2 | 9        |
| 3     | 5 + 3 \* 2 | 11       |

The expression generates evenly spaced positions without modifying the original starting position.

#### 6. Executing the height callback

```javascript
Const rectangleHeight = height(position);
```

The parameter `height` holds whichever function was supplied by the caller.

For:

```text
estimateArea(0, 1, 4, squareHeight);
```

The callback is:

```javascript
Const squareHeight = position =>
  Position * position;
```

During rectangle index 2:

```text
Height(2)
```

Is equivalent to:

```text
squareHeight(2)
```

Which returns:

```text
2 * 2 = 4
```

Consequently:

```text
rectangleHeight = 4;
```

The higher-order function does not need to know how the height is calculated.

#### 7. Calculating the rectangle area

```javascript
Const area = rectangleHeight * width;
```

For rectangle index 2:

```text
rectangleHeight = 4
width = 1

area = 4 * 1
area = 4
```

This calculation remains the same regardless of which height callback is supplied.

#### 8. Accumulating the area

```text
Total += area;
```

This is equivalent to:

```text
Total = total + area;
```

The newly calculated rectangle area is added to the previously accumulated area.

#### 9. Returning the final result

```javascript
Return total;
```

The return statement is placed outside the loop because every rectangle must contribute to the estimated area.

Placing it inside the loop would terminate the calculation after the first rectangle.

### Trace table 1 â€” Square-height callback

```text
estimateArea(0, 1, 4, squareHeight);
```

| Index | Position | Height | Rectangle area | Total before | Total after |
| ----- | -------- | ------ | -------------- | ------------ | ----------- |
| 0     | 0        | 0      | 0              | 0            | 0           |
| 1     | 1        | 1      | 1              | 0            | 1           |
| 2     | 2        | 4      | 4              | 1            | 5           |
| 3     | 3        | 9      | 9              | 5            | 14          |

Final returned value:

```text
14
```

### Trace table 2 â€” Smaller rectangle width

```text
estimateArea(0, 0.5, 4, squareHeight);
```

| Index | Position | Height | Rectangle area | Total |
| ----- | -------- | ------ | -------------- | ----- |
| 0     | 0        | 0      | 0              | 0     |
| 1     | 0.5      | 0.25   | 0.125          | 0.125 |
| 2     | 1        | 1      | 0.5            | 0.625 |
| 3     | 1.5      | 2.25   | 1.125          | 1.75  |

Final returned value:

```text
1.75
```

Notice that this calculation covers positions from 0 to 2, whereas the first calculation covers positions from 0 to 4.

Reducing the rectangle width without increasing the number of rectangles changes the total interval being examined.

### Trace table 3 â€” Linear-height callback

```text
estimateArea(1, 1, 3, linearHeight);
```

The callback is:

```javascript
Const linearHeight = position =>
  Position * 2;
```

| Index | Position | Height | Rectangle area | Total |
| ----- | -------- | ------ | -------------- | ----- |
| 0     | 1        | 2      | 2              | 2     |
| 1     | 2        | 4      | 4              | 6     |
| 2     | 3        | 6      | 6              | 12    |

Final returned value:

```text
12
```

### Visual exploration

The following simulation keeps the interval fixed between 0 and 4 while changing the number of rectangles.

Height callback

- positionÂ²
- position Ã— 2\
  Current selection unavailable.

Number of rectangles

> **Slider**
>
> Current value unavailable.
>
> **Range:** 2 to 32

Rectangle width

Estimated area

Exact area

Percentage error

# %


Equivalent function invocation

estimateArea(0, , ,\
position =>\
);

For these increasing curves, using more rectangles over the same interval improves the left-edge approximation.

### Design reasoning

Without a higher-order function, we might create separate area estimation functions for every mathematical formula.

```javascript
Function estimateSquareArea(start, width, rectangles) {
  Let total = 0;

  For (let index = 0; index < rectangles; index++) {
    Const position = start + index * width;

    Const height = position * position;

    Total += height * width;
  }

  Return total;
}
```

```javascript
Function estimateLinearArea(start, width, rectangles) {
  Let total = 0;

  For (let index = 0; index < rectangles; index++) {
    Const position = start + index * width;

    Const height = position * 2;

    Total += height * width;
  }

  Return total;
}
```

Notice that almost the entire algorithm is duplicated.

Only the height calculation changes.

By extracting the changing calculation into a callback:

```javascript
Const rectangleHeight = height(position);
```

We create one reusable algorithm that supports different mathematical formulas.

| Responsibility              | Responsible function |
| --------------------------- | -------------------- |
| Controlling repetition      | `estimateArea`       |
| Calculating positions       | `estimateArea`       |
| Determining curve height    | Supplied callback    |
| Calculating rectangle areas | `estimateArea`       |
| Accumulating areas          | `estimateArea`       |
| Returning the final result  | `estimateArea`       |

The numerical integration algorithm does not need to know the mathematical formula describing the curve.

The supplied callback defines the curve.

This demonstrates how higher-order functions can separate a general computational algorithm from a mathematical model.


# 15. Summary and Mastery Assessment

## 15.1 Essential programming patterns

### Pattern 1 â€” Receiving a callback

```javascript
Function execute(callback) {
  Callback();
}
```

### Pattern 2 â€” Passing a function reference

```text
Execute(operation);
```

### Pattern 3 â€” Passing arguments to a callback

```javascript
Function execute(value, callback) {
  Callback(value);
}
```

### Pattern 4 â€” Returning a callback result

```javascript
Function execute(value, callback) {
  Return callback(value);
}
```

### Pattern 5 â€” Passing an inline callback

```javascript
Execute(10, number => number * 2);
```

### Pattern 6 â€” Conditional callback execution

```text
If (condition) {
  Callback();
}
```

### Pattern 7 â€” Repeated callback execution

```javascript
For (let i = 1; i <= limit; i++) {
  Callback(i);
}
```

### Pattern 8 â€” Predicate callback

```text
If (condition(number)) {
  Count++;
}
```

### Pattern 9 â€” Transformation callback

```javascript
Const transformed = transform(number);
```

### Pattern 10 â€” Accumulator callback

```text
Result = combine(result, number);
```

### Pattern 11 â€” Multiple callbacks

```javascript
Const intermediate = first(value);

Return second(intermediate);
```

### Pattern 12 â€” Returning a function

```javascript
Function getOperation() {
  Return number => number * 2;
}
```

## 15.2 Selecting the appropriate pattern

| Problem characteristic                   | Appropriate pattern         |
| ---------------------------------------- | --------------------------- |
| Execute a supplied operation             | Basic callback              |
| Supply information to an operation       | Parameterized callback      |
| Obtain a calculated result               | Returning callback          |
| Perform an operation only when permitted | Conditional callback        |
| Perform an operation repeatedly          | Loop with callback          |
| Determine whether a value qualifies      | Predicate callback          |
| Change a value                           | Transformation callback     |
| Update a cumulative result               | Accumulator callback        |
| Report processing progress               | Reporting callback          |
| Coordinate several behaviours            | Multiple callbacks          |
| Choose an operation for later use        | Function-returning function |

## 15.3 Recognizing when to introduce a higher-order function

```javascript
<svg viewBox=â€0 0 340 385â€ width=â€100%â€ xmlns=http://www.w3.org/2000/svg><rect x=â€65â€ y=â€8â€ width=â€210â€ height=â€42â€ rx=â€8â€ fill=â€#64748bâ€ fill-opacity=â€.1â€ stroke=â€#64748bâ€ /><text x=â€170â€ y=â€26â€ text-anchor=â€middleâ€ font-size=â€11â€ fill=â€currentColorâ€>Examine the processing</text><text x=â€170â€ y=â€40â€ text-anchor=â€middleâ€ font-size=â€11â€ fill=â€currentColorâ€>requirements</text><path d=â€M170 50 V75â€ stroke=â€currentColorâ€ /><path d=â€M165 69 L170 76 L175 69â€ fill=â€noneâ€ stroke=â€currentColorâ€ /><path d=â€M170 77 L280 121 L170 165 L60 121 Zâ€ fill=â€#d97706â€ fill-opacity=â€.08â€ stroke=â€#d97706â€ /><text x=â€170â€ y=â€117â€ text-anchor=â€middleâ€ font-size=â€11â€ fill=â€currentColorâ€>Does behaviour</text><text x=â€170â€ y=â€131â€ text-anchor=â€middleâ€ font-size=â€11â€ fill=â€currentColorâ€>need to vary?</text><path d=â€M60 121 H30 V194â€ fill=â€noneâ€ stroke=â€currentColorâ€ /><text x=â€35â€ y=â€112â€ font-size=â€10â€ fill=â€currentColorâ€>No</text><rect x=â€4â€ y=â€195â€ width=â€108â€ height=â€52â€ rx=â€7â€ fill=â€#64748bâ€ fill-opacity=â€.1â€ stroke=â€#64748bâ€ /><text x=â€58â€ y=â€216â€ text-anchor=â€middleâ€ font-size=â€10â€ fill=â€currentColorâ€>Ordinary function</text><text x=â€58â€ y=â€230â€ text-anchor=â€middleâ€ font-size=â€10â€ fill=â€currentColorâ€>may be sufficient</text><path d=â€M170 165 V193â€ stroke=â€currentColorâ€ /><text x=â€179â€ y=â€182â€ font-size=â€10â€ fill=â€currentColorâ€>Yes</text><rect x=â€127â€ y=â€195â€ width=â€208â€ height=â€52â€ rx=â€8â€ fill=â€#2563ebâ€ fill-opacity=â€.1â€ stroke=â€#2563ebâ€ /><text x=â€231â€ y=â€216â€ text-anchor=â€middleâ€ font-size=â€11â€ fill=â€currentColorâ€>Separate common processing</text><text x=â€231â€ y=â€232â€ text-anchor=â€middleâ€ font-size=â€11â€ fill=â€currentColorâ€>from changing behaviour</text><path d=â€M231 247 V270â€ stroke=â€currentColorâ€ /><rect x=â€127â€ y=â€271â€ width=â€208â€ height=â€35â€ rx=â€7â€ fill=â€#2563ebâ€ fill-opacity=â€.1â€ stroke=â€#2563ebâ€ /><text x=â€231â€ y=â€292â€ text-anchor=â€middleâ€ font-size=â€11â€ fill=â€currentColorâ€>Define the callback contract</text><path d=â€M231 306 V327â€ stroke=â€currentColorâ€ /><rect x=â€127â€ y=â€328â€ width=â€208â€ height=â€35â€ rx=â€7â€ fill=â€#16a34aâ€ fill-opacity=â€.1â€ stroke=â€#16a34aâ€ /><text x=â€231â€ y=â€350â€ text-anchor=â€middleâ€ font-size=â€11â€ fill=â€currentColorâ€>Implement and test</text></svg>
```

A higher-order function is useful when separating behaviour improves reuse, clarity or flexibility.

Not every ordinary function needs to be converted into a higher-order function.

## 15.4 Essential principles

| Principle                                          | Meaning                                                                  |
| --- | --- |
| Functions are values                               | They can be supplied as arguments                                        |
| Higher-order functions receive or return functions | They operate with function values                                        |
| Callbacks are ordinary functions                   | No special callback syntax is required                                   |
| References differ from invocations                 | Pass `operation`, not `operation()` when the function itself is required |
| Callbacks can receive arguments                    | The receiving function supplies them                                     |
| Callbacks can return values                        | The receiving function decides how to use them                           |
| Callback returns are local                         | They do not automatically terminate the caller                           |
| Callbacks may execute zero or many times           | The receiving function controls invocation                               |
| Callbacks are not necessarily asynchronous         | Synchronous callbacks execute immediately when invoked                   |
| Callback contracts matter                          | Arguments and return values must be compatible                           |
| Higher-order functions improve generalization      | Processing logic can be reused                                           |
| Functions can return functions                     | Behaviour can be selected for later execution                            |

## 15.5 Mastery checklist

Check each skill only when you can demonstrate it independently.

## Unit 06 mastery assessment

## /25


% self-assessed mastery

[Reset assessment]

## Module progress

## JavaScript Functions

# 75%

6 of 8 core teaching units covered

## Navigation

**Previous:** Unit 05 â€” Function Expressions and Arrow Functions

**Current:** Unit 06 â€” Higher-Order Functions and Callbacks

**Next:** Unit 07 â€” Closures

[Back to Table of Contents](#table-of-contents)


## Teaching methodology applied

This unit contains 24 worked examples and 10 independent exercises with complete, directly visible solutions.

The examples progressively introduce callback execution, argument forwarding, return-value handling, conditional execution, repeated execution, multiple callbacks, function-returning functions and reusable computational algorithms.

Previously learned searching, counting, accumulation and streak patterns have been deliberately revisited to demonstrate how higher-order functions generalize those algorithms.

New problem structures include threshold-crossing detection, callback-controlled state transitions, disagreement counting and numerical integration.

Most examples assume valid inputs and compatible callbacks unless validation is part of the problem. Arrays, objects, array methods, closures and asynchronous execution have intentionally been excluded from the teaching code to preserve progressive learning.

In this continuation, Exercise 10 has been expanded with additional conceptual explanations, expression decomposition, three complete trace tables and a comparison between ordinary and higher-order function implementations.

**Recommended Markdown filename:** `06-higher-order-functions-and-callbacks.md`

---

[Previous: Unit 05 - Function Expressions and Arrow Functions](05-function-expressions-and-arrow-functions.md) | [Next: Unit 07 - Closures](07-closures.md)
