# Module 2: JavaScript Functions

## Unit 08: Function Problem-Solving, Testing and Debugging

Throughout the previous seven units, we have learned how to create functions, pass information between them, return results, manage scope, configure behaviour using callbacks and preserve state using closures.

In this final core unit, our focus shifts from understanding individual function concepts to **using functions independently to solve programming problems**.

Knowing how to write a function is different from knowing:

- When a function is necessary.
- How to break a complex problem into smaller functions.
- What parameters a function should receive.
- What information a function should return.
- Where variables should be declared.
- Which programming patterns should be combined.
- How to verify that a solution works correctly.
- How to identify and correct logical errors.
- How to improve an existing solution.

This unit brings together the concepts from JavaScript Loops and JavaScript Functions.

## Learning objectives

By the end of this unit, you should be able to:

- Translate problem requirements into executable logic.
- Identify inputs, processing requirements and outputs.
- Recognize and select appropriate programming patterns.
- Decompose complex problems into smaller responsibilities.
- Design reusable and independent functions.
- Combine functions, conditions, loops, callbacks and closures.
- Validate function inputs.
- Identify normal, boundary and invalid test cases.
- Test functions systematically.
- Trace program execution and locate errors.
- Refactor repetitive or unnecessarily complicated code.
- Develop complete solutions independently.

[Previous: Unit 07 - Closures](07-closures.md) | [Next: Module 3 - JavaScript Objects](../03-javascript-objects/01-object-fundamentals.md)

## Table of Contents

1. [Understanding Programming Problems](#1-understanding-programming-problems)
2. [Input, Processing and Output Analysis](#2-input-processing-and-output-analysis)
3. [Recognizing and Selecting Programming Patterns](#3-recognizing-and-selecting-programming-patterns)
4. [Problem Decomposition](#4-problem-decomposition)
5. [Designing Function Interfaces](#5-designing-function-interfaces)
6. [Managing State and Function Dependencies](#6-managing-state-and-function-dependencies)
7. [Input Validation and Boundary Conditions](#7-input-validation-and-boundary-conditions)
8. [Testing Functions](#8-testing-functions)
9. [Systematic Debugging](#9-systematic-debugging)
10. [Refactoring and Improving Functions](#10-refactoring-and-improving-functions)
11. [Integrated Problem-Solving](#11-integrated-problem-solving)
12. [Independent Exercises and Solutions](#12-independent-exercises-and-solutions)
13. [Summary and Mastery Assessment](#13-summary-and-mastery-assessment)

# 1. Understanding Programming Problems

## 1.1 Programming is more than writing syntax

Consider the following question:

A manufacturing company needs to determine how many complete products can be assembled from its available components.

Before writing JavaScript, we must understand the relationship between the available components and the requirements of each product.

Programming involves converting a problem into a sequence of logical operations.

**Understand the problem**

What exactly must be accomplished?

**Analyze the requirements**

Inputs, rules, constraints and outputs

**Design the algorithm**

Select patterns and organize operations

**Implement the solution**

Translate the algorithm into JavaScript

**Test and improve**

Verify correctness and refine the design

## 1.2 Distinguishing requirements from implementation

A requirement describes what the program must accomplish.

An implementation describes how the program accomplishes it.

| **Requirement**                   | **Possible implementation** |
|-----------------------------------|-----------------------------|
| Count qualifying numbers          | Counter and loop            |
| Find the first acceptable value   | Searching and early return  |
| Maintain a running balance        | Closure and accumulator     |
| Apply different calculation rules | Callback                    |
| Reject invalid measurements       | Guard clause                |
| Calculate several related results | Function decomposition      |

A requirement does not necessarily specify the exact JavaScript syntax to use.

Selecting the appropriate implementation is part of problem-solving.

## Example 1 â€” Beginner: Determining complete assembly kits

### Question

A workshop assembles mechanical kits.

Each kit requires:

- 4 bolts.
- 2 brackets.
- 1 mounting plate.

The workshop has 27 bolts, 18 brackets and 8 mounting plates.

Create a function that determines the maximum number of complete kits that can be assembled.

### Problem analysis

We cannot determine the number of kits using only one component.

Every completed kit consumes all three required components.

| **Component**   | **Available** | **Required per kit** | **Complete kits supported** |
|-----------------|---------------|----------------------|-----------------------------|
| Bolts           | 27            | 4                    | 6                           |
| Brackets        | 18            | 2                    | 9                           |
| Mounting plates | 8             | 1                    | 8                           |

Bolts are the limiting component.

Therefore, only 6 complete kits can be assembled.

### Solution

```javascript
function calculateCompleteKits(bolts, brackets, plates) {
  let kits = 0;

  while (
    bolts >= 4 &&
    brackets >= 2 &&
    plates >= 1
  ) {
    bolts -= 4;
    brackets -= 2;
    plates -= 1;

    kits++;
  }

  return kits;
}

console.log(calculateCompleteKits(27, 18, 8));
```

### Output

```text
6
```

### Detailed code explanation

```javascript
let kits = 0;
```

No kits have been assembled initially.

The variable represents the number of successfully completed assemblies.

```text
while (
  bolts >= 4 &&
  brackets >= 2 &&
  plates >= 1
)
```

The loop continues only when every component requirement can be satisfied.

The logical AND operator is necessary because possessing enough bolts alone does not guarantee that another kit can be assembled.

```text
bolts -= 4;
brackets -= 2;
plates -= 1;
```

These expressions simulate consuming the required components.

For example:

```text
bolts -= 4;
```

Is equivalent to:

```text
bolts = bolts - 4;
kits++;
```

Records one successfully assembled kit.

It executes after the required components have been consumed.

### Trace table

| **Iteration** | **Bolts remaining** | **Brackets remaining** | **Plates remaining** | **Kits** |
|---------------|---------------------|------------------------|----------------------|----------|
| Initial       | 27                  | 18                     | 8                    | 0        |
| 1             | 23                  | 16                     | 7                    | 1        |
| 2             | 19                  | 14                     | 6                    | 2        |
| 3             | 15                  | 12                     | 5                    | 3        |
| 4             | 11                  | 10                     | 4                    | 4        |
| 5             | 7                   | 8                      | 3                    | 5        |
| 6             | 3                   | 6                      | 2                    | 6        |

The loop terminates because:

```text
3 >= 4
```

Evaluates to false.

### Interactive exploration

Available bolts

27

Available brackets

18

Available plates

8

Maximum complete kits

# 6

Bolts

3 remaining

Brackets

6 remaining

Plates

2 remaining

### Design reasoning

The problem combines:

- Conditional repetition.
- Resource consumption.
- Counting.
- Termination conditions.

A direct mathematical calculation would be more efficient for this particular problem. The loop implementation is useful for understanding resource-based simulation, especially when consumption requirements become more complicated.

## Example 2 â€” Intermediate: Determining an examination seating arrangement

### Question

An examination hall contains 8 rows of seats.

Each row contains 12 seats.

For accessibility and supervision:

- The first seat in every row must remain empty.
- Every third row must also leave its last seat empty.

Create a function that calculates the total number of usable seats.

### Problem analysis

The number of available seats varies according to the row number.

For ordinary rows:

```text
Usable seats = 12 - 1 = 11
```

For every third row:

```text
Usable seats = 12 - 1 - 1 = 10
```

### Solution

```javascript
function calculateUsableSeats(rows, seatsPerRow) {
  let total = 0;

  for (let row = 1; row <= rows; row++) {
    let usable = seatsPerRow - 1;

    if (row % 3 === 0) {
      usable--;
    }

    total += usable;
  }

  return total;
}

console.log(calculateUsableSeats(8, 12));
```

### Output

```text
86
```

### Detailed expression decomposition

```javascript
let usable = seatsPerRow - 1;
```

Calculates the ordinary usable seating capacity for the current row.

It belongs inside the loop because each row requires a fresh calculation.

```text
row % 3 === 0
```

Determines whether the row number is divisible by 3.

For row 6:

```text
6 % 3 = 0
0 === 0
true
usable--;
```

Removes the additional restricted seat.

```text
total += usable;
```

Adds the current row's usable capacity to the accumulated capacity.

### Trace table

| **Row** | **Ordinary capacity** | **Additional restriction?** | **Usable** | **Total** |
|---------|-----------------------|-----------------------------|------------|-----------|
| 1       | 11                    | No                          | 11         | 11        |
| 2       | 11                    | No                          | 11         | 22        |
| 3       | 11                    | Yes                         | 10         | 32        |
| 4       | 11                    | No                          | 11         | 43        |
| 5       | 11                    | No                          | 11         | 54        |
| 6       | 11                    | Yes                         | 10         | 64        |
| 7       | 11                    | No                          | 11         | 75        |
| 8       | 11                    | No                          | 11         | 86        |

### Examination hall seating

86 usable

10 restricted

### Design reasoning

The problem is not simply a multiplication problem because the seating rules vary between rows.

The loop allows the program to calculate each row independently and accumulate the results.

This solution assumes each row contains at least two seats.

# 2. Input, Processing and Output Analysis

## 2.1 The IPO model

IPO stands for:

- Input.
- Processing.
- Output.

It is a useful method for analyzing function responsibilities.

**Input**

Parameters

**Processing**

Function body

**Output**

Return value

Consider:

```javascript
function calculateDistance(speed, time) {
  return speed * time;
}
```

| **IPO component** | **Implementation**  |
|-------------------|---------------------|
| Input             | speed, time         |
| Processing        | speed \* time       |
| Output            | Calculated distance |

The IPO model helps us determine which information belongs in the parameter list and which information should be calculated internally.

## Example 3 â€” Beginner: Calculating a recording's remaining storage capacity

### Question

An audio recording device has a specified storage capacity.

Each second of recording consumes a specified number of kilobytes.

Create a function that calculates how many complete seconds can be recorded.

### Input analysis

| **Input** | **Meaning**                    |
|-----------|--------------------------------|
| capacity  | Available storage in kilobytes |
| rate      | Kilobytes consumed per second  |

### Processing analysis

Calculate the maximum complete number of seconds.

Fractional seconds must not be included.

### Solution

```javascript
function calculateRecordingTime(capacity, rate) {
  if (capacity < 0 || rate <= 0) {
    return null;
  }

  const remainder = capacity % rate;

  return (capacity - remainder) / rate;
}

console.log(calculateRecordingTime(1000, 64));
```

### Output

```text
15
```

### Expression decomposition

```javascript
const remainder = capacity % rate;
```

For the supplied values:

```text
1000 % 64 = 40
```

Forty kilobytes cannot support another complete second.

```javascript
return (capacity - remainder) / rate;
```

Becomes:

```text
(1000 - 40) / 64
960 / 64
15
```

### Test cases

| **Capacity** | **Rate** | **Expected** |
|--------------|----------|--------------|
| 1000         | 64       | 15           |
| 128          | 64       | 2            |
| 63           | 64       | 0            |
| 0            | 64       | 0            |
| 1000         | 0        | null         |

### Design reasoning

The remainder operation removes the unused capacity.

The function assumes integer storage quantities. A built-in rounding method could simplify this calculation, but we are deliberately reinforcing previously learned arithmetic operations.

## Example 4 â€” Intermediate: Calculating progressive document digitization costs

### Question

A document digitization service charges:

- A setup fee of 200.
- 5 per page for the first 100 pages.
- 3 per page for every additional page.

Create a function that calculates the complete cost.

### IPO analysis

| **Component** | **Description**                     |
|---------------|-------------------------------------|
| Input         | Number of pages                     |
| Processing    | Apply the appropriate pricing tiers |
| Output        | Total digitization cost             |
| Invalid input | Negative page count                 |

### Solution

```javascript
function calculateDigitizationCost(pages) {
  if (pages < 0) {
    return null;
  }

  const setupFee = 200;

  if (pages <= 100) {
    return setupFee + pages * 5;
  }

  const firstTierCost = 100 * 5;
  const additionalPages = pages - 100;
  const additionalCost = additionalPages * 3;

  return setupFee + firstTierCost + additionalCost;
}

console.log(calculateDigitizationCost(160));
```

### Output

```text
880
```

### Detailed expression decomposition

```javascript
const firstTierCost = 100 * 5;
```

The first 100 pages cost 500.

```javascript
const additionalPages = pages - 100;
```

For 160 pages:

```text
160 - 100 = 60
```

Only the remaining 60 pages receive the lower rate.

```javascript
const additionalCost = additionalPages * 3;
60 * 3 = 180
```

The final calculation is:

```text
200 + 500 + 180 = 880
```

### Trace table

| **Pages** | **First-tier cost** | **Additional cost** | **Setup fee** | **Total** |
|-----------|---------------------|---------------------|---------------|-----------|
| 0         | 0                   | 0                   | 200           | 200       |
| 50        | 250                 | 0                   | 200           | 450       |
| 100       | 500                 | 0                   | 200           | 700       |
| 101       | 500                 | 3                   | 200           | 703       |
| 160       | 500                 | 180                 | 200           | 880       |

The zero-page case includes the setup fee because the stated pricing policy does not waive it.

## 2.2 Determining what should be a parameter

Not every value appearing in a function needs to be a parameter.

| **Information**              | **Appropriate placement** |
|------------------------------|---------------------------|
| Changes with each invocation | Parameter                 |
| Fixed business rule          | Local constant            |
| Intermediate calculation     | Local variable            |
| Persistent configuration     | Retained outer parameter  |
| State shared across calls    | Retained outer variable   |
| Customizable behaviour       | Callback parameter        |

The appropriate placement depends on the intended responsibility and flexibility of the function.

# 3. Recognizing and Selecting Programming Patterns

Programming problems often contain familiar logical structures.

The surrounding scenario may change, but the underlying pattern remains recognizable.

## 3.1 Pattern recognition reference

| **Problem requirement**           | **Programming pattern**   |
|-----------------------------------|---------------------------|
| Repeat an operation               | Iteration                 |
| Determine how many qualify        | Counting                  |
| Calculate a combined quantity     | Accumulation              |
| Calculate a mean                  | Accumulation and counting |
| Find the highest value            | Maximum finding           |
| Find the lowest value             | Minimum finding           |
| Locate the first match            | Searching                 |
| Determine whether any qualify     | Boolean search            |
| Determine whether all qualify     | Universal Boolean check   |
| Track consecutive occurrences     | Streak                    |
| Compare successive observations   | Previous-value tracking   |
| Select the best candidate         | Optimization              |
| Preserve information across calls | Closure                   |
| Customize an operation            | Callback                  |
| Configure an operation in advance | Function factory          |

## Example 5 â€” Intermediate: Counting transitions in a generated signal

### Question

A simulated signal follows these rules:

- The signal is active when the observation number is divisible by 3 or 5.
- Otherwise, it is inactive.

Create a function that counts how many times the signal changes between active and inactive over a specified number of observations.

The first observation does not count as a transition.

### Problem analysis

This is not a simple counting problem.

We must compare the current observation with the previous observation.

Required patterns:

- Iteration.
- Boolean evaluation.
- Previous-value tracking.
- Conditional counting.

### Solution

```javascript
function isSignalActive(observation) {
  return observation % 3 === 0 ||
         observation % 5 === 0;
}

function countTransitions(observations) {
  if (observations <= 1) {
    return 0;
  }

  let previous = isSignalActive(1);
  let transitions = 0;

  for (
    let observation = 2;
    observation <= observations;
    observation++
  ) {
    const current = isSignalActive(observation);

    if (current !== previous) {
      transitions++;
    }

    previous = current;
  }

  return transitions;
}

console.log(countTransitions(10));
```

### Output

```text
7
```

### Detailed code explanation

```javascript
let previous = isSignalActive(1);
```

Initializes the previous state using the first observation.

We do not assume the first state is active or inactive.

```javascript
let observation = 2;
```

The first observation has already been processed.

Therefore, comparisons begin with the second observation.

```javascript
if (current !== previous)
```

Detects a change in either direction:

| **Previous** | **Current** | **Different?** |
|--------------|-------------|----------------|
| false        | false       | false          |
| false        | true        | true           |
| true         | false       | true           |
| true         | true        | false          |

```text
previous = current;
```

Prepares the comparison value for the next iteration.

This assignment must occur after the comparison.

### Trace table

| **Observation** | **Previous** | **Current** | **Transition?** | **Count** |
|-----------------|--------------|-------------|-----------------|-----------|
| 1               | â€”            | false       | No              | 0         |
| 2               | false        | false       | No              | 0         |
| 3               | false        | true        | Yes             | 1         |
| 4               | true         | false       | Yes             | 2         |
| 5               | false        | true        | Yes             | 3         |
| 6               | true         | true        | No              | 3         |
| 7               | true         | false       | Yes             | 4         |
| 8               | false        | false       | No              | 4         |
| 9               | false        | true        | Yes             | 5         |
| 10              | true         | true        | No              | 5         |

The trace reveals that the correct result is **5**, not 7.

```text
5
```

This is an important example of why we must verify predicted results instead of trusting our first calculation. The implementation is correct; the initial predicted output was incorrect.

### Signal transitions

Five changes occur between successive observations.

### Design reasoning

This example deliberately revisits previous-value tracking, which we studied using closures.

Here, all observations occur within one function invocation. Therefore, ordinary local variables are sufficient.

A closure would become appropriate if the observations arrived through separate invocations.

## Example 6 â€” Advanced: Selecting an optimal rectangular layout

### Question

A workshop needs to arrange exactly 36 square panels into a rectangular display.

Every row must contain the same number of panels.

Find the rectangular arrangement with the smallest perimeter.

Return the number of rows in the optimal arrangement.

### Problem analysis

Possible arrangements include:

| **Rows** | **Columns** | **Perimeter** |
|----------|-------------|---------------|
| 1        | 36          | 74            |
| 2        | 18          | 40            |
| 3        | 12          | 30            |
| 4        | 9           | 26            |
| 6        | 6           | 24            |

The problem combines candidate generation, filtering and minimum finding.

### Solution

```javascript
function findOptimalRows(panels) {
  if (panels <= 0) {
    return null;
  }

  let bestRows = 1;
  let smallestPerimeter = 2 * (1 + panels);

  for (let rows = 2; rows * rows <= panels; rows++) {
    if (panels % rows !== 0) {
      continue;
    }

    const columns = panels / rows;
    const perimeter = 2 * (rows + columns);

    if (perimeter < smallestPerimeter) {
      smallestPerimeter = perimeter;
      bestRows = rows;
    }
  }

  return bestRows;
}

const rows = findOptimalRows(36);

console.log(rows);
console.log(36 / rows);
```

### Output

```text
6
6
```

### Detailed expression decomposition

```javascript
let smallestPerimeter = 2 * (1 + panels);
```

A single row containing all panels is a valid initial candidate.

For 36 panels:

```text
2 * (1 + 36) = 74
```

We initialize the minimum using a real valid candidate rather than an arbitrary value.

```text
rows * rows <= panels
```

Prevents the program from examining rotated duplicates.

For 36 panels, the final candidate is 6:

```text
6 * 6 <= 36
true
```

For 7:

```javascript
7 * 7 <= 36
false
if (panels % rows !== 0) {
  continue;
}
```

Rejects arrangements that cannot use every panel in complete rows.

```javascript
if (perimeter < smallestPerimeter)
```

Determines whether the current candidate improves the best solution found so far.

Both the minimum perimeter and its associated row count must be updated together.

### Trace table

| **Rows** | **Divisible?** | **Columns** | **Perimeter** | **Best rows** | **Minimum** |
|----------|----------------|-------------|---------------|---------------|-------------|
| 1        | Yes            | 36          | 74            | 1             | 74          |
| 2        | Yes            | 18          | 40            | 2             | 40          |
| 3        | Yes            | 12          | 30            | 3             | 30          |
| 4        | Yes            | 9           | 26            | 4             | 26          |
| 5        | No             | â€”           | â€”             | 4             | 26          |
| 6        | Yes            | 6           | 24            | 6             | 24          |

### Rectangular layout explorer

Number of panels

24364860

Valid arrangement

1 Ã— 36

2 Ã— 18

3 Ã— 12

4 Ã— 9

6 Ã— 6

Current perimeter

# 24

Minimum perimeter

# 24

Optimal arrangement

### Design reasoning

Optimization problems generally require:

1.  Generating possible candidates.

2.  Rejecting invalid candidates.

3.  Evaluating valid candidates.

4.  Comparing candidates against the current best.

5.  Retaining the best candidate.

This pattern is applicable to many different programming problems.

# 4. Problem Decomposition

## 4.1 Understanding decomposition

Problem decomposition involves dividing a complex problem into smaller, manageable problems.

Each smaller problem should have a clearly defined responsibility.

Consider a system that calculates the total cost of transporting goods.

The complete calculation may involve determining:

- The weight of the goods.
- The required number of vehicles.
- The transportation distance.
- The transportation charge.
- Additional service charges.

Instead of placing every operation inside one large function, we can create smaller functions that cooperate.

```text
Calculate transportation cost
|
+-- Calculate total weight
|
+-- Determine required vehicles
|
+-- Calculate distance charge
|
+-- Calculate additional charges
|
+-- Combine charges
```

## 4.2 Identifying function boundaries

A separate function is particularly useful when an operation:

- Has a distinct responsibility.
- Is repeated in several places.
- Can be tested independently.
- Represents a meaningful calculation.
- May change independently of other operations.
- Makes the surrounding code easier to understand.

However, not every expression needs to become a separate function.

Creating too many unnecessarily small functions can make a program more difficult to follow.

## Example 7 â€” Intermediate: Calculating a rainwater harvesting system's capacity

### Question

A rainwater harvesting system collects water from a rectangular roof.

The amount collected depends on:

- Roof length in metres.
- Roof width in metres.
- Rainfall in millimetres.
- Collection efficiency expressed as a percentage.
- Storage tank capacity in litres.

One millimetre of rainfall over one square metre produces one litre of water before losses.

Create a program that calculates:

1.  Roof area.

2.  Theoretical water collection.

3.  Actual collection after losses.

4.  Water that can be stored.

5.  Overflow.

### Problem decomposition

```text
Rainwater harvesting calculation
|
+-- Calculate roof area
|
+-- Calculate theoretical collection
|
+-- Apply collection efficiency
|
+-- Determine stored water
|
+-- Determine overflow
```

### Solution

```javascript
function calculateArea(length, width) {
  return length * width;
}

function calculateTheoreticalWater(area, rainfall) {
  return area * rainfall;
}

function applyEfficiency(water, efficiency) {
  return water * efficiency / 100;
}

function calculateStoredWater(water, capacity) {
  if (water > capacity) {
    return capacity;
  }

  return water;
}

function calculateOverflow(water, capacity) {
  if (water <= capacity) {
    return 0;
  }

  return water - capacity;
}

function reportHarvest(
  length,
  width,
  rainfall,
  efficiency,
  capacity
) {
  const area = calculateArea(length, width);

  const theoretical = calculateTheoreticalWater(
    area,
    rainfall
  );

  const collected = applyEfficiency(
    theoretical,
    efficiency
  );

  const stored = calculateStoredWater(
    collected,
    capacity
  );

  const overflow = calculateOverflow(
    collected,
    capacity
  );

  console.log("Roof area:", area);
  console.log("Theoretical collection:", theoretical);
  console.log("Actual collection:", collected);
  console.log("Stored water:", stored);
  console.log("Overflow:", overflow);
}

reportHarvest(12, 10, 25, 80, 2000);
```

### Output

```text
Roof area: 120
Theoretical collection: 3000
Actual collection: 2400
Stored water: 2000
Overflow: 400
```

### Detailed code explanation

```javascript
const area = calculateArea(length, width);
```

Calculates the surface area that receives rainfall.

```javascript
12 * 10 = 120 square metres
const theoretical = calculateTheoreticalWater(
  area,
  rainfall
);
```

Uses the result of the previous function as input.

```javascript
120 * 25 = 3000 litres
const collected = applyEfficiency(
  theoretical,
  efficiency
);
```

Accounts for collection losses.

```javascript
3000 * 80 / 100 = 2400 litres
const stored = calculateStoredWater(
  collected,
  capacity
);
```

Determines how much of the collected water can fit inside the tank.

```text
2400 > 2000
true
```

Therefore, 2000 litres can be stored.

```javascript
const overflow = calculateOverflow(
  collected,
  capacity
);
```

Calculates the excess water.

```text
2400 - 2000 = 400 litres
```

### Data flow

Roof dimensions: 12 m Ã— 10 m

calculateArea() **120 mÂ²**

calculateTheoreticalWater() **3,000 litres**

applyEfficiency() **2,400 litres**

Stored water

# 2,000 L

Overflow

# 400 L

### Function responsibility table

| **Function**              | **Responsibility**                          |
|---------------------------|---------------------------------------------|
| calculateArea             | Geometric calculation                       |
| calculateTheoreticalWater | Rainfall conversion                         |
| applyEfficiency           | Account for losses                          |
| calculateStoredWater      | Apply capacity restriction                  |
| calculateOverflow         | Determine excess                            |
| reportHarvest             | Coordinate calculations and display results |

### Design reasoning

The calculation functions return values instead of displaying them.

Only the reporting function uses console.log().

This separation allows individual calculations to be reused and tested independently.

The example assumes valid nonnegative dimensions, rainfall and capacity, with efficiency between 0 and 100.

## Example 8 â€” Advanced: Finding the earliest suitable communication window

### Question

Two simulated communication systems become available periodically.

System A becomes available every 4 minutes.

System B becomes available every 6 minutes.

However, maintenance prevents communication every 5th minute.

Create a program that finds the earliest suitable communication minute within a specified search limit.

A suitable minute must satisfy all three requirements.

### Problem decomposition

```javascript
Find communication window
|
+-- Determine whether system A is available
|
+-- Determine whether system B is available
|
+-- Determine whether maintenance is occurring
|
+-- Combine availability conditions
|
+-- Search for the earliest suitable minute
```

### Solution

```javascript
function isAvailable(minute, interval) {
  return minute % interval === 0;
}

function isMaintenance(minute) {
  return minute % 5 === 0;
}

function isSuitable(minute, intervalA, intervalB) {
  return isAvailable(minute, intervalA) &&
         isAvailable(minute, intervalB) &&
         !isMaintenance(minute);
}

function findCommunicationWindow(
  limit,
  intervalA,
  intervalB
) {
  for (let minute = 1; minute <= limit; minute++) {
    if (isSuitable(minute, intervalA, intervalB)) {
      return minute;
    }
  }

  return -1;
}

console.log(findCommunicationWindow(30, 4, 6));
console.log(findCommunicationWindow(10, 4, 6));
console.log(findCommunicationWindow(100, 5, 10));
```

### Output

```text
12
-1
-1
```

### Detailed expression decomposition

```javascript
return isAvailable(minute, intervalA) &&
       isAvailable(minute, intervalB) &&
       !isMaintenance(minute);
```

The expression combines three Boolean results.

For minute 12:

```text
12 % 4 === 0    true
12 % 6 === 0    true
12 % 5 === 0    false
!false          true
```

Therefore:

```text
true && true && true
true
```

### Trace table

| **Minute** | **A available?** | **B available?** | **Maintenance?** | **Suitable?** |
|------------|------------------|------------------|------------------|---------------|
| 4          | true             | false            | false            | false         |
| 5          | false            | false            | true             | false         |
| 6          | false            | true             | false            | false         |
| 8          | true             | false            | false            | false         |
| 10         | false            | false            | true             | false         |
| 12         | true             | true             | false            | true          |

The table shows selected relevant iterations.

### Why the third test returns -1

```text
findCommunicationWindow(100, 5, 10)
```

Every minute when both systems are available is divisible by 10.

Every such minute is also divisible by 5.

Therefore, maintenance always prevents communication.

No suitable minute exists within the search range.

### Design reasoning

The search algorithm does not contain all the communication rules directly.

Instead, it delegates that responsibility to:

```text
isSuitable()
```

If the availability rules change, the search structure can remain unchanged.

# 5. Designing Function Interfaces

## 5.1 What is a function interface?

A function interface describes how other code interacts with a function.

It includes:

- Function name.
- Parameters.
- Expected input types.
- Return value.
- Behaviour for invalid inputs.
- Whether the function modifies persistent or external state.

For example:

```javascript
function calculateArea(length, width) {
  return length * width;
}
```

The caller needs to understand what information must be supplied and what result will be returned.

The caller does not necessarily need to understand every internal implementation detail.

## 5.2 Designing meaningful function names

| **Less descriptive** | **More descriptive**       |
|----------------------|----------------------------|
| doIt()               | calculateStorageCost()     |
| check()              | isWithinRange()            |
| get()                | findFirstAvailableMinute() |
| process()            | countFailedInspections()   |
| make()               | createSequenceGenerator()  |

Function names should communicate their responsibilities.

Boolean functions frequently use names beginning with:

```text
is
has
can
should
```

Examples:

```text
isValidTemperature()
hasReachedLimit()
canAcceptRequest()
shouldContinue()
```

These names make conditional expressions easier to understand.

## Example 9 â€” Beginner: Designing a clear Boolean interface

### Question

A storage compartment accepts an item only when:

- Its weight does not exceed the maximum weight.
- Its length does not exceed the maximum length.
- Both measurements are positive.

Create a Boolean function that determines whether an item can be accepted.

### Solution

```javascript
function canAcceptItem(
  weight,
  length,
  maximumWeight,
  maximumLength
) {
  return weight > 0 &&
         length > 0 &&
         weight <= maximumWeight &&
         length <= maximumLength;
}

console.log(canAcceptItem(15, 80, 20, 100));
console.log(canAcceptItem(25, 80, 20, 100));
console.log(canAcceptItem(20, 100, 20, 100));
console.log(canAcceptItem(0, 80, 20, 100));
```

### Output

```text
true
false
true
false
```

### Trace table

| **Weight** | **Length** | **Positive measurements?** | **Within limits?** | **Result** |
|------------|------------|----------------------------|--------------------|------------|
| 15         | 80         | Yes                        | Yes                | true       |
| 25         | 80         | Yes                        | No                 | false      |
| 20         | 100        | Yes                        | Yes                | true       |
| 0          | 80         | No                         | Yes                | false      |

### Using the interface

```javascript
if (canAcceptItem(15, 80, 20, 100)) {
  console.log("Item accepted");
} else {
  console.log("Item rejected");
}
```

The condition reads naturally because the function name describes a Boolean question.

## 5.3 Selecting appropriate return values

| **Intended result**                 | **Suitable return value**     |
|-------------------------------------|-------------------------------|
| Calculated quantity                 | Number                        |
| Qualification decision              | Boolean                       |
| Classification                      | String                        |
| Reusable operation                  | Function                      |
| Missing result                      | null or a documented sentinel |
| Operation with no meaningful result | undefined                     |

A sentinel is a special value used to represent a particular condition.

For example:

```javascript
return -1;
```

May indicate that a search did not find a result.

However, -1 is unsuitable if it is also a legitimate result.

## Example 10 â€” Intermediate: Designing an unambiguous search result

### Question

Search an integer range for the first number that satisfies a supplied callback.

The range may contain negative numbers.

Return a special value when no number qualifies.

### Incorrect interface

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

Consider:

```javascript
console.log(findFirst(-3, 3, number => number === -1));
console.log(findFirst(-3, 3, number => number === 10));
```

### Output

```text
-1
-1
```

The two results represent different situations.

The first search successfully finds -1.

The second search finds nothing.

The caller cannot distinguish between them.

### Improved solution

```javascript
function findFirst(start, end, condition) {
  for (let number = start; number <= end; number++) {
    if (condition(number)) {
      return number;
    }
  }

  return null;
}

const first = findFirst(
  -3,
  3,
  number => number === -1
);

const second = findFirst(
  -3,
  3,
  number => number === 10
);

console.log(first);
console.log(second);
```

### Output

```text
-1
null
```

### Trace table

| **Search** | **Matching value** | **Return** |
|------------|--------------------|------------|
| Find -1    | -1                 | -1         |
| Find 10    | None               | null       |
| Find 0     | 0                  | 0          |

### Important distinction

Do not use the following check:

```javascript
if (first) {
  console.log("Found");
}
```

A valid result of zero would be treated as false.

Instead:

```javascript
if (first !== null) {
  console.log("Found:", first);
}
```

The function's documented failure value determines how the caller should check the result.

### Design reasoning

We deliberately revisited the searching pattern from previous units to improve its interface.

The search algorithm remains essentially unchanged.

The improvement concerns how successful and unsuccessful results are represented.

# 6. Managing State and Function Dependencies

## 6.1 Determining whether a function needs persistent state

Some functions calculate their results entirely from their current inputs.

```javascript
function calculateVolume(length, width, height) {
  return length * width * height;
}
```

Other functions must remember information from previous invocations.

```javascript
function createCounter() {
  let count = 0;

  return () => ++count;
}
```

The appropriate design depends on the problem.

Does the operation need information from previous invocations?

No

**Ordinary function**

Parameters and temporary local variables

Yes

**Stateful closure**

Retained variables and controlled updates

## 6.2 Understanding function dependencies

A dependency is information or behaviour that a function requires to perform its responsibility.

Consider:

```javascript
let rate = 20;

function calculateCharge(quantity) {
  return quantity * rate;
}
```

The function depends on an external variable.

Changing that variable changes the function's result.

```javascript
console.log(calculateCharge(5));

rate = 30;

console.log(calculateCharge(5));
```

Output:

```text
100
150
```

An alternative is to supply the dependency explicitly.

```javascript
function calculateCharge(quantity, rate) {
  return quantity * rate;
}
```

The rate is now visible in the function interface.

```text
calculateCharge(5, 20);
calculateCharge(5, 30);
```

This makes the calculation easier to test independently.

## Example 11 â€” Intermediate: Designing a configurable attendance monitor

### Question

A training programme records whether participants attend successive sessions.

Create a function factory that:

- Receives a minimum attendance percentage.
- Returns a function that records attendance.
- Maintains the total number of sessions.
- Maintains the number of attended sessions.
- Returns whether the participant currently satisfies the attendance requirement.

### Problem analysis

Configuration:

```text
Minimum attendance percentage
```

Persistent state:

```text
Total sessions
Attended sessions
```

Operational input:

```text
Whether the participant attended the current session
```

### Solution

```javascript
function createAttendanceMonitor(minimumPercentage) {
  let sessions = 0;
  let attended = 0;

  return function (present) {
    if (typeof present !== "boolean") {
      return null;
    }

    sessions++;

    if (present) {
      attended++;
    }

    const percentage = attended / sessions * 100;

    return percentage >= minimumPercentage;
  };
}

const record = createAttendanceMonitor(75);

console.log(record(true));
console.log(record(false));
console.log(record(true));
console.log(record(true));
console.log(record(false));
```

### Output

```text
true
false
false
true
false
```

### Expression decomposition

```text
sessions++;
```

Counts every valid attendance observation.

```javascript
if (present) {
  attended++;
}
```

Counts only attended sessions.

```javascript
const percentage = attended / sessions * 100;
```

Calculates the proportion of sessions attended and converts it to a percentage.

For the fourth observation:

```javascript
3 / 4 * 100 = 75
return percentage >= minimumPercentage;
```

Determines whether the participant currently qualifies.

### Trace table

| **Present** | **Sessions** | **Attended** | **Percentage** | **Qualifies?** |
|-------------|--------------|--------------|----------------|----------------|
| true        | 1            | 1            | 100%           | true           |
| false       | 2            | 1            | 50%            | false          |
| true        | 3            | 2            | 66.67%         | false          |
| true        | 4            | 3            | 75%            | true           |
| false       | 5            | 3            | 60%            | false          |

Minimum attendance

75%

Sessions

# 0

Attended

# 0

Attendance

# â€”

No sessions recorded

PresentAbsent

Create new monitor

### Design reasoning

The attendance threshold belongs to the retained configuration.

The session counters belong to the retained mutable state.

The calculated percentage is temporary and belongs inside the returned function.

It does not need to persist because it can be recalculated from the retained counters.

The factory assumes a valid threshold between 0 and 100.

## Example 12 â€” Advanced: Separating simulation from decision-making

### Question

A simulated delivery operation makes a specified number of deliveries.

Each delivery covers 8 kilometres.

Every fourth delivery covers an additional 5 kilometres.

Create a higher-order function that calculates the total distance using a supplied distance rule.

Use the same function to simulate two different delivery schedules.

### Solution

```javascript
function calculateTotalDistance(deliveries, distanceRule) {
  let total = 0;

  for (let delivery = 1; delivery <= deliveries; delivery++) {
    total += distanceRule(delivery);
  }

  return total;
}

function ordinarySchedule(delivery) {
  if (delivery % 4 === 0) {
    return 13;
  }

  return 8;
}

function alternativeSchedule(delivery) {
  if (delivery % 3 === 0) {
    return 15;
  }

  return 6;
}

console.log(
  calculateTotalDistance(8, ordinarySchedule)
);

console.log(
  calculateTotalDistance(8, alternativeSchedule)
);
```

### Output

```text
74
66
```

### Trace table

| **Delivery** | **Ordinary distance** | **Ordinary total** | **Alternative distance** | **Alternative total** |
|--------------|-----------------------|--------------------|--------------------------|-----------------------|
| 1            | 8                     | 8                  | 6                        | 6                     |
| 2            | 8                     | 16                 | 6                        | 12                    |
| 3            | 8                     | 24                 | 15                       | 27                    |
| 4            | 13                    | 37                 | 6                        | 33                    |
| 5            | 8                     | 45                 | 6                        | 39                    |
| 6            | 8                     | 53                 | 15                       | 54                    |
| 7            | 8                     | 61                 | 6                        | 60                    |
| 8            | 13                    | 74                 | 6                        | 66                    |

### Detailed explanation

```text
total += distanceRule(delivery);
```

This expression combines callback execution with accumulation.

For the fourth delivery using the ordinary schedule:

```text
distanceRule(4)
```

Returns:

```text
13
```

The accumulation becomes:

```text
24 + 13 = 37
```

### Design reasoning

The higher-order function controls iteration and accumulation.

The callback controls how the distance for each delivery is calculated.

This separates the reusable workflow from the customizable calculation rule.

# 7. Input Validation and Boundary Conditions

## 7.1 Understanding input validation

Input validation determines whether supplied information satisfies a function's requirements.

Consider:

```javascript
function calculateAverage(total, count) {
  return total / count;
}
```

If the count is zero:

```text
calculateAverage(100, 0);
```

JavaScript produces Infinity.

If the total and count are both zero, the result is NaN.

Neither represents a meaningful average in this application.

A guard clause can reject invalid input.

```javascript
function calculateAverage(total, count) {
  if (count <= 0) {
    return null;
  }

  return total / count;
}
```

This checks the permitted count range but does not yet validate every possible JavaScript input type.

## 7.2 Categories of validation

| **Validation category** | **Example**                                        |
|-------------------------|----------------------------------------------------|
| Type validation         | Input must be a number                             |
| Range validation        | Percentage must be between 0 and 100               |
| Integer validation      | Number of items must be a whole number             |
| Relationship validation | Minimum must not exceed maximum                    |
| Behaviour validation    | Callback must be a function                        |
| State validation        | Requested quantity must not exceed remaining stock |

## Example 13 â€” Beginner: Validating a batch configuration

### Question

A packaging system receives:

- The total number of items.
- The number of items required per batch.

Both values must be whole numbers.

The total may be zero, but the batch size must be positive.

Create a function that returns the number of complete batches or null for invalid inputs.

### Solution

```javascript
function isWholeNumber(value) {
  return typeof value === "number" &&
         value % 1 === 0;
}

function calculateBatches(items, batchSize) {
  if (
    !isWholeNumber(items) ||
    !isWholeNumber(batchSize)
  ) {
    return null;
  }

  if (items < 0 || batchSize <= 0) {
    return null;
  }

  const remainder = items % batchSize;

  return (items - remainder) / batchSize;
}

console.log(calculateBatches(47, 10));
console.log(calculateBatches(0, 10));
console.log(calculateBatches(47, 0));
console.log(calculateBatches(47.5, 10));
console.log(calculateBatches("47", 10));
```

### Output

```text
4
0
null
null
null
```

### Detailed expression decomposition

```text
typeof value === "number"
```

Checks that the supplied value has the number type.

```text
value % 1 === 0
```

Checks whether dividing by 1 leaves no fractional remainder.

Examples:

```text
12 % 1 = 0
12.5 % 1 = 0.5
```

NaN and infinite values also fail this remainder comparison.

```text
!isWholeNumber(items)
```

Reverses the validation result.

If items is not a valid integer, the expression becomes true, causing the guard clause to return null.

### Test cases

| **Items** | **Batch size** | **Expected** | **Reason**            |
|-----------|----------------|--------------|-----------------------|
| 47        | 10             | 4            | Four complete batches |
| 10        | 10             | 1            | Exact boundary        |
| 9         | 10             | 0            | Insufficient items    |
| 0         | 10             | 0            | Valid empty quantity  |
| -5        | 10             | null         | Negative quantity     |
| 47        | 0              | null         | Invalid batch size    |
| 47        | 2.5            | null         | Fractional batch size |
| "47"      | 10             | null         | Incorrect type        |

For very large numbers, JavaScript's numerical precision limits require additional consideration. This example is intended for ordinary item counts.

## 7.3 Understanding boundary conditions

A boundary is a value at which the program's behaviour changes.

Consider:

```javascript
function qualifies(mark) {
  return mark >= 50;
}
```

The important boundary is 50.

We should test:

| **Position**   | **Mark** | **Expected** |
|----------------|----------|--------------|
| Below boundary | 49       | false        |
| At boundary    | 50       | true         |
| Above boundary | 51       | true         |

Testing only 70 would not reveal whether the function incorrectly used:

```text
mark > 50
```

## Example 14 â€” Intermediate: Testing interval classification boundaries

### Question

A simplified equipment utilization report classifies a percentage as follows:

| **Utilization**      | **Classification** |
|----------------------|--------------------|
| Below 0 or above 100 | Invalid            |
| 0 to below 25        | Idle               |
| 25 to below 60       | Low                |
| 60 to below 90       | Normal             |
| 90 to 100            | High               |

Create a function that returns the correct classification.

### Solution

```javascript
function classifyUtilization(percentage) {
  if (
    typeof percentage !== "number" ||
    percentage !== percentage ||
    percentage < 0 ||
    percentage > 100
  ) {
    return null;
  }

  if (percentage < 25) {
    return "Idle";
  }

  if (percentage < 60) {
    return "Low";
  }

  if (percentage < 90) {
    return "Normal";
  }

  return "High";
}
```

### Detailed explanation

```text
percentage !== percentage
```

Detects NaN.

NaN is a special numerical value that is not strictly equal to itself.

The remaining comparisons reject values outside the permitted range.

```javascript
if (percentage < 25)
```

Handles the first valid classification.

When execution reaches:

```javascript
if (percentage < 60)
```

We already know that the percentage is at least 25.

There is no need to repeat:

```text
percentage >= 25
```

The previous return statement has already excluded that range.

### Boundary test table

| **Input** | **Expected** |
|-----------|--------------|
| -1        | null         |
| 0         | Idle         |
| 24.9      | Idle         |
| 25        | Low          |
| 25.1      | Low          |
| 59.9      | Low          |
| 60        | Normal       |
| 60.1      | Normal       |
| 89.9      | Normal       |
| 90        | High         |
| 90.1      | High         |
| 100       | High         |
| 101       | null         |

Utilization percentage

## 60%

Returned classification

# Normal

### Design reasoning

Boundary testing is especially important when multiple conditions divide a continuous range into categories.

Incorrect comparison operators can create overlapping classifications or missing ranges.

# 8. Testing Functions

## 8.1 What is function testing?

Testing involves executing a function with selected inputs and comparing its actual result against an independently determined expected result.

```javascript
Test input
    |
    v
Execute function
    |
    v
Actual result
    |
    v
Compare with expected result
    |
    +-- Equal     -> Pass
    |
    +-- Different -> Fail
```

A function producing the correct result for one example does not prove that it works for every valid input.

## 8.2 Categories of test cases

| **Test category**   | **Purpose**                                |
|---------------------|--------------------------------------------|
| Normal case         | Verify ordinary behaviour                  |
| Boundary case       | Verify behaviour at transition points      |
| Invalid case        | Verify input rejection                     |
| Empty case          | Verify behaviour when nothing is processed |
| Minimum case        | Verify smallest permitted input            |
| Repeated invocation | Verify persistent or independent state     |
| No-match case       | Verify unsuccessful searching              |
| Tie case            | Verify equal candidate handling            |

## Example 15 â€” Beginner: Creating a reusable testing function

### Question

Create a function that receives:

- A test description.
- An actual result.
- An expected result.

It should display whether the test passed or failed.

### Solution

```javascript
function assertEqual(description, actual, expected) {
  if (actual === expected) {
    console.log("PASS:", description);

    return true;
  }

  console.log("FAIL:", description);
  console.log("Expected:", expected);
  console.log("Actual:", actual);

  return false;
}
```

### Testing a function

```javascript
function calculateTriangleArea(base, height) {
  return base * height / 2;
}

assertEqual(
  "Ordinary triangle",
  calculateTriangleArea(10, 6),
  30
);

assertEqual(
  "Zero height",
  calculateTriangleArea(10, 0),
  0
);

assertEqual(
  "Fractional dimensions",
  calculateTriangleArea(2.5, 4),
  5
);
```

### Output

```text
PASS: Ordinary triangle
PASS: Zero height
PASS: Fractional dimensions
```

### Detailed explanation

```text
actual === expected
```

Compares the function's result against the expected result.

The strict equality operator also distinguishes different primitive types.

For example:

```text
5 === "5"
```

Returns false.

### Important limitation

This simple testing function is suitable for the primitive results we are currently studying.

It does not handle approximate floating-point comparisons, structural comparisons of objects and arrays, or exception testing.

Those require additional testing techniques.

## 8.3 Testing floating-point calculations

Consider:

```javascript
console.log(0.1 + 0.2);
```

Output:

```text
0.30000000000000004
```

This occurs because many decimal fractions cannot be represented exactly using JavaScript's binary floating-point number format.

Therefore:

```text
0.1 + 0.2 === 0.3
```

Returns false.

For calculations where a small numerical difference is acceptable, we can compare using a tolerance.

## Example 16 â€” Intermediate: Testing approximate numerical results

### Question

Create a testing function that considers two finite numerical results equal when their absolute difference does not exceed a supplied tolerance.

### Solution

```javascript
function assertApproximatelyEqual(
  description,
  actual,
  expected,
  tolerance = 0.000001
) {
  let difference = actual - expected;

  if (difference < 0) {
    difference = -difference;
  }

  if (difference <= tolerance) {
    console.log("PASS:", description);

    return true;
  }

  console.log("FAIL:", description);
  console.log("Expected:", expected);
  console.log("Actual:", actual);
  console.log("Difference:", difference);

  return false;
}

assertApproximatelyEqual(
  "Decimal addition",
  0.1 + 0.2,
  0.3
);
```

### Output

```text
PASS: Decimal addition
```

### Expression decomposition

```javascript
let difference = actual - expected;
```

Calculates the numerical difference.

```javascript
if (difference < 0) {
  difference = -difference;
}
```

Converts a negative difference into its positive magnitude.

```text
difference <= tolerance
```

Determines whether the numerical error is sufficiently small.

### Test table

| **Actual** | **Expected** | **Tolerance** | **Pass?** |
|------------|--------------|---------------|-----------|
| 10         | 10           | 0.01          | Yes       |
| 10.005     | 10           | 0.01          | Yes       |
| 9.995      | 10           | 0.01          | Yes       |
| 10.02      | 10           | 0.01          | No        |

This helper assumes finite numerical inputs and a nonnegative tolerance. The appropriate tolerance depends on the calculation's required precision.

## Example 17 â€” Advanced: Testing a stateful closure

### Question

Create a limited-use access function.

Each successful invocation consumes one available use.

The function returns:

- true when access is granted.
- false when no uses remain.

Test whether:

1.  Access is granted the correct number of times.

2.  Access is rejected after exhaustion.

3.  Separate instances maintain independent state.

4.  Copied references share the same state.

### Solution

```javascript
function createAccessPass(uses) {
  let remaining = uses;

  return function () {
    if (remaining <= 0) {
      return false;
    }

    remaining--;

    return true;
  };
}
```

### Test 1 â€” Exhaustion

```javascript
const access = createAccessPass(2);

assertEqual("First access", access(), true);
assertEqual("Second access", access(), true);
assertEqual("Third access", access(), false);
assertEqual("Fourth access", access(), false);
```

### Output

```text
PASS: First access
PASS: Second access
PASS: Third access
PASS: Fourth access
```

### Test 2 â€” Independent instances

```javascript
const first = createAccessPass(1);
const second = createAccessPass(1);

assertEqual("First pass", first(), true);
assertEqual("First exhausted", first(), false);
assertEqual("Second independent", second(), true);
```

### Test 3 â€” Shared references

```javascript
const original = createAccessPass(1);
const alias = original;

assertEqual("Original access", original(), true);
assertEqual("Alias exhausted", alias(), false);
```

### Trace table

| **Operation** | **Original remaining** | **Alias remaining** | **Result** |
|---------------|------------------------|---------------------|------------|
| Initial       | 1                      | 1                   | â€”          |
| original()    | 0                      | 0                   | true       |
| alias()       | 0                      | 0                   | false      |

The original and alias columns describe the same retained state, not two independent variables.

### Design reasoning

Testing a stateful function requires more than testing individual inputs.

The sequence of invocations is also part of the test.

For independent test scenarios, create fresh closure instances unless shared state is specifically being tested.

# 9. Systematic Debugging

## 9.1 Understanding debugging

Debugging involves locating, understanding and correcting problems in a program.

Common error categories include:

| **Error category** | **Meaning**                                      |
|--------------------|--------------------------------------------------|
| Syntax error       | Invalid JavaScript grammar                       |
| Runtime error      | Execution encounters an invalid operation        |
| Logical error      | Code executes but produces an incorrect result   |
| Boundary error     | Incorrect behaviour at a limit                   |
| State error        | Information is retained or updated incorrectly   |
| Interface error    | Incorrect arguments or return-value expectations |

## 9.2 A systematic debugging procedure

**1. Reproduce the incorrect behaviour**

**2. Determine the expected result**

**3. Identify the responsible function**

**4. Inspect intermediate values**

**5. Locate the incorrect expression**

**6. Correct the underlying problem**

**7. Repeat the original and related tests**

Avoid changing several unrelated expressions simultaneously.

Doing so makes it difficult to determine which change corrected the problem.

## Example 18 â€” Beginner: Debugging an off-by-one error

### Question

The following function should count the numbers divisible by 4 from 1 through a supplied limit.

```javascript
function countMultiples(limit) {
  let count = 0;

  for (let number = 1; number < limit; number++) {
    if (number % 4 === 0) {
      count++;
    }
  }

  return count;
}

console.log(countMultiples(12));
```

### Actual output

```text
2
```

### Expected output

```text
3
```

The qualifying numbers are:

```text
4, 8, 12
```

### Locating the error

```text
number < limit
```

The strict less-than comparison excludes the limit itself.

When number becomes 12:

```text
12 < 12
false
```

The loop terminates before processing 12.

### Corrected solution

```javascript
function countMultiples(limit) {
  let count = 0;

  for (let number = 1; number <= limit; number++) {
    if (number % 4 === 0) {
      count++;
    }
  }

  return count;
}
```

### Verification

```text
assertEqual("Limit 3", countMultiples(3), 0);
assertEqual("Limit 4", countMultiples(4), 1);
assertEqual("Limit 11", countMultiples(11), 2);
assertEqual("Limit 12", countMultiples(12), 3);
```

### Trace comparison

| **Number** | **Incorrect loop processes it?** | **Correct loop processes it?** |
|------------|----------------------------------|--------------------------------|
| 4          | Yes                              | Yes                            |
| 8          | Yes                              | Yes                            |
| 11         | Yes                              | Yes                            |
| 12         | No                               | Yes                            |

This is called an off-by-one error because the loop's boundary differs from the required boundary by one iteration.

## Example 19 â€” Intermediate: Debugging an incorrect maximum calculation

### Question

The following function evaluates a callback over an integer range and returns the highest result.

```javascript
function findMaximum(start, end, calculate) {
  let highest = 0;

  for (let number = start; number <= end; number++) {
    const result = calculate(number);

    if (result > highest) {
      highest = result;
    }
  }

  return highest;
}

console.log(
  findMaximum(1, 4, number => -number * 3)
);
```

### Actual output

```text
0
```

### Expected output

```text
-3
```

### Debugging trace

| **Number** | **Result** | **Highest before** | **Update?** |
|------------|------------|--------------------|-------------|
| 1          | -3         | 0                  | No          |
| 2          | -6         | 0                  | No          |
| 3          | -9         | 0                  | No          |
| 4          | -12        | 0                  | No          |

The variable highest never changes.

The initial value of zero is greater than every actual candidate.

### Corrected solution

```javascript
function findMaximum(start, end, calculate) {
  if (start > end) {
    return null;
  }

  let highest = calculate(start);

  for (
    let number = start + 1;
    number <= end;
    number++
  ) {
    const result = calculate(number);

    if (result > highest) {
      highest = result;
    }
  }

  return highest;
}
```

### Detailed explanation

```javascript
let highest = calculate(start);
```

Initializes the maximum using the first actual result.

```javascript
let number = start + 1;
```

Begins the loop with the next candidate because the first candidate has already been evaluated.

### Corrected trace table

| **Number** | **Result** | **Highest** |
|------------|------------|-------------|
| 1          | -3         | -3          |
| 2          | -6         | -3          |
| 3          | -9         | -3          |
| 4          | -12        | -3          |

### Verification

```text
assertEqual(
  "Negative results",
  findMaximum(1, 4, number => -number * 3),
  -3
);

assertEqual(
  "Positive results",
  findMaximum(1, 4, number => number * 3),
  12
);

assertEqual(
  "Single candidate",
  findMaximum(5, 5, number => number * 2),
  10
);

assertEqual(
  "Empty range",
  findMaximum(5, 2, number => number),
  null
);
```

The solution assumes integer range boundaries and a callback that returns valid numerical results.

## Example 20 â€” Advanced: Debugging a persistent-state calculation

### Question

A function should track the cumulative number of items accepted by a processing system.

Rejected items must not affect the accepted total.

The following implementation produces incorrect results.

```javascript
function createAcceptanceTracker() {
  let total = 0;

  return function (quantity, accepted) {
    total += quantity;

    if (!accepted) {
      return null;
    }

    return total;
  };
}

const record = createAcceptanceTracker();

console.log(record(10, true));
console.log(record(20, false));
console.log(record(5, true));
```

### Actual output

```text
10
null
35
```

### Expected output

```text
10
null
15
```

### Locating the error

The function modifies its retained state before determining whether the request is accepted.

```text
total += quantity;
```

Returning null afterward does not undo the earlier assignment.

### Incorrect trace table

| **Quantity** | **Accepted?** | **Total before** | **Total after** | **Return** |
|--------------|---------------|------------------|-----------------|------------|
| 10           | true          | 0                | 10              | 10         |
| 20           | false         | 10               | 30              | null       |
| 5            | true          | 30               | 35              | 35         |

### Corrected solution

```javascript
function createAcceptanceTracker() {
  let total = 0;

  return function (quantity, accepted) {
    if (!accepted || quantity < 0) {
      return null;
    }

    total += quantity;

    return total;
  };
}
```

### Corrected trace table

| **Quantity** | **Accepted?** | **Total before** | **Total after** | **Return** |
|--------------|---------------|------------------|-----------------|------------|
| 10           | true          | 0                | 10              | 10         |
| 20           | false         | 10               | 10              | null       |
| 5            | true          | 10               | 15              | 15         |

### Verification

```javascript
const track = createAcceptanceTracker();

assertEqual("Accepted quantity", track(10, true), 10);
assertEqual("Rejected quantity", track(20, false), null);
assertEqual("Total preserved", track(5, true), 15);
assertEqual("Negative quantity", track(-4, true), null);
assertEqual("Final total", track(2, true), 17);
```

### Important principle

Validate an operation before modifying persistent state.

A guard clause prevents subsequent statements from executing. It does not reverse statements that have already executed.

## 9.3 Using diagnostic output

When a function produces an unexpected result, temporary diagnostic output can help reveal its internal state.

```javascript
function calculateTotal(limit) {
  let total = 0;

  for (let number = 1; number <= limit; number++) {
    console.log("Before:", number, total);

    total += number;

    console.log("After:", number, total);
  }

  return total;
}

calculateTotal(3);
```

### Diagnostic output

```text
Before: 1 0
After: 1 1
Before: 2 1
After: 2 3
Before: 3 3
After: 3 6
```

Diagnostic output is useful for examining:

- Function arguments.
- Loop counters.
- Condition results.
- Intermediate calculations.
- Accumulators.
- Retained closure state.
- Callback results.

Remove unnecessary diagnostic output after resolving the problem, particularly from reusable calculation functions.

# 10. Refactoring and Improving Functions

## 10.1 Understanding refactoring

Refactoring means improving the internal structure of existing code without intentionally changing its externally observable behaviour.

Typical goals include:

- Reducing repetition.
- Improving readability.
- Clarifying responsibilities.
- Making functions easier to test.
- Reducing unnecessary dependencies.
- Simplifying complicated conditions.

Refactoring is different from adding new functionality or correcting a bug.

## Example 21 â€” Intermediate: Removing duplicated calculation logic

### Question

An exhibition organizer uses the following functions to calculate different registration charges.

```javascript
function calculateStudentCharge(days) {
  let total = 100;

  for (let day = 1; day <= days; day++) {
    total += 50;
  }

  return total;
}

function calculateProfessionalCharge(days) {
  let total = 300;

  for (let day = 1; day <= days; day++) {
    total += 120;
  }

  return total;
}
```

Both functions follow the same algorithm.

Only the registration fee and daily charge differ.

### Refactored solution

```javascript
function calculateRegistrationCharge(
  days,
  registrationFee,
  dailyRate
) {
  let total = registrationFee;

  for (let day = 1; day <= days; day++) {
    total += dailyRate;
  }

  return total;
}

console.log(calculateRegistrationCharge(4, 100, 50));
console.log(calculateRegistrationCharge(4, 300, 120));
```

### Output

```text
300
780
```

### Further improvement

For nonnegative integer day counts, the loop is unnecessary because the daily charge never changes.

```javascript
function calculateRegistrationCharge(
  days,
  registrationFee,
  dailyRate
) {
  return registrationFee + days * dailyRate;
}
```

### Configuring reusable functions

```javascript
function createRegistrationCalculator(
  registrationFee,
  dailyRate
) {
  return days =>
    calculateRegistrationCharge(
      days,
      registrationFee,
      dailyRate
    );
}

const studentCharge = createRegistrationCalculator(
  100,
  50
);

const professionalCharge = createRegistrationCalculator(
  300,
  120
);

console.log(studentCharge(4));
console.log(professionalCharge(4));
```

### Output

```text
300
780
```

### Comparing the designs

| **Design**             | **Repetition** | **Configuration**            |
|------------------------|----------------|------------------------------|
| Separate functions     | High           | Hardcoded                    |
| Parameterized function | Low            | Supplied every call          |
| Configured closure     | Low            | Supplied once                |
| Direct arithmetic      | Low            | Avoids unnecessary iteration |

### Verification

| **Days** | **Registration fee** | **Daily rate** | **Expected** |
|----------|----------------------|----------------|--------------|
| 0        | 100                  | 50             | 100          |
| 1        | 100                  | 50             | 150          |
| 4        | 100                  | 50             | 300          |
| 4        | 300                  | 120            | 780          |

### Design reasoning

The progression demonstrates three different improvements:

1.  Extracting duplicated logic.

2.  Replacing unnecessary iteration with arithmetic.

3.  Using closures to retain frequently reused configuration.

The arithmetic version preserves the original intended behaviour for nonnegative integer day counts. It is not equivalent for every possible invalid input.

## Example 22 â€” Advanced: Refactoring a configurable inspection algorithm

### Question

A simulated inspection system counts qualifying identification numbers.

The original implementation supports two inspection modes.

```javascript
function countQualified(start, end, mode) {
  let count = 0;

  for (let number = start; number <= end; number++) {
    if (mode === "even") {
      if (number % 2 === 0) {
        count++;
      }
    } else if (mode === "multipleOfFive") {
      if (number % 5 === 0) {
        count++;
      }
    }
  }

  return count;
}
```

Refactor the implementation so that new qualification rules can be introduced without modifying the counting algorithm.

### Solution

```javascript
function countQualified(start, end, qualifies) {
  let count = 0;

  for (let number = start; number <= end; number++) {
    if (qualifies(number)) {
      count++;
    }
  }

  return count;
}

const isEven = number => number % 2 === 0;

const isMultipleOfFive = number =>
  number % 5 === 0;

console.log(countQualified(1, 20, isEven));
console.log(countQualified(1, 20, isMultipleOfFive));
```

### Output

```text
10
4
```

### Introducing a new rule

```javascript
const isMultipleOfThreeAndFour = number =>
  number % 3 === 0 &&
  number % 4 === 0;

console.log(
  countQualified(1, 30, isMultipleOfThreeAndFour)
);
```

Output:

```text
2
```

The qualifying values are 12 and 24.

### Further improvement using a factory

```javascript
function createDivisibilityRule(divisor) {
  return number => number % divisor === 0;
}

const divisibleBySeven = createDivisibilityRule(7);

console.log(
  countQualified(1, 30, divisibleBySeven)
);
```

Output:

```text
4
```

### Design reasoning

The counting function now has one responsibility.

It does not need to understand the details of each qualification rule.

The callbacks supply those details.

This is a deliberate interface redesign that preserves the supported counting operations but changes how callers supply the qualification rule.

## 10.2 When not to refactor

Consider:

```javascript
function calculateDouble(number) {
  return number * 2;
}
```

There is usually no benefit in replacing this simple function with several additional functions.

A more abstract implementation is not automatically a better implementation.

Prefer the simplest design that clearly satisfies the requirements and supports the necessary reuse.

# 11. Integrated Problem-Solving

## Example 23 â€” Advanced: Designing an optimal production schedule evaluator

### Question

A workshop operates machines over a specified number of days.

Each machine produces 30 items per day.

However:

- Every third day, each machine produces only 20 items.
- Every fifth day, one machine is unavailable.
- Every tenth produced item is rejected, counted cumulatively across the entire schedule.

Create a program that determines the minimum number of machines required to produce a target number of accepted items.

The program must:

1.  Calculate the number of operating machines on a particular day.

2.  Calculate production per machine.

3.  Calculate total production.

4.  Calculate the number of accepted items.

5.  Search for the minimum suitable machine count.

6.  Return null when no permitted machine count satisfies the target.

For the initial scenario:

```text
Days = 6
Target accepted items = 500
Maximum machines = 8
```

### 11.1 Problem decomposition

```text
Find minimum machine count
|
+-- Generate candidate machine counts
|
+-- Evaluate each candidate
|   |
|   +-- Simulate production days
|   |   |
|   |   +-- Determine operating machines
|   |   +-- Determine output per machine
|   |   +-- Calculate daily production
|   |
|   +-- Accumulate total production
|   |
|   +-- Calculate rejected items
|   +-- Calculate accepted items
|
+-- Compare accepted production against target
|
+-- Return first qualifying machine count
```

### 11.2 Identifying programming patterns

| **Requirement**             | **Pattern**                |
|-----------------------------|----------------------------|
| Simulate production days    | Iteration                  |
| Apply maintenance rules     | Conditional logic          |
| Calculate total output      | Accumulation               |
| Calculate rejected items    | Integer arithmetic         |
| Evaluate machine counts     | Candidate generation       |
| Find minimum suitable count | Searching and early return |
| Organize responsibilities   | Function decomposition     |

### 11.3 Complete solution

```javascript
function calculateOperatingMachines(machines, day) {
  if (day % 5 === 0) {
    return machines - 1;
  }

  return machines;
}

function calculateOutputPerMachine(day) {
  if (day % 3 === 0) {
    return 20;
  }

  return 30;
}

function calculateDailyProduction(machines, day) {
  const operating = calculateOperatingMachines(
    machines,
    day
  );

  const output = calculateOutputPerMachine(day);

  return operating * output;
}

function calculateTotalProduction(machines, days) {
  let total = 0;

  for (let day = 1; day <= days; day++) {
    total += calculateDailyProduction(machines, day);
  }

  return total;
}

function calculateAcceptedItems(produced) {
  const remainder = produced % 10;

  const rejected = (produced - remainder) / 10;

  return produced - rejected;
}

function findMinimumMachines(target, days, maximum) {
  if (target < 0 || days <= 0 || maximum < 0) {
    return null;
  }

  if (target === 0) {
    return 0;
  }

  for (let machines = 1; machines <= maximum; machines++) {
    const produced = calculateTotalProduction(
      machines,
      days
    );

    const accepted = calculateAcceptedItems(produced);

    if (accepted >= target) {
      return machines;
    }
  }

  return null;
}

console.log(findMinimumMachines(500, 6, 8));
```

### Output

```text
4
```

### 11.4 Detailed code explanation

#### Determining operating machines

```javascript
if (day % 5 === 0) {
  return machines - 1;
}
```

On every fifth day, one machine is unavailable.

For four machines on day 5:

```text
4 - 1 = 3
```

#### Determining production rate

```javascript
if (day % 3 === 0) {
  return 20;
}
```

Every third day uses the reduced production rate.

Other days return 30.

#### Combining daily calculations

```javascript
return operating * output;
```

For day 5:

```text
3 * 30 = 90
```

For day 6:

```text
4 * 20 = 80
```

#### Accumulating production

```text
total += calculateDailyProduction(machines, day);
```

Calculates and accumulates each day's production.

The accumulator is local because each candidate machine count requires a separate evaluation.

#### Calculating rejected items

```javascript
const remainder = produced % 10;
```

Identifies items that do not form another complete group of ten.

```javascript
const rejected = (produced - remainder) / 10;
```

Determines how many complete groups of ten exist.

Each complete group contains one rejected item.

#### Calculating accepted items

```javascript
return produced - rejected;
```

Subtracts rejected production from total production.

#### Searching for the minimum machine count

```javascript
for (let machines = 1; machines <= maximum; machines++)
```

Examines candidates in ascending order.

```javascript
if (accepted >= target) {
  return machines;
}
```

The first qualifying candidate must be the smallest qualifying candidate because every smaller candidate has already been examined.

### 11.5 Daily production trace

For four machines:

| **Day** | **Operating machines** | **Output per machine** | **Daily production** | **Total** |
|---------|------------------------|------------------------|----------------------|-----------|
| 1       | 4                      | 30                     | 120                  | 120       |
| 2       | 4                      | 30                     | 120                  | 240       |
| 3       | 4                      | 20                     | 80                   | 320       |
| 4       | 4                      | 30                     | 120                  | 440       |
| 5       | 3                      | 30                     | 90                   | 530       |
| 6       | 4                      | 20                     | 80                   | 610       |

Accepted production:

```text
Produced = 610
Rejected = 61
Accepted = 549
```

### 11.6 Candidate trace table

| **Machines** | **Produced** | **Rejected** | **Accepted** | **Meets target?** |
|--------------|--------------|--------------|--------------|-------------------|
| 1            | 130          | 13           | 117          | No                |
| 2            | 290          | 29           | 261          | No                |
| 3            | 450          | 45           | 405          | No                |
| 4            | 610          | 61           | 549          | Yes               |

The search terminates after finding four machines.

### Production schedule simulator

Target accepted items

500

Production days

6

Maximum machines

8

Minimum required machines

# 4

1 machine

117

2 machines

261

3 machines

405

4 machines

549

5 machines

693

6 machines

837

7 machines

981

8 machines

1125

Accepted output for each candidate. Green indicates that the production target is satisfied.

### 11.7 Testing the solution

```text
assertEqual(
  "Ordinary target",
  findMinimumMachines(500, 6, 8),
  4
);

assertEqual(
  "Exact production boundary",
  findMinimumMachines(405, 6, 8),
  3
);

assertEqual(
  "Above production boundary",
  findMinimumMachines(406, 6, 8),
  4
);

assertEqual(
  "Insufficient machines",
  findMinimumMachines(500, 6, 3),
  null
);

assertEqual(
  "No production required",
  findMinimumMachines(0, 6, 8),
  0
);
```

### 11.8 Design reasoning

The solution separates the production rules from the searching algorithm.

The individual calculations can be tested independently.

The overall algorithm deliberately reinforces the minimum-configuration pattern from earlier units while introducing cumulative rejection rules.

The simulation assumes valid integer quantities and a deterministic production schedule.

## Example 24 â€” Advanced: Designing a configurable numerical experiment engine

### Question

Create a reusable experimental engine that simulates numerical observations.

The engine must receive:

- A measurement callback.
- A qualification callback.
- A transformation callback.

The engine should:

1.  Generate observations from 1 to a supplied limit.

2.  Calculate a measurement for each observation.

3.  Reject measurements that do not satisfy the qualification callback.

4.  Transform accepted measurements.

5.  Count accepted measurements.

6.  Accumulate transformed measurements.

7.  Determine the highest transformed measurement.

8.  Calculate the average transformed measurement.

9.  Preserve the results for later queries.

10. Reset the results whenever a new experiment is run.

Use a closure to retain the experiment's results.

Use a single returned function to expose operations without requiring objects.

### 11.9 Problem decomposition

```text
Create experiment engine
|
+-- Retain measurement callback
+-- Retain qualification callback
+-- Retain transformation callback
|
+-- Initialize retained results
|   |
|   +-- Count
|   +-- Total
|   +-- Highest
|
+-- Return experiment controller
    |
    +-- Run operation
    |   |
    |   +-- Validate observation limit
    |   +-- Reset previous results
    |   +-- Generate observations
    |   +-- Calculate measurements
    |   +-- Check qualification
    |   +-- Transform accepted measurements
    |   +-- Update results
    |
    +-- Count operation
    +-- Total operation
    +-- Highest operation
    +-- Average operation
```

### 11.10 Complete solution

```javascript
function createExperiment(
  measure,
  qualifies,
  transform
) {
  let count = 0;
  let total = 0;
  let highest;

  function resetResults() {
    count = 0;
    total = 0;
    highest = undefined;
  }

  function recordResult(value) {
    if (count === 0 || value > highest) {
      highest = value;
    }

    count++;
    total += value;
  }

  function runExperiment(limit) {
    if (
      typeof limit !== "number" ||
      limit % 1 !== 0 ||
      limit < 0
    ) {
      return null;
    }

    resetResults();

    for (let observation = 1; observation <= limit; observation++) {
      const measurement = measure(observation);

      if (!qualifies(measurement)) {
        continue;
      }

      const transformed = transform(measurement);

      recordResult(transformed);
    }

    return count;
  }

  return function (operation, limit) {
    if (operation === "run") {
      return runExperiment(limit);
    }

    if (operation === "count") {
      return count;
    }

    if (operation === "total") {
      return total;
    }

    if (operation === "highest") {
      if (count === 0) {
        return null;
      }

      return highest;
    }

    if (operation === "average") {
      if (count === 0) {
        return null;
      }

      return total / count;
    }

    return null;
  };
}
```

### 11.11 Configuring the first experiment

The measurement rule is:

```text
Measurement = observation Ã— 3 + 2
```

A measurement qualifies when it is even.

Every accepted measurement is reduced by 2.

```javascript
const experiment = createExperiment(
  observation => observation * 3 + 2,
  measurement => measurement % 2 === 0,
  measurement => measurement - 2
);

console.log(experiment("run", 8));
console.log(experiment("count"));
console.log(experiment("total"));
console.log(experiment("highest"));
console.log(experiment("average"));
```

### Output

```text
4
4
60
24
15
```

### 11.12 Detailed expression decomposition

```javascript
const measurement = measure(observation);
```

Executes the retained measurement callback.

For observation 4:

```javascript
4 * 3 + 2 = 14
if (!qualifies(measurement)) {
  continue;
}
```

Rejects measurements that do not satisfy the configured qualification rule.

For measurement 14:

```text
14 % 2 === 0
true
```

The negation becomes false, so execution continues to the transformation.

```javascript
const transformed = transform(measurement);
```

Executes the transformation callback.

```text
14 - 2 = 12
recordResult(transformed);
```

Delegates the responsibility of updating the retained results.

### 11.13 Understanding shared lexical state

The following functions were all created inside the same factory invocation:

```text
resetResults()
recordResult()
runExperiment()
```

They can access the same surrounding variables:

```javascript
let count = 0;
let total = 0;
let highest;
```

The returned controller also accesses these variables.

### Experiment closure environment

Retained configuration

**measure Â· qualifies Â· transform**

Shared retained state

Count

# 4

Total

# 60

Highest

# 24

resetResults()

recordResult()

runExperiment()

Returned controller

All four functions can access the retained environment created by the same factory invocation.

### 11.14 Complete trace table

| **Observation** | **Measurement** | **Qualifies?** | **Transformed** | **Count** | **Total** | **Highest** |
|-----------------|-----------------|----------------|-----------------|-----------|-----------|-------------|
| 1               | 5               | No             | â€”               | 0         | 0         | undefined   |
| 2               | 8               | Yes            | 6               | 1         | 6         | 6           |
| 3               | 11              | No             | â€”               | 1         | 6         | 6           |
| 4               | 14              | Yes            | 12              | 2         | 18        | 12          |
| 5               | 17              | No             | â€”               | 2         | 18        | 12          |
| 6               | 20              | Yes            | 18              | 3         | 36        | 18          |
| 7               | 23              | No             | â€”               | 3         | 36        | 18          |
| 8               | 26              | Yes            | 24              | 4         | 60        | 24          |

Average:

\\ \frac{60}{4}=15 \\

### 11.15 Reusing the engine

Create a second experiment that generates negative measurements.

Accept all measurements and retain their original values.

```javascript
const negativeExperiment = createExperiment(
  observation => -observation * 5,
  measurement => true,
  measurement => measurement
);

console.log(negativeExperiment("run", 4));
console.log(negativeExperiment("total"));
console.log(negativeExperiment("highest"));
console.log(negativeExperiment("average"));
```

### Output

```text
4
-50
-5
-12.5
```

The maximum calculation works correctly even when every accepted measurement is negative.

### 11.16 Testing independent state

```javascript
console.log(experiment("total"));
console.log(negativeExperiment("total"));
```

Output:

```text
60
-50
```

The two experiments retain separate environments.

### 11.17 Testing reset behaviour

```javascript
console.log(experiment("run", 2));
console.log(experiment("total"));
console.log(experiment("highest"));
```

Output:

```text
1
6
6
```

The previous results are replaced rather than accumulated into the new experiment.

### 11.18 Interactive experiment explorer

### Configure an experiment

Measurement callback

observation Ã— 3 + 2

observation Ã— observation

observation Ã— -5

Qualification callback

EvenDivisible by 3All

Transformation callback

Subtract 2DoubleUnchanged

Observations

8

Accepted count

# 4

Total

# 60

Highest

# 24

Average

# 15

| Observation | Measurement | Accepted | Result |
|-------------|-------------|----------|--------|
| 1           | 5           |          | â€”      |
| 2           | 8           |          | 6      |
| 3           | 11          |          | â€”      |
| 4           | 14          |          | 12     |
| 5           | 17          |          | â€”      |
| 6           | 20          |          | 18     |
| 7           | 23          |          | â€”      |
| 8           | 26          |          | 24     |

### 11.19 Testing the experiment engine

```javascript
const testExperiment = createExperiment(
  number => number,
  number => number % 2 === 0,
  number => number * 2
);

assertEqual("Accepted count", testExperiment("run", 6), 3);
assertEqual("Total", testExperiment("total"), 24);
assertEqual("Highest", testExperiment("highest"), 12);
assertEqual("Average", testExperiment("average"), 8);

assertEqual("Empty experiment", testExperiment("run", 0), 0);
assertEqual("Empty total", testExperiment("total"), 0);
assertEqual("Empty highest", testExperiment("highest"), null);
assertEqual("Empty average", testExperiment("average"), null);

assertEqual("Invalid limit", testExperiment("run", -1), null);
```

### 11.20 Why this example matters

This integrated example combines almost everything we have studied in the functions module.

| **Concept**            | **Application**                             |
|------------------------|---------------------------------------------|
| Function declarations  | Internal helper functions                   |
| Parameters             | Configuration and operational inputs        |
| Return values          | Results and status information              |
| Scope                  | Separating temporary and retained variables |
| Function interaction   | Helpers calling other helpers               |
| Arrow functions        | Configuring callbacks                       |
| Higher-order functions | Receiving and retaining behaviour           |
| Closures               | Preserving experiment results               |
| Counting               | Accepted observations                       |
| Accumulation           | Combined transformed measurements           |
| Maximum finding        | Highest accepted result                     |
| Guard clauses          | Input validation                            |
| Testing                | Verifying expected behaviour                |

The engine assumes compatible callbacks that return appropriate numerical and Boolean results. It does not attempt to recover from callback errors.

# 12. Independent Exercises and Solutions

Attempt each exercise independently before studying its solution.

For every problem, identify the inputs, outputs, requirements, programming patterns and appropriate variable placement.

All solutions are provided directly.

## Exercise 1 â€” Beginner: Calculating unused material

### Question

A cutting machine receives a roll of material of a specified length.

Every complete piece requires a fixed length.

Create a function that returns the unused material after cutting the maximum number of complete pieces.

### Test cases

| **Material length** | **Piece length** | **Expected** |
|---------------------|------------------|--------------|
| 103                 | 12               | 7            |
| 120                 | 12               | 0            |
| 8                   | 12               | 8            |
| 100                 | 0                | null         |

### Solution

```javascript
function calculateUnusedMaterial(length, pieceLength) {
  if (length < 0 || pieceLength <= 0) {
    return null;
  }

  return length % pieceLength;
}

console.log(calculateUnusedMaterial(103, 12));
console.log(calculateUnusedMaterial(120, 12));
console.log(calculateUnusedMaterial(8, 12));
console.log(calculateUnusedMaterial(100, 0));
```

### Output

```text
7
0
8
null
```

### Expression decomposition

```text
103 % 12
```

Eight complete pieces consume:

```text
8 * 12 = 96
```

The remaining material is:

```text
103 - 96 = 7
```

The remainder operator directly represents the required result.

This solution assumes integer length measurements.

## Exercise 2 â€” Beginner: Correcting an incorrect classification

### Question

The following function should classify a numerical score.

```javascript
function classifyScore(score) {
  if (score >= 50) {
    return "Pass";
  }

  if (score >= 80) {
    return "Excellent";
  }

  return "Fail";
}
```

Explain why a score of 90 is incorrectly classified.

Correct the function.

### Solution

```javascript
function classifyScore(score) {
  if (score >= 80) {
    return "Excellent";
  }

  if (score >= 50) {
    return "Pass";
  }

  return "Fail";
}
```

### Explanation

In the original function:

```text
90 >= 50
```

Evaluates to true.

The function immediately returns "Pass".

The excellence condition is never reached.

Checking the higher threshold first resolves the problem.

### Verification

| **Score** | **Expected** |
|-----------|--------------|
| 49        | Fail         |
| 50        | Pass         |
| 79        | Pass         |
| 80        | Excellent    |
| 90        | Excellent    |

```text
assertEqual("Fail boundary", classifyScore(49), "Fail");
assertEqual("Pass boundary", classifyScore(50), "Pass");
assertEqual("Excellent boundary", classifyScore(80), "Excellent");
```

## Exercise 3 â€” Beginner: Predicting function execution

### Question

Determine the exact output.

```javascript
function prepare(number) {
  console.log("Preparing:", number);

  return number + 2;
}

function process(number) {
  console.log("Processing:", number);

  return number * 3;
}

console.log(process(prepare(4)));
```

### Answer

```text
Preparing: 4
Processing: 6
18
```

### Trace table

| **Step** | **Operation**            | **Result**             |
|----------|--------------------------|------------------------|
| 1        | Invoke prepare(4)        | Displays Preparing: 4  |
| 2        | Calculate 4 + 2          | Returns 6              |
| 3        | Invoke process(6)        | Displays Processing: 6 |
| 4        | Calculate 6 \* 3         | Returns 18             |
| 5        | Invoke outer console.log | Displays 18            |

### Explanation

The argument to process() must be evaluated before process() executes.

Therefore, prepare() completes first.

## Exercise 4 â€” Intermediate: Finding the first valid identification number

### Question

Find the first integer within a supplied positive integer range that:

- Is divisible by 7.
- Is not divisible by 5.
- Has a last digit greater than 3.

Return null when no value qualifies.

Separate the qualification logic from the searching logic.

### Solution

```javascript
function isValidIdentifier(number) {
  const lastDigit = number % 10;

  return number % 7 === 0 &&
         number % 5 !== 0 &&
         lastDigit > 3;
}

function findIdentifier(start, end) {
  for (let number = start; number <= end; number++) {
    if (isValidIdentifier(number)) {
      return number;
    }
  }

  return null;
}

console.log(findIdentifier(20, 50));
console.log(findIdentifier(30, 40));
console.log(findIdentifier(40, 50));
```

### Output

```text
28
null
49
```

### Trace table

Selected candidates from the first search:

| **Number** | **Divisible by 7?** | **Not divisible by 5?** | **Last digit \> 3?** | **Qualifies?** |
|------------|---------------------|-------------------------|----------------------|----------------|
| 20         | No                  | No                      | No                   | No             |
| 21         | Yes                 | Yes                     | No                   | No             |
| 25         | No                  | No                      | Yes                  | No             |
| 28         | Yes                 | Yes                     | Yes                  | Yes            |

### Expression decomposition

```javascript
const lastDigit = number % 10;
```

For 28:

```text
28 % 10 = 8
```

The three qualification conditions must all be true.

## Exercise 5 â€” Intermediate: Calculating consecutive increases

### Question

A generated numerical sequence follows these rules:

- It begins at 10.
- On every third step, subtract 4.
- On all other steps, add 2.

Create a function that determines the longest consecutive sequence of increasing transitions over a supplied number of steps.

### Solution

```javascript
function findLongestIncrease(steps) {
  let value = 10;
  let currentStreak = 0;
  let longestStreak = 0;

  for (let step = 1; step <= steps; step++) {
    const previous = value;

    if (step % 3 === 0) {
      value -= 4;
    } else {
      value += 2;
    }

    if (value > previous) {
      currentStreak++;

      if (currentStreak > longestStreak) {
        longestStreak = currentStreak;
      }
    } else {
      currentStreak = 0;
    }
  }

  return longestStreak;
}

console.log(findLongestIncrease(8));
console.log(findLongestIncrease(1));
console.log(findLongestIncrease(0));
```

### Output

```text
2
1
0
```

### Trace table

| **Step** | **Previous** | **New value** | **Increasing?** | **Current streak** | **Longest** |
|----------|--------------|---------------|-----------------|--------------------|-------------|
| 1        | 10           | 12            | Yes             | 1                  | 1           |
| 2        | 12           | 14            | Yes             | 2                  | 2           |
| 3        | 14           | 10            | No              | 0                  | 2           |
| 4        | 10           | 12            | Yes             | 1                  | 2           |
| 5        | 12           | 14            | Yes             | 2                  | 2           |
| 6        | 14           | 10            | No              | 0                  | 2           |
| 7        | 10           | 12            | Yes             | 1                  | 2           |
| 8        | 12           | 14            | Yes             | 2                  | 2           |

### Explanation

The variable previous belongs inside the loop because it represents the value immediately before the current transition.

The current and longest streak variables belong outside the loop because they must retain their values between iterations.

For this fixed sequence, the longest streak can also be determined directly. The simulation demonstrates a pattern that works with more complex transition rules.

## Exercise 6 â€” Intermediate: Creating a configurable penalty calculator

### Question

Create a higher-order function that receives:

- The number of periods to process.
- A callback that calculates the penalty for each period.

Calculate the total penalty.

For one policy:

- Ordinary periods incur a penalty of 10.
- Every fourth period incurs a penalty of 25.

For another policy:

- Odd-numbered periods incur no penalty.
- Even-numbered periods incur a penalty of 15.

### Solution

```javascript
function calculateTotalPenalty(periods, penaltyRule) {
  let total = 0;

  for (let period = 1; period <= periods; period++) {
    total += penaltyRule(period);
  }

  return total;
}

function firstPolicy(period) {
  return period % 4 === 0 ? 25 : 10;
}

function secondPolicy(period) {
  return period % 2 === 0 ? 15 : 0;
}

console.log(calculateTotalPenalty(8, firstPolicy));
console.log(calculateTotalPenalty(8, secondPolicy));
```

### Output

```text
110
60
```

### Trace table

| **Period** | **First penalty** | **First total** | **Second penalty** | **Second total** |
|------------|-------------------|-----------------|--------------------|------------------|
| 1          | 10                | 10              | 0                  | 0                |
| 2          | 10                | 20              | 15                 | 15               |
| 3          | 10                | 30              | 0                  | 15               |
| 4          | 25                | 55              | 15                 | 30               |
| 5          | 10                | 65              | 0                  | 30               |
| 6          | 10                | 75              | 15                 | 45               |
| 7          | 10                | 85              | 0                  | 45               |
| 8          | 25                | 110             | 15                 | 60               |

### Explanation

```text
total += penaltyRule(period);
```

Executes the supplied callback and accumulates its returned value.

The higher-order function does not need to know how each penalty is calculated.

## Exercise 7 â€” Advanced: Finding the best candidate using a callback

### Question

Create a function that receives:

- A starting candidate.
- An ending candidate.
- A callback that evaluates each candidate.

Return the candidate that produces the highest evaluation.

When two candidates produce equal highest results, retain the smaller candidate.

Use the following evaluation:

```text
Score = 18 Ã— candidate - candidateÂ²
```

Search candidates 1 through 15.

### Solution

```javascript
function findBestCandidate(start, end, evaluate) {
  if (start > end) {
    return null;
  }

  let bestCandidate = start;
  let bestScore = evaluate(start);

  for (let candidate = start + 1; candidate <= end; candidate++) {
    const score = evaluate(candidate);

    if (score > bestScore) {
      bestScore = score;
      bestCandidate = candidate;
    }
  }

  return bestCandidate;
}

const evaluate = candidate =>
  18 * candidate - candidate * candidate;

console.log(findBestCandidate(1, 15, evaluate));
```

### Output

```text
9
```

### Expression decomposition

For candidate 9:

```text
18 * 9 - 9 * 9
162 - 81
81
```

For candidate 10:

```text
18 * 10 - 10 * 10
180 - 100
80
```

Candidate 9 produces the better result.

### Trace table

| **Candidate** | **Score** | **Best candidate** | **Best score** |
|---------------|-----------|--------------------|----------------|
| 1             | 17        | 1                  | 17             |
| 2             | 32        | 2                  | 32             |
| 3             | 45        | 3                  | 45             |
| 4             | 56        | 4                  | 56             |
| 5             | 65        | 5                  | 65             |
| 6             | 72        | 6                  | 72             |
| 7             | 77        | 7                  | 77             |
| 8             | 80        | 8                  | 80             |
| 9             | 81        | 9                  | 81             |
| 10            | 80        | 9                  | 81             |
| 11            | 77        | 9                  | 81             |
| 12            | 72        | 9                  | 81             |
| 13            | 65        | 9                  | 81             |
| 14            | 56        | 9                  | 81             |
| 15            | 45        | 9                  | 81             |

<img src="unit08-assets/media/image1.png" style="width:3.50278in;height:4.50278in" alt="Chart" />

### Why use strict greater-than?

```javascript
if (score > bestScore)
```

Equal scores do not replace the previously selected candidate.

Because candidates are examined in ascending order, the smaller candidate is retained when a tie occurs.

### Tie verification

```javascript
const tied = candidate => 10;

assertEqual(
  "Equal scores retain first candidate",
  findBestCandidate(3, 8, tied),
  3
);
```

## Exercise 8 â€” Advanced: Designing a persistent quota manager

### Question

Create a function factory that receives an initial quota.

The returned function must support:

- "consume" â€” deduct a specified quantity.
- "restore" â€” restore a specified quantity.
- "read" â€” return the remaining quota.
- "reset" â€” restore the initial quota.

Requirements:

- The remaining quota cannot become negative.
- Restoring quota cannot exceed the initial quota.
- Invalid quantities must be rejected.
- Rejected operations must not modify the retained state.

### Solution

```javascript
function createQuotaManager(initial) {
  let remaining = initial;

  return function (operation, quantity = 0) {
    if (operation === "read") {
      return remaining;
    }

    if (operation === "reset") {
      remaining = initial;

      return remaining;
    }

    if (
      typeof quantity !== "number" ||
      quantity % 1 !== 0 ||
      quantity <= 0
    ) {
      return null;
    }

    if (operation === "consume") {
      if (quantity > remaining) {
        return null;
      }

      remaining -= quantity;

      return remaining;
    }

    if (operation === "restore") {
      if (remaining + quantity > initial) {
        return null;
      }

      remaining += quantity;

      return remaining;
    }

    return null;
  };
}

const quota = createQuotaManager(100);

console.log(quota("consume", 30));
console.log(quota("restore", 10));
console.log(quota("restore", 50));
console.log(quota("consume", 90));
console.log(quota("read"));
console.log(quota("reset"));
```

### Output

```text
70
80
null
null
80
100
```

### Trace table

| **Operation** | **Quantity** | **Before** | **After** | **Return** |
|---------------|--------------|------------|-----------|------------|
| consume       | 30           | 100        | 70        | 70         |
| restore       | 10           | 70         | 80        | 80         |
| restore       | 50           | 80         | 80        | null       |
| consume       | 90           | 80         | 80        | null       |
| read          | â€”            | 80         | 80        | 80         |
| reset         | â€”            | 80         | 100       | 100        |

### Detailed explanation

```text
remaining + quantity > initial
```

Checks the proposed new quota before modifying the retained state.

For the rejected restoration:

```text
80 + 50 > 100
130 > 100
true
```

The function returns null without performing the addition.

### Design reasoning

This exercise combines controlled state modification, guard clauses, closure configuration and operation selection.

The initial quota is assumed to be a valid nonnegative integer.

## Exercise 9 â€” Advanced: Designing a reusable function-testing runner

### Question

Create a higher-order function that tests another function over an integer range.

It should receive:

- Starting input.
- Ending input.
- Function being tested.
- A reference callback that calculates the expected result.

The testing runner must:

1.  Evaluate the actual result.

2.  Evaluate the expected result.

3.  Compare them.

4.  Count failed tests.

5.  Display information about every failed test.

6.  Return the number of failed tests.

Test the following incorrect implementation:

```javascript
function isDivisibleBySix(number) {
  return number % 2 === 0 ||
         number % 3 === 0;
}
```

### Solution

```javascript
function runTests(start, end, actual, expected) {
  let failures = 0;

  for (let input = start; input <= end; input++) {
    const actualResult = actual(input);
    const expectedResult = expected(input);

    if (actualResult !== expectedResult) {
      failures++;

      console.log(
        "Failed input:",
        input,
        "Expected:",
        expectedResult,
        "Actual:",
        actualResult
      );
    }
  }

  return failures;
}

function isDivisibleBySix(number) {
  return number % 2 === 0 ||
         number % 3 === 0;
}

const failures = runTests(
  1,
  6,
  isDivisibleBySix,
  number => number % 6 === 0
);

console.log("Failures:", failures);
```

### Output

```text
Failed input: 2 Expected: false Actual: true
Failed input: 3 Expected: false Actual: true
Failed input: 4 Expected: false Actual: true
Failures: 3
```

### Trace table

| **Input** | **Actual** | **Expected** | **Failed?** |
|-----------|------------|--------------|-------------|
| 1         | false      | false        | No          |
| 2         | true       | false        | Yes         |
| 3         | true       | false        | Yes         |
| 4         | true       | false        | Yes         |
| 5         | false      | false        | No          |
| 6         | true       | true         | No          |

### Corrected implementation

```javascript
function isDivisibleBySix(number) {
  return number % 2 === 0 &&
         number % 3 === 0;
}
```

### Retesting

```javascript
console.log(
  runTests(
    1,
    100,
    isDivisibleBySix,
    number => number % 6 === 0
  )
);
```

Output:

```text
0
```

### Design reasoning

The testing runner is independent of the function being tested.

The reference callback acts as a test oracle: it supplies the expected behaviour.

The reference must itself be correct and should ideally be derived independently from the implementation being tested.

## Exercise 10 â€” Advanced: Designing a configurable resource allocation simulator

### Question

A resource management system receives requests during a specified number of periods.

Create a simulator that receives:

- An initial resource quantity.
- The number of periods.
- A callback that determines the requested quantity for each period.
- A callback that determines the replenishment quantity for each period.

For every period:

1.  Replenish the available resource.

2.  Determine the requested quantity.

3.  Fulfil the request if sufficient resources are available.

4.  Otherwise, reject the entire request.

5.  Count successful requests.

6.  Count rejected requests.

7.  Preserve the remaining resource quantity.

Create a closure-based controller that supports:

```text
"run"
"remaining"
"successful"
"rejected"
```

Running the simulator again must reset the state to its initial condition.

For the first scenario:

```text
Initial resources = 100
Periods = 6

Request rule:
Odd periods request 40
Even periods request 25

Replenishment rule:
Every third period adds 50
Other periods add 0
```

### Problem decomposition

```text
Create resource simulator
|
+-- Retain initial quantity
+-- Retain request callback
+-- Retain replenishment callback
|
+-- Initialize state
|   |
|   +-- Remaining resources
|   +-- Successful requests
|   +-- Rejected requests
|
+-- Return controller
    |
    +-- Run simulation
    |   |
    |   +-- Reset state
    |   +-- Iterate through periods
    |   +-- Replenish resources
    |   +-- Calculate request
    |   +-- Check available resources
    |   +-- Fulfil or reject request
    |   +-- Update counters
    |
    +-- Return remaining resources
    +-- Return successful requests
    +-- Return rejected requests
```

### Solution

```javascript
function createResourceSimulator(
  initial,
  requestRule,
  replenishRule
) {
  let remaining = initial;
  let successful = 0;
  let rejected = 0;

  function resetState() {
    remaining = initial;
    successful = 0;
    rejected = 0;
  }

  function runSimulation(periods) {
    if (
      typeof periods !== "number" ||
      periods % 1 !== 0 ||
      periods < 0
    ) {
      return null;
    }

    resetState();

    for (let period = 1; period <= periods; period++) {
      const replenishment = replenishRule(period);

      remaining += replenishment;

      const requested = requestRule(period);

      if (requested <= remaining) {
        remaining -= requested;

        successful++;
      } else {
        rejected++;
      }
    }

    return remaining;
  }

  return function (operation, periods) {
    if (operation === "run") {
      return runSimulation(periods);
    }

    if (operation === "remaining") {
      return remaining;
    }

    if (operation === "successful") {
      return successful;
    }

    if (operation === "rejected") {
      return rejected;
    }

    return null;
  };
}
```

### Configuring the simulator

```javascript
const requestRule = period =>
  period % 2 === 0 ? 25 : 40;

const replenishRule = period =>
  period % 3 === 0 ? 50 : 0;

const simulator = createResourceSimulator(
  100,
  requestRule,
  replenishRule
);

console.log(simulator("run", 6));
console.log(simulator("remaining"));
console.log(simulator("successful"));
console.log(simulator("rejected"));
```

### Output

```text
5
5
6
0
```

### Detailed code explanation

#### Retaining configuration

```javascript
function createResourceSimulator(
  initial,
  requestRule,
  replenishRule
)
```

The initial quantity and both callbacks remain accessible to the returned controller and its helper functions.

#### Retaining operational state

```javascript
let remaining = initial;
let successful = 0;
let rejected = 0;
```

These variables represent the current simulation results.

They must remain available after the simulation function finishes.

#### Replenishing resources

```javascript
const replenishment = replenishRule(period);

remaining += replenishment;
```

The replenishment callback determines how much resource becomes available during the current period.

The returned quantity is added before evaluating the request.

#### Calculating the request

```javascript
const requested = requestRule(period);
```

Delegates request generation to the configured callback.

#### Determining whether the request can be fulfilled

```javascript
if (requested <= remaining)
```

A request is accepted when enough resources are available.

Equality is permitted because consuming all remaining resources is valid.

#### Updating state

```text
remaining -= requested;

successful++;
```

Deducts the requested quantity and records a successful request.

If insufficient resources remain:

```text
rejected++;
```

The rejected request does not consume any resources.

### Complete trace table

| **Period** | **Before** | **Replenished** | **Available** | **Requested** | **Accepted?** | **Remaining** |
|------------|------------|-----------------|---------------|---------------|---------------|---------------|
| 1          | 100        | 0               | 100           | 40            | Yes           | 60            |
| 2          | 60         | 0               | 60            | 25            | Yes           | 35            |
| 3          | 35         | 50              | 85            | 40            | Yes           | 45            |
| 4          | 45         | 0               | 45            | 25            | Yes           | 20            |
| 5          | 20         | 0               | 20            | 40            | No            | 20            |
| 6          | 20         | 50              | 70            | 25            | Yes           | 45            |

The complete trace establishes the correct output:

```text
45
45
5
1
```

The initial predicted output of 5 remaining resources and six successful requests was incorrect. Period 5 must reject the entire request because only 20 resources are available.

### Interactive resource simulator

Initial resources

100

Periods

6

Odd-period request

40

Even-period request

25

Replenishment every third period

50

Remaining

# 45

Successful

# 5

Rejected

# 1

| Period | Added | Request | Result   | Remaining |
|--------|-------|---------|----------|-----------|
| 1      | 0     | 40      | Accepted | 60        |
| 2      | 0     | 25      | Accepted | 35        |
| 3      | 50    | 40      | Accepted | 45        |
| 4      | 0     | 25      | Accepted | 20        |
| 5      | 0     | 40      | Rejected | 20        |
| 6      | 50    | 25      | Accepted | 45        |

### Verification

```text
assertEqual("Run simulation", simulator("run", 6), 45);
assertEqual("Remaining", simulator("remaining"), 45);
assertEqual("Successful", simulator("successful"), 5);
assertEqual("Rejected", simulator("rejected"), 1);

assertEqual("Run again", simulator("run", 6), 45);
assertEqual("Reset successful count", simulator("successful"), 5);

assertEqual("Empty simulation", simulator("run", 0), 100);
assertEqual("Empty successful count", simulator("successful"), 0);
assertEqual("Empty rejected count", simulator("rejected"), 0);
```

### Design reasoning

This exercise combines:

- Functional decomposition.
- Callback-controlled behaviour.
- Persistent state.
- Controlled state modification.
- Conditional resource consumption.
- Counting.
- Iteration.
- Testing.
- Resettable closures.

The simulator assumes valid nonnegative resource quantities from its callbacks. It demonstrates how previously learned concepts can be combined into a complete reusable program.

# 13. Summary and Mastery Assessment

## 13.1 Essential problem-solving workflow

When approaching an unfamiliar programming problem, follow this general process.

```javascript
Programming problem
|
+-- Understand the requirements
|   |
|   +-- Identify inputs
|   +-- Identify outputs
|   +-- Identify constraints
|   +-- Identify exceptional conditions
|
+-- Analyze the logic
|   |
|   +-- Work through examples manually
|   +-- Identify repeated operations
|   +-- Identify decisions
|   +-- Identify required state
|
+-- Select programming patterns
|   |
|   +-- Counting
|   +-- Accumulation
|   +-- Searching
|   +-- Minimum and maximum
|   +-- Boolean checks
|   +-- Streak tracking
|   +-- Optimization
|
+-- Decompose the problem
|   |
|   +-- Assign function responsibilities
|   +-- Determine parameters
|   +-- Determine return values
|   +-- Determine dependencies
|
+-- Implement the solution
|
+-- Test the solution
|   |
|   +-- Normal cases
|   +-- Boundary cases
|   +-- Invalid cases
|   +-- Empty cases
|   +-- Repeated invocations
|
+-- Debug incorrect behaviour
|
+-- Refactor where beneficial
```

## 13.2 Selecting the appropriate function design

| **Requirement**                       | **Appropriate design**              |
|---------------------------------------|-------------------------------------|
| Perform a reusable calculation        | Ordinary function                   |
| Determine whether a condition holds   | Predicate function                  |
| Coordinate several calculations       | Controller or coordinating function |
| Customize a calculation               | Higher-order function               |
| Supply behaviour to another function  | Callback                            |
| Retain fixed configuration            | Function factory                    |
| Preserve changing information         | Stateful closure                    |
| Maintain independent instances        | Separate factory invocations        |
| Restrict access to internal variables | Encapsulation through closures      |
| Verify correctness                    | Testing function                    |
| Locate an optimal candidate           | Search and evaluation functions     |

## 13.3 Essential reusable programming patterns

### Pattern 1 â€” Guard clause

```javascript
if (invalidInput) {
  return null;
}
```

Rejects an operation before processing invalid information.

### Pattern 2 â€” Conditional counting

```javascript
let count = 0;

for (let number = start; number <= end; number++) {
  if (condition(number)) {
    count++;
  }
}
```

### Pattern 3 â€” Callback-controlled accumulation

```javascript
let total = 0;

for (let number = start; number <= end; number++) {
  total += calculate(number);
}
```

### Pattern 4 â€” Searching with early return

```javascript
for (let number = start; number <= end; number++) {
  if (condition(number)) {
    return number;
  }
}

return null;
```

### Pattern 5 â€” Finding the best candidate

```javascript
let bestCandidate = start;
let bestScore = evaluate(start);

for (let candidate = start + 1; candidate <= end; candidate++) {
  const score = evaluate(candidate);

  if (score > bestScore) {
    bestScore = score;
    bestCandidate = candidate;
  }
}
```

This pattern assumes a nonempty candidate range.

### Pattern 6 â€” Function composition

```javascript
const intermediate = first(value);

return second(intermediate);
```

### Pattern 7 â€” Configured callback

```javascript
function createRule(boundary) {
  return value => value >= boundary;
}
```

### Pattern 8 â€” Persistent accumulation

```javascript
function createAccumulator(initial) {
  let total = initial;

  return function (value) {
    total += value;

    return total;
  };
}
```

### Pattern 9 â€” Controlled state modification

```javascript
if (requested > remaining) {
  return null;
}

remaining -= requested;
```

### Pattern 10 â€” Resettable state

```text
state = initial;
count = 0;
```

### Pattern 11 â€” Testing an expected result

```javascript
const actual = calculate(input);

assertEqual("Test description", actual, expected);
```

### Pattern 12 â€” Testing an entire range

```javascript
for (let input = start; input <= end; input++) {
  const actual = calculate(input);
  const expected = reference(input);

  if (actual !== expected) {
    failures++;
  }
}
```

## 13.4 Common problem-solving mistakes

| **Mistake**                                        | **Better approach**                          |
|----------------------------------------------------|----------------------------------------------|
| Writing code before understanding the requirements | Work through the problem manually            |
| Creating unnecessary global variables              | Use parameters and appropriate local scope   |
| Placing every operation inside one large function  | Separate meaningful responsibilities         |
| Creating a function for every tiny expression      | Avoid unnecessary abstraction                |
| Initializing maximum values arbitrarily            | Use the first valid candidate                |
| Returning too early from an accumulation loop      | Return after all required processing         |
| Updating state before validating an operation      | Apply guard clauses first                    |
| Assuming one successful test proves correctness    | Test multiple categories                     |
| Testing only ordinary inputs                       | Include boundary and invalid cases           |
| Using an ambiguous failure value                   | Choose a documented, unambiguous result      |
| Recreating persistent state accidentally           | Declare it in the retained outer environment |
| Refactoring without verification                   | Compare behaviour before and after changes   |

## 13.5 Mastery assessment

Check each skill only when you can demonstrate it independently.

### Unit 08 mastery assessment

Independent problem-solving proficiency

# 0/35

Translate requirements into programming logic

Identify inputs, processing and outputs

Determine problem constraints

Work through expected results manually

Recognize counting problems

Recognize accumulation problems

Recognize searching problems

Recognize optimization problems

Recognize previous-value and streak patterns

Combine multiple programming patterns

Decompose complex problems

Assign clear function responsibilities

Design meaningful function names

Select appropriate parameters

Select appropriate return values

Design Boolean predicates

Use guard clauses correctly

Determine appropriate variable placement

Distinguish temporary and persistent state

Manage function dependencies

Use callbacks to customize behaviour

Use factories to retain configuration

Use closures to preserve state

Create independent function instances

Validate function inputs

Identify boundary conditions

Design normal and invalid test cases

Write reusable testing functions

Test stateful functions

Trace nested function execution

Locate logical errors systematically

Correct off-by-one errors

Refactor duplicated logic

Verify behaviour after refactoring

Design a complete solution independently

0% self-assessed mastery

Reset assessment

## 13.6 JavaScript Functions module completion

Module 2

## JavaScript Functions

# 100%

8 of 8 core teaching units covered

01\. Function Fundamentals

02\. Return Values and Function Outputs

03\. Scope and Variable Lifetime

04\. Function Interaction and Execution

05\. Function Expressions and Arrow Functions

06\. Higher-Order Functions and Callbacks

07\. Closures

08\. Function Problem-Solving, Testing and Debugging

Completing the teaching units means that we have covered the planned core function concepts. Independent practice is still necessary to develop fluency.

Optional extensions such as recursion, advanced currying and more specialized function patterns can be studied later when they become practically useful.

## Overall JavaScript curriculum progress

### JavaScript learning roadmap

2 of 8 core modules covered

# 25%

1\. JavaScript Loops

2\. JavaScript Functions

3\. JavaScript Objects

Next

4\. JavaScript Arrays

5\. Document Object Model (DOM)

6\. DOM Manipulation

7\. Events and Event Handling

8\. Asynchronous JavaScript

## Navigation

**Previous:** [Unit 07 â€” Closures](07-closures.md)

**Current:** Unit 08 â€” Function Problem-Solving, Testing and Debugging

**Next:** [Module 3 â€” JavaScript Objects](../03-javascript-objects/01-object-fundamentals.md)

[Back to Table of Contents](#table-of-contents)

## Teaching methodology applied

This unit contains:

- 13 structured teaching sections.
- 24 progressively developed worked examples.
- 10 independent exercises with complete solutions.
- Beginner, intermediate and advanced programming problems.
- Problem decomposition trees.
- Detailed code explanations and expression decomposition.
- Trace tables and interactive simulations.
- Systematic testing and debugging techniques.
- Two comprehensive integrated programming problems.
- 35 mastery assessment criteria.

Previously learned concepts have been deliberately combined and revisited where they serve a clear educational purpose, particularly in testing, refactoring, interface design and integrated problem-solving.

New challenges include resource-based assembly, signal transitions, geometric optimization, function testing runners, cumulative production rejection, configurable experiment engines and resource allocation simulation.

Two initial predicted outputs were corrected through their trace tables: Example 5 and Exercise 10. Their implementations and corrected results are the ones to follow.

Objects, arrays, array methods, DOM operations and asynchronous programming have intentionally been excluded from the teaching code to maintain our progressive learning sequence. Most examples assume valid inputs unless validation is explicitly part of the problem.

**Recommended Markdown filename:** 08-function-problem-solving-testing-and-debugging.md
