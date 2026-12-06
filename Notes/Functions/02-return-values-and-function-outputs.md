# Module 2: JavaScript Functions

## Unit 02: Return Values and Function Outputs

We will continue with the comprehensive, single-output teaching format used in Unit 01, rather than splitting each unit into multiple lessons.

Your proposed improvements to example questions will form part of our teaching methodology henceforth. In particular, we will distinguish between **reusing programming concepts** and **recycling programming problems**. We need to reuse concepts to develop proficiency, but the problems themselves should introduce new ways of thinking.

In this unit, we will use problems involving healthcare supplies, manufacturing, water consumption, academic assessments, telecommunications, agriculture, quality control and other practical scenarios.

We will build upon variables, conditionals, plain loops, parameters, arguments and default parameters without introducing arrays, objects or other concepts from future modules.

## Learning objectives

By the end of this unit, you should be able to:

- Understand the purpose of return values.

- Distinguish returning a value from displaying a value.

- Return literals, variables and expressions.

- Capture and store returned values.

- Use returned values directly in expressions and conditions.

- Pass returned values as arguments to other functions.

- Understand how return affects function execution.

- Return values conditionally.

- Use multiple return statements appropriately.

- Implement early returns and guard clauses.

- Return results calculated using loops.

- Understand implicit and explicit undefined return values.

- Design functions that separate computation from presentation.

- Recognize and solve practical problems using return values.

[Previous: Unit 01 - Function Fundamentals, Parameters and Arguments](01-function-fundamentals.md) | [Next: Unit 03 - Scope and Variable Lifetime](03-scope-and-variable-lifetime.md)

## Table of Contents

1. [Introduction to Return Values](#1-introduction-to-return-values)
2. [Returning Values vs Displaying Values](#2-returning-values-vs-displaying-values)
3. [Returning Literals, Variables and Expressions](#3-returning-literals-variables-and-expressions)
4. [Capturing and Using Return Values](#4-capturing-and-using-return-values)
5. [Return Statements and Function Execution](#5-return-statements-and-function-execution)
6. [Conditional Return Values](#6-conditional-return-values)
7. [Early Returns and Guard Clauses](#7-early-returns-and-guard-clauses)
8. [Return Values and Loops](#8-return-values-and-loops)
9. [Returning and Using Boolean Values](#9-returning-and-using-boolean-values)
10. [Combining Functions Through Return Values](#10-combining-functions-through-return-values)
11. [Undefined Return Values](#11-undefined-return-values)
12. [Function Design and Problem-Solving](#12-function-design-and-problem-solving)
13. [Common Errors and Debugging](#13-common-errors-and-debugging)
14. [Independent Exercises and Solutions](#14-independent-exercises-and-solutions)
15. [Summary and Mastery Assessment](#15-summary-and-mastery-assessment)

# 1. Introduction to Return Values

## 1.1 Understanding return values

A return value is a value that a function sends back to the place where the function was called.

In the previous unit, most of our functions performed operations and displayed their results using console.log().

However, displaying a result does not necessarily make that result available for further processing.

Consider:

```javascript
function calculateArea(length, width) {
  let area = length * width;

  return area;
}

let result = calculateArea(10, 5);

console.log(result);
```

Output:

```javascript
50
```

The function receives two values, processes them and returns the calculated result.

Information enters through parameters and leaves through the return statement.

## 1.2 Syntax of the return statement

```javascript
function functionName(parameters) {
  // Processing

  return value;
}
```

The return keyword performs two important operations:

1.  Sends a value back to the caller.

2.  Terminates the current function execution.

The returned value can be a number, string, boolean, variable, expression or another function's result.

## 1.3 Understanding a function call as an expression

Consider:

```javascript
let result = calculateArea(10, 5);
```

JavaScript must evaluate the right-hand side before assigning a value to result.

Conceptually:

```javascript
let result = calculateArea(10, 5);
```

Becomes:

```javascript
let result = 50;
```

The function call produces a value that can participate in other operations.

This is one of the most important reasons for using return values.

# 2. Returning Values vs Displaying Values

## 2.1 Understanding the difference

Consider these two functions:

```javascript
function displayTemperature(celsius) {
  let fahrenheit = celsius * 9 / 5 + 32;

  console.log(fahrenheit);
}
function convertTemperature(celsius) {
  let fahrenheit = celsius * 9 / 5 + 32;

  return fahrenheit;
}
```

Both calculate a temperature.

However, they communicate their results differently.

| **Operation**                     | **console.log()** | **return**   |
|-----------------------------------|-------------------|--------------|
| Displays a value                  | Yes               | No           |
| Sends a value to the caller       | No                | Yes          |
| Makes the result reusable         | No                | Yes          |
| Terminates the function           | No                | Yes          |
| Useful for displaying information | Yes               | Not directly |
| Useful for further computation    | No                | Yes          |

## Beginner Example 1: Calculating usable hospital supplies

### Question

A hospital receives boxes of medical gloves. Some gloves are damaged and cannot be used.

Write a function that receives:

- Number of boxes.

- Number of gloves per box.

- Number of damaged gloves.

The function should return the number of usable gloves.

### Expected results

| **Boxes** | **Gloves per box** | **Damaged** | **Usable** |
|-----------|--------------------|-------------|------------|
| 10        | 100                | 25          | 975        |
| 5         | 50                 | 10          | 240        |
| 3         | 100                | 0           | 300        |

### Problem analysis

We first determine the total number of gloves received.

```javascript
boxes * glovesPerBox
```

We then subtract the damaged gloves.

The hospital may need the result for inventory records, distribution or additional calculations.

Therefore, returning the result is more appropriate than only displaying it.

### Solution

```javascript
function calculateUsableGloves(
  boxes,
  glovesPerBox,
  damaged
) {
  let totalGloves = boxes * glovesPerBox;

  let usableGloves = totalGloves - damaged;

  return usableGloves;
}

let available = calculateUsableGloves(10, 100, 25);

console.log(available);
```

Output:

```javascript
975
```

### Detailed code explanation

```javascript
let totalGloves = boxes * glovesPerBox;
```

This calculates the entire shipment before accounting for damaged items.

```javascript
let usableGloves = totalGloves - damaged;
```

The damaged gloves are removed from the total.

```javascript
return usableGloves;
```

The value stored in usableGloves is returned to the caller.

```javascript
let available = calculateUsableGloves(10, 100, 25);
```

The returned value is assigned to available.

### Trace table

| **Step** | **Operation**       | **Result** |
|----------|---------------------|------------|
| 1        | boxes = 10          | 10         |
| 2        | glovesPerBox = 100  | 100        |
| 3        | damaged = 25        | 25         |
| 4        | 10 \* 100           | 1000       |
| 5        | 1000 - 25           | 975        |
| 6        | return usableGloves | 975        |
| 7        | Assign to available | 975        |

## Beginner Example 2: Investigating a missing result

### Question

A programmer writes the following function to convert hours into minutes:

```javascript
function convertToMinutes(hours) {
  console.log(hours * 60);
}

let duration = convertToMinutes(3);

console.log(duration);
```

Predict the output and explain why.

### Answer

```javascript
180
undefined
```

The first output comes from:

```javascript
console.log(hours * 60);
```

The function displays 180, but it does not return that value.

Consequently:

```javascript
let duration = convertToMinutes(3);
```

Assigns undefined to duration.

### Corrected solution

```javascript
function convertToMinutes(hours) {
  return hours * 60;
}

let duration = convertToMinutes(3);

console.log(duration);
```

Output:

```javascript
180
```

### Comparison

**Displaying**

convertToMinutes(3)

Console: 180

Returned value

**undefined**

**Returning**

convertToMinutes(3)

return 180

Returned value

**180**

## Intermediate Example 3: Combining water consumption measurements

### Question

A building records water meter readings at the beginning and end of a monitoring period.

Write a reusable function that calculates water consumption.

Use it to determine:

- Consumption during the morning.

- Consumption during the afternoon.

- Combined daily consumption.

- Remaining water allowance from a daily limit of 1,000 litres.

### Given data

| **Period** | **Starting reading** | **Ending reading** |
|------------|----------------------|--------------------|
| Morning    | 1200                 | 1550               |
| Afternoon  | 1550                 | 1820               |

### Problem analysis

There are several related operations.

The individual consumption calculations follow the same rule:

```javascript
endingReading - startingReading
```

However, the results must be combined outside the function.

This requires return values.

### Solution

```javascript
function calculateConsumption(startReading, endReading) {
  return endReading - startReading;
}

let morning = calculateConsumption(1200, 1550);

let afternoon = calculateConsumption(1550, 1820);

let dailyConsumption = morning + afternoon;

let remainingAllowance = 1000 - dailyConsumption;

console.log("Morning:", morning);
console.log("Afternoon:", afternoon);
console.log("Daily consumption:", dailyConsumption);
console.log("Remaining allowance:", remainingAllowance);
```

Output:

```javascript
Morning: 350
Afternoon: 270
Daily consumption: 620
Remaining allowance: 380
```

### Expression decomposition

```javascript
let dailyConsumption = morning + afternoon;
```

The variables contain results returned by separate function calls.

```javascript
let dailyConsumption = 350 + 270;
```

Therefore:

```javascript
let dailyConsumption = 620;
```

The function does not need to know whether its result represents morning or afternoon consumption.

It performs one reusable operation.

### Daily water allowance

Consumed

# 620 L

Remaining

# 380 L

Morning: 350 L

Afternoon: 270 L

Remaining: 380 L

### Trace table

| **Operation**                    | **Returned value** | **Stored in**      |
|----------------------------------|--------------------|--------------------|
| calculateConsumption(1200, 1550) | 350                | morning            |
| calculateConsumption(1550, 1820) | 270                | afternoon          |
| morning + afternoon              | 620                | dailyConsumption   |
| 1000 - dailyConsumption          | 380                | remainingAllowance |

### Design principle

A function that calculates and returns a result gives the caller control over how that result is subsequently used.

# 3. Returning Literals, Variables and Expressions

## 3.1 Returning a literal

A literal is a value written directly in the program.

```javascript
function getEmergencyNumber() {
  return 112;
}
function getStatus() {
  return "Operational";
}
function getPermission() {
  return true;
}
```

These functions return fixed values.

Such functions are useful when an operation must provide a predefined value, although a simple constant may be sufficient in many situations.

## 3.2 Returning a variable

```javascript
function calculateDifference(first, second) {
  let difference = first - second;

  return difference;
}
```

JavaScript evaluates the variable and returns its current value.

## 3.3 Returning an expression

```javascript
function calculateDifference(first, second) {
  return first - second;
}
```

JavaScript evaluates the expression before returning its result.

Both implementations produce the same result.

## Beginner Example 1: Manufacturing machine capacity

### Question

A machine produces a fixed number of components per hour.

Write a function that returns the number of components it can produce during a specified number of operating hours.

### Solution

```javascript
function calculateCapacity(rate, hours) {
  return rate * hours;
}

console.log(calculateCapacity(45, 8));
console.log(calculateCapacity(60, 6));
```

Output:

```javascript
360
360
```

### Expression decomposition

```javascript
return rate * hours;
```

For the first invocation:

```javascript
return 45 * 8;
```

Then:

```javascript
return 360;
```

The multiplication occurs before the value is returned.

## Intermediate Example 2: Calculating weighted academic marks

### Question

A course calculates a student's final mark using:

- Coursework: 30%.

- Practical assessment: 20%.

- Final examination: 50%.

Write a function that returns the weighted final mark.

### Test cases

| **Coursework** | **Practical** | **Examination** | **Final mark** |
|----------------|---------------|-----------------|----------------|
| 80             | 70            | 90              | 83             |
| 60             | 75            | 50              | 58             |
| 100            | 100           | 100             | 100            |

### Solution

```javascript
function calculateFinalMark(coursework, practical, exam) {
  let courseworkContribution = coursework * 0.30;

  let practicalContribution = practical * 0.20;

  let examContribution = exam * 0.50;

  let finalMark =
    courseworkContribution +
    practicalContribution +
    examContribution;

  return finalMark;
}

console.log(calculateFinalMark(80, 70, 90));
```

Output:

```javascript
83
```

### Detailed explanation

```javascript
let courseworkContribution = coursework * 0.30;
```

Multiplying by 0.30 calculates 30% of the coursework mark.

For a coursework mark of 80:

```javascript
80 * 0.30
```

Produces 24.

The same principle applies to the practical assessment and examination.

### Trace table

| **Variable**           | **Calculation**  | **Value** |
|------------------------|------------------|-----------|
| courseworkContribution | 80 \* 0.30       | 24        |
| practicalContribution  | 70 \* 0.20       | 14        |
| examContribution       | 90 \* 0.50       | 45        |
| finalMark              | 24 + 14 + 45     | 83        |
| Returned value         | return finalMark | 83        |

### Alternative implementation

```javascript
function calculateFinalMark(coursework, practical, exam) {
  return coursework * 0.30 +
         practical * 0.20 +
         exam * 0.50;
}
```

Both are correct.

The first implementation is easier to inspect and debug because each intermediate result has a meaningful name.

The second implementation is more concise.

### Interactive exploration

### Coursework

**80%**

### Practical assessment

**70%**

### Final examination

**90%**

Coursework contribution

24.0

Practical contribution

14.0

Examination contribution

45.0

Returned final mark

# 83.0%

calculateFinalMark(80, 70, 90)

## 3.4 When should you use an intermediate variable?

| **Situation**                        | **Appropriate approach**       |
|--------------------------------------|--------------------------------|
| Simple calculation                   | Return the expression directly |
| Complex calculation                  | Use intermediate variables     |
| Result needed for several operations | Store it in a variable         |
| Meaningful intermediate results      | Use descriptive variables      |
| Debugging a calculation              | Separate the operations        |
| Returning a predefined value         | Return the literal             |

Do not introduce variables merely because every function must supposedly have a result variable. There is no such requirement.

# 4. Capturing and Using Return Values

A returned value can be used in several ways.

```javascript
let result = calculateValue();
console.log(calculateValue());
let total = calculateValue() + 100;
if (calculateValue() > 100) {
  console.log("Limit exceeded");
}
```

A function invocation that returns a value can participate in expressions just like other values.

## Beginner Example 1: Calculating storage requirements

### Question

A recording device generates a specified number of megabytes of data every minute.

Write a function that returns the storage required for a recording.

Determine how much storage remains on a device with 2,000 MB available after recording for 45 minutes at 30 MB per minute.

### Solution

```javascript
function calculateStorage(rate, minutes) {
  return rate * minutes;
}

let requiredStorage = calculateStorage(30, 45);

let remainingStorage = 2000 - requiredStorage;

console.log(requiredStorage);
console.log(remainingStorage);
```

Output:

```javascript
1350
650
```

### Trace table

| **Expression**           | **Result** |
|--------------------------|------------|
| calculateStorage(30, 45) | 1350       |
| requiredStorage          | 1350       |
| 2000 - requiredStorage   | 650        |

## Intermediate Example 2: Using a function call directly in a condition

### Question

A delivery drone has a maximum flight duration of 40 minutes.

The drone must travel to a destination, spend five minutes delivering a package and return along the same route.

Write a function that returns the total mission duration.

Determine whether a destination requiring 18 minutes of one-way travel can be reached safely within the specified duration.

### Problem analysis

The mission includes:

- Outbound flight.

- Delivery time.

- Return flight.

The travel time must therefore be counted twice.

### Solution

```javascript
function calculateMissionDuration(oneWayTime, deliveryTime) {
  return oneWayTime * 2 + deliveryTime;
}

if (calculateMissionDuration(18, 5) <= 40) {
  console.log("Within flight duration");
} else {
  console.log("Flight duration exceeded");
}
```

Output:

```javascript
Flight duration exceeded
```

### Expression decomposition

```javascript
calculateMissionDuration(18, 5) <= 40
```

First, JavaScript evaluates the function call.

```javascript
18 * 2 + 5
```

Produces:

```javascript
41
```

The condition becomes:

```javascript
41 <= 40
```

Which evaluates to false.

Therefore, the else block executes.

### Trace table

| **One-way time** | **Delivery time** | **Total duration** | **Within limit?** |
|------------------|-------------------|--------------------|-------------------|
| 15               | 5                 | 35                 | Yes               |
| 17               | 5                 | 39                 | Yes               |
| 18               | 5                 | 41                 | No                |
| 20               | 5                 | 45                 | No                |

This is a simplified programming problem, not a complete real-world drone safety assessment.

## Intermediate Example 3: Comparing returned values

### Question

Two internet providers offer different download speeds.

Assume the speeds remain constant and are expressed in megabytes per second.

Write a function that estimates the time required to download a file.

Compare two providers for a 1,200 MB file:

- Provider A: 15 MB/s.

- Provider B: 24 MB/s.

Determine which provider completes the download faster and by how many seconds.

### Solution

```javascript
function calculateDownloadTime(fileSize, speed) {
  return fileSize / speed;
}

let timeA = calculateDownloadTime(1200, 15);

let timeB = calculateDownloadTime(1200, 24);

if (timeA < timeB) {
  console.log("Provider A is faster");
  console.log("Time saved:", timeB - timeA);
} else if (timeB < timeA) {
  console.log("Provider B is faster");
  console.log("Time saved:", timeA - timeB);
} else {
  console.log("Both providers take the same time");
}
```

Output:

```javascript
Provider B is faster
Time saved: 30
```

### Estimated download duration

Lower duration is better

Provider A

**80 seconds**

Provider B

**50 seconds**

Provider B saves 30 seconds.

### Design reasoning

The function performs the same mathematical operation for both providers.

The comparison belongs outside the function because it involves two separate results.

This introduces an important principle: a function does not have to solve the entire problem. It can solve one meaningful part of a larger problem.

## Advanced Example 4: Determining minimum packaging requirements

### Question

A manufacturing company packs components into containers.

Each container has a fixed capacity. Any remaining components require an additional container.

Write a function that returns the minimum number of containers required.

The company has 30 containers available.

Determine whether it has enough containers for two production batches that must be packaged separately:

- Batch A: 275 components, 20 per container.

- Batch B: 320 components, 25 per container.

Do not use Math.ceil().

### Problem analysis

We need to account for incomplete containers.

For 275 components:

```javascript
13 full containers = 260 components
Remaining components = 15
Required containers = 14
```

We can use the remainder operator to determine whether an additional container is necessary.

### Solution

```javascript
function calculateContainers(items, capacity) {
  let remainder = items % capacity;

  let fullContainers = (items - remainder) / capacity;

  let required = fullContainers;

  if (remainder > 0) {
    required++;
  }

  return required;
}

let batchA = calculateContainers(275, 20);

let batchB = calculateContainers(320, 25);

let totalRequired = batchA + batchB;

let remaining = 30 - totalRequired;

console.log("Batch A:", batchA);
console.log("Batch B:", batchB);
console.log("Total required:", totalRequired);

if (remaining >= 0) {
  console.log("Enough containers");
  console.log("Remaining:", remaining);
} else {
  console.log("Additional containers:", -remaining);
}
```

Output:

```javascript
Batch A: 14
Batch B: 13
Total required: 27
Enough containers
Remaining: 3
```

### Detailed expression decomposition

```javascript
let remainder = items % capacity;
```

For Batch A:

```javascript
275 % 20
```

Produces 15.

```javascript
let fullContainers = (items - remainder) / capacity;
```

Substituting the values:

```javascript
(275 - 15) / 20
260 / 20
```

Produces 13.

Why subtract the remainder?

Because we want the number of completely filled containers, not a fractional container count.

```javascript
if (remainder > 0) {
  required++;
}
```

If there are leftover components, one additional container is required.

### Trace table

| **Operation**        | **Batch A** | **Batch B** |
|----------------------|-------------|-------------|
| Items                | 275         | 320         |
| Capacity             | 20          | 25          |
| Remainder            | 15          | 20          |
| Full containers      | 13          | 12          |
| Additional container | 1           | 1           |
| Returned value       | 14          | 13          |

### Boundary cases

| **Items** | **Capacity** | **Expected result** |
|-----------|--------------|---------------------|
| 100       | 20           | 5                   |
| 101       | 20           | 6                   |
| 1         | 20           | 1                   |
| 0         | 20           | 0                   |

We assume capacity is a positive integer. Input validation will be introduced later in this unit.

# 5. Return Statements and Function Execution

## 5.1 Return terminates the current function

Consider:

```javascript
function demonstrate() {
  console.log("A");

  return 100;

  console.log("B");
}

let result = demonstrate();

console.log(result);
```

Output:

```javascript
A
100
```

The statement after return does not execute.

Return transfers execution back to the caller.

## Beginner Example 1: Predicting execution order

### Question

Predict the output:

```javascript
function processTicket() {
  console.log("Checking ticket");

  return "Accepted";

  console.log("Saving ticket");
}

console.log("Start");

let status = processTicket();

console.log(status);

console.log("End");
```

### Answer

```javascript
Start
Checking ticket
Accepted
End
```

### Trace table

| **Step** | **Statement**                  | **Effect**               |
|----------|--------------------------------|--------------------------|
| 1        | console.log("Start")           | Displays Start           |
| 2        | processTicket()                | Enters function          |
| 3        | console.log("Checking ticket") | Displays Checking ticket |
| 4        | return "Accepted"              | Exits function           |
| 5        | Assign returned value          | status = "Accepted"      |
| 6        | console.log(status)            | Displays Accepted        |
| 7        | console.log("End")             | Displays End             |

Notice that return terminates the function, not the entire program.

## Intermediate Example 2: Debugging an incomplete calculation

### Question

A programmer wants to calculate the percentage of defective products in a manufacturing batch.

However, the function returns an incorrect result.

```javascript
function calculateDefectRate(total, defective) {
  let proportion = defective / total;

  return proportion;

  let percentage = proportion * 100;

  return percentage;
}

console.log(calculateDefectRate(200, 12));
```

Expected output:

```javascript
6
```

Actual output:

```javascript
0.06
```

Explain and correct the error.

### Solution

```javascript
function calculateDefectRate(total, defective) {
  let proportion = defective / total;

  let percentage = proportion * 100;

  return percentage;
}

console.log(calculateDefectRate(200, 12));
```

Output:

```javascript
6
```

### Explanation

The original function returned before converting the proportion into a percentage.

```javascript
return proportion;
```

Once this statement executes, all subsequent statements in that invocation are skipped.

The return statement should be placed after the required computation.

# 6. Conditional Return Values

## 6.1 Understanding conditional returns

A function can return different values depending on its inputs.

```javascript
function classifyNumber(number) {
  if (number > 0) {
    return "Positive";
  } else if (number < 0) {
    return "Negative";
  } else {
    return "Zero";
  }
}
```

Although the function contains three return statements, only one executes during each invocation.

## Beginner Example 1: Classifying library borrowing periods

### Question

A library classifies borrowed books according to the number of days they have been held.

| **Days held** | **Status**              |
|---------------|-------------------------|
| 0â€“7           | Within borrowing period |
| 8â€“14          | Reminder required       |
| Above 14      | Overdue                 |

Write a function that returns the appropriate status.

### Solution

```javascript
function classifyBorrowing(days) {
  if (days <= 7) {
    return "Within borrowing period";
  } else if (days <= 14) {
    return "Reminder required";
  } else {
    return "Overdue";
  }
}

console.log(classifyBorrowing(5));
console.log(classifyBorrowing(10));
console.log(classifyBorrowing(20));
```

Output:

```javascript
Within borrowing period
Reminder required
Overdue
```

### Why is the second condition sufficient?

```javascript
else if (days <= 14)
```

This condition is evaluated only when:

```javascript
days <= 7
```

Is false.

Therefore, JavaScript already knows that days is greater than 7.

We do not need to write:

```javascript
days > 7 && days <= 14
```

### Trace table

| **Days** | **days \<= 7** | **days \<= 14** | **Returned value**      |
|----------|----------------|-----------------|-------------------------|
| 5        | true           | Not evaluated   | Within borrowing period |
| 7        | true           | Not evaluated   | Within borrowing period |
| 8        | false          | true            | Reminder required       |
| 14       | false          | true            | Reminder required       |
| 15       | false          | false           | Overdue                 |

## Intermediate Example 2: Determining irrigation requirements

### Question

An automated agricultural monitoring system uses soil moisture and expected rainfall to determine irrigation requirements.

Apply the following simplified rules:

- If soil moisture is at least 70%, return 0 litres.

- Otherwise, if expected rainfall is at least 10 mm, return 0 litres.

- If soil moisture is below 30%, return 40 litres.

- Otherwise, return 20 litres.

### Solution

```javascript
function calculateIrrigation(moisture, rainfall) {
  if (moisture >= 70) {
    return 0;
  }

  if (rainfall >= 10) {
    return 0;
  }

  if (moisture < 30) {
    return 40;
  }

  return 20;
}

console.log(calculateIrrigation(80, 0));
console.log(calculateIrrigation(20, 15));
console.log(calculateIrrigation(25, 2));
console.log(calculateIrrigation(50, 3));
```

Output:

```javascript
0
0
40
20
```

### Why does the order matter?

Consider:

```javascript
calculateIrrigation(20, 15);
```

The soil is dry, but sufficient rainfall is expected.

If we checked low moisture first, the function would return 40 litres before considering rainfall.

The conditions must follow the priority of the requirements.

### Trace table

| **Moisture** | **Rainfall** | **First matching rule** | **Returned value** |
|--------------|--------------|-------------------------|--------------------|
| 80           | 0            | Sufficient moisture     | 0                  |
| 20           | 15           | Expected rainfall       | 0                  |
| 25           | 2            | Low moisture            | 40                 |
| 50           | 3            | Remaining case          | 20                 |

### Interactive exploration

### Soil moisture

**25%**

### Expected rainfall

**2 mm**

Returned irrigation requirement

# 40 litres

Low soil moisture

calculateIrrigation(25, 2)

These irrigation thresholds are illustrative programming rules, not agricultural recommendations.

## Advanced Example 3: Selecting a quality-control action

### Question

A factory inspects manufactured products using three measurements:

- Number of critical defects.

- Number of minor defects.

- Whether the safety test passed.

The following rules apply in priority order:

1.  If the safety test failed, return "Reject".

2.  If any critical defect exists, return "Reject".

3.  If more than five minor defects exist, return "Rework".

4.  If at least one minor defect exists, return "Review".

5.  Otherwise, return "Approve".

### Solution

```javascript
function determineQualityAction(
  criticalDefects,
  minorDefects,
  safetyPassed
) {
  if (safetyPassed === false) {
    return "Reject";
  }

  if (criticalDefects > 0) {
    return "Reject";
  }

  if (minorDefects > 5) {
    return "Rework";
  }

  if (minorDefects > 0) {
    return "Review";
  }

  return "Approve";
}

console.log(determineQualityAction(0, 0, true));
console.log(determineQualityAction(0, 3, true));
console.log(determineQualityAction(0, 8, true));
console.log(determineQualityAction(1, 2, true));
console.log(determineQualityAction(0, 0, false));
```

Output:

```javascript
Approve
Review
Rework
Reject
Reject
```

### Trace table

| **Critical** | **Minor** | **Safety passed** | **First matching rule** | **Result** |
|--------------|-----------|-------------------|-------------------------|------------|
| 0            | 0         | true              | No defects              | Approve    |
| 0            | 3         | true              | Minor defects           | Review     |
| 0            | 8         | true              | Excessive minor defects | Rework     |
| 1            | 2         | true              | Critical defect         | Reject     |
| 0            | 0         | false             | Safety failure          | Reject     |

### Design improvement

The first two conditions return the same result.

They can be combined using the logical OR operator.

```javascript
function determineQualityAction(
  criticalDefects,
  minorDefects,
  safetyPassed
) {
  if (safetyPassed === false || criticalDefects > 0) {
    return "Reject";
  }

  if (minorDefects > 5) {
    return "Rework";
  }

  if (minorDefects > 0) {
    return "Review";
  }

  return "Approve";
}
```

Both versions are correct for the specified inputs.

Separate conditions can make individual business rules more visible. Combining related conditions can reduce repetition.

# 7. Early Returns and Guard Clauses

## 7.1 Understanding early returns

An early return terminates a function before reaching its normal final operation.

```javascript
function divide(a, b) {
  if (b === 0) {
    return "Cannot divide by zero";
  }

  return a / b;
}
```

The function checks a special condition before performing its main operation.

## 7.2 Understanding guard clauses

A guard clause is an early check that prevents a function from continuing when a required condition is not satisfied.

Common uses include invalid inputs, missing values, unsupported operations and situations where further processing is unnecessary.

## Beginner Example 1: Validating a percentage

### Question

Write a function that receives a percentage.

Return "Invalid percentage" if it is below 0 or above 100.

Otherwise, return "Valid percentage".

### Solution

```javascript
function validatePercentage(percentage) {
  if (percentage < 0 || percentage > 100) {
    return "Invalid percentage";
  }

  return "Valid percentage";
}
```

### Expression decomposition

```javascript
percentage < 0 || percentage > 100
```

A percentage is outside the accepted range if either condition is true.

The OR operator is appropriate because only one of these invalid conditions needs to occur.

### Trace table

| **Percentage** | **Below 0** | **Above 100** | **Returned value** |
|----------------|-------------|---------------|--------------------|
| -5             | true        | Not evaluated | Invalid percentage |
| 0              | false       | false         | Valid percentage   |
| 75             | false       | false         | Valid percentage   |
| 100            | false       | false         | Valid percentage   |
| 110            | false       | true          | Invalid percentage |

This function assumes a numeric input.

## Intermediate Example 2: Validating room reservations

### Question

A training centre accepts room reservation requests.

A request is accepted only when:

- The number of participants is positive.

- The number of participants does not exceed room capacity.

- The requested duration is between one and eight hours.

- The room is available.

Return a descriptive result for the first failed requirement.

### Solution

```javascript
function evaluateReservation(
  participants,
  capacity,
  hours,
  available
) {
  if (participants <= 0) {
    return "Invalid participant count";
  }

  if (participants > capacity) {
    return "Room capacity exceeded";
  }

  if (hours < 1 || hours > 8) {
    return "Invalid reservation duration";
  }

  if (available === false) {
    return "Room unavailable";
  }

  return "Reservation accepted";
}
```

### Test cases

```javascript
console.log(evaluateReservation(0, 30, 4, true));

console.log(evaluateReservation(40, 30, 4, true));

console.log(evaluateReservation(20, 30, 10, true));

console.log(evaluateReservation(20, 30, 4, false));

console.log(evaluateReservation(20, 30, 4, true));
```

Output:

```javascript
Invalid participant count
Room capacity exceeded
Invalid reservation duration
Room unavailable
Reservation accepted
```

### Trace table

| **Participants** | **Capacity** | **Hours** | **Available** | **Result**                   |
|------------------|--------------|-----------|---------------|------------------------------|
| 0                | 30           | 4         | true          | Invalid participant count    |
| 40               | 30           | 4         | true          | Room capacity exceeded       |
| 20               | 30           | 10        | true          | Invalid reservation duration |
| 20               | 30           | 4         | false         | Room unavailable             |
| 20               | 30           | 4         | true          | Reservation accepted         |

### Comparison with nested conditionals

Without early returns, the same logic could be implemented as:

```javascript
function evaluateReservation(
  participants,
  capacity,
  hours,
  available
) {
  if (participants > 0) {
    if (participants <= capacity) {
      if (hours >= 1 && hours <= 8) {
        if (available === true) {
          return "Reservation accepted";
        } else {
          return "Room unavailable";
        }
      } else {
        return "Invalid reservation duration";
      }
    } else {
      return "Room capacity exceeded";
    }
  } else {
    return "Invalid participant count";
  }
}
```

The nested implementation is valid for the expected input types, but it introduces unnecessary indentation.

Guard clauses allow us to eliminate invalid cases and then proceed with the main operation.

## Advanced Example 3: Calculating a valid manufacturing yield

### Question

Manufacturing yield represents the percentage of produced components that meet quality requirements.

Write a function that returns the manufacturing yield.

Requirements:

- Both inputs must be finite numbers.

- The total produced must be greater than zero.

- The number accepted cannot be negative.

- The number accepted cannot exceed the total produced.

- Return null if any requirement is violated.

### Solution

```javascript
function calculateYield(produced, accepted) {
  if (
    typeof produced !== "number" ||
    typeof accepted !== "number"
  ) {
    return null;
  }

  if (
    produced !== produced ||
    accepted !== accepted ||
    produced === Infinity ||
    accepted === Infinity ||
    produced === -Infinity ||
    accepted === -Infinity
  ) {
    return null;
  }

  if (produced <= 0) {
    return null;
  }

  if (accepted < 0 || accepted > produced) {
    return null;
  }

  return accepted / produced * 100;
}

let result = calculateYield(500, 475);

if (result === null) {
  console.log("Invalid production data");
} else {
  console.log("Yield:", result);
}
```

Output:

```javascript
Yield: 95
```

### Understanding the validation

```javascript
typeof produced !== "number"
```

Checks whether the input has an unexpected type.

However, NaN also has the type "number".

```javascript
produced !== produced
```

Detects NaN, because NaN is the only JavaScript value that is not strictly equal to itself.

The infinity checks reject positive and negative infinity.

In practical JavaScript, Number.isFinite() provides a much simpler way to perform these checks. We are using already accessible operators here rather than depending on object methods.

### Why return null?

Zero is a legitimate manufacturing yield.

```javascript
calculateYield(500, 0);
```

Returns 0.

Returning 0 for invalid data would make it difficult to distinguish an invalid calculation from a valid zero yield.

null deliberately represents the absence of a valid result.

### Test cases

| **Produced** | **Accepted** | **Returned value** |
|--------------|--------------|--------------------|
| 500          | 475          | 95                 |
| 500          | 0            | 0                  |
| 0            | 0            | null               |
| 100          | 120          | null               |
| 100          | -5           | null               |
| "100"        | 80           | null               |

### Important design principle

Do not use a failure value that could be confused with a legitimate result.

# 8. Return Values and Loops

This is where our previous knowledge of plain loops becomes particularly useful.

A function can contain a loop that calculates, searches, counts, accumulates or determines a result.

The function then returns that result.

## 8.1 Returning after a loop

```javascript
function calculateSum(limit) {
  let total = 0;

  for (let i = 1; i <= limit; i++) {
    total += i;
  }

  return total;
}
```

The return statement executes after all required iterations are completed.

## 8.2 Returning inside a loop

```javascript
function findFirstMultiple(limit, divisor) {
  for (let i = 1; i <= limit; i++) {
    if (i % divisor === 0) {
      return i;
    }
  }

  return -1;
}
```

Here, the function terminates immediately when the required value is found.

### Comparison

| **Return placement**                 | **Typical purpose**               |
|--------------------------------------|-----------------------------------|
| After the loop                       | Complete accumulation or counting |
| Inside a conditional within the loop | Stop when a result is found       |
| Inside the loop without a condition  | Return during the first iteration |
| Before the loop                      | Validation or special cases       |

## Beginner Example 1: Counting scheduled maintenance dates

### Question

A facility performs equipment maintenance on every day number that is divisible by either 4 or 6.

Write a function that returns the number of maintenance days within a given period.

If a day is divisible by both 4 and 6, count it only once.

### Solution

```javascript
function countMaintenanceDays(days) {
  let count = 0;

  for (let day = 1; day <= days; day++) {
    if (day % 4 === 0 || day % 6 === 0) {
      count++;
    }
  }

  return count;
}

console.log(countMaintenanceDays(12));
```

Output:

```javascript
4
```

### Problem pattern

This combines counting, conditional selection and logical OR.

### Expression decomposition

```javascript
day % 4 === 0 || day % 6 === 0
```

A maintenance day qualifies if it is divisible by 4, divisible by 6, or divisible by both.

Because there is only one increment operation, overlapping days are counted once.

### Trace table

| **Day** | **Divisible by 4** | **Divisible by 6** | **Count** |
|---------|--------------------|--------------------|-----------|
| 1       | No                 | No                 | 0         |
| 2       | No                 | No                 | 0         |
| 3       | No                 | No                 | 0         |
| 4       | Yes                | No                 | 1         |
| 5       | No                 | No                 | 1         |
| 6       | No                 | Yes                | 2         |
| 7       | No                 | No                 | 2         |
| 8       | Yes                | No                 | 3         |
| 9       | No                 | No                 | 3         |
| 10      | No                 | No                 | 3         |
| 11      | No                 | No                 | 3         |
| 12      | Yes                | Yes                | 4         |

After the loop:

```javascript
return count;
```

Returns 4.

## Intermediate Example 2: Finding the first synchronized operating day

### Question

Two machines undergo scheduled inspections at different intervals.

Machine A is inspected every four days.

Machine B is inspected every six days.

Write a function that returns the first day on which both machines require inspection within a given monitoring period.

Return -1 if no synchronized inspection occurs.

### Solution

```javascript
function findSharedInspection(intervalA, intervalB, days) {
  for (let day = 1; day <= days; day++) {
    if (
      day % intervalA === 0 &&
      day % intervalB === 0
    ) {
      return day;
    }
  }

  return -1;
}

console.log(findSharedInspection(4, 6, 20));

console.log(findSharedInspection(4, 6, 10));
```

Output:

```javascript
12
-1
```

### Why use AND instead of OR?

The previous example counted days satisfying either maintenance schedule.

This problem requires both schedules to coincide.

```javascript
day % intervalA === 0 &&
day % intervalB === 0
```

Both conditions must be true.

### Trace table

| **Day** | **day % 4** | **day % 6** | **Both zero?**  |
|---------|-------------|-------------|-----------------|
| 1       | 1           | 1           | No              |
| 2       | 2           | 2           | No              |
| 3       | 3           | 3           | No              |
| 4       | 0           | 4           | No              |
| 5       | 1           | 5           | No              |
| 6       | 2           | 0           | No              |
| 7       | 3           | 1           | No              |
| 8       | 0           | 2           | No              |
| 9       | 1           | 3           | No              |
| 10      | 2           | 4           | No              |
| 11      | 3           | 5           | No              |
| 12      | 0           | 0           | Yes â€” return 12 |

The function does not need to examine days 13 through 20.

The required first occurrence has already been found.

## 8.3 Return versus break

Both return and break can stop a loop, but they have different effects.

```javascript
function exampleBreak() {
  for (let i = 1; i <= 5; i++) {
    if (i === 3) {
      break;
    }

    console.log(i);
  }

  console.log("Finished");

  return 100;
}
```

Output when called:

```javascript
1
2
Finished
```

Returned value: 100.

Now consider:

```javascript
function exampleReturn() {
  for (let i = 1; i <= 5; i++) {
    if (i === 3) {
      return i;
    }

    console.log(i);
  }

  console.log("Finished");

  return 100;
}
```

Output when called:

```javascript
1
2
```

Returned value: 3.

| **Feature**                      | **break** | **return**                   |
|----------------------------------|-----------|------------------------------|
| Stops the current loop           | Yes       | Yes, by exiting the function |
| Terminates the function          | No        | Yes                          |
| Sends a value to the caller      | No        | Yes                          |
| Allows statements after the loop | Yes       | No, for that invocation      |

## Intermediate Example 3: Determining whether a number is prime

### Question

Write a function that determines whether a positive integer is a prime number.

A prime number is an integer greater than 1 that has exactly two positive divisors: 1 and itself.

Return true if the number is prime and false otherwise.

### Problem analysis

For a number to be prime, no integer between 2 and the number minus 1 should divide it exactly.

If we discover even one additional divisor, we can immediately return false.

### Solution

```javascript
function isPrime(number) {
  if (number <= 1) {
    return false;
  }

  for (let divisor = 2; divisor < number; divisor++) {
    if (number % divisor === 0) {
      return false;
    }
  }

  return true;
}

console.log(isPrime(7));
console.log(isPrime(12));
console.log(isPrime(2));
console.log(isPrime(1));
```

Output:

```javascript
true
false
true
false
```

### Why initialize divisor to 2?

Every positive integer is divisible by 1.

Testing divisibility by 1 would incorrectly reject every prime number.

### Why use divisor \< number?

Every positive integer is divisible by itself.

We are searching for additional divisors, not the two expected divisors.

### Trace table: isPrime(7)

| **Divisor** | **Remainder** | **Divides exactly?** | **Action**  |
|-------------|---------------|----------------------|-------------|
| 2           | 1             | No                   | Continue    |
| 3           | 1             | No                   | Continue    |
| 4           | 3             | No                   | Continue    |
| 5           | 2             | No                   | Continue    |
| 6           | 1             | No                   | Continue    |
| 7           | Not evaluated | Loop ends            | Return true |

### Trace table: isPrime(12)

| **Divisor** | **Remainder** | **Divides exactly?** | **Action**   |
|-------------|---------------|----------------------|--------------|
| 2           | 0             | Yes                  | Return false |

### Why return true after the loop?

We cannot conclude that a number is prime simply because one attempted divisor failed.

All necessary divisors must be checked before returning true.

However, one successful divisor is sufficient to return false.

### Improved implementation

We can reduce unnecessary iterations.

```javascript
function isPrime(number) {
  if (number <= 1) {
    return false;
  }

  for (
    let divisor = 2;
    divisor * divisor <= number;
    divisor++
  ) {
    if (number % divisor === 0) {
      return false;
    }
  }

  return true;
}
```

Factors occur in pairs.

For example, the factors of 36 include:

```javascript
1 Ã— 36
2 Ã— 18
3 Ã— 12
4 Ã— 9
6 Ã— 6
```

If a composite number has a factor greater than its square root, it also has a corresponding factor at or below its square root.

Therefore, we only need to test divisors while:

```javascript
divisor * divisor <= number
```

### Interactive trace

### Number to examine

# 29

| Divisor | Remainder | Action   |
|---------|-----------|----------|
| 2       | 1         | Continue |
| 3       | 2         | Continue |
| 4       | 1         | Continue |
| 5       | 4         | Continue |

**Returned value**

true

29 is prime.

The function assumes an integer input.

## Advanced Example 4: Finding when a reservoir reaches a critical level

### Question

A reservoir starts with a specified amount of water.

Every day:

- A fixed amount of water enters the reservoir.

- Water consumption starts at a specified amount.

- Daily consumption increases by a specified amount after each day.

Write a function that returns the first day on which the remaining water reaches or falls below a critical level.

Return:

- 0 if the initial water level is already critical.

- The first critical day if the level becomes critical during monitoring.

- -1 if it never becomes critical during monitoring.

### Given data

| **Parameter**              | **Value** |
|----------------------------|-----------|
| Initial water              | 1000 L    |
| Daily inflow               | 50 L      |
| Initial consumption        | 100 L     |
| Daily consumption increase | 25 L      |
| Critical level             | 300 L     |
| Monitoring period          | 10 days   |

### Problem analysis

This problem combines simulation, changing state, accumulation of effects, conditional searching and early termination.

The daily water level depends on the previous day's water level.

The daily consumption also changes over time.

### Solution

```javascript
function findCriticalDay(
  initialWater,
  inflow,
  initialConsumption,
  increase,
  criticalLevel,
  days
) {
  let water = initialWater;

  let consumption = initialConsumption;

  if (water <= criticalLevel) {
    return 0;
  }

  for (let day = 1; day <= days; day++) {
    water += inflow;

    water -= consumption;

    if (water <= criticalLevel) {
      return day;
    }

    consumption += increase;
  }

  return -1;
}

let criticalDay = findCriticalDay(
  1000,
  50,
  100,
  25,
  300,
  10
);

console.log(criticalDay);
```

Output:

```javascript
7
```

### Detailed code explanation

```javascript
let water = initialWater;
```

This variable represents the changing water level.

It is initialized outside the loop because the water remaining at the end of one day must carry into the next day.

```javascript
let consumption = initialConsumption;
```

Consumption also changes across iterations.

Initializing it inside the loop would reset the consumption every day.

```javascript
if (water <= criticalLevel) {
  return 0;
}
```

The reservoir may already be critical before monitoring begins.

Day zero represents this initial state.

```javascript
water += inflow;
```

Equivalent to:

```javascript
water = water + inflow;
```

Adds the daily water supply.

```javascript
water -= consumption;
```

Equivalent to:

```javascript
water = water - consumption;
```

Removes the water consumed during the day.

```javascript
if (water <= criticalLevel) {
  return day;
}
```

Checks whether the required event has occurred.

Because the question asks for the first critical day, further iterations are unnecessary.

```javascript
consumption += increase;
```

Prepares the consumption amount for the following day.

### Trace table

| **Day** | **Starting water** | **Inflow** | **Consumption** | **Ending water** | **Critical?** |
|---------|--------------------|------------|-----------------|------------------|---------------|
| 0       | 1000               | â€”          | â€”               | 1000             | No            |
| 1       | 1000               | 50         | 100             | 950              | No            |
| 2       | 950                | 50         | 125             | 875              | No            |
| 3       | 875                | 50         | 150             | 775              | No            |
| 4       | 775                | 50         | 175             | 650              | No            |
| 5       | 650                | 50         | 200             | 500              | No            |
| 6       | 500                | 50         | 225             | 325              | No            |
| 7       | 325                | 50         | 250             | 125              | Yes           |

<img src="unit02-assets/media/image1.png" style="width:3.50278in;height:4.50278in" alt="Chart" />

â–  Remaining water

â–  Critical level

### Why return -1 instead of 0?

Day zero is already a legitimate result.

Returning zero for an unsuccessful search would create ambiguity.

The value -1 represents a day that cannot occur within the monitoring period.

This is called a sentinel value.

## Advanced Example 5: Finding the longest uninterrupted operating period

### Question

A machine operates for a specified number of days.

It is unavailable on every day divisible by a given maintenance interval.

Write a function that returns the longest sequence of consecutive operating days.

For example, during a ten-day period with maintenance every fourth day:

```javascript
Day:       1 2 3 4 5 6 7 8 9 10
Operating: Y Y Y N Y Y Y N Y Y
```

The longest uninterrupted operating period is three days.

### Problem analysis

We are not counting all operating days.

We are measuring consecutive operating days.

This requires two variables:

- currentStreak: length of the current operating sequence.

- longestStreak: largest sequence encountered so far.

### Solution

```javascript
function findLongestOperatingPeriod(days, maintenanceInterval) {
  let currentStreak = 0;

  let longestStreak = 0;

  for (let day = 1; day <= days; day++) {
    if (day % maintenanceInterval === 0) {
      currentStreak = 0;
    } else {
      currentStreak++;

      if (currentStreak > longestStreak) {
        longestStreak = currentStreak;
      }
    }
  }

  return longestStreak;
}

console.log(findLongestOperatingPeriod(10, 4));
console.log(findLongestOperatingPeriod(15, 6));
console.log(findLongestOperatingPeriod(3, 5));
console.log(findLongestOperatingPeriod(10, 1));
```

Output:

```javascript
3
5
3
0
```

### Expression decomposition

```javascript
currentStreak = 0;
```

Maintenance interrupts the current sequence.

The streak must restart when operation resumes.

```javascript
currentStreak++;
```

Each operating day extends the current uninterrupted sequence by one.

```javascript
if (currentStreak > longestStreak)
```

Determines whether the current sequence has established a new maximum.

```javascript
longestStreak = currentStreak;
```

Preserves the new maximum.

### Trace table

| **Day** | **Maintenance?** | **Current streak** | **Longest streak** |
|---------|------------------|--------------------|--------------------|
| 1       | No               | 1                  | 1                  |
| 2       | No               | 2                  | 2                  |
| 3       | No               | 3                  | 3                  |
| 4       | Yes              | 0                  | 3                  |
| 5       | No               | 1                  | 3                  |
| 6       | No               | 2                  | 3                  |
| 7       | No               | 3                  | 3                  |
| 8       | Yes              | 0                  | 3                  |
| 9       | No               | 1                  | 3                  |
| 10      | No               | 2                  | 3                  |

### Operating sequence

O = Operating, M = Maintenance. Longest streak = 3 days.

### Why not return inside the loop?

The first operating streak may not necessarily be the longest.

The function must complete the required examination before returning the maximum.

This problem assumes a positive integer maintenance interval.

# 9. Returning and Using Boolean Values

## 9.1 Understanding boolean-returning functions

A function that answers a yes-or-no question can return a boolean.

```javascript
function isEven(number) {
  return number % 2 === 0;
}
```

The expression itself evaluates to either true or false.

Functions of this kind are commonly called predicate functions.

Common naming conventions include:

| **Prefix** | **Purpose**                             |
|------------|-----------------------------------------|
| is         | Checks a state or characteristic        |
| has        | Checks possession or existence          |
| can        | Checks capability or permission         |
| should     | Checks whether an action is appropriate |
| needs      | Checks whether something is required    |

These are conventions, not JavaScript syntax requirements.

## Beginner Example 1: Checking whether a package fits

### Question

A storage locker has a fixed width, height and depth.

Write a function that determines whether a package fits without rotating it.

### Solution

```javascript
function canFitPackage(
  packageWidth,
  packageHeight,
  packageDepth,
  lockerWidth,
  lockerHeight,
  lockerDepth
) {
  return packageWidth <= lockerWidth &&
         packageHeight <= lockerHeight &&
         packageDepth <= lockerDepth;
}

console.log(canFitPackage(30, 20, 40, 35, 25, 45));

console.log(canFitPackage(30, 50, 40, 35, 25, 45));
```

Output:

```javascript
true
false
```

### Expression decomposition

For the first invocation:

```javascript
30 <= 35 &&
20 <= 25 &&
40 <= 45
```

Becomes:

```javascript
true && true && true
```

Which produces true.

All three dimensions must fit.

## Beginner Example 2: Checking examination eligibility

### Question

A student may sit an examination only if:

- Attendance is at least 75%.

- Coursework has been submitted.

- Registration is complete.

Write a function that returns whether the student is eligible.

### Solution

```javascript
function isEligible(
  attendance,
  courseworkSubmitted,
  registered
) {
  return attendance >= 75 &&
         courseworkSubmitted === true &&
         registered === true;
}

if (isEligible(80, true, true)) {
  console.log("Examination permitted");
} else {
  console.log("Examination not permitted");
}
```

Output:

```javascript
Examination permitted
```

### Why return a boolean rather than a message?

The caller may need to display a message, perform another check, update a counter or combine the result with other conditions.

Returning a boolean preserves flexibility.

## Intermediate Example 3: Determining whether two time periods overlap

### Question

A meeting room cannot accommodate two meetings at the same time.

Meeting times are represented as minutes after midnight.

Write a function that determines whether two meetings overlap.

A meeting ending exactly when another begins does not count as an overlap.

### Problem analysis

Two meetings overlap when:

- Meeting A begins before Meeting B ends.

- Meeting B begins before Meeting A ends.

Both conditions must be satisfied.

### Solution

```javascript
function hasOverlap(startA, endA, startB, endB) {
  return startA < endB && startB < endA;
}

console.log(hasOverlap(540, 600, 570, 630));

console.log(hasOverlap(540, 600, 600, 660));

console.log(hasOverlap(540, 600, 480, 530));
```

Output:

```javascript
true
false
false
```

### Visual explanation

### Trace table

| **Meeting A** | **Meeting B** | **startA \< endB** | **startB \< endA** | **Result** |
|---------------|---------------|--------------------|--------------------|------------|
| 540â€“600       | 570â€“630       | true               | true               | true       |
| 540â€“600       | 600â€“660       | true               | false              | false      |
| 540â€“600       | 480â€“530       | false              | Not evaluated      | false      |
| 540â€“600       | 550â€“580       | true               | true               | true       |
| 540â€“600       | 500â€“650       | true               | true               | true       |

### Why use strict less-than comparisons?

Using \<= would classify two adjacent meetings as overlapping.

The requirement explicitly allows one meeting to start when another ends.

This example demonstrates how the choice of comparison operator depends on the precise requirements.

We assume each meeting has a valid start time earlier than its end time.

## Advanced Example 4: Checking whether a production target is achievable

### Question

A production facility has two machines.

Machine A operates every day.

Machine B operates every day except maintenance days, which occur every third day.

Write a function that determines whether a production target can be achieved within a specified number of days.

Return true immediately when the target is achieved.

Otherwise, return false.

### Solution

```javascript
function canAchieveTarget(
  rateA,
  rateB,
  target,
  days
) {
  let total = 0;

  if (target <= 0) {
    return true;
  }

  for (let day = 1; day <= days; day++) {
    total += rateA;

    if (day % 3 !== 0) {
      total += rateB;
    }

    if (total >= target) {
      return true;
    }
  }

  return false;
}

console.log(canAchieveTarget(40, 30, 300, 5));

console.log(canAchieveTarget(40, 30, 400, 5));
```

Output:

```javascript
true
false
```

### Trace table

| **Day** | **Machine A** | **Machine B** | **Daily output** | **Cumulative output** |
|---------|---------------|---------------|------------------|-----------------------|
| 1       | 40            | 30            | 70               | 70                    |
| 2       | 40            | 30            | 70               | 140                   |
| 3       | 40            | 0             | 40               | 180                   |
| 4       | 40            | 30            | 70               | 250                   |
| 5       | 40            | 30            | 70               | 320                   |

For a target of 300, the function returns true on day five.

For a target of 400, the loop finishes without achieving the target, so the function returns false.

### Alternative using a boolean flag

```javascript
function canAchieveTarget(
  rateA,
  rateB,
  target,
  days
) {
  let total = 0;

  let achieved = target <= 0;

  for (let day = 1; day <= days; day++) {
    if (achieved) {
      break;
    }

    total += rateA;

    if (day % 3 !== 0) {
      total += rateB;
    }

    if (total >= target) {
      achieved = true;
      break;
    }
  }

  return achieved;
}
```

Both approaches work for the intended inputs.

However, the early-return implementation is simpler because the function only needs to answer whether the target is achievable.

A flag is more useful when additional processing must continue after detecting an event.

# 10. Combining Functions Through Return Values

## 10.1 Understanding function composition

Functions can work together by passing the result of one operation into another.

```javascript
function double(number) {
  return number * 2;
}

function addTen(number) {
  return number + 10;
}

let result = addTen(double(5));

console.log(result);
```

Output:

```javascript
20
```

### Evaluation order

```javascript
addTen(double(5))
```

First:

```javascript
double(5)
```

Returns 10.

Then:

```javascript
addTen(10)
```

Returns 20.

## Beginner Example 1: Converting recording duration

### Question

Write two functions:

- One converts hours into minutes.

- Another converts minutes into seconds.

Combine the functions to calculate the number of seconds in 2.5 hours.

### Solution

```javascript
function hoursToMinutes(hours) {
  return hours * 60;
}

function minutesToSeconds(minutes) {
  return minutes * 60;
}

let duration = minutesToSeconds(hoursToMinutes(2.5));

console.log(duration);
```

Output:

```javascript
9000
```

### Trace table

| **Function call**     | **Calculation** | **Returned value** |
|-----------------------|-----------------|--------------------|
| hoursToMinutes(2.5)   | 2.5 \* 60       | 150                |
| minutesToSeconds(150) | 150 \* 60       | 9000               |

### Alternative implementation

```javascript
let minutes = hoursToMinutes(2.5);

let seconds = minutesToSeconds(minutes);

console.log(seconds);
```

The second implementation is easier to inspect because the intermediate result is named.

## Intermediate Example 2: Calculating usable construction material

### Question

A construction project requires tiles to cover a rectangular floor.

Each tile has a specified area.

The project requires an additional 10% material allowance for cutting and breakage.

Write separate functions to calculate:

1.  Floor area.

2.  Required area including the allowance.

3.  Whole tiles required.

Given:

- Floor length: 8 metres.

- Floor width: 6 metres.

- Tile area: 0.25 square metres.

### Solution

```javascript
function calculateArea(length, width) {
  return length * width;
}

function addAllowance(area, percentage) {
  return area + area * percentage / 100;
}

function calculateTiles(area, tileArea) {
  let tiles = 0;

  let coveredArea = 0;

  while (coveredArea < area) {
    coveredArea += tileArea;

    tiles++;
  }

  return tiles;
}

let floorArea = calculateArea(8, 6);

let requiredArea = addAllowance(floorArea, 10);

let tiles = calculateTiles(requiredArea, 0.25);

console.log("Floor area:", floorArea);
console.log("Required area:", requiredArea);
console.log("Tiles:", tiles);
```

Output:

```javascript
Floor area: 48
Required area: 52.8
Tiles: 212
```

### Problem decomposition

| **Function**     | **Responsibility**             |
|------------------|--------------------------------|
| calculateArea()  | Calculate rectangular area     |
| addAllowance()   | Increase area by a percentage  |
| calculateTiles() | Determine whole tiles required |

### Detailed loop explanation

```javascript
while (coveredArea < area)
```

Continue adding tiles until the covered area reaches or exceeds the required area.

```javascript
coveredArea += tileArea;
```

Each tile contributes its area to the total coverage.

```javascript
tiles++;
```

Counts each tile used.

### Selected trace table

| **Tiles** | **Covered area** | **Sufficient?** |
|-----------|------------------|-----------------|
| 0         | 0                | No              |
| 1         | 0.25             | No              |
| 2         | 0.50             | No              |
| 210       | 52.50            | No              |
| 211       | 52.75            | No              |
| 212       | 53.00            | Yes             |

### Combined invocation

```javascript
let tiles = calculateTiles(
  addAllowance(calculateArea(8, 6), 10),
  0.25
);
```

This produces the same result.

However, deeply nested function calls can become difficult to read.

The version using intermediate variables is preferable here.

The loop is deliberately used to reinforce existing knowledge. In production code, a direct rounding calculation is more efficient. The example assumes positive tile area and ignores actual tile layout and cutting geometry.

## Advanced Example 3: Designing a reusable telecommunications usage evaluator

### Question

A telecommunications provider wants to evaluate a customer's monthly data usage.

The billing rules are:

- The customer has a monthly data allowance.

- Usage beyond the allowance incurs an additional charge per gigabyte.

- A warning is issued when usage reaches at least 80% of the allowance.

- If usage exceeds the allowance, the status becomes "Allowance exceeded".

Write separate functions that calculate:

- Excess data.

- Additional charge.

- Usage percentage.

- Usage status.

### Given data

| **Parameter** | **Value**  |
|---------------|------------|
| Allowance     | 50 GB      |
| Actual usage  | 62 GB      |
| Excess rate   | 120 per GB |

### Solution

```javascript
function calculateExcess(usage, allowance) {
  if (usage <= allowance) {
    return 0;
  }

  return usage - allowance;
}

function calculateExtraCharge(excess, rate) {
  return excess * rate;
}

function calculateUsagePercentage(usage, allowance) {
  return usage / allowance * 100;
}

function determineUsageStatus(percentage) {
  if (percentage > 100) {
    return "Allowance exceeded";
  }

  if (percentage >= 80) {
    return "Usage warning";
  }

  return "Normal usage";
}

let allowance = 50;

let usage = 62;

let excess = calculateExcess(usage, allowance);

let charge = calculateExtraCharge(excess, 120);

let percentage = calculateUsagePercentage(
  usage,
  allowance
);

let status = determineUsageStatus(percentage);

console.log("Excess data:", excess);
console.log("Extra charge:", charge);
console.log("Usage percentage:", percentage);
console.log("Status:", status);
```

Output:

```javascript
Excess data: 12
Extra charge: 1440
Usage percentage: 124
Status: Allowance exceeded
```

### Trace table

| **Function**             | **Inputs** | **Returned value** |
|--------------------------|------------|--------------------|
| calculateExcess          | 62, 50     | 12                 |
| calculateExtraCharge     | 12, 120    | 1440               |
| calculateUsagePercentage | 62, 50     | 124                |
| determineUsageStatus     | 124        | Allowance exceeded |

### Information flow

### Interactive exploration

### Monthly allowance

**50 GB**

### Actual usage

**62 GB**

### Excess rate

**120 per GB**

Usage percentage

**124.0%**

Excess data

# 12 GB

Additional charge

# 1,440

Allowance exceeded

### Why use multiple functions?

Each function has a distinct responsibility.

The charging rules could change without requiring us to rewrite the percentage calculation.

The status thresholds could change without affecting how excess data is calculated.

This is an introduction to modular problem-solving.

# 11. Undefined Return Values

## 11.1 Functions without return statements

Every ordinary JavaScript function invocation that completes normally produces a value.

If no explicit value is returned, the result is undefined.

```javascript
function displayNotice() {
  console.log("System ready");
}

let result = displayNotice();

console.log(result);
```

Output:

```javascript
System ready
undefined
```

## 11.2 Return without a value

```javascript
function stopProcessing() {
  return;
}

console.log(stopProcessing());
```

Output:

```javascript
undefined
```

A bare return statement terminates execution without providing a specific result.

## 11.3 Explicitly returning undefined

```javascript
function getUnavailableValue() {
  return undefined;
}
```

This also produces undefined.

| **Implementation**  | **Returned value** |
|---------------------|--------------------|
| No return statement | undefined          |
| return;             | undefined          |
| return undefined;   | undefined          |

## Beginner Example 1: Stopping an operation without returning data

### Question

Write a function that displays a warning if a requested operation is not permitted.

If permission is denied, stop the function before displaying the execution message.

### Solution

```javascript
function executeOperation(permitted) {
  if (permitted === false) {
    console.log("Permission denied");

    return;
  }

  console.log("Executing operation");
}

executeOperation(false);

executeOperation(true);
```

Output:

```javascript
Permission denied
Executing operation
```

### Why use a bare return?

The function is designed to perform an action rather than calculate a reusable value.

We only need to prevent further execution.

## Intermediate Example 2: Missing return paths

### Question

A programmer writes a function to classify examination results.

```javascript
function classifyResult(mark) {
  if (mark >= 70) {
    return "Distinction";
  }

  if (mark >= 50) {
    return "Pass";
  }
}

console.log(classifyResult(80));
console.log(classifyResult(60));
console.log(classifyResult(35));
```

Predict the output.

### Answer

```javascript
Distinction
Pass
undefined
```

The third invocation does not satisfy either condition.

Execution reaches the end of the function without returning a value.

### Corrected solution

```javascript
function classifyResult(mark) {
  if (mark >= 70) {
    return "Distinction";
  }

  if (mark >= 50) {
    return "Pass";
  }

  return "Fail";
}
```

### Trace table

| **Mark** | **First condition** | **Second condition** | **Result**  |
|----------|---------------------|----------------------|-------------|
| 80       | true                | Not evaluated        | Distinction |
| 60       | false               | true                 | Pass        |
| 35       | false               | false                | Fail        |

### Design principle

When a function is expected to calculate or classify a result, ensure that every intended execution path returns an appropriate value.

# 12. Function Design and Problem-Solving

## 12.1 A systematic problem-solving framework

When designing a function that returns a value, consider:

| **Step**                | **Question**                                    |
|-------------------------|-------------------------------------------------|
| Understand the problem  | What must be accomplished?                      |
| Identify inputs         | What information does the function need?        |
| Identify output         | What should the function return?                |
| Determine output type   | Number, string, boolean or absence of a result? |
| Identify rules          | What conditions govern the result?              |
| Select patterns         | Counting, searching, accumulation, simulation?  |
| Identify special cases  | What could prevent a valid calculation?         |
| Select return placement | Before, inside or after a loop?                 |
| Test the solution       | Do normal and boundary cases work?              |

## Advanced Integrated Example: Finding the best production plan

### Question

A factory has several possible machine configurations.

Each configuration uses a different number of identical machines.

Every machine produces 40 components per day.

On every fourth day, one machine is unavailable for maintenance.

The factory must produce at least 900 components within five days.

Write a program that determines the minimum number of machines required, considering configurations from one to six machines.

Return -1 if none of the configurations can achieve the target.

### Problem decomposition

We need to solve two separate problems.

First, calculate the total production for a given machine configuration.

Second, search for the smallest configuration that achieves the target.

### Function 1: Calculate production

```javascript
function calculateProduction(machines, rate, days) {
  let total = 0;

  for (let day = 1; day <= days; day++) {
    let operatingMachines = machines;

    if (day % 4 === 0) {
      operatingMachines--;
    }

    let dailyProduction = operatingMachines * rate;

    total += dailyProduction;
  }

  return total;
}
```

### Function 2: Search for the minimum configuration

```javascript
function findMinimumMachines(
  target,
  rate,
  days,
  maximumMachines
) {
  for (
    let machines = 1;
    machines <= maximumMachines;
    machines++
  ) {
    let production = calculateProduction(
      machines,
      rate,
      days
    );

    if (production >= target) {
      return machines;
    }
  }

  return -1;
}
```

### Main program

```javascript
let requiredMachines = findMinimumMachines(
  900,
  40,
  5,
  6
);

if (requiredMachines === -1) {
  console.log("No suitable configuration");
} else {
  console.log("Required machines:", requiredMachines);

  let production = calculateProduction(
    requiredMachines,
    40,
    5
  );

  console.log("Expected production:", production);
}
```

Output:

```javascript
Required machines: 5
Expected production: 960
```

### Detailed explanation of variable placement

```javascript
let total = 0;
```

Declared outside the production loop because production must accumulate across days.

```javascript
let operatingMachines = machines;
```

Declared inside the loop because the number of operating machines must be recalculated for each day.

If this variable were initialized outside the loop and repeatedly reduced during maintenance, the machine count would incorrectly continue decreasing.

```javascript
let dailyProduction = operatingMachines * rate;
```

Declared inside the loop because daily production depends on that day's operating machines.

### Inner calculation trace: Five machines

| **Day** | **Available machines** | **Rate** | **Daily production** | **Total** |
|---------|------------------------|----------|----------------------|-----------|
| 1       | 5                      | 40       | 200                  | 200       |
| 2       | 5                      | 40       | 200                  | 400       |
| 3       | 5                      | 40       | 200                  | 600       |
| 4       | 4                      | 40       | 160                  | 760       |
| 5       | 5                      | 40       | 200                  | 960       |

### Outer search trace

| **Machines** | **Returned production** | **Target achieved?** | **Action**             |
|--------------|-------------------------|----------------------|------------------------|
| 1            | 160                     | No                   | Continue               |
| 2            | 360                     | No                   | Continue               |
| 3            | 560                     | No                   | Continue               |
| 4            | 760                     | No                   | Continue               |
| 5            | 960                     | Yes                  | Return 5               |
| 6            | Not calculated          | â€”                    | Function already ended |

<img src="unit02-assets/media/image2.png" style="width:3.50278in;height:4.50278in" alt="Chart" />

The sixth configuration is shown for comparison but is not evaluated by the search function.

### Why does the first successful configuration represent the minimum?

The search begins with one machine and increases the machine count by one.

Every smaller configuration has already been tested and rejected before the first successful configuration is found.

Therefore, the first successful configuration is the minimum among the configurations being examined.

### Interactive exploration

### Production target

**900 units**

### Daily output per machine

**40**

### Production period

**5 days**

1 machine

160

2 machines

360

3 machines

560

4 machines

760

5 machines

960

6 machines

1160

Returned minimum configuration

# 5 machines

Expected production: 960 units

### Concepts combined

| **Concept**           | **Application**                            |
|-----------------------|--------------------------------------------|
| Parameters            | Configure production conditions            |
| Accumulation          | Calculate total production                 |
| Conditional logic     | Account for maintenance                    |
| Loop-based simulation | Model each production day                  |
| Searching             | Find a suitable configuration              |
| Early return          | Stop at the first successful configuration |
| Sentinel value        | Represent unsuccessful search              |
| Function composition  | Use one function inside another            |
| Problem decomposition | Separate calculation from selection        |

This is the kind of integrated problem that develops programming proficiency beyond memorizing individual JavaScript statements.

# 13. Common Errors and Debugging

## Error 1: Displaying instead of returning

Incorrect:

```javascript
function multiply(a, b) {
  console.log(a * b);
}

let result = multiply(4, 5);
```

result receives undefined.

Correct:

```javascript
function multiply(a, b) {
  return a * b;
}
```

## Error 2: Forgetting to invoke the function

Incorrect:

```javascript
let result = multiply;
```

This assigns the function itself rather than its calculated result.

Correct:

```javascript
let result = multiply(4, 5);
```

## Error 3: Returning before completing a calculation

Incorrect:

```javascript
function calculateTotal(limit) {
  let total = 0;

  for (let i = 1; i <= limit; i++) {
    total += i;

    return total;
  }
}
```

The function returns during the first iteration.

Correct:

```javascript
function calculateTotal(limit) {
  let total = 0;

  for (let i = 1; i <= limit; i++) {
    total += i;
  }

  return total;
}
```

## Error 4: Returning false too early during a search

Incorrect:

```javascript
function hasMultipleOfFive(limit) {
  for (let i = 1; i <= limit; i++) {
    if (i % 5 === 0) {
      return true;
    } else {
      return false;
    }
  }

  return false;
}
```

The first unsuccessful candidate causes the function to terminate.

Correct:

```javascript
function hasMultipleOfFive(limit) {
  for (let i = 1; i <= limit; i++) {
    if (i % 5 === 0) {
      return true;
    }
  }

  return false;
}
```

### Important reasoning

One successful match proves that a matching value exists.

One unsuccessful match does not prove that no matching value exists.

## Error 5: Returning an incorrect failure value

Incorrect:

```javascript
function calculateRate(total, count) {
  if (count === 0) {
    return 0;
  }

  return total / count;
}
```

Zero may also be a valid calculated rate.

Better:

```javascript
function calculateRate(total, count) {
  if (count === 0) {
    return null;
  }

  return total / count;
}
```

## Error 6: Missing a return statement in a function that calls another function

Incorrect:

```javascript
function double(number) {
  return number * 2;
}

function calculate(number) {
  double(number);
}

console.log(calculate(5));
```

Output:

```javascript
undefined
```

The inner function returns 10, but the outer function does not return it.

Correct:

```javascript
function calculate(number) {
  return double(number);
}
```

## Error 7: Using a newline immediately after return

Incorrect:

```javascript
function calculate() {
  return
    10 + 20;
}

console.log(calculate());
```

Output:

```javascript
undefined
```

JavaScript's automatic semicolon insertion treats this as:

```javascript
function calculate() {
  return;

  10 + 20;
}
```

Correct:

```javascript
function calculate() {
  return 10 + 20;
}
```

For multiline expressions, parentheses can be used:

```javascript
function calculate() {
  return (
    10 +
    20
  );
}
```

## Error 8: Confusing assignment with comparison

Incorrect:

```javascript
function isAvailable(stock) {
  return stock = 0;
}
```

This assigns zero to the parameter and returns zero.

Correct:

```javascript
function isAvailable(stock) {
  return stock > 0;
}
```

## Error 9: Ignoring a returned value

```javascript
function increase(number) {
  return number + 10;
}

let score = 50;

increase(score);

console.log(score);
```

Output:

```javascript
50
```

The returned value was not stored or otherwise used.

Correct:

```javascript
score = increase(score);
```

Now score becomes 60.

This deliberately revisits primitive value passing from Unit 01 to demonstrate how return values allow us to obtain an updated value without directly modifying the caller's variable inside the function.

## Error 10: Attempting to return several values using separate return statements

Incorrect:

```javascript
function calculateMeasurements(length, width) {
  return length * width;

  return 2 * (length + width);
}
```

Only the first return statement executes.

For now, use separate functions.

```javascript
function calculateArea(length, width) {
  return length * width;
}

function calculatePerimeter(length, width) {
  return 2 * (length + width);
}
```

Later, objects and arrays will allow us to return structured collections of related results.

# 14. Independent Exercises and Solutions

Attempt each question before examining its solution.

The exercises include different problem structures rather than repeating the worked examples with altered numerical values.

## Beginner Exercise 1: Predicting return values

### Question

Predict the complete output.

```javascript
function first(number) {
  console.log(number);

  return number + 5;
}

function second(number) {
  return number * 2;
}

let result = second(first(10));

console.log(result);
```

Show solution

## Beginner Exercise 2: Calculating image memory requirements

### Question

An uncompressed image has a specified width and height in pixels.

Each pixel requires a specified number of bytes.

Write a function that returns the total number of bytes required.

| **Width** | **Height** | **Bytes per pixel** | **Expected result** |
|-----------|------------|---------------------|---------------------|
| 100       | 100        | 3                   | 30000               |
| 200       | 150        | 4                   | 120000              |
| 50        | 50         | 1                   | 2500                |

Show solution

## Beginner Exercise 3: Checking a leap year

### Question

Write a function that returns whether a year is a leap year under Gregorian calendar rules.

A year is a leap year if it is divisible by 400, or if it is divisible by 4 but not divisible by 100.

| **Year** | **Expected result** |
|----------|---------------------|
| 2024     | true                |
| 2025     | false               |
| 1900     | false               |
| 2000     | true                |

Show solution

## Intermediate Exercise 4: Finding the number of digits

### Question

Write a function that returns the number of decimal digits in a non-negative integer.

Do not convert the number into a string or use mathematical object methods.

| **Input** | **Expected result** |
|-----------|---------------------|
| 7         | 1                   |
| 125       | 3                   |
| 9000      | 4                   |
| 0         | 1                   |

Show solution

## Intermediate Exercise 5: Determining the greatest common divisor

### Question

Write a function that returns the greatest positive integer that divides two positive integers without a remainder.

| **First number** | **Second number** | **Expected result** |
|------------------|-------------------|---------------------|
| 12               | 18                | 6                   |
| 20               | 30                | 10                  |
| 7                | 13                | 1                   |
| 15               | 15                | 15                  |

Show solution

## Intermediate Exercise 6: Counting qualifying digit positions

### Question

Write a function that receives a non-negative integer and returns the number of its decimal digits that are even.

Zero is considered an even digit.

Do not convert the number into a string.

| **Number** | **Expected result** |
|------------|---------------------|
| 123456     | 3                   |
| 1357       | 0                   |
| 2048       | 4                   |
| 0          | 1                   |

Show solution

## Intermediate Exercise 7: Debugging a divisibility search

### Question

The following function should determine whether a number has any divisor between 2 and a specified limit.

```javascript
function hasDivisor(number, limit) {
  for (let divisor = 2; divisor <= limit; divisor++) {
    if (number % divisor === 0) {
      return true;
    }

    return false;
  }

  return false;
}
```

However:

```javascript
hasDivisor(15, 5);
```

Incorrectly returns false.

Explain and correct the problem.

Show solution

## Advanced Exercise 8: Calculating the minimum battery recharge requirement

### Question

A battery-powered monitoring device consumes a fixed amount of energy every day.

Every third day, an additional diagnostic operation consumes extra energy.

The device must maintain at least a specified reserve.

Write a function that returns the first day on which the battery falls below the reserve.

Return 0 if the initial battery level is already below the reserve, and -1 if the battery remains within the required reserve throughout the monitoring period.

### Test cases

| **Initial energy** | **Daily usage** | **Extra usage** | **Reserve** | **Days** | **Expected** |
|--------------------|-----------------|-----------------|-------------|----------|--------------|
| 500                | 60              | 30              | 100         | 10       | 6            |
| 500                | 60              | 30              | 100         | 3        | -1           |
| 80                 | 60              | 30              | 100         | 5        | 0            |

Show solution

## Advanced Exercise 9: Reversing a positive integer

### Question

Write a function that reverses the decimal digits of a non-negative integer without converting it into a string.

| **Input** | **Expected result** |
|-----------|---------------------|
| 1234      | 4321                |
| 507       | 705                 |
| 1200      | 21                  |
| 0         | 0                   |

Show solution

## Advanced Exercise 10: Checking whether a number is a palindrome

### Question

A numeric palindrome reads the same forwards and backwards.

Write a function that determines whether a non-negative integer is a palindrome.

Reuse the reverseNumber() function from Exercise 9.

| **Number** | **Expected result** |
|------------|---------------------|
| 1221       | true                |
| 1234       | false               |
| 707        | true                |
| 10         | false               |
| 0          | true                |

Show solution

## Advanced Exercise 11: Finding the most efficient transport configuration

### Question

A warehouse needs to transport a specified number of packages.

A vehicle can carry a fixed number of packages per trip.

Every vehicle can complete a specified number of trips per day.

Write two functions:

1.  Calculate how many packages a given number of vehicles can transport within a specified period.

2.  Return the minimum number of vehicles required to transport all packages.

Return -1 if the available vehicle limit is insufficient.

### Test cases

| **Packages** | **Capacity** | **Trips/day** | **Days** | **Maximum vehicles** | **Expected** |
|--------------|--------------|---------------|----------|----------------------|--------------|
| 950          | 50           | 3             | 2        | 5                    | 4            |
| 1500         | 50           | 2             | 2        | 5                    | -1           |
| 200          | 50           | 2             | 2        | 5                    | 1            |

Show solution

# 15. Summary and Mastery Assessment

## 15.1 Essential syntax

### Returning a literal

```javascript
return 100;
```

### Returning a variable

```javascript
return total;
```

### Returning an expression

```javascript
return price * quantity;
```

### Returning a boolean expression

```javascript
return number % 2 === 0;
```

### Returning another function's result

```javascript
return calculateTotal(amount);
```

### Returning conditionally

```javascript
if (condition) {
  return firstValue;
}

return secondValue;
```

### Returning after a loop

```javascript
function calculate(limit) {
  let total = 0;

  for (let i = 1; i <= limit; i++) {
    total += i;
  }

  return total;
}
```

### Returning inside a loop

```javascript
function search(limit) {
  for (let i = 1; i <= limit; i++) {
    if (i % 5 === 0) {
      return i;
    }
  }

  return -1;
}
```

## 15.2 Essential principles

| **Principle**                         | **Explanation**                                          |
|---------------------------------------|----------------------------------------------------------|
| Return communicates a result          | The caller receives the returned value                   |
| Return terminates execution           | Subsequent statements in that invocation are skipped     |
| Displaying is not returning           | console.log() does not return the displayed value        |
| Function calls are expressions        | Returned values can participate in other operations      |
| Return placement matters              | Returning too early can produce incomplete results       |
| Multiple returns are permitted        | Only the first executed return terminates the invocation |
| Guard clauses simplify validation     | Invalid cases can be handled before main processing      |
| Boolean functions answer questions    | Return true or false for predicates                      |
| Searches can terminate early          | Stop once the required result is found                   |
| Accumulation normally completes first | Return the final result after the necessary iterations   |
| Failure values must be meaningful     | Distinguish unsuccessful results from valid results      |
| Functions can cooperate               | One function's output becomes another function's input   |
| Missing return produces undefined     | Unless execution fails to complete normally              |

## 15.3 Selecting the appropriate return pattern

| **Problem requirement**                  | **Recommended pattern**                       |
|------------------------------------------|-----------------------------------------------|
| Calculate a simple result                | Direct expression return                      |
| Calculate a complex result               | Intermediate variables and final return       |
| Classify an input                        | Conditional returns                           |
| Validate an input                        | Guard clauses                                 |
| Determine whether something exists       | Boolean return                                |
| Find the first matching value            | Return inside a loop                          |
| Find a maximum or minimum                | Track the result and return after examination |
| Count qualifying values                  | Accumulate count and return after the loop    |
| Simulate until a target is reached       | Conditional return inside the simulation      |
| Perform an action without producing data | No explicit value return or bare return       |
| Represent an unsuccessful search         | Appropriate sentinel value                    |
| Combine several operations               | Return values between functions               |

## 15.4 Mastery checklist

You should be able to complete these tasks independently before progressing.

### Unit 02 mastery

**0/23**

Explain what a return value is.

Distinguish console.log() from return.

Return literals, variables and expressions.

Capture a returned value in a variable.

Use returned values in arithmetic expressions.

Use function calls directly in conditions.

Predict execution order involving return.

Explain why statements after return are skipped.

Implement conditional return values.

Use multiple return statements correctly.

Implement early returns and guard clauses.

Choose meaningful failure values.

Return results calculated using loops.

Distinguish return from break.

Avoid returning false prematurely during searches.

Design boolean-returning functions.

Pass one function's result into another function.

Explain implicit undefined return values.

Recognize missing return paths.

Debug incorrectly placed return statements.

Separate computation from presentation.

Decompose complex problems into cooperating functions.

Solve unfamiliar problems without copying worked examples.

23 objectives remaining.

## 15.5 What you should understand beyond syntax

The main objective of this unit is not simply knowing how to write:

```javascript
return result;
```

It is understanding how to decide:

- What result a function should produce.

- When the result becomes available.

- Whether further processing is necessary.

- When execution should terminate.

- How other functions can use the result.

- How to divide a complex problem into smaller operations.

Return values transform functions from isolated operations into reusable building blocks that can cooperate to solve larger problems.

## Module Progress

### JavaScript Functions

2 of 8 core units

Unit 01

Function Fundamentals, Parameters and Arguments

Unit 02

Return Values and Function Outputs

Current

Unit 03

Scope and Variable Lifetime

Next

Unit 04

Function Interaction and Execution

Unit 05

Function Expressions and Arrow Functions

Unit 06

Higher-Order Functions and Callbacks

Unit 07

Closures

Unit 08

Function Problem-Solving, Testing and Debugging

Optional advanced topics follow the eight core units.

**Previous:** Unit 01 â€” Function Fundamentals, Parameters and Arguments.

**Next:** Unit 03 â€” Scope and Variable Lifetime.

### Teaching methodology applied

This unit introduces fresh problem structures, including interval overlap detection, digit extraction, prime testing, consecutive streak tracking, prioritized decision-making, minimum-configuration searching and cooperating functions.

The number of examples varies according to the importance and complexity of each concept. Earlier problems and patterns have been revisited only where they support comparison, reinforcement or function composition.

Most examples assume valid inputs of the specified types unless input validation is explicitly part of the problem. Arrays, objects, advanced built-in methods and future function concepts have deliberately been deferred to preserve our progressive learning sequence.


---

[Previous: Unit 01 - Function Fundamentals, Parameters and Arguments](01-function-fundamentals.md) | [Next: Unit 03 - Scope and Variable Lifetime](03-scope-and-variable-lifetime.md)

[Back to Table of Contents](#table-of-contents)
