# Module 2: JavaScript Functions

# Unit 01: Function Fundamentals, Parameters and Arguments

## Learning objectives

By the end of this unit, you should be able to:

- Understand functions as reusable units of program logic.

- Declare and invoke functions independently.

- Identify which operations should be encapsulated within functions.

- Determine which values should become parameters.

- Understand how arguments are evaluated and assigned to parameters.

- Work with multiple parameters and default parameters.

- Understand primitive value passing.

- Combine functions with previously learned programming concepts.

- Convert ordinary JavaScript programs into reusable functions.

- Read, trace, debug and modify function-based programs.

- Analyze programming problems and develop solutions independently.

## Table of Contents

1. [Introduction to Functions](#1-introduction-to-functions)
2. [Function Declaration and Invocation](#2-function-declaration-and-invocation)
3. [Function Body and Operations](#3-function-body-and-operations)
4. [Parameters and Arguments](#4-parameters-and-arguments)
5. [Argument Evaluation and Matching](#5-argument-evaluation-and-matching)
6. [Missing and Extra Arguments](#6-missing-and-extra-arguments)
7. [Default Parameters](#7-default-parameters)
8. [Primitive Value Passing](#8-primitive-value-passing)
9. [Function Design and Problem-Solving](#9-function-design-and-problem-solving)
10. [Common Errors and Debugging](#10-common-errors-and-debugging)
11. [Independent Exercises and Solutions](#11-independent-exercises-and-solutions)
12. [Summary and Mastery Assessment](#12-summary-and-mastery-assessment)

We will use an adaptive number of beginner, intermediate and advanced examples. Each example will introduce a different behavior, application or programming challenge rather than merely changing the values.

We will only use previously learned concepts: variables, primitive values, operators, expressions, conditional statements and plain loops.

# 1. Introduction to Functions

## 1.1 Understanding functions

A function is a callable unit of JavaScript code that encapsulates instructions for performing a particular operation.

Functions allow us to define an operation once and execute it whenever it is needed.

Think of operations performed by a banking application:

- Checking a customer's balance.

- Calculating transaction charges.

- Validating a withdrawal.

- Calculating loan repayments.

- Displaying transaction information.

Each operation has a particular responsibility. Instead of mixing all these operations into one large block of code, we can organize them into separate functions.

## 1.2 Functions as reusable operations

Consider a supermarket that calculates the total cost of different purchases.

Without functions:

```javascript
let price1 = 500;
let quantity1 = 3;
let total1 = price1 * quantity1;

console.log(total1);

let price2 = 800;
let quantity2 = 4;
let total2 = price2 * quantity2;

console.log(total2);
```

Output:

```text
1500
3200
```

Although the prices and quantities are different, the underlying operation remains the same.

```text
price * quantity
```

We can encapsulate that operation inside a function.

```javascript
function calculateTotal(price, quantity) {
  let total = price * quantity;

  console.log(total);
}

calculateTotal(500, 3);
calculateTotal(800, 4);
```

Output:

```text
1500
3200
```

The calculation logic is now defined in one place.

Different inputs are processed using the same reusable operation.

Do not worry about the complete syntax yet. We will study each component progressively.

## 1.3 Functions as units of logic

Functions are useful even when an operation is not repeated.

For example:

```javascript
function displayWelcome() {
  console.log("Welcome to our banking system");
}

function displayMenu() {
  console.log("1. Deposit");
  console.log("2. Withdraw");
  console.log("3. Check balance");
}

displayWelcome();
displayMenu();
```

Output:

```text
Welcome to our banking system
1. Deposit
2. Withdraw
3. Check balance
```

Each function represents a separate responsibility.

The purpose here is not primarily repetition. It is organizing program logic.

## 1.4 Functions as input-processing-output relationships

Many functions can be understood using the following model:

For a salary calculation:

| **Component** | **Example**                  |
|---------------|------------------------------|
| Input         | Hours worked and hourly rate |
| Processing    | Multiply hours by rate       |
| Output        | Calculated salary            |

For a temperature conversion:

| **Component** | **Example**               |
|---------------|---------------------------|
| Input         | Temperature in Celsius    |
| Processing    | Apply conversion formula  |
| Output        | Temperature in Fahrenheit |

Not every function requires input, and not every function explicitly returns a result.

For this unit, we will display results using console.log(). Returning results will be taught comprehensively in Unit 02.

# 2. Function Declaration and Invocation

## 2.1 Function anatomy

The basic syntax is:

```javascript
function functionName() {
  // Instructions
}
```

Example:

```javascript
function greet() {
  console.log("Hello");
}

greet();
```

| **Component** | **Responsibility**               |
|---------------|----------------------------------|
| function      | Declares a function              |
| greet         | Identifies the function          |
| ()            | Contains parameter declarations  |
| { }           | Encloses executable instructions |
| greet()       | Invokes the function             |

## 2.2 Declaration versus invocation

Declaring a function makes the operation available.

Invoking the function executes its instructions.

```javascript
function greet() {
  console.log("Hello");
}
```

Output: Nothing.

```javascript
function greet() {
  console.log("Hello");
}

greet();
```

Output:

```text
Hello
```

**Declaration defines the operation. Invocation executes the operation.**

## Beginner examples

### Example 1: Application welcome screen

#### Problem statement

A banking application should display a welcome message whenever its welcome operation is executed.

Create a reusable operation that displays:

```text
Welcome to ABC Bank
Your trusted banking partner
```

Execute the operation twice.

#### Problem analysis

| **Component** | **Requirement**             |
|---------------|-----------------------------|
| Operation     | Display welcome information |
| Inputs        | None                        |
| Instructions  | Display two messages        |
| Invocations   | Two                         |

#### Solution

```javascript
function displayWelcome() {
  console.log("Welcome to ABC Bank");
  console.log("Your trusted banking partner");
}

displayWelcome();
displayWelcome();
```

#### Output

```text
Welcome to ABC Bank
Your trusted banking partner
Welcome to ABC Bank
Your trusted banking partner
```

#### Detailed code explanation

```javascript
function displayWelcome()
```

The function name describes the operation it performs.

The empty parentheses indicate that no parameters have been declared.

```javascript
console.log("Welcome to ABC Bank");
console.log("Your trusted banking partner");
```

Both instructions belong to the function body.

Whenever the function is invoked, both execute in their written order.

```javascript
displayWelcome();
displayWelcome();
```

These are two separate invocations.

#### Execution trace

| **Step** | **Instruction**      | **Behavior**                |
|----------|----------------------|-----------------------------|
| 1        | Function declaration | Function becomes available  |
| 2        | First invocation     | Enter function body         |
| 3        | First log            | Display welcome message     |
| 4        | Second log           | Display second message      |
| 5        | End of body          | Resume outside function     |
| 6        | Second invocation    | Enter function again        |
| 7        | Both logs            | Display both messages again |
| 8        | End of body          | Complete execution          |

### Example 2: Predicting function execution order

#### Question

Predict the output without executing the following program.

```javascript
function displayReceipt() {
  console.log("Printing receipt");
  console.log("Receipt printed");
}

console.log("Transaction started");

displayReceipt();

console.log("Transaction completed");
```

#### Answer

```text
Transaction started
Printing receipt
Receipt printed
Transaction completed
```

#### Execution reasoning

JavaScript does not execute the function body simply because its declaration appears first.

When execution reaches:

```javascript
displayReceipt();
```

Control temporarily transfers into the function body.

After the body completes, execution resumes after the invocation.

### Example 3: Identifying declaration and invocation errors

#### Question

The following program is expected to display a message, but nothing appears.

```javascript
function displayMessage() {
  console.log("Payment successful");
}

displayMessage;
```

Identify and correct the problem.

#### Solution

```javascript
function displayMessage() {
  console.log("Payment successful");
}

displayMessage();
```

Output:

```text
Payment successful
```

#### Explanation

```javascript
displayMessage;
```

References the function without invoking it.

```javascript
displayMessage();
```

Invokes the function.

The parentheses are essential when the intention is to execute the function.

We will study function references more thoroughly when learning function expressions and callbacks.

## Intermediate examples

### Example 4: Repeated security announcements

#### Problem statement

A warehouse needs to display the following security announcement five times:

```text
Wear protective equipment
Report unsafe conditions
```

The announcement should be defined only once.

#### Problem analysis

Two separate responsibilities exist:

| **Responsibility**                 | **Programming construct** |
|------------------------------------|---------------------------|
| Define the announcement            | Function                  |
| Repeat the announcement five times | Loop                      |

#### Solution

```javascript
function displayAnnouncement() {
  console.log("Wear protective equipment");
  console.log("Report unsafe conditions");
}

for (let i = 1; i <= 5; i++) {
  displayAnnouncement();
}
```

#### Detailed expression decomposition

```javascript
let i = 1
```

Starts the repetition counter at one.

```text
i <= 5
```

Allows five iterations.

```javascript
i++
```

Advances the counter after each iteration.

```javascript
displayAnnouncement();
```

Invokes the function once during each iteration.

#### Trace table

| **Iteration** | **i** | **Condition** | **Function calls so far** | **Messages displayed so far** |
|---------------|-------|---------------|---------------------------|-------------------------------|
| 1             | 1     | true          | 1                         | 2                             |
| 2             | 2     | true          | 2                         | 4                             |
| 3             | 3     | true          | 3                         | 6                             |
| 4             | 4     | true          | 4                         | 8                             |
| 5             | 5     | true          | 5                         | 10                            |
| Exit          | 6     | false         | 5                         | 10                            |

The function defines what to repeat. The loop determines how many times to repeat it.

### Example 5: Conditional function invocation

#### Problem statement

A banking application should display a successful transaction message when a customer's balance is sufficient to cover a withdrawal.

Otherwise, it should display an insufficient funds message.

Define the two messages as separate reusable operations.

Test using a balance of KSh 5000 and a withdrawal of KSh 3000.

#### Solution

```javascript
function displaySuccess() {
  console.log("Transaction successful");
}

function displayFailure() {
  console.log("Insufficient funds");
}

let balance = 5000;
let withdrawal = 3000;

if (balance >= withdrawal) {
  displaySuccess();
} else {
  displayFailure();
}
```

#### Output

```text
Transaction successful
```

#### Expression decomposition

```text
balance >= withdrawal
```

Substitute the current values:

```text
5000 >= 3000
```

Result:

```text
true
```

Therefore:

```javascript
displaySuccess();
```

is executed.

#### Trace table

| **Balance** | **Withdrawal** | **Condition** | **Function invoked** |
|-------------|----------------|---------------|----------------------|
| 5000        | 3000           | true          | displaySuccess       |
| 5000        | 5000           | true          | displaySuccess       |
| 5000        | 6000           | false         | displayFailure       |

#### Design reasoning

Functions do not have to execute unconditionally.

A conditional statement can determine which operation should be performed.

This separates decision-making from the operation being performed.

## Advanced example

### Example 6: Refactoring repeated program logic

#### Problem statement

A factory processes six products.

Every third product requires a detailed quality inspection. Other products require a standard inspection.

The current implementation is:

```javascript
for (let product = 1; product <= 6; product++) {
  if (product % 3 === 0) {
    console.log("Checking product");
    console.log("Checking packaging");
    console.log("Checking safety requirements");
  } else {
    console.log("Checking product");
    console.log("Checking packaging");
  }
}
```

Refactor the program to reduce duplicated instructions while preserving its behavior.

#### Problem analysis

Both inspection types perform:

```javascript
console.log("Checking product");
console.log("Checking packaging");
```

Only detailed inspections perform:

```javascript
console.log("Checking safety requirements");
```

Therefore, the common instructions can be extracted into a reusable function.

#### Solution

```javascript
function standardInspection() {
  console.log("Checking product");
  console.log("Checking packaging");
}

function safetyInspection() {
  console.log("Checking safety requirements");
}

for (let product = 1; product <= 6; product++) {
  standardInspection();

  if (product % 3 === 0) {
    safetyInspection();
  }
}
```

#### Detailed expression decomposition

```javascript
standardInspection();
```

Every product requires the standard inspection. Therefore, the invocation is outside the conditional statement but inside the loop.

```javascript
product % 3 === 0
```

The remainder operator determines whether the current product number is divisible by three.

```javascript
safetyInspection();
```

This invocation occurs only when the condition is true.

#### Trace table

| **Product** | **product % 3** | **Standard inspection** | **Safety inspection** |
|-------------|-----------------|-------------------------|-----------------------|
| 1           | 1               | Yes                     | No                    |
| 2           | 2               | Yes                     | No                    |
| 3           | 0               | Yes                     | Yes                   |
| 4           | 1               | Yes                     | No                    |
| 5           | 2               | Yes                     | No                    |
| 6           | 0               | Yes                     | Yes                   |

#### Design reasoning

The improvement involves recognizing shared behavior rather than simply placing every branch inside a different function.

This is an important programming technique known as refactoring: improving code structure without changing its intended behavior.

# 3. Function Body and Operations

## 3.1 Understanding the function body

The function body contains the instructions that execute when the function is invoked.

```javascript
function performOperation() {
  // Function body
}
```

A function body can contain variable declarations, calculations, conditional statements, loops and combinations of these operations.

The programming patterns you learned during loops remain applicable inside functions.

## Beginner examples

### Example 1: Calculating an electricity bill

#### Problem statement

A household consumes 120 units of electricity.

Each unit costs KSh 25, and a fixed service charge of KSh 200 applies.

Create a function that calculates and displays the total electricity bill.

#### Problem analysis

| **Information** | **Value** |
|-----------------|-----------|
| Units consumed  | 120       |
| Cost per unit   | 25        |
| Service charge  | 200       |

The total bill consists of the consumption charge plus the service charge.

#### Solution

```javascript
function calculateBill() {
  let units = 120;
  let unitPrice = 25;
  let serviceCharge = 200;

  let consumptionCharge = units * unitPrice;
  let totalBill = consumptionCharge + serviceCharge;

  console.log(totalBill);
}

calculateBill();
```

#### Output

```text
3200
```

#### Expression decomposition

```javascript
let consumptionCharge = units * unitPrice;
```

Calculates the amount payable for electricity consumption.

```javascript
120 * 25 = 3000
let totalBill = consumptionCharge + serviceCharge;
```

Adds the fixed charge.

```text
3000 + 200 = 3200
```

#### Trace table

| **Variable**      | **Value** |
|-------------------|-----------|
| units             | 120       |
| unitPrice         | 25        |
| serviceCharge     | 200       |
| consumptionCharge | 3000      |
| totalBill         | 3200      |

### Example 2: Customer eligibility classification

#### Problem statement

A store classifies customers according to their accumulated loyalty points.

| **Points**     | **Classification** |
|----------------|--------------------|
| Below 100      | Regular            |
| 100â€“499        | Silver             |
| 500â€“999        | Gold               |
| 1000 and above | Platinum           |

Create a function that determines the classification of a customer with 750 points.

#### Solution

```javascript
function classifyCustomer() {
  let points = 750;

  if (points >= 1000) {
    console.log("Platinum");
  } else if (points >= 500) {
    console.log("Gold");
  } else if (points >= 100) {
    console.log("Silver");
  } else {
    console.log("Regular");
  }
}

classifyCustomer();
```

#### Output

```text
Gold
```

#### Trace table

| **Condition**   | **Evaluation** | **Result** |
|-----------------|----------------|------------|
| points \>= 1000 | 750 \>= 1000   | false      |
| points \>= 500  | 750 \>= 500    | true       |
| points \>= 100  | Not evaluated  | --         |
| else            | Not executed   | --         |

#### Why check the highest category first?

If we checked:

```text
points >= 100
```

first, a customer with 750 points would incorrectly be classified as Silver.

Ordering the conditions from highest to lowest ensures that the most appropriate category is selected.

## Intermediate examples

### Example 3: Generating invoice numbers

#### Problem statement

A business needs to generate five consecutive invoice numbers beginning at 1001.

Create a function that displays the invoice numbers.

#### Solution

```javascript
function generateInvoices() {
  for (let invoice = 1001; invoice <= 1005; invoice++) {
    console.log("INV-" + invoice);
  }
}

generateInvoices();
```

#### Output

```text
INV-1001
INV-1002
INV-1003
INV-1004
INV-1005
```

#### Expression decomposition

```javascript
let invoice = 1001
```

The starting value represents the first invoice number rather than an ordinary repetition counter.

```text
invoice <= 1005
```

Includes invoice number 1005.

```text
"INV-" + invoice
```

Concatenates the invoice prefix with the current invoice number.

#### Trace table

| **Iteration** | **invoice** | **Displayed value** |
|---------------|-------------|---------------------|
| 1             | 1001        | INV-1001            |
| 2             | 1002        | INV-1002            |
| 3             | 1003        | INV-1003            |
| 4             | 1004        | INV-1004            |
| 5             | 1005        | INV-1005            |

### Example 4: Counting maintenance days

#### Problem statement

A machine operates for 30 days.

Maintenance is required every seventh day.

Create a function that determines the total number of maintenance days during this period.

#### Problem analysis

The question asks **how many** days satisfy a condition.

Therefore, we need the counting pattern.

#### Solution

```javascript
function countMaintenanceDays() {
  let count = 0;

  for (let day = 1; day <= 30; day++) {
    if (day % 7 === 0) {
      count++;
    }
  }

  console.log(count);
}

countMaintenanceDays();
```

#### Output

```text
4
```

#### Detailed code explanation

```javascript
let count = 0;
```

No qualifying days have been encountered before the loop begins.

```javascript
day % 7 === 0
```

Identifies days that are exact multiples of seven.

```javascript
count++;
```

Counts a qualifying day rather than adding its numerical value.

#### Trace table

| **Day or range** | **Qualifies?** | **count** |
|------------------|----------------|-----------|
| 1â€“6              | No             | 0         |
| 7                | Yes            | 1         |
| 8â€“13             | No             | 1         |
| 14               | Yes            | 2         |
| 15â€“20            | No             | 2         |
| 21               | Yes            | 3         |
| 22â€“27            | No             | 3         |
| 28               | Yes            | 4         |
| 29â€“30            | No             | 4         |

### Example 5: Independent function invocations

#### Question

Predict the output.

```javascript
function countItems() {
  let count = 0;

  for (let i = 1; i <= 3; i++) {
    count++;
  }

  console.log(count);
}

countItems();
countItems();
countItems();
```

#### Answer

```text
3
3
3
```

Not:

```text
3
6
9
```

#### Explanation

Every invocation executes:

```javascript
let count = 0;
```

again.

Each invocation has its own local count binding.

#### Trace table

| **Invocation** | **Initial count** | **After iteration 1** | **After iteration 2** | **After iteration 3** |
|----------------|-------------------|-----------------------|-----------------------|-----------------------|
| 1              | 0                 | 1                     | 2                     | 3                     |
| 2              | 0                 | 1                     | 2                     | 3                     |
| 3              | 0                 | 1                     | 2                     | 3                     |

This behavior will become clearer when we study scope and variable lifetime.

## Advanced example

### Example 6: Inventory depletion simulation

#### Problem statement

A warehouse begins with 95 units of a product.

It normally dispatches 20 units each day.

If fewer than 20 units remain, it dispatches the remaining quantity.

The warehouse operates for a maximum of seven days but stops dispatching when its stock is exhausted.

Create a function that displays:

- The total quantity dispatched.

- The remaining stock.

- The number of dispatch days.

#### Expected result

```text
Total dispatched: 95
Remaining stock: 0
Dispatch days: 5
```

#### Problem analysis

| **Requirement**              | **Programming pattern** |
|------------------------------|-------------------------|
| Track remaining stock        | State update            |
| Track total dispatched       | Accumulation            |
| Count dispatch days          | Counting                |
| Prevent excessive dispatch   | Conditional logic       |
| Stop when stock is exhausted | Early loop termination  |

#### Solution

```javascript
function simulateDispatch() {
  let stock = 95;
  let dailyDemand = 20;
  let totalDispatched = 0;
  let dispatchDays = 0;

  for (let day = 1; day <= 7; day++) {
    if (stock === 0) {
      break;
    }

    let dispatched = dailyDemand;

    if (stock < dailyDemand) {
      dispatched = stock;
    }

    stock -= dispatched;
    totalDispatched += dispatched;
    dispatchDays++;
  }

  console.log("Total dispatched: " + totalDispatched);
  console.log("Remaining stock: " + stock);
  console.log("Dispatch days: " + dispatchDays);
}

simulateDispatch();
```

#### Detailed code explanation

```javascript
let stock = 95;
```

Represents the initial inventory and subsequently tracks the remaining inventory.

```javascript
let totalDispatched = 0;
```

The accumulator starts at zero because no units have been dispatched.

```javascript
let dispatchDays = 0;
```

Counts actual dispatch days.

We cannot simply use seven because the stock may be exhausted earlier.

```javascript
if (stock === 0) {
  break;
}
```

Prevents further dispatch operations after the stock is exhausted.

```javascript
let dispatched = dailyDemand;
```

Establishes the normal dispatch quantity for the current day.

It is declared inside the loop because the actual quantity must be determined independently each day.

```javascript
if (stock < dailyDemand) {
  dispatched = stock;
}
```

Prevents dispatching more units than are available.

```javascript
stock -= dispatched;
```

Equivalent to:

```javascript
stock = stock - dispatched;
```

Updates the remaining stock.

```javascript
totalDispatched += dispatched;
```

Accumulates the quantity dispatched.

```javascript
dispatchDays++;
```

Counts the completed dispatch operation.

#### Trace table

| **Day** | **Starting stock** | **Dispatched** | **Remaining stock** | **Total dispatched** | **Dispatch days** |
|---------|--------------------|----------------|---------------------|----------------------|-------------------|
| 1       | 95                 | 20             | 75                  | 20                   | 1                 |
| 2       | 75                 | 20             | 55                  | 40                   | 2                 |
| 3       | 55                 | 20             | 35                  | 60                   | 3                 |
| 4       | 35                 | 20             | 15                  | 80                   | 4                 |
| 5       | 15                 | 15             | 0                   | 95                   | 5                 |
| 6       | 0                  | --             | 0                   | 95                   | 5                 |

![Chart](functions-assets/media/image1.png)

â–  Remaining stock

â–  Total dispatched

### Limitation of our current functions

Consider:

```javascript
let stock = 95;
let dailyDemand = 20;
```

These values are fixed inside the function.

If another warehouse begins with 200 units and dispatches 35 units per day, we would have to modify the function body.

Parameters solve this limitation.

# 4. Parameters and Arguments

## 4.1 Understanding parameters

A parameter is a named binding declared in a function's parameter list that receives an input value during invocation.

```javascript
function greet(name) {
  console.log("Hello " + name);
}
```

Here:

```text
name
```

is a parameter.

It represents information that will be supplied when the function is invoked.

## 4.2 Understanding arguments

An argument is an actual input supplied during function invocation.

```javascript
greet("Mary");
```

Here:

```text
"Mary"
```

is an argument.

| **Parameter**              | **Argument**               |
|----------------------------|----------------------------|
| Declared in the function   | Supplied during invocation |
| Receives information       | Provides information       |
| Represents a named binding | Represents an input value  |
| name                       | "Mary"                     |

## 4.3 Why parameters are necessary

Compare these implementations.

Fixed operation:

```javascript
function calculateSquare() {
  let number = 5;

  console.log(number * number);
}
```

Parameterized operation:

```javascript
function calculateSquare(number) {
  console.log(number * number);
}

calculateSquare(5);
calculateSquare(8);
calculateSquare(12);
```

Output:

```text
25
64
144
```

The second implementation separates the operation from the information being processed.

## Beginner examples

### Example 1: Converting fixed logic into reusable logic

#### Problem statement

A shop uses the following program to calculate the price of a product after adding 16% tax.

```javascript
function calculatePrice() {
  let price = 1000;
  let tax = price * 0.16;

  console.log(price + tax);
}
```

Modify the function so that it can calculate the final price of any product without changing its body.

#### Test cases

| **Original price** | **Expected final price** |
|--------------------|--------------------------|
| 1000               | 1160                     |
| 2500               | 2900                     |
| 5000               | 5800                     |

#### Problem analysis

The product price changes between executions.

The tax rate remains fixed.

Therefore, price should become a parameter.

#### Solution

```javascript
function calculatePrice(price) {
  let tax = price * 0.16;
  let finalPrice = price + tax;

  console.log(finalPrice);
}

calculatePrice(1000);
calculatePrice(2500);
calculatePrice(5000);
```

#### Expression decomposition

```text
price * 0.16
```

The decimal 0.16 represents 16%.

For the first invocation:

```text
1000 * 0.16 = 160
price + tax
```

Adds the calculated tax to the original price.

#### Trace table

| **Invocation** | **price** | **tax** | **finalPrice** |
|----------------|-----------|---------|----------------|
| 1              | 1000      | 160     | 1160           |
| 2              | 2500      | 400     | 2900           |
| 3              | 5000      | 800     | 5800           |

#### Design principle

A value should become a parameter when the caller needs to supply or control that value.

### Example 2: Multiple independent inputs

#### Problem statement

A supermarket needs an operation that calculates the total cost of purchasing multiple units of a product.

Different products have different prices and quantities.

#### Test cases

| **Unit price** | **Quantity** | **Expected total** |
|----------------|--------------|--------------------|
| 500            | 3            | 1500               |
| 750            | 4            | 3000               |
| 1200           | 2            | 2400               |

#### Problem analysis

Both price and quantity can change.

Therefore, two parameters are required.

#### Solution

```javascript
function calculateTotal(price, quantity) {
  let total = price * quantity;

  console.log(total);
}

calculateTotal(500, 3);
calculateTotal(750, 4);
calculateTotal(1200, 2);
```

#### Parameter matching

```javascript
calculateTotal(750, 4);
```

| **Position** | **Parameter** | **Argument** |
|--------------|---------------|--------------|
| First        | price         | 750          |
| Second       | quantity      | 4            |

JavaScript matches arguments to parameters by position.

#### Interactive demonstration

Unit price

**KSh 500**

Quantity

**3**

calculateTotal(500, 3); price = 500 quantity = 3 total = 500 \* 3

Console output

# 1500

### Example 3: Parameters with different primitive types

#### Problem statement

A school needs to display student examination reports containing a student's name, examination score and whether the student submitted the required assignment.

A student passes only if their score is at least 50 and the assignment was submitted.

#### Test cases

| **Name** | **Score** | **Assignment submitted** | **Result** |
|----------|-----------|--------------------------|------------|
| Mary     | 75        | true                     | Pass       |
| John     | 65        | false                    | Fail       |
| David    | 45        | true                     | Fail       |
| Sarah    | 50        | true                     | Pass       |

#### Solution

```javascript
function displayReport(name, score, submitted) {
  console.log("Student: " + name);
  console.log("Score: " + score);

  if (score >= 50 && submitted === true) {
    console.log("Result: Pass");
  } else {
    console.log("Result: Fail");
  }
}

displayReport("Mary", 75, true);
displayReport("John", 65, false);
displayReport("David", 45, true);
displayReport("Sarah", 50, true);
```

#### Detailed expression decomposition

```javascript
score >= 50 && submitted === true
```

The condition consists of two smaller conditions.

First:

```text
score >= 50
```

Checks the examination requirement.

Second:

```javascript
submitted === true
```

Checks the assignment requirement.

The logical AND operator:

```text
&&
```

Requires both conditions to be true.

#### Trace table

| **Name** | **Score condition** | **Submission condition** | **Combined result** |
|----------|---------------------|--------------------------|---------------------|
| Mary     | true                | true                     | true                |
| John     | true                | false                    | false               |
| David    | false               | Not evaluated            | false               |
| Sarah    | true                | true                     | true                |

For David, JavaScript short-circuits the && expression because the first condition is false.

#### Important observation

Parameters are not restricted to numbers.

They can receive strings, numbers, booleans and other JavaScript values.

## Intermediate examples

### Example 4: Distinguishing parameters from fixed business rules

#### Problem statement

A delivery company calculates its charges using the following rules:

- Base delivery charge: KSh 100.

- Distance charge: KSh 30 per kilometre.

- Weight charge: KSh 50 per kilogram.

- Additional surcharge: KSh 200 when the package weighs more than 10 kilograms.

Develop a reusable function that calculates the total delivery charge.

#### Test cases

| **Distance** | **Weight** | **Expected charge** |
|--------------|------------|---------------------|
| 5 km         | 2 kg       | 350                 |
| 10 km        | 10 kg      | 900                 |
| 15 km        | 12 kg      | 1350                |

#### Problem analysis

| **Information** | **Changes per delivery?** | **Representation** |
|-----------------|---------------------------|--------------------|
| Distance        | Yes                       | Parameter          |
| Weight          | Yes                       | Parameter          |
| Base charge     | No                        | Fixed value        |
| Distance rate   | No                        | Fixed value        |
| Weight rate     | No                        | Fixed value        |
| Surcharge       | Conditional               | Local variable     |

#### Solution

```javascript
function calculateDelivery(distance, weight) {
  let baseCharge = 100;
  let distanceCharge = distance * 30;
  let weightCharge = weight * 50;
  let surcharge = 0;

  if (weight > 10) {
    surcharge = 200;
  }

  let total = baseCharge + distanceCharge
            + weightCharge + surcharge;

  console.log(total);
}

calculateDelivery(5, 2);
calculateDelivery(10, 10);
calculateDelivery(15, 12);
```

#### Detailed code explanation

```javascript
let surcharge = 0;
```

The default assumption is that no surcharge applies.

```text
weight > 10
```

The requirement states *more than* 10 kilograms.

Therefore, exactly 10 kilograms does not qualify.

Using \>= would incorrectly apply the surcharge to a package weighing exactly 10 kilograms.

```javascript
surcharge = 200;
```

Changes the surcharge only when the requirement is satisfied.

#### Trace table

| **Distance** | **Weight** | **Distance charge** | **Weight charge** | **Surcharge** | **Total** |
|--------------|------------|---------------------|-------------------|---------------|-----------|
| 5            | 2          | 150                 | 100               | 0             | 350       |
| 10           | 10         | 300                 | 500               | 0             | 900       |
| 15           | 12         | 450                 | 600               | 200           | 1350      |

### Example 5: Parameterizing loop boundaries

#### Problem statement

A company generates identification numbers for different departments.

Each department specifies its first and last identification number.

Create a reusable operation that displays all identification numbers within the supplied range, including both boundaries.

#### Test cases

```text
1001 to 1004
2001 to 2003
3005 to 3007
```

#### Solution

```javascript
function generateIDs(start, end) {
  for (let id = start; id <= end; id++) {
    console.log("EMP-" + id);
  }
}

generateIDs(1001, 1004);
generateIDs(2001, 2003);
generateIDs(3005, 3007);
```

#### Output

```text
EMP-1001
EMP-1002
EMP-1003
EMP-1004
EMP-2001
EMP-2002
EMP-2003
EMP-3005
EMP-3006
EMP-3007
```

#### Expression decomposition

```javascript
let id = start
```

Allows the caller to control the beginning of the sequence.

```text
id <= end
```

Allows the caller to control the ending of the sequence.

Both boundaries are now dynamic.

#### Trace table for the second invocation

| **id** | **id \<= 2003** | **Output** |
|--------|-----------------|------------|
| 2001   | true            | EMP-2001   |
| 2002   | true            | EMP-2002   |
| 2003   | true            | EMP-2003   |
| 2004   | false           | --         |

#### Boundary cases

```javascript
generateIDs(5, 5);
```

Produces one identification number.

```javascript
generateIDs(10, 5);
```

Produces nothing because the loop condition is false before the first iteration.

### Example 6: Parameterizing a selection condition

#### Problem statement

A maintenance company wants to determine how many days within a specified period require equipment maintenance.

Different machines have different maintenance intervals.

Develop a reusable function that receives the total operating days and maintenance interval.

#### Test cases

| **Operating days** | **Maintenance interval** | **Expected count** |
|--------------------|--------------------------|--------------------|
| 30                 | 7                        | 4                  |
| 20                 | 5                        | 4                  |
| 15                 | 3                        | 5                  |
| 5                  | 7                        | 0                  |

#### Solution

```javascript
function countMaintenance(days, interval) {
  let count = 0;

  for (let day = 1; day <= days; day++) {
    if (day % interval === 0) {
      count++;
    }
  }

  console.log(count);
}

countMaintenance(30, 7);
countMaintenance(20, 5);
countMaintenance(15, 3);
countMaintenance(5, 7);
```

#### Expression decomposition

```text
day <= days
```

Controls the duration of the simulation.

```javascript
day % interval === 0
```

Controls which days qualify.

The parameter days determines how long the loop executes.

The parameter interval determines the selection condition.

#### Trace table

For:

```javascript
countMaintenance(15, 3);
```

| **Day** | **Remainder** | **Qualifies?** | **count** |
|---------|---------------|----------------|-----------|
| 1       | 1             | No             | 0         |
| 2       | 2             | No             | 0         |
| 3       | 0             | Yes            | 1         |
| 4       | 1             | No             | 1         |
| 5       | 2             | No             | 1         |
| 6       | 0             | Yes            | 2         |
| 7       | 1             | No             | 2         |
| 8       | 2             | No             | 2         |
| 9       | 0             | Yes            | 3         |
| 10      | 1             | No             | 3         |
| 11      | 2             | No             | 3         |
| 12      | 0             | Yes            | 4         |
| 13      | 1             | No             | 4         |
| 14      | 2             | No             | 4         |
| 15      | 0             | Yes            | 5         |

### Example 7: Parameterizing sequence generation

#### Problem statement

A savings platform allows customers to start with an initial monthly contribution and increase it by a fixed amount every subsequent month.

Create a reusable operation that calculates total personal contributions over a specified number of months.

#### Test cases

| **Initial contribution** | **Monthly increase** | **Months** | **Expected total** |
|--------------------------|----------------------|------------|--------------------|
| 1000                     | 200                  | 4          | 5200               |
| 500                      | 100                  | 3          | 1800               |
| 2000                     | 0                    | 5          | 10000              |

#### Solution

```javascript
function calculateSavings(initial, increase, months) {
  let contribution = initial;
  let total = 0;

  for (let month = 1; month <= months; month++) {
    total += contribution;
    contribution += increase;
  }

  console.log(total);
}

calculateSavings(1000, 200, 4);
calculateSavings(500, 100, 3);
calculateSavings(2000, 0, 5);
```

#### Variable responsibilities

| **Variable** | **Responsibility**           |
|--------------|------------------------------|
| initial      | Original contribution        |
| increase     | Monthly increment            |
| months       | Number of months             |
| contribution | Current monthly contribution |
| total        | Accumulated contributions    |
| month        | Current iteration            |

#### Why create contribution?

```javascript
let contribution = initial;
```

The initial contribution represents the starting value.

The current contribution changes during the simulation.

Separating these responsibilities makes the program easier to understand.

#### Why accumulate before increasing?

```javascript
total += contribution;
contribution += increase;
```

The current month's contribution must be accumulated before preparing the next month's contribution.

Reversing these instructions would cause the first month to begin with an already increased contribution.

#### Trace table

| **Month** | **Contribution** | **Previous total** | **Updated total** | **Next contribution** |
|-----------|------------------|--------------------|-------------------|-----------------------|
| 1         | 1000             | 0                  | 1000              | 1200                  |
| 2         | 1200             | 1000               | 2200              | 1400                  |
| 3         | 1400             | 2200               | 3600              | 1600                  |
| 4         | 1600             | 3600               | 5200              | 1800                  |

## Advanced examples

### Example 8: Progressive savings with a one-time bonus

#### Problem statement

A savings platform allows customers to create personalized monthly savings plans.

Each customer specifies:

- Initial monthly contribution.

- Monthly contribution increase.

- Number of months.

- Savings target.

- Bonus amount.

The bonus is awarded when accumulated personal contributions reach or exceed the target for the first time.

The bonus must only be awarded once and must not be counted as a personal contribution.

Display the total personal contributions, target month, bonus received and final savings.

#### Test cases

| **Initial** | **Increase** | **Months** | **Target** | **Bonus** |
|-------------|--------------|------------|------------|-----------|
| 1000        | 200          | 4          | 3000       | 500       |
| 500         | 100          | 3          | 5000       | 500       |
| 2000        | 500          | 5          | 6000       | 1000      |

#### Expected results

| **Contributions** | **Target month** | **Bonus received** | **Final savings** |
|-------------------|------------------|--------------------|-------------------|
| 5200              | 3                | 500                | 5700              |
| 1800              | Not reached      | 0                  | 1800              |
| 15000             | 3                | 1000               | 16000             |

#### Problem decomposition

We need to solve several smaller problems.

| **Requirement**                 | **Pattern**         |
|---------------------------------|---------------------|
| Generate monthly contributions  | Sequence generation |
| Calculate total contributions   | Accumulation        |
| Detect first target achievement | Searching           |
| Prevent repeated bonuses        | Boolean flag        |
| Record target month             | State tracking      |
| Calculate final savings         | Arithmetic          |

#### Solution

```javascript
function calculateSavingsPlan(initial, increase, months, target, bonus) {
  let contribution = initial;
  let total = 0;
  let targetReached = false;
  let targetMonth = 0;
  let bonusReceived = 0;

  for (let month = 1; month <= months; month++) {
    total += contribution;

    if (total >= target && targetReached === false) {
      targetReached = true;
      targetMonth = month;
      bonusReceived = bonus;
    }

    contribution += increase;
  }

  let finalSavings = total + bonusReceived;

  console.log("Personal contributions: " + total);

  if (targetReached) {
    console.log("Target month: " + targetMonth);
  } else {
    console.log("Target not reached");
  }

  console.log("Bonus received: " + bonusReceived);
  console.log("Final savings: " + finalSavings);
}

calculateSavingsPlan(1000, 200, 4, 3000, 500);
```

#### Output

```text
Personal contributions: 5200
Target month: 3
Bonus received: 500
Final savings: 5700
```

#### Detailed code explanation

```javascript
let targetReached = false;
```

The target has not been achieved before the simulation begins, assuming a positive target.

This boolean flag remembers whether the target has already been achieved.

```javascript
let targetMonth = 0;
```

Zero is used as the initial placeholder because the simulation begins at month one.

```javascript
let bonusReceived = 0;
```

No bonus has been awarded initially.

```javascript
total += contribution;
```

Adds the current contribution before checking the target.

This is necessary because the current contribution may cause the target to be reached.

```javascript
total >= target && targetReached === false
```

This condition checks two requirements.

First:

```text
total >= target
```

Has the accumulated contribution reached or exceeded the target?

Second:

```javascript
targetReached === false
```

Has the target never been reached before?

Both must be true.

```javascript
targetReached = true;
```

Records that the target has now been achieved.

Future iterations cannot enter the same conditional branch.

```javascript
targetMonth = month;
```

Records the first month when the target was achieved.

```javascript
bonusReceived = bonus;
```

Records the bonus separately from personal contributions.

```javascript
let finalSavings = total + bonusReceived;
```

Combines personal contributions and the awarded bonus after the simulation completes.

#### Trace table

| **Month** | **Contribution** | **Total** | **Target condition** | **Flag after check** | **Target month** | **Bonus** |
|-----------|------------------|-----------|----------------------|----------------------|------------------|-----------|
| 1         | 1000             | 1000      | false                | false                | 0                | 0         |
| 2         | 1200             | 2200      | false                | false                | 0                | 0         |
| 3         | 1400             | 3600      | true                 | true                 | 3                | 500       |
| 4         | 1600             | 5200      | false                | true                 | 3                | 500       |

During month four:

```javascript
5200 >= 3000 && true === false
```

Becomes:

```text
true && false
```

Which evaluates to:

```text
false
```

Therefore, the bonus is not awarded again.

#### Interactive execution simulation

Initial contribution

**1,000**

Monthly increase

**200**

Months

**4**

Target

**3,000**

Bonus

**500**

calculateSavingsPlan(1000, 200, 4, 3000, 500);

| Month | Contribution | Total | Target reached |
|-------|--------------|-------|----------------|
| 1     | 1000         | 1000  | No             |
| 2     | 1200         | 2200  | No             |
| 3     | 1400         | 3600  | First reached  |
| 4     | 1600         | 5200  | Yes            |

Personal contributions

# 5,200

Target month

# 3

Bonus received

# 500

Final savings

# 5,700

### Example 9: Inventory simulation with dynamic demand

#### Problem statement

A warehouse begins with a specified quantity of stock.

Daily demand begins at a specified amount and increases by a fixed quantity each subsequent day.

The warehouse must not dispatch more stock than it has available.

The simulation stops when stock is exhausted or the specified operating period ends.

Display:

- Total units dispatched.

- Remaining stock.

- Number of dispatch days.

- Whether stock was exhausted.

#### Test cases

| **Initial stock** | **Initial demand** | **Daily increase** | **Days** |
|-------------------|--------------------|--------------------|----------|
| 100               | 20                 | 5                  | 7        |
| 200               | 10                 | 5                  | 4        |
| 60                | 20                 | 0                  | 3        |

#### Expected results

| **Total dispatched** | **Remaining stock** | **Dispatch days** | **Exhausted** |
|----------------------|---------------------|-------------------|---------------|
| 100                  | 0                   | 4                 | Yes           |
| 70                   | 130                 | 4                 | No            |
| 60                   | 0                   | 3                 | Yes           |

#### Solution

```javascript
function simulateInventory(initialStock, initialDemand, increase, days) {
  let stock = initialStock;
  let demand = initialDemand;
  let totalDispatched = 0;
  let dispatchDays = 0;

  for (let day = 1; day <= days; day++) {
    if (stock === 0) {
      break;
    }

    let dispatched = demand;

    if (stock < demand) {
      dispatched = stock;
    }

    stock -= dispatched;
    totalDispatched += dispatched;
    dispatchDays++;

    demand += increase;
  }

  console.log("Total dispatched: " + totalDispatched);
  console.log("Remaining stock: " + stock);
  console.log("Dispatch days: " + dispatchDays);

  if (stock === 0) {
    console.log("Stock exhausted");
  } else {
    console.log("Stock available");
  }
}

simulateInventory(100, 20, 5, 7);
```

#### Detailed design reasoning

The four parameters represent information that changes between simulations.

The local variables represent information that changes during each simulation.

This distinction is fundamental.

| **Parameters** | **Processing variables** |
|----------------|--------------------------|
| initialStock   | stock                    |
| initialDemand  | demand                   |
| increase       | dispatched               |
| days           | totalDispatched          |
| --             | dispatchDays             |

#### Trace table

| **Day** | **Starting stock** | **Demand** | **Dispatched** | **Ending stock** | **Total dispatched** |
|---------|--------------------|------------|----------------|------------------|----------------------|
| 1       | 100                | 20         | 20             | 80               | 20                   |
| 2       | 80                 | 25         | 25             | 55               | 45                   |
| 3       | 55                 | 30         | 30             | 25               | 75                   |
| 4       | 25                 | 35         | 25             | 0                | 100                  |
| 5       | 0                  | 40         | --             | 0                | 100                  |

#### Important distinction

```text
demand
```

represents the requested quantity.

```text
dispatched
```

represents the actual quantity supplied.

These values are not necessarily equal.

Recognizing such distinctions is an essential problem-solving skill.

# 5. Argument Evaluation and Matching

## 5.1 Types of argument expressions

Arguments can be supplied using literal values, variables or expressions.

```javascript
calculateTotal(500, 3);
calculateTotal(productPrice, quantity);
calculateTotal(400 + 100, 2 + 1);
```

JavaScript evaluates argument expressions before executing the function body.

## Beginner examples

### Example 1: Passing variables

#### Problem statement

A payroll application already stores the hours worked and hourly rate in variables.

Use these variables to invoke a salary calculation function.

#### Solution

```javascript
function calculateSalary(hours, rate) {
  console.log(hours * rate);
}

let hoursWorked = 35;
let hourlyRate = 500;

calculateSalary(hoursWorked, hourlyRate);
```

#### Output

```text
17500
```

#### Trace table

| **Argument expression** | **Evaluated value** | **Receiving parameter** |
|-------------------------|---------------------|-------------------------|
| hoursWorked             | 35                  | hours                   |
| hourlyRate              | 500                 | rate                    |

The parameter names do not need to match the names of the argument variables.

### Example 2: Passing calculated expressions

#### Problem statement

An employee works 30 regular hours and 5 additional hours, all paid at the same rate.

The hourly rate is KSh 400 plus a KSh 50 hourly allowance.

Calculate the total salary without declaring separate variables for the combined hours and combined rate.

#### Solution

```javascript
function calculateSalary(hours, rate) {
  console.log(hours * rate);
}

calculateSalary(30 + 5, 400 + 50);
```

#### Output

```text
15750
```

#### Evaluation trace

| **Step** | **Expression**   | **Result** |
|----------|------------------|------------|
| 1        | 30 + 5           | 35         |
| 2        | 400 + 50         | 450        |
| 3        | Initialize hours | 35         |
| 4        | Initialize rate  | 450        |
| 5        | hours \* rate    | 15750      |

The function receives the evaluated values, not the unevaluated expressions.

### Example 3: Argument order

#### Question

Predict the output.

```javascript
function calculateRemaining(balance, withdrawal) {
  console.log(balance - withdrawal);
}

calculateRemaining(5000, 1500);
calculateRemaining(1500, 5000);
```

#### Answer

```text
3500
-3500
```

#### Explanation

JavaScript does not interpret the semantic meaning of the arguments.

It assigns the first argument to the first parameter and the second argument to the second parameter.

| **Invocation** | **balance** | **withdrawal** | **Result** |
|----------------|-------------|----------------|------------|
| First          | 5000        | 1500           | 3500       |
| Second         | 1500        | 5000           | -3500      |

## Intermediate examples

### Example 4: Argument evaluation order

#### Question

Predict the output and final value of number.

```javascript
function displayValues(first, second) {
  console.log(first);
  console.log(second);
}

let number = 5;

displayValues(number++, number++);

console.log(number);
```

#### Answer

```text
5
6
7
```

#### Detailed expression decomposition

Arguments are evaluated from left to right.

First:

```javascript
number++
```

Produces the current value, 5, and then increments number to 6.

Second:

```javascript
number++
```

Produces the current value, 6, and then increments number to 7.

The function receives 5 and 6.

#### Trace table

| **Operation**       | **Produced value** | **Current number** |
|---------------------|--------------------|--------------------|
| Initial declaration | --                 | 5                  |
| First number++      | 5                  | 6                  |
| Second number++     | 6                  | 7                  |
| Function invocation | 5, 6               | 7                  |

Although this behavior is valid, using increment expressions inside argument lists can make code harder to understand.

A clearer equivalent is:

```javascript
let first = number++;
let second = number++;

displayValues(first, second);
```

### Example 5: Comparing prefix and postfix increments

#### Question

Predict the output.

```javascript
function displayValues(a, b, c) {
  console.log(a);
  console.log(b);
  console.log(c);
}

let number = 10;

displayValues(number++, ++number, number);

console.log(number);
```

#### Answer

```text
10
12
12
12
```

#### Trace table

| **Argument** | **Evaluation**         | **Produced value** | **number afterward** |
|--------------|------------------------|--------------------|----------------------|
| number++     | Produce then increment | 10                 | 11                   |
| ++number     | Increment then produce | 12                 | 12                   |
| number       | Read current value     | 12                 | 12                   |

The function body executes after all three arguments have been evaluated.

### Example 6: JavaScript does not enforce parameter types automatically

#### Question

Predict the output.

```javascript
function addValues(a, b) {
  console.log(a + b);
}

addValues(10, 5);
addValues("10", 5);
addValues(10, "5");
```

#### Answer

```text
15
105
105
```

The last two outputs are strings.

#### Explanation

The parameter names do not enforce numeric types.

When both operands are numbers, + performs numeric addition.

When one operand is a string in these examples, + performs string concatenation.

#### Improved implementation

If the operation should accept only numbers, we can validate the arguments.

```javascript
function addValues(a, b) {
  if (typeof a === "number" && typeof b === "number") {
    console.log(a + b);
  } else {
    console.log("Invalid input");
  }
}

addValues(10, 5);
addValues("10", 5);
```

Output:

```text
15
Invalid input
```

This introduces an important design principle: a function may need to validate the information it receives.

# 6. Missing and Extra Arguments

## 6.1 Missing arguments

When a parameter has no corresponding argument and no default value, its value is undefined.

```javascript
function displayValue(value) {
  console.log(value);
}

displayValue();
```

Output:

```text
undefined
```

## 6.2 Extra arguments

JavaScript allows a function to receive more arguments than it has declared parameters.

```javascript
function displayValue(value) {
  console.log(value);
}

displayValue(10, 20, 30);
```

Output:

```text
10
```

The additional arguments are not assigned to the declared parameter.

Mechanisms for accessing additional arguments will be studied later.

## Beginner examples

### Example 1: Missing numerical information

#### Question

Predict the output.

```javascript
function calculateTotal(price, quantity) {
  console.log(price * quantity);
}

calculateTotal(500);
```

#### Answer

```text
NaN
```

#### Explanation

| **Parameter** | **Value** |
|---------------|-----------|
| price         | 500       |
| quantity      | undefined |

The expression becomes:

```text
500 * undefined
```

JavaScript cannot produce a valid numerical multiplication result from these values.

The result is NaN.

### Example 2: Missing string information

#### Question

Predict the output.

```javascript
function displayCustomer(firstName, lastName) {
  console.log(firstName + " " + lastName);
}

displayCustomer("Mary");
```

#### Answer

```text
Mary undefined
```

#### Explanation

```text
lastName
```

receives undefined.

String concatenation converts it to the string "undefined".

This demonstrates that missing arguments can produce different outcomes depending on how they are used.

### Example 3: Extra arguments

#### Question

Predict the output.

```javascript
function calculateArea(length, width) {
  console.log(length * width);
}

calculateArea(10, 5, 100);
```

#### Answer

```text
50
```

The argument 100 is not assigned to either declared parameter.

JavaScript does not automatically reject the invocation.

## Intermediate example

### Example 4: Detecting missing required information

#### Problem statement

A purchase calculation requires both the unit price and quantity.

If either value is missing, the function should display an appropriate message rather than calculate an invalid result.

#### Test cases

| **Invocation**            | **Expected output**          |
|---------------------------|------------------------------|
| calculatePurchase(500, 3) | 1500                         |
| calculatePurchase(500)    | Missing required information |
| calculatePurchase()       | Missing required information |
| calculatePurchase(500, 0) | 0                            |

#### Solution

```javascript
function calculatePurchase(price, quantity) {
  if (price === undefined || quantity === undefined) {
    console.log("Missing required information");
  } else {
    console.log(price * quantity);
  }
}

calculatePurchase(500, 3);
calculatePurchase(500);
calculatePurchase();
calculatePurchase(500, 0);
```

#### Expression decomposition

```javascript
price === undefined
```

Checks whether the price is undefined.

```javascript
quantity === undefined
```

Checks whether the quantity is undefined.

```text
||
```

The logical OR operator requires at least one condition to be true.

#### Why not use this condition?

```javascript
if (!price || !quantity)
```

Because zero is a falsy value.

A quantity of zero would incorrectly be classified as missing.

#### Trace table

| **price** | **quantity** | **Missing information?** | **Output**    |
|-----------|--------------|--------------------------|---------------|
| 500       | 3            | No                       | 1500          |
| 500       | undefined    | Yes                      | Error message |
| undefined | undefined    | Yes                      | Error message |
| 500       | 0            | No                       | 0             |

# 7. Default Parameters

## 7.1 Understanding default parameters

A default parameter provides a fallback value when the corresponding argument is missing or explicitly undefined.

Syntax:

```javascript
function functionName(parameter = defaultValue) {
  // Instructions
}
```

Example:

```javascript
function greet(name = "Guest") {
  console.log("Hello " + name);
}

greet("Mary");
greet();
```

Output:

```text
Hello Mary
Hello Guest
```

Default parameters are useful when some inputs are optional.

## Beginner examples

### Example 1: Optional customer name

#### Problem statement

An application should greet registered users by name.

When no name is supplied, it should greet the user as Guest.

#### Solution

```javascript
function greet(name = "Guest") {
  console.log("Welcome " + name);
}

greet("Mary");
greet("John");
greet();
greet(undefined);
```

#### Output

```text
Welcome Mary
Welcome John
Welcome Guest
Welcome Guest
```

#### Trace table

| **Argument** | **Default used?** | **Parameter value** |
|--------------|-------------------|---------------------|
| Mary         | No                | Mary                |
| John         | No                | John                |
| Missing      | Yes               | Guest               |
| undefined    | Yes               | Guest               |

### Example 2: Default purchase quantity

#### Problem statement

A shopping system assumes that a customer purchases one unit unless a different quantity is supplied.

Develop a function that calculates the total purchase cost.

#### Test cases

| **Price** | **Quantity** | **Expected total** |
|-----------|--------------|--------------------|
| 500       | Missing      | 500                |
| 500       | 4            | 2000               |
| 500       | 0            | 0                  |

#### Solution

```javascript
function calculateTotal(price, quantity = 1) {
  console.log(price * quantity);
}

calculateTotal(500);
calculateTotal(500, 4);
calculateTotal(500, 0);
```

#### Output

```text
500
2000
0
```

#### Why is the default value one?

A purchase normally contains at least one unit when the quantity is omitted.

Multiplying the price by one preserves the original price.

The choice of default value depends on the requirements, not merely JavaScript syntax.

### Example 3: Defaults versus falsy values

#### Question

Predict the output.

```javascript
function displayValue(value = 100) {
  console.log(value);
}

displayValue();
displayValue(undefined);
displayValue(null);
displayValue(0);
displayValue(false);
displayValue("");
```

#### Answer

```text
100
100
null
0
false
```

The final invocation displays an empty string.

#### Behavior table

| **Argument** | **Default activated?** | **Received value** |
|--------------|------------------------|--------------------|
| Missing      | Yes                    | 100                |
| undefined    | Yes                    | 100                |
| null         | No                     | null               |
| 0            | No                     | 0                  |
| false        | No                     | false              |
| Empty string | No                     | Empty string       |

**Default parameters respond to** undefined**, not to all falsy values.**

## Intermediate examples

### Example 4: Multiple default parameters

#### Problem statement

A delivery service normally charges a base fee of KSh 100 and a distance rate of KSh 30 per kilometre.

Customers with special agreements may have different rates.

Create a reusable function that calculates delivery charges while allowing the standard rates to be omitted.

#### Solution

```javascript
function calculateDelivery(distance, base = 100, rate = 30) {
  let total = base + distance * rate;

  console.log(total);
}

calculateDelivery(10);
calculateDelivery(10, 50);
calculateDelivery(10, 50, 20);
```

#### Output

```text
400
350
250
```

#### Trace table

| **distance** | **base** | **rate** | **Total** |
|--------------|----------|----------|-----------|
| 10           | 100      | 30       | 400       |
| 10           | 50       | 30       | 350       |
| 10           | 50       | 20       | 250       |

Each default is evaluated independently when its corresponding argument is undefined.

### Example 5: Skipping an optional argument

#### Problem statement

Using the previous delivery function, calculate the charge for 10 kilometres using the default base fee but a custom distance rate of KSh 20.

#### Incorrect attempt

```javascript
calculateDelivery(10, 20);
```

This assigns 20 to base, not rate.

#### Correct solution

```javascript
function calculateDelivery(distance, base = 100, rate = 30) {
  console.log(base + distance * rate);
}

calculateDelivery(10, undefined, 20);
```

#### Output

```text
300
```

#### Parameter matching

| **Position** | **Argument** | **Parameter value** |
|--------------|--------------|---------------------|
| 1            | 10           | distance = 10       |
| 2            | undefined    | base = 100          |
| 3            | 20           | rate = 20           |

Explicitly supplying undefined activates the second parameter's default without preventing the third argument from being supplied.

### Example 6: Default expressions using earlier parameters

#### Problem statement

A company normally awards employees a bonus equal to 10% of their salary.

However, the company may specify a different bonus for particular employees.

Develop a function that calculates total payment.

#### Test cases

| **Salary** | **Bonus argument** | **Expected payment** |
|------------|--------------------|----------------------|
| 30000      | Missing            | 33000                |
| 30000      | 5000               | 35000                |
| 30000      | 0                  | 30000                |

#### Solution

```javascript
function calculatePay(salary, bonus = salary * 0.1) {
  let totalPay = salary + bonus;

  console.log(totalPay);
}

calculatePay(30000);
calculatePay(30000, 5000);
calculatePay(30000, 0);
```

#### Detailed expression decomposition

```text
bonus = salary * 0.1
```

The default value is not a fixed number.

It is an expression calculated using the earlier parameter salary.

For the first invocation:

```text
salary = 30000
bonus = 30000 * 0.1
bonus = 3000
```

#### Trace table

| **salary** | **Supplied bonus** | **Default evaluated?** | **Actual bonus** | **totalPay** |
|------------|--------------------|------------------------|------------------|--------------|
| 30000      | Missing            | Yes                    | 3000             | 33000        |
| 30000      | 5000               | No                     | 5000             | 35000        |
| 30000      | 0                  | No                     | 0                | 30000        |

### Example 7: Parameter initialization order

#### Question

What is wrong with the following function?

```javascript
function calculatePay(bonus = salary * 0.1, salary) {
  console.log(salary + bonus);
}

calculatePay(undefined, 30000);
```

#### Answer

It produces a ReferenceError.

The default expression attempts to access salary before that parameter has been initialized.

Parameters are initialized from left to right.

#### Correct implementation

```javascript
function calculatePay(salary, bonus = salary * 0.1) {
  console.log(salary + bonus);
}

calculatePay(30000);
```

Output:

```text
33000
```

#### Design principle

When a default parameter depends on another parameter, place the dependency before it.

## Advanced examples

### Example 8: Optional configuration of a savings plan

#### Problem statement

A savings platform requires customers to specify their monthly contribution.

The standard plan lasts 12 months, with no monthly contribution increase.

Customers may customize the duration and monthly increase.

Develop a function that calculates accumulated savings.

#### Test cases

| **Initial** | **Months** | **Increase** | **Expected total** |
|-------------|------------|--------------|--------------------|
| 1000        | Default    | Default      | 12000              |
| 1000        | 4          | Default      | 4000               |
| 1000        | 4          | 200          | 5200               |
| 500         | Default    | 100          | 12600              |

#### Solution

```javascript
function calculateSavings(initial, months = 12, increase = 0) {
  let contribution = initial;
  let total = 0;

  for (let month = 1; month <= months; month++) {
    total += contribution;
    contribution += increase;
  }

  console.log(total);
}

calculateSavings(1000);
calculateSavings(1000, 4);
calculateSavings(1000, 4, 200);
calculateSavings(500, undefined, 100);
```

#### Output

```text
12000
4000
5200
12600
```

#### Design reasoning

```text
initial
```

Is required because the platform cannot determine the customer's contribution without receiving it.

```text
months = 12
```

Represents the standard duration.

```text
increase = 0
```

Represents a plan where monthly contributions remain constant.

The defaults make common invocations simpler while preserving customization.

### Example 9: Default parameters and conditional pricing

#### Problem statement

An employee payment system uses a standard working limit of 40 hours and an overtime multiplier of 1.5.

Different contracts may specify different limits and multipliers.

Create a function that calculates employee payment using these standard values when custom values are not supplied.

#### Test cases

| **Hours** | **Rate** | **Regular limit** | **Multiplier** | **Expected salary** |
|-----------|----------|-------------------|----------------|---------------------|
| 35        | 500      | Default           | Default        | 17500               |
| 45        | 500      | Default           | Default        | 23750               |
| 45        | 500      | 35                | 2              | 27500               |
| 45        | 500      | Default           | 2              | 25000               |

#### Solution

```javascript
function calculateSalary(hours, rate, limit = 40, multiplier = 1.5) {
  let salary = 0;

  if (hours <= limit) {
    salary = hours * rate;
  } else {
    let regularPay = limit * rate;
    let overtimeHours = hours - limit;
    let overtimePay = overtimeHours * rate * multiplier;

    salary = regularPay + overtimePay;
  }

  console.log(salary);
}

calculateSalary(35, 500);
calculateSalary(45, 500);
calculateSalary(45, 500, 35, 2);
calculateSalary(45, 500, undefined, 2);
```

#### Detailed expression decomposition

```text
hours <= limit
```

Determines whether overtime applies using the supplied or default limit.

```text
limit * rate
```

Calculates regular payment when overtime exists.

```text
hours - limit
```

Isolates the overtime hours.

```text
overtimeHours * rate * multiplier
```

Calculates overtime payment using the applicable multiplier.

#### Trace table

| **Hours** | **Limit** | **Multiplier** | **Regular pay** | **Overtime pay** | **Salary** |
|-----------|-----------|----------------|-----------------|------------------|------------|
| 35        | 40        | 1.5            | 17500           | 0                | 17500      |
| 45        | 40        | 1.5            | 20000           | 3750             | 23750      |
| 45        | 35        | 2              | 17500           | 10000            | 27500      |
| 45        | 40        | 2              | 20000           | 5000             | 25000      |

# 8. Primitive Value Passing

## 8.1 Understanding pass by value

JavaScript passes arguments by value.

When a primitive variable is supplied as an argument, its value is used to initialize a separate parameter binding.

Reassigning the parameter does not reassign the original variable.

```javascript
let score = 50;
```

If score is supplied to a function, the function receives the value 50.

It does not receive direct control over the variable score.

## Beginner examples

### Example 1: Reassigning a numerical parameter

#### Question

Predict the output.

```javascript
function increase(number) {
  number += 10;

  console.log(number);
}

let score = 50;

increase(score);

console.log(score);
```

#### Answer

```text
60
50
```

#### Trace table

| **Step**                 | **score** | **number**                |
|--------------------------|-----------|---------------------------|
| Before invocation        | 50        | --                        |
| Parameter initialization | 50        | 50                        |
| number += 10             | 50        | 60                        |
| After invocation         | 50        | No longer accessible here |

### Example 2: Reassigning a string parameter

#### Question

Predict the output.

```javascript
function changeName(name) {
  name = "Sarah";

  console.log(name);
}

let customer = "Mary";

changeName(customer);

console.log(customer);
```

#### Answer

```text
Sarah
Mary
```

The assignment changes the parameter name, not the external variable customer.

### Example 3: Identical variable and parameter names

#### Question

Predict the output.

```javascript
let balance = 5000;

function withdraw(balance) {
  balance -= 1000;

  console.log(balance);
}

withdraw(balance);

console.log(balance);
```

#### Answer

```text
4000
5000
```

#### Explanation

Although both variables are named balance, they represent different bindings.

The parameter receives the value of the external variable.

Changing the parameter does not change the external variable.

The detailed rules governing this behavior will be covered in Unit 03: Scope and Variable Lifetime.

## Intermediate examples

### Example 4: Passing the same variable to multiple parameters

#### Question

Predict the output.

```javascript
function modifyValues(a, b) {
  a += 10;
  b *= 2;

  console.log(a);
  console.log(b);
}

let number = 5;

modifyValues(number, number);

console.log(number);
```

#### Answer

```text
15
10
5
```

#### Trace table

| **Operation**            | **number** | **a** | **b** |
|--------------------------|------------|-------|-------|
| Initial declaration      | 5          | --    | --    |
| Parameter initialization | 5          | 5     | 5     |
| a += 10                  | 5          | 15    | 5     |
| b \*= 2                  | 5          | 15    | 10    |
| After invocation         | 5          | --    | --    |

Both parameters receive the value 5, but they remain independent bindings.

### Example 5: Repeated invocations with unchanged arguments

#### Question

Predict the output.

```javascript
function withdraw(balance, amount) {
  balance -= amount;

  console.log(balance);
}

let accountBalance = 5000;

withdraw(accountBalance, 1000);
withdraw(accountBalance, 1000);
withdraw(accountBalance, 1000);

console.log(accountBalance);
```

#### Answer

```text
4000
4000
4000
5000
```

Not:

```text
4000
3000
2000
2000
```

#### Trace table

| **Invocation** | **External balance** | **Parameter balance initially** | **Parameter balance afterward** |
|----------------|----------------------|---------------------------------|---------------------------------|
| 1              | 5000                 | 5000                            | 4000                            |
| 2              | 5000                 | 5000                            | 4000                            |
| 3              | 5000                 | 5000                            | 4000                            |

Every invocation receives the unchanged external value.

### Example 6: Parameter reassignment versus external variable modification

#### Question

Compare these two programs.

Program A:

```javascript
let score = 50;

function increase(value) {
  value += 10;
}

increase(score);

console.log(score);
```

Program B:

```javascript
let score = 50;

function increase() {
  score += 10;
}

increase();

console.log(score);
```

#### Answer

Program A:

```text
50
```

Program B:

```text
60
```

#### Explanation

Program A modifies a parameter binding.

Program B directly accesses and modifies an external variable.

| **Behavior**               | **Program A** | **Program B** |
|----------------------------|---------------|---------------|
| Receives an argument       | Yes           | No            |
| Modifies a parameter       | Yes           | No            |
| Modifies external variable | No            | Yes           |
| Final external score       | 50            | 60            |

Program B depends on an external variable, making the operation less independent.

We will study this dependency in greater depth when learning scope, side effects and function design.

## Advanced example

### Example 7: Simulating a transaction without modifying the original balance

#### Problem statement

A banking application wants to preview a series of withdrawals without actually changing the customer's stored account balance.

Each preview should receive:

- Current account balance.

- Withdrawal amount.

- Maximum number of withdrawals.

Stop when the available balance cannot cover another withdrawal.

Display the number of successful withdrawals, total withdrawn and simulated remaining balance.

#### Test case

```text
Original balance: 5000
Withdrawal amount: 1200
Maximum withdrawals: 6
```

#### Expected result

```text
Successful withdrawals: 4
Total withdrawn: 4800
Simulated balance: 200
Original account balance: 5000
```

#### Solution

```javascript
function previewWithdrawals(balance, amount, limit) {
  let count = 0;
  let totalWithdrawn = 0;

  for (let i = 1; i <= limit; i++) {
    if (balance < amount) {
      break;
    }

    balance -= amount;
    totalWithdrawn += amount;
    count++;
  }

  console.log("Successful withdrawals: " + count);
  console.log("Total withdrawn: " + totalWithdrawn);
  console.log("Simulated balance: " + balance);
}

let accountBalance = 5000;

previewWithdrawals(accountBalance, 1200, 6);

console.log("Original account balance: " + accountBalance);
```

#### Detailed expression decomposition

```text
balance < amount
```

Checks whether the simulated balance is insufficient.

```javascript
break;
```

Terminates the loop before an unaffordable withdrawal occurs.

```javascript
balance -= amount;
```

Modifies the parameter binding.

The external account balance remains unchanged.

```javascript
totalWithdrawn += amount;
```

Accumulates successful withdrawals.

```javascript
count++;
```

Counts completed withdrawal operations.

#### Trace table

| **Iteration** | **Starting simulated balance** | **Withdrawal** | **Ending balance** | **Total withdrawn** | **Count** |
|---------------|--------------------------------|----------------|--------------------|---------------------|-----------|
| 1             | 5000                           | 1200           | 3800               | 1200                | 1         |
| 2             | 3800                           | 1200           | 2600               | 2400                | 2         |
| 3             | 2600                           | 1200           | 1400               | 3600                | 3         |
| 4             | 1400                           | 1200           | 200                | 4800                | 4         |
| 5             | 200                            | --             | 200                | 4800                | 4         |

The external variable remains 5000 throughout the entire simulation.

This demonstrates a practical benefit of primitive value passing: a function can perform calculations on a supplied value without automatically modifying the caller's variable.

# 9. Function Design and Problem-Solving

Knowing function syntax is not sufficient. You must also know how to derive a function from a problem statement.

## 9.1 General problem-solving framework

1.  **Understand the problem**

> Determine what operation is required.

2.  **Identify inputs**

> Determine which information must be supplied.

3.  **Identify fixed rules**

> Separate business rules from changing information.

4.  **Determine the expected output**

> Establish what the operation should produce.

5.  **Select programming patterns**

> Identify calculations, conditions, counting, accumulation, searching or other relevant patterns.

6.  **Determine variable responsibilities**

> Identify which values represent inputs, state, counters and intermediate calculations.

7.  **Develop the implementation**

> Translate the reasoning into JavaScript.

8.  **Trace and test**

> Verify normal cases, boundary cases and exceptional cases.

## 9.2 Worked example: Designing a transport fare calculator

### Problem statement

A transport company charges KSh 100 for the first five kilometres and KSh 25 for every additional kilometre.

Passengers travelling during peak hours pay an additional 20% of the calculated fare.

Develop a reusable operation that calculates the total fare.

### Step 1: Identify inputs

The information that changes between journeys is:

```text
Distance
Whether the journey occurs during peak hours
```

Therefore:

```javascript
function calculateFare(distance, peakHours) {
}
```

### Step 2: Identify fixed rules

```text
Base fare = 100
Included distance = 5
Additional kilometre rate = 25
Peak surcharge rate = 20%
```

These values do not need to become parameters under the current requirements.

### Step 3: Identify processing

If the journey exceeds five kilometres, calculate the additional distance.

Then determine whether a peak-hour surcharge applies.

### Step 4: Develop the base calculation

```javascript
let fare = 100;

if (distance > 5) {
  let additionalDistance = distance - 5;

  fare += additionalDistance * 25;
}
```

The base fare is initialized before the condition because every valid journey costs at least KSh 100.

### Step 5: Apply the surcharge

```javascript
if (peakHours) {
  fare += fare * 0.2;
}
```

The surcharge is calculated after the distance charge because it applies to the complete calculated fare.

### Complete solution

```javascript
function calculateFare(distance, peakHours) {
  let fare = 100;

  if (distance > 5) {
    let additionalDistance = distance - 5;

    fare += additionalDistance * 25;
  }

  if (peakHours) {
    fare += fare * 0.2;
  }

  console.log(fare);
}

calculateFare(3, false);
calculateFare(5, true);
calculateFare(10, false);
calculateFare(10, true);
```

### Trace table

| **Distance** | **Peak hours** | **Base fare** | **Additional charge** | **Surcharge** | **Final fare** |
|--------------|----------------|---------------|-----------------------|---------------|----------------|
| 3            | false          | 100           | 0                     | 0             | 100            |
| 5            | true           | 100           | 0                     | 20            | 120            |
| 10           | false          | 100           | 125                   | 0             | 225            |
| 10           | true           | 100           | 125                   | 45            | 270            |

## 9.3 When should a value become a parameter?

Consider the following questions.

| **Question**                                    | **Likely decision**       |
|-------------------------------------------------|---------------------------|
| Does the value change between invocations?      | Parameter                 |
| Does the caller need to control the value?      | Parameter                 |
| Is the value an optional input?                 | Default parameter         |
| Is the value a fixed business rule?             | Local fixed value         |
| Is the value calculated from other inputs?      | Local processing variable |
| Does the value track progress during execution? | Local state variable      |

These are design guidelines rather than strict language rules.

## 9.4 Recognizing unnecessary parameters

Consider:

```javascript
function calculateTotal(price, quantity, total) {
  total = price * quantity;

  console.log(total);
}

calculateTotal(500, 3, 0);
```

The third parameter is unnecessary.

The caller does not need to supply total because the function calculates it internally.

Better:

```javascript
function calculateTotal(price, quantity) {
  let total = price * quantity;

  console.log(total);
}

calculateTotal(500, 3);
```

Parameters should represent information the function needs from its caller.

Local variables should represent information the function creates or calculates during processing.

# 10. Common Errors and Debugging

## Error 1: Forgetting to invoke the function

```javascript
function greet() {
  console.log("Hello");
}
```

Correction:

```javascript
greet();
```

## Error 2: Omitting invocation parentheses

```javascript
greet;
```

Correction:

```javascript
greet();
```

## Error 3: Incorrect parameter order

```javascript
function calculateBalance(balance, withdrawal) {
  console.log(balance - withdrawal);
}

calculateBalance(1000, 5000);
```

If the intended balance is 5000, correct the argument order.

```javascript
calculateBalance(5000, 1000);
```

## Error 4: Redeclaring a parameter

```javascript
function calculate(number) {
  let number = 10;

  console.log(number);
}
```

This produces a syntax error.

A parameter is already a declared binding.

If reassignment is intended:

```javascript
function calculate(number) {
  number = 10;

  console.log(number);
}
```

However, overwriting an input immediately may indicate that the parameter is unnecessary.

## Error 5: Hardcoding a parameterized value

```javascript
function calculateTotal(price, quantity) {
  let total = 500 * quantity;

  console.log(total);
}
```

The parameter price is ignored.

Correction:

```javascript
let total = price * quantity;
```

## Error 6: Initializing an accumulator inside a loop

Incorrect:

```javascript
function calculateSavings(amount, months) {
  for (let month = 1; month <= months; month++) {
    let total = 0;

    total += amount;

    console.log(total);
  }
}
```

The accumulator is recreated during every iteration.

Correct:

```javascript
function calculateSavings(amount, months) {
  let total = 0;

  for (let month = 1; month <= months; month++) {
    total += amount;
  }

  console.log(total);
}
```

## Error 7: Confusing default parameters with falsy values

```javascript
function calculateTotal(price, quantity = 1) {
  console.log(price * quantity);
}

calculateTotal(500, 0);
```

Output:

```text
0
```

Zero does not activate the default.

## Error 8: Expecting parameter reassignment to update external variables

```javascript
function increase(value) {
  value++;
}

let number = 10;

increase(number);

console.log(number);
```

Output:

```text
10
```

The parameter and external variable are separate bindings.

## Error 9: Confusing function termination with loop termination

```javascript
function displayNumbers() {
  for (let i = 1; i <= 5; i++) {
    if (i === 3) {
      break;
    }

    console.log(i);
  }

  console.log("Completed");
}

displayNumbers();
```

Output:

```text
1
2
Completed
```

break terminates the loop, not the entire function.

We will learn how to terminate function execution using return in the next unit.

# 11. Independent Exercises and Solutions

Attempt each question independently before revealing its solution.

The exercises deliberately include different question types and difficulty levels.

## Beginner exercises

### Exercise 1: Execution order

Predict the output.

```javascript
function display() {
  console.log("B");
  console.log("C");
}

console.log("A");

display();

console.log("D");

display();
```

Show solution

### Exercise 2: Fuel cost calculator

A vehicle consumes a specified number of litres of fuel.

Develop a reusable function that calculates the fuel cost using the quantity consumed and price per litre.

| **Litres** | **Price per litre** | **Expected output** |
|------------|---------------------|---------------------|
| 20         | 180                 | 3600                |
| 35         | 190                 | 6650                |
| 0          | 180                 | 0                   |

Show solution

### Exercise 3: Refactoring hardcoded logic

The following function calculates the area of a fixed rectangle.

```javascript
function calculateArea() {
  let length = 10;
  let width = 5;

  console.log(length * width);
}
```

Modify it to support rectangles of different dimensions.

Test using dimensions 10 by 5, 20 by 8 and 7 by 7.

Show solution

## Intermediate exercises

### Exercise 4: Electricity tariff calculation

An electricity provider uses the following simplified tariff:

| **Consumption** | **Rate**        |
|-----------------|-----------------|
| First 50 units  | KSh 10 per unit |
| Next 50 units   | KSh 15 per unit |
| Remaining units | KSh 20 per unit |

A fixed service charge of KSh 100 applies.

Create a reusable function that calculates the total bill.

Test with 30, 75 and 120 units.

Expected results: 400, 975 and 1750.

Show solution

### Exercise 5: Counting and accumulating qualifying numbers

Develop a function that receives a starting number, ending number and divisor.

Display both the number of qualifying values and their sum.

A value qualifies if it is divisible by the supplied divisor.

| **Start** | **End** | **Divisor** | **Expected count** | **Expected sum** |
|-----------|---------|-------------|--------------------|------------------|
| 1         | 10      | 2           | 5                  | 30               |
| 1         | 15      | 3           | 5                  | 45               |
| 1         | 5       | 10          | 0                  | 0                |

Show solution

### Exercise 6: Debugging a savings function

The following program should calculate the total savings over several months.

```javascript
function calculateSavings(amount, months) {
  let total = 0;

  for (let month = 1; month < months; month++) {
    total = amount;
  }

  console.log(total);
}

calculateSavings(500, 4);
```

The expected output is 2000, but the program displays 500.

Identify and correct both logical errors.

Show solution

### Exercise 7: Default argument behavior

Predict the output.

```javascript
function calculate(a, b = 10, c = a + b) {
  console.log(a + b + c);
}

calculate(5);
calculate(5, 0);
calculate(5, undefined, 20);
calculate(5, 2, 3);
```

Show solution

## Advanced exercises

### Exercise 8: Production target analysis

A factory begins producing a specified number of units on the first day.

Daily production increases by a fixed amount every subsequent day.

Develop a function that determines:

- Total production over the specified period.

- The first day cumulative production reaches the target.

- Whether the target was achieved.

The simulation must continue for the entire period even after the target is achieved.

#### Test cases

| **Initial production** | **Daily increase** | **Days** | **Target** |
|------------------------|--------------------|----------|------------|
| 100                    | 20                 | 5        | 350        |
| 50                     | 10                 | 4        | 500        |

Expected results:

| **Total production** | **Target day** | **Achieved** |
|----------------------|----------------|--------------|
| 700                  | 3              | Yes          |
| 260                  | Not reached    | No           |

Show solution

### Exercise 9: Loan repayment simulation

A borrower specifies a loan amount, monthly repayment and maximum repayment period.

If the remaining balance is smaller than the monthly repayment, pay only the remaining balance.

Stop when the loan is fully repaid or the maximum repayment period ends.

Display the total paid, remaining balance and number of payments.

Assume no interest or additional charges.

#### Test cases

| **Loan** | **Monthly repayment** | **Months** |
|----------|-----------------------|------------|
| 10000    | 3000                  | 6          |
| 10000    | 2000                  | 3          |
| 6000     | 2000                  | 3          |

Show solution

### Exercise 10: Integrated challenge â€” Warehouse replenishment

A warehouse begins with a specified quantity of stock.

Each day, a fixed quantity is sold.

If available stock is insufficient, sell only the available stock.

At the end of each day, if the remaining stock is below the reorder threshold, replenish the stock by a specified quantity.

Develop a function that simulates the operation for a specified number of days.

Display:

- Total units sold.

- Total units replenished.

- Number of replenishments.

- Final stock.

#### Test case

```text
Initial stock: 50
Daily demand: 20
Reorder threshold: 15
Replenishment quantity: 40
Operating days: 5
```

#### Expected result

```text
Total sold: 100
Total replenished: 80
Replenishments: 2
Final stock: 30
```

Show solution

# 12. Summary and Mastery Assessment

## 12.1 Essential syntax

```javascript
function functionName(parameter1, parameter2 = defaultValue) {
  // Local variables
  // Calculations
  // Conditional statements
  // Loops
  // Operations
}

functionName(argument1, argument2);
```

## 12.2 Essential principles

| **Concept**             | **Key understanding**                                          |
|-------------------------|----------------------------------------------------------------|
| Function                | Callable unit of program logic                                 |
| Declaration             | Defines the function                                           |
| Invocation              | Executes the function                                          |
| Function body           | Contains executable instructions                               |
| Parameter               | Receives input                                                 |
| Argument                | Supplies input                                                 |
| Argument evaluation     | Occurs before body execution                                   |
| Argument matching       | Based on position                                              |
| Missing argument        | Produces undefined unless a default applies                    |
| Default parameter       | Fallback for undefined                                         |
| Primitive value passing | Parameter reassignment does not reassign the caller's variable |
| Local initialization    | Occurs independently during each invocation                    |
| Parameter selection     | Based on required changing inputs                              |
| Local variables         | Represent intermediate calculations and processing state       |

## 12.3 Function mastery checklist

## Unit 01 mastery

0 of 20

Declare and invoke functions independently.

Trace execution before, during and after invocation.

Recognize repeated logic that should become a function.

Organize separate operations into functions.

Identify required parameters from problem statements.

Distinguish parameters from arguments.

Distinguish changing inputs from fixed business rules.

Use parameters in calculations and conditions.

Use parameters to control loop boundaries.

Use parameters to control selection conditions.

Combine functions with previously learned loop patterns.

Understand argument evaluation order.

Understand missing and extra arguments.

Use default parameters correctly.

Use default expressions involving earlier parameters.

Understand primitive value passing.

Recognize unnecessary parameters.

Debug function-based programs.

Refactor hardcoded programs into reusable functions.

Solve unfamiliar integrated programming problems.

## 12.4 Learning progress

## Module 2: JavaScript Functions

Unit 1 of 8

01\. Function fundamentals, parameters and arguments

Covered

02\. Return values

03\. Scope and variable lifetime

04\. Function interaction and execution

05\. Function expressions and arrow functions

06\. Higher-order functions and callbacks

07\. Closures

08\. Function-based problem-solving, testing and debugging

## Teaching approach applied

This regenerated unit contains 40 worked examples, in addition to introductory demonstrations, and 10 independent exercises. The number of examples varies according to the importance, complexity and practical applications of each concept.

The examples cover code construction, output prediction, debugging, refactoring, expression evaluation, boundary behavior, pattern recognition and integrated problem-solving.

I deliberately kept the numerical simulations focused on valid inputs unless input validation was the learning objective. Comprehensive validation, detailed scope behavior and returning reusable results will be covered progressively rather than introducing future concepts prematurely.

**Previous:** JavaScript Loops

**Current:** Unit 01 â€” Function Fundamentals, Parameters and Arguments

**Next:** Unit 02 â€” Return Values

The next unit will follow the same adaptive teaching methodology, with multiple diverse examples at beginner, intermediate and advanced levels wherever necessary.
