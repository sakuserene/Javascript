# Module 2: JavaScript Functions

# Unit 02: Return Values

## Learning objectives

By the end of this unit, you should be able to:

- Understand the purpose and behavior of return.

- Distinguish displaying values from returning values.

- Receive, store and reuse returned values.

- Use function results in expressions, conditions and loops.

- Understand implicit and explicit return values.

- Understand how return terminates function execution.

- Implement conditional returns, early returns and guard clauses.

- Recognize and correct return-related errors.

- Design functions that produce reusable results.

- Solve unfamiliar problems by combining functions with previously learned programming patterns.

## Table of Contents

1. [Introduction to Return Values](#1-introduction-to-return-values)
2. [Returning Values and Expressions](#2-returning-values-and-expressions)
3. [Receiving and Storing Returned Values](#3-receiving-and-storing-returned-values)
4. [Using Returned Values](#4-using-returned-values)
5. [Return versus console.log()](#5-return-versus-consolelog)
6. [Function Termination and Return Behavior](#6-function-termination-and-return-behavior)
7. [Conditional Returns](#7-conditional-returns)
8. [Early Returns and Guard Clauses](#8-early-returns-and-guard-clauses)
9. [Returning Values from Loops](#9-returning-values-from-loops)
10. [Function Design and Integrated Problem-Solving](#10-function-design-and-integrated-problem-solving)
11. [Common Errors and Debugging](#11-common-errors-and-debugging)
12. [Independent Exercises and Solutions](#12-independent-exercises-and-solutions)
13. [Summary and Mastery Assessment](#13-summary-and-mastery-assessment)

---

**Previous:** [Unit 01 - Function Fundamentals, Parameters and Arguments](./01-function-fundamentals.md)

**Current:** Unit 02 - Return Values

**Next:** [Unit 03 - Scope and Variable Lifetime](./03-scope-and-variable-lifetime.md)

---
Each concept will have an adaptive number of beginner, intermediate and advanced examples, with detailed explanations, expression decomposition, design reasoning and execution traces.

# 1. Introduction to Return Values

## 1.1 Understanding return values

In the previous unit, we learned how to supply information to functions through parameters and arguments.

Consider:

function calculateTotal(price, quantity) {

let total = price \* quantity;

console.log(total);

}

calculateTotal(500, 3);

Output:

1500

The function successfully calculates and displays the total.

However, suppose we want to use that calculated total to:

- Calculate tax.

- Determine discount eligibility.

- Calculate the customer's remaining balance.

- Calculate delivery charges.

- Perform further calculations.

Displaying the result is not sufficient.

We need the function to make its calculated result available to the code that invoked it.

This is the purpose of return.

function calculateTotal(price, quantity) {

let total = price \* quantity;

return total;

}

let purchaseTotal = calculateTotal(500, 3);

console.log(purchaseTotal);

Output:

1500

The function now produces a result that other parts of the program can use.

## 1.2 The two responsibilities of return

The return statement performs two important operations:

1.  Terminates the current function invocation.

2.  Supplies a value to the caller.

Syntax:

return expression;

The expression is evaluated, and its resulting value is returned.

## 1.3 Understanding the caller

The caller is the code that invokes a function.

let result = calculateTotal(500, 3);

The function invocation:

calculateTotal(500, 3)

produces the returned value.

Conceptually, the assignment becomes:

let result = 1500;

This is why function invocations can be used as expressions.

# 2. Returning Values and Expressions

A function can return primitive values, variable values and the results of expressions.

We will focus on primitive values in this unit. Returning arrays, objects and functions will be covered in their appropriate topics.

## Beginner examples

### Example 1: Returning a fixed numerical value

#### Problem statement

A delivery application uses a standard delivery charge of KSh 150.

Create a function that makes this charge available to other parts of the application.

#### Solution

function getDeliveryCharge() {

return 150;

}

let charge = getDeliveryCharge();

console.log(charge);

#### Output

150

#### Detailed code explanation

return 150;

Terminates the function and supplies the numerical value 150.

let charge = getDeliveryCharge();

The function executes before the assignment is completed.

The returned value initializes charge.

#### Execution trace

| **Step** | **Operation**     | **Result**          |
|----------|-------------------|---------------------|
| 1        | Declare function  | Function available  |
| 2        | Invoke function   | Enter function body |
| 3        | return 150        | Return 150          |
| 4        | Initialize charge | 150                 |
| 5        | Display charge    | 150                 |

### Example 2: Returning a string

#### Problem statement

An application needs to retrieve its name whenever another part of the program requires it.

Create a function that returns the application name.

#### Solution

function getApplicationName() {

return "Smart Banking";

}

let applicationName = getApplicationName();

console.log("Welcome to " + applicationName);

#### Output

Welcome to Smart Banking

#### Expression decomposition

"Welcome to " + applicationName

Substituting the returned value:

"Welcome to " + "Smart Banking"

The two strings are concatenated.

The function supplies information without deciding how that information should be displayed.

### Example 3: Returning a variable

#### Problem statement

A supermarket calculates the total cost of a purchase.

The calculated total must be available for further processing.

#### Test cases

| **Price** | **Quantity** | **Expected result** |
|-----------|--------------|---------------------|
| 500       | 3            | 1500                |
| 800       | 4            | 3200                |
| 1200      | 0            | 0                   |

#### Solution

function calculateTotal(price, quantity) {

let total = price \* quantity;

return total;

}

let firstPurchase = calculateTotal(500, 3);

let secondPurchase = calculateTotal(800, 4);

let thirdPurchase = calculateTotal(1200, 0);

console.log(firstPurchase);

console.log(secondPurchase);

console.log(thirdPurchase);

#### Output

1500

3200

0

#### Detailed code explanation

let total = price \* quantity;

Calculates and stores the result inside the function.

return total;

Reads the value stored in total and supplies that value to the caller.

It does not make the local variable itself available outside the function.

#### Trace table

| **Invocation** | **price** | **quantity** | **total** | **Returned value** |
|----------------|-----------|--------------|-----------|--------------------|
| 1              | 500       | 3            | 1500      | 1500               |
| 2              | 800       | 4            | 3200      | 3200               |
| 3              | 1200      | 0            | 0         | 0                  |

### Example 4: Returning an expression directly

#### Problem statement

A fuel station calculates the cost of fuel using the quantity purchased and price per litre.

Develop a function that returns the calculated cost without declaring an unnecessary intermediate variable.

#### Solution

function calculateFuelCost(litres, price) {

return litres \* price;

}

let cost = calculateFuelCost(20, 180);

console.log(cost);

#### Output

3600

#### Expression decomposition

return litres \* price;

JavaScript first evaluates:

20 \* 180

Which produces:

3600

The return statement then supplies that value to the caller.

#### Comparing implementations

Implementation A:

function calculateFuelCost(litres, price) {

let total = litres \* price;

return total;

}

Implementation B:

function calculateFuelCost(litres, price) {

return litres \* price;

}

Both produce the same result.

| **Implementation**    | **Advantage**                                              |
|-----------------------|------------------------------------------------------------|
| Intermediate variable | Useful for inspection, debugging and additional processing |
| Direct expression     | Concise for straightforward calculations                   |

Neither approach is universally better. Choose according to readability and processing requirements.

## Intermediate examples

### Example 5: Returning a boolean expression

#### Problem statement

A banking application needs to determine whether a customer's balance is sufficient to cover a withdrawal.

The operation should produce true when the withdrawal is affordable and false otherwise.

#### Test cases

| **Balance** | **Withdrawal** | **Expected result** |
|-------------|----------------|---------------------|
| 5000        | 3000           | true                |
| 5000        | 5000           | true                |
| 5000        | 6000           | false               |

#### Solution

function canWithdraw(balance, amount) {

return balance \>= amount;

}

console.log(canWithdraw(5000, 3000));

console.log(canWithdraw(5000, 5000));

console.log(canWithdraw(5000, 6000));

#### Output

true

true

false

#### Expression decomposition

return balance \>= amount;

The comparison is evaluated before its result is returned.

For the first invocation:

5000 \>= 3000

Produces:

true

#### Trace table

| **balance** | **amount** | **Evaluated expression** | **Returned value** |
|-------------|------------|--------------------------|--------------------|
| 5000        | 3000       | 5000 \>= 3000            | true               |
| 5000        | 5000       | 5000 \>= 5000            | true               |
| 5000        | 6000       | 5000 \>= 6000            | false              |

#### Alternative implementation

function canWithdraw(balance, amount) {

if (balance \>= amount) {

return true;

} else {

return false;

}

}

This is valid but unnecessarily verbose because the comparison already produces a boolean.

Functions that determine whether a condition is satisfied are commonly called **predicate functions**.

Examples include:

isEligible()

isEven()

isValid()

canWithdraw()

hasDiscount()

### Example 6: Returning a compound logical expression

#### Problem statement

A company offers a promotional discount to customers who satisfy all the following requirements:

- Their purchase is at least KSh 5000.

- They are registered members.

- They have at least 100 loyalty points.

Develop a function that determines discount eligibility.

#### Test cases

| **Purchase** | **Member** | **Points** | **Expected** |
|--------------|------------|------------|--------------|
| 6000         | true       | 150        | true         |
| 4000         | true       | 150        | false        |
| 6000         | false      | 150        | false        |
| 6000         | true       | 80         | false        |
| 5000         | true       | 100        | true         |

#### Solution

function isDiscountEligible(amount, member, points) {

return amount \>= 5000 &&

member === true &&

points \>= 100;

}

Example invocation:

let eligible = isDiscountEligible(6000, true, 150);

console.log(eligible);

#### Output

true

#### Expression decomposition

amount \>= 5000

Checks the purchase requirement.

member === true

Checks membership.

points \>= 100

Checks the loyalty requirement.

The && operators require all three conditions to be satisfied.

#### Trace table

| **Amount** | **Member** | **Points** | **Amount check** | **Member check** | **Points check** | **Return** |
|------------|------------|------------|------------------|------------------|------------------|------------|
| 6000       | true       | 150        | true             | true             | true             | true       |
| 4000       | true       | 150        | false            | --               | --               | false      |
| 6000       | false      | 150        | true             | false            | --               | false      |
| 6000       | true       | 80         | true             | true             | false            | false      |
| 5000       | true       | 100        | true             | true             | true             | true       |

The dashes indicate expressions skipped because of short-circuit evaluation.

### Example 7: Returning a calculated value after multiple operations

#### Problem statement

An online store calculates a customer's final purchase amount using the following rules:

- Calculate the subtotal from price and quantity.

- Apply a specified percentage discount.

- Add a specified delivery charge.

Develop a function that returns the final payable amount.

#### Test cases

| **Price** | **Quantity** | **Discount** | **Delivery** | **Expected** |
|-----------|--------------|--------------|--------------|--------------|
| 1000      | 3            | 10%          | 200          | 2900         |
| 500       | 4            | 0%           | 150          | 2150         |
| 2000      | 2            | 25%          | 0            | 3000         |

#### Problem analysis

Changing inputs:

price

quantity

discountRate

delivery

Processing:

Calculate subtotal

Calculate discount

Subtract discount

Add delivery

Return final amount

#### Solution

function calculatePayable(price, quantity, discountRate, delivery) {

let subtotal = price \* quantity;

let discount = subtotal \* discountRate / 100;

let discountedTotal = subtotal - discount;

let finalTotal = discountedTotal + delivery;

return finalTotal;

}

let payable = calculatePayable(1000, 3, 10, 200);

console.log(payable);

#### Output

2900

#### Detailed expression decomposition

let subtotal = price \* quantity;

Calculates the purchase cost before adjustments.

1000 Ã— 3 = 3000

let discount = subtotal \* discountRate / 100;

Converts the percentage into its monetary equivalent.

3000 Ã— 10 / 100 = 300

let discountedTotal = subtotal - discount;

Subtracts the discount.

3000 - 300 = 2700

let finalTotal = discountedTotal + delivery;

Adds the delivery charge after applying the discount.

2700 + 200 = 2900

return finalTotal;

Supplies the completed calculation to the caller.

#### Trace table

| **Price** | **Quantity** | **Subtotal** | **Discount** | **Discounted total** | **Delivery** | **Return** |
|-----------|--------------|--------------|--------------|----------------------|--------------|------------|
| 1000      | 3            | 3000         | 300          | 2700                 | 200          | 2900       |
| 500       | 4            | 2000         | 0            | 2000                 | 150          | 2150       |
| 2000      | 2            | 4000         | 1000         | 3000                 | 0            | 3000       |

## Advanced examples

### Example 8: Returning an accumulated result

#### Problem statement

A savings platform allows customers to increase their monthly contributions by a fixed amount every month.

Develop a function that returns the total accumulated contributions over a specified period.

Unlike the previous unit, the calculated savings must be available for further processing outside the function.

#### Test cases

| **Initial** | **Increase** | **Months** | **Expected return** |
|-------------|--------------|------------|---------------------|
| 1000        | 200          | 4          | 5200                |
| 500         | 100          | 3          | 1800                |
| 2000        | 0            | 5          | 10000               |
| 1000        | 200          | 0          | 0                   |

#### Solution

function calculateSavings(initial, increase, months) {

let contribution = initial;

let total = 0;

for (let month = 1; month \<= months; month++) {

total += contribution;

contribution += increase;

}

return total;

}

let savings = calculateSavings(1000, 200, 4);

console.log(savings);

#### Output

5200

#### Detailed code explanation

let contribution = initial;

Tracks the contribution for the current month.

let total = 0;

Creates an accumulator that persists throughout the loop.

total += contribution;

Adds the current month's contribution.

contribution += increase;

Prepares the contribution for the following month.

return total;

Returns the completed accumulation after the loop finishes.

#### Why is return outside the loop?

The function must process every month before supplying the final result.

Placing return total inside the loop would terminate the function during the first iteration.

#### Trace table

| **Month** | **Contribution** | **Previous total** | **Updated total** | **Next contribution** |
|-----------|------------------|--------------------|-------------------|-----------------------|
| 1         | 1000             | 0                  | 1000              | 1200                  |
| 2         | 1200             | 1000               | 2200              | 1400                  |
| 3         | 1400             | 2200               | 3600              | 1600                  |
| 4         | 1600             | 3600               | 5200              | 1800                  |
| Exit      | --               | --                 | 5200              | --                    |

<img src="return-values-assets/media/image1.png" style="width:3.50278in;height:4.50278in" alt="Chart" />

â–  Monthly contribution

â–  Accumulated savings

#### Further application

Because the result is returned, we can now write:

let savings = calculateSavings(1000, 200, 4);

let target = 10000;

let remaining = target - savings;

console.log(remaining);

Output:

4800

This demonstrates the difference between merely performing an operation and producing a reusable result.

# 3. Receiving and Storing Returned Values

## 3.1 Function invocations as expressions

A function invocation that returns a value can participate in an expression.

Consider:

function double(number) {

return number \* 2;

}

let result = double(5);

The invocation:

double(5)

evaluates to 10.

Therefore:

let result = double(5);

behaves like:

let result = 10;

## Beginner examples

### Example 1: Storing results from independent invocations

#### Problem statement

A company needs to calculate and store the salaries of three employees.

Each employee has a different number of working hours and hourly rate.

#### Solution

function calculateSalary(hours, rate) {

return hours \* rate;

}

let salary1 = calculateSalary(40, 500);

let salary2 = calculateSalary(35, 600);

let salary3 = calculateSalary(30, 450);

console.log(salary1);

console.log(salary2);

console.log(salary3);

#### Output

20000

21000

13500

#### Trace table

| **Invocation** | **hours** | **rate** | **Returned value** | **Receiving variable** |
|----------------|-----------|----------|--------------------|------------------------|
| 1              | 40        | 500      | 20000              | salary1                |
| 2              | 35        | 600      | 21000              | salary2                |
| 3              | 30        | 450      | 13500              | salary3                |

Each invocation produces its own result.

### Example 2: Reassigning an existing variable

#### Problem statement

A customer has an account balance of KSh 5000.

Create a function that calculates the balance after a withdrawal. Use its returned value to update the customer's account balance.

#### Solution

function withdraw(balance, amount) {

return balance - amount;

}

let accountBalance = 5000;

accountBalance = withdraw(accountBalance, 1500);

console.log(accountBalance);

#### Output

3500

#### Detailed expression decomposition

accountBalance = withdraw(accountBalance, 1500);

Execution occurs in the following order:

1.  Read the current account balance: 5000.

2.  Invoke the function with 5000 and 1500.

3.  Calculate 5000 - 1500.

4.  Return 3500.

5.  Assign 3500 to accountBalance.

#### Connection to primitive value passing

In Unit 01, we learned that changing a parameter does not automatically change the original variable.

Returning a result and assigning it explicitly solves this problem.

Compare:

withdraw(accountBalance, 1500);

With:

accountBalance = withdraw(accountBalance, 1500);

Only the second statement updates accountBalance.

This simplified example assumes that the withdrawal is valid. Validation will be introduced later in this unit.

### Example 3: Ignoring a returned value

#### Question

Predict the output.

function increase(number) {

return number + 10;

}

let score = 50;

increase(score);

console.log(score);

#### Answer

50

#### Explanation

The function returns 60, but the caller does not store or otherwise use it.

Returning a value does not automatically display it or assign it to the original variable.

#### Correct implementation

score = increase(score);

console.log(score);

Output:

60

## Intermediate examples

### Example 4: Combining independently returned results

#### Problem statement

A business purchases three different products.

Calculate the total cost of each purchase using a reusable function, then calculate the combined purchase cost.

#### Purchase information

| **Product** | **Unit price** | **Quantity** |
|-------------|----------------|--------------|
| A           | 500            | 3            |
| B           | 800            | 4            |
| C           | 1200           | 2            |

#### Solution

function calculateTotal(price, quantity) {

return price \* quantity;

}

let totalA = calculateTotal(500, 3);

let totalB = calculateTotal(800, 4);

let totalC = calculateTotal(1200, 2);

let combinedTotal = totalA + totalB + totalC;

console.log(combinedTotal);

#### Output

7100

#### Trace table

| **Operation**  | **Result** |
|----------------|------------|
| Product A      | 1500       |
| Product B      | 3200       |
| Product C      | 2400       |
| Combined total | 7100       |

#### Alternative implementation

let combinedTotal =

calculateTotal(500, 3) +

calculateTotal(800, 4) +

calculateTotal(1200, 2);

Both implementations are valid.

The first makes individual results available for later use. The second is concise when only the combined result is required.

### Example 5: Updating state through repeated invocations

#### Problem statement

A customer begins with KSh 10000 in their account.

They make three withdrawals of KSh 1200, KSh 2500 and KSh 800.

Use a function that returns the updated balance after each transaction.

#### Solution

function withdraw(balance, amount) {

return balance - amount;

}

let balance = 10000;

balance = withdraw(balance, 1200);

balance = withdraw(balance, 2500);

balance = withdraw(balance, 800);

console.log(balance);

#### Output

5500

#### Trace table

| **Transaction** | **Previous balance** | **Withdrawal** | **Returned balance** | **Updated balance** |
|-----------------|----------------------|----------------|----------------------|---------------------|
| 1               | 10000                | 1200           | 8800                 | 8800                |
| 2               | 8800                 | 2500           | 6300                 | 6300                |
| 3               | 6300                 | 800            | 5500                 | 5500                |

#### Design reasoning

Each invocation receives the result of the previous transaction through the updated balance variable.

The function performs the calculation. The caller decides whether to apply the returned result.

# 4. Using Returned Values

Returned values can be used in arithmetic expressions, comparisons, logical expressions, conditional statements, loops and arguments to other functions.

## 4.1 Using returned values in arithmetic expressions

### Beginner example: Calculating tax-inclusive prices

#### Problem statement

A shop needs to calculate a product's tax and add it to the original price.

Create a function that returns the tax amount.

#### Solution

function calculateTax(price, rate) {

return price \* rate / 100;

}

let price = 5000;

let finalPrice = price + calculateTax(price, 16);

console.log(finalPrice);

#### Output

5800

#### Expression decomposition

price + calculateTax(price, 16)

First, the function invocation produces:

calculateTax(5000, 16)

Which returns:

800

The surrounding expression becomes:

5000 + 800

Result:

5800

## 4.2 Using returned values in comparisons

### Beginner example: Determining free delivery eligibility

#### Problem statement

A store provides free delivery when a customer's total purchase is at least KSh 3000.

Create a purchase calculation function and use its returned result to determine delivery eligibility.

#### Solution

function calculateTotal(price, quantity) {

return price \* quantity;

}

if (calculateTotal(800, 4) \>= 3000) {

console.log("Free delivery");

} else {

console.log("Delivery charge applies");

}

#### Output

Free delivery

#### Expression decomposition

calculateTotal(800, 4) \>= 3000

The function returns 3200.

The comparison becomes:

3200 \>= 3000

Which evaluates to true.

#### Trace table

| **Price** | **Quantity** | **Returned total** | **Condition** | **Output**     |
|-----------|--------------|--------------------|---------------|----------------|
| 800       | 4            | 3200               | true          | Free delivery  |
| 1000      | 3            | 3000               | true          | Free delivery  |
| 500       | 4            | 2000               | false         | Charge applies |

## 4.3 Using boolean results directly in conditions

### Intermediate example: Employee eligibility

#### Problem statement

Employees qualify for a training program if they have worked for at least two years and have a performance score of at least 80.

Develop a function that determines eligibility and use its result to select the appropriate message.

#### Solution

function isEligible(years, score) {

return years \>= 2 && score \>= 80;

}

let yearsWorked = 3;

let performanceScore = 85;

if (isEligible(yearsWorked, performanceScore)) {

console.log("Training approved");

} else {

console.log("Training not approved");

}

#### Output

Training approved

#### Detailed explanation

if (isEligible(yearsWorked, performanceScore))

The function returns a boolean.

Consequently, the conditional statement becomes:

if (true)

There is no need to write:

if (isEligible(yearsWorked, performanceScore) === true)

The additional comparison is redundant because the function already returns a boolean.

## 4.4 Using returned values as arguments

### Intermediate example: Calculating a discounted purchase

#### Problem statement

A supermarket calculates a purchase subtotal and then applies a percentage discount.

Create separate functions for these two operations and use the subtotal as the input to the discount calculation.

#### Solution

function calculateTotal(price, quantity) {

return price \* quantity;

}

function applyDiscount(amount, rate) {

return amount - amount \* rate / 100;

}

let finalPrice = applyDiscount(

calculateTotal(1000, 5),

10

);

console.log(finalPrice);

#### Output

4500

#### Detailed execution trace

| **Step** | **Operation**                    | **Result** |
|----------|----------------------------------|------------|
| 1        | Evaluate calculateTotal(1000, 5) | 5000       |
| 2        | Evaluate second argument         | 10         |
| 3        | Invoke applyDiscount(5000, 10)   | --         |
| 4        | Calculate discount               | 500        |
| 5        | Subtract discount                | 4500       |
| 6        | Return final result              | 4500       |
| 7        | Initialize finalPrice            | 4500       |

#### Alternative implementation

let subtotal = calculateTotal(1000, 5);

let finalPrice = applyDiscount(subtotal, 10);

This is easier to inspect when learning or debugging.

More detailed function interaction will be covered in Unit 04.

## 4.5 Using returned values in loops

### Intermediate example: Counting qualifying production days

#### Problem statement

A factory produces 100 units on the first day and increases daily production by 20 units every subsequent day.

Determine how many of the first seven days have production of at least 180 units.

Create a reusable function that determines whether daily production qualifies.

#### Solution

function meetsTarget(production, target) {

return production \>= target;

}

let production = 100;

let count = 0;

for (let day = 1; day \<= 7; day++) {

if (meetsTarget(production, 180)) {

count++;

}

production += 20;

}

console.log(count);

#### Output

3

#### Pattern recognition

This problem combines:

- Sequence generation.

- Boolean-returning functions.

- Conditional selection.

- Counting.

#### Trace table

| **Day** | **Production** | **Returned boolean** | **count** |
|---------|----------------|----------------------|-----------|
| 1       | 100            | false                | 0         |
| 2       | 120            | false                | 0         |
| 3       | 140            | false                | 0         |
| 4       | 160            | false                | 0         |
| 5       | 180            | true                 | 1         |
| 6       | 200            | true                 | 2         |
| 7       | 220            | true                 | 3         |

### Advanced example: Accumulating calculated transaction charges

#### Problem statement

A payment platform charges a transaction fee of 2% of the transaction amount, with a minimum fee of KSh 20.

A business makes five transactions. The first transaction is KSh 500, and every subsequent transaction increases by KSh 500.

Calculate the total transaction amount and total transaction fees.

#### Expected results

Total transactions: 7500

Total fees: 160

#### Problem analysis

We need two accumulators because the problem asks for two different totals.

The transaction fee calculation can be separated into a reusable function.

#### Solution

function calculateFee(amount) {

let fee = amount \* 0.02;

if (fee \< 20) {

fee = 20;

}

return fee;

}

let amount = 500;

let totalTransactions = 0;

let totalFees = 0;

for (let transaction = 1; transaction \<= 5; transaction++) {

totalTransactions += amount;

totalFees += calculateFee(amount);

amount += 500;

}

console.log("Total transactions: " + totalTransactions);

console.log("Total fees: " + totalFees);

#### Detailed expression decomposition

let fee = amount \* 0.02;

Calculates 2% of the transaction amount.

if (fee \< 20)

Determines whether the calculated fee is below the required minimum.

fee = 20;

Enforces the minimum charge.

totalFees += calculateFee(amount);

This expression combines function invocation and accumulation.

Equivalent to:

let fee = calculateFee(amount);

totalFees = totalFees + fee;

#### Trace table

| **Transaction** | **Amount** | **Calculated 2%** | **Returned fee** | **Total transactions** | **Total fees** |
|-----------------|------------|-------------------|------------------|------------------------|----------------|
| 1               | 500        | 10                | 20               | 500                    | 20             |
| 2               | 1000       | 20                | 20               | 1500                   | 40             |
| 3               | 1500       | 30                | 30               | 3000                   | 70             |
| 4               | 2000       | 40                | 40               | 5000                   | 110            |
| 5               | 2500       | 50                | 50               | 7500                   | 160            |

#### Design reasoning

The function handles the fee calculation.

The loop handles repeated transactions and accumulation.

Separating these responsibilities makes the fee calculation reusable in other parts of the application.

# 5. Return versus console.log()

## 5.1 Understanding the fundamental difference

This is one of the most important distinctions in JavaScript functions.

| **Behavior**                             | **return** | **console.log()** |
|------------------------------------------|------------|-------------------|
| Supplies a function result to the caller | Yes        | No                |
| Displays information in the console      | No         | Yes               |
| Terminates the current function          | Yes        | No                |
| Allows calculated results to be reused   | Yes        | Not by itself     |
| Can be used for debugging                | Sometimes  | Yes               |

## Beginner examples

### Example 1: Displaying versus returning

Program A:

function add(a, b) {

console.log(a + b);

}

let result = add(10, 5);

console.log(result);

Output:

15

undefined

Program B:

function add(a, b) {

return a + b;

}

let result = add(10, 5);

console.log(result);

Output:

15

#### Explanation

Program A displays 15 inside the function but does not explicitly return a value.

Consequently, the function invocation evaluates to undefined.

Program B returns 15, which initializes result.

**console.log()**

**return**

### Example 2: Returning without displaying

#### Question

What does this program display?

function calculateArea(length, width) {

return length \* width;

}

calculateArea(10, 5);

#### Answer

Nothing is explicitly displayed by the program.

The function returns 50, but the result is ignored.

To display it:

console.log(calculateArea(10, 5));

Output:

50

A browser developer console may independently echo the result of an expression entered directly into it. That is different from the function displaying the result.

### Example 3: Displaying and returning together

#### Question

Predict the output.

function calculateTotal(price, quantity) {

let total = price \* quantity;

console.log("Calculating purchase");

return total;

}

let result = calculateTotal(500, 3);

console.log(result);

#### Answer

Calculating purchase

1500

A function can display information and return a value.

However, these remain separate operations.

## Intermediate examples

### Example 4: Debugging a missing return value

#### Problem statement

A store calculates a purchase total and adds a delivery charge of KSh 200.

The following program produces an unexpected result.

function calculateTotal(price, quantity) {

console.log(price \* quantity);

}

let total = calculateTotal(500, 3);

let payable = total + 200;

console.log(payable);

#### Actual output

1500

NaN

#### Problem analysis

The function displays the purchase total but returns undefined.

Therefore:

let total = calculateTotal(500, 3);

becomes:

let total = undefined;

The next expression becomes:

undefined + 200

Which produces NaN.

#### Corrected solution

function calculateTotal(price, quantity) {

return price \* quantity;

}

let total = calculateTotal(500, 3);

let payable = total + 200;

console.log(payable);

#### Output

1700

### Example 5: Returning the result of console.log()

#### Question

Predict the output.

function calculateTotal(price, quantity) {

return console.log(price \* quantity);

}

let result = calculateTotal(500, 3);

console.log(result);

#### Answer

1500

undefined

#### Detailed explanation

return console.log(price \* quantity);

JavaScript evaluates the expression after return.

First:

price \* quantity

Produces 1500.

Then:

console.log(1500)

Displays 1500 and returns undefined.

Finally, the surrounding return statement returns that undefined value.

#### Correct implementation

return price \* quantity;

## Advanced example

### Example 6: Refactoring a display-based program into reusable logic

#### Problem statement

A payroll system currently calculates and displays salaries.

function calculateSalary(hours, rate) {

console.log(hours \* rate);

}

The company now needs to calculate:

- Individual employee salaries.

- Combined payroll.

- A 5% employer contribution based on combined payroll.

- Total employment cost.

Refactor the function and implement the additional requirements.

#### Solution

function calculateSalary(hours, rate) {

return hours \* rate;

}

let salary1 = calculateSalary(40, 500);

let salary2 = calculateSalary(35, 600);

let salary3 = calculateSalary(30, 450);

let payroll = salary1 + salary2 + salary3;

let contribution = payroll \* 0.05;

let employmentCost = payroll + contribution;

console.log("Combined payroll: " + payroll);

console.log("Employer contribution: " + contribution);

console.log("Employment cost: " + employmentCost);

#### Output

Combined payroll: 54500

Employer contribution: 2725

Employment cost: 57225

#### Trace table

| **Operation**         | **Result** |
|-----------------------|------------|
| Employee 1 salary     | 20000      |
| Employee 2 salary     | 21000      |
| Employee 3 salary     | 13500      |
| Combined payroll      | 54500      |
| Employer contribution | 2725       |
| Total employment cost | 57225      |

#### Design principle

Separate calculation from presentation whenever the calculated information needs to be reused.

# 6. Function Termination and Return Behavior

## 6.1 Return terminates function execution

When JavaScript executes a return statement, the current function invocation ends.

Instructions following that executed return statement do not execute.

### Beginner example 1: Unreachable instructions

#### Question

Predict the output.

function calculate() {

console.log("Started");

return 100;

console.log("Completed");

}

let result = calculate();

console.log(result);

#### Answer

Started

100

#### Trace table

| **Instruction**      | **Executed?** | **Effect**                 |
|----------------------|---------------|----------------------------|
| First console.log    | Yes           | Displays Started           |
| return 100           | Yes           | Returns 100 and terminates |
| Second console.log   | No            | Unreachable                |
| External console.log | Yes           | Displays 100               |

The statement after return 100 is unreachable in this function.

### Beginner example 2: Multiple consecutive return statements

#### Question

function getValue() {

return 10;

return 20;

return 30;

}

console.log(getValue());

#### Answer

10

The first return statement terminates the invocation.

A single invocation cannot continue executing subsequent return statements after returning.

## 6.2 Implicit return of undefined

When a normal function completes without executing an explicit return statement, its result is undefined.

### Example 3: Function without return

function displayMessage() {

console.log("Payment successful");

}

let result = displayMessage();

console.log(result);

Output:

Payment successful

undefined

The function performs an operation but does not explicitly supply a result.

## 6.3 Empty return statements

A return statement does not require an expression.

return;

An empty return terminates the current function and returns undefined.

### Example 4: Stopping an invalid operation

#### Problem statement

A function should display a payment confirmation only when the supplied amount is positive.

For invalid amounts, display an error and stop processing.

#### Solution

function processPayment(amount) {

if (amount \<= 0) {

console.log("Invalid amount");

return;

}

console.log("Processing payment");

console.log("Payment successful");

}

processPayment(-500);

#### Output

Invalid amount

#### Trace table

| **Instruction**    | **Behavior**        |
|--------------------|---------------------|
| amount \<= 0       | true                |
| Display error      | Executed            |
| return;            | Terminates function |
| Processing message | Not executed        |
| Success message    | Not executed        |

## 6.4 Return and automatic semicolon insertion

### Intermediate example: Unexpected undefined

#### Question

Why does this function return undefined instead of 1500?

function calculateTotal(price, quantity) {

return

price \* quantity;

}

console.log(calculateTotal(500, 3));

#### Answer

JavaScript treats the line break immediately after return as the end of the return statement through automatic semicolon insertion.

The code behaves like:

function calculateTotal(price, quantity) {

return;

price \* quantity;

}

#### Correct implementation

function calculateTotal(price, quantity) {

return price \* quantity;

}

For a multiline expression, begin the expression on the same line as return.

function calculateTotal(price, quantity) {

return (

price \* quantity

);

}

# 7. Conditional Returns

## 7.1 Understanding conditional returns

A function can contain multiple return statements.

Different execution paths can return different values.

function classify(number) {

if (number \> 0) {

return "Positive";

}

return "Non-positive";

}

Only the return statement reached during the current invocation executes.

## Beginner examples

### Example 1: Classifying numbers

#### Problem statement

Create a function that classifies a number as positive, negative or zero.

#### Solution

function classifyNumber(number) {

if (number \> 0) {

return "Positive";

} else if (number \< 0) {

return "Negative";

} else {

return "Zero";

}

}

console.log(classifyNumber(10));

console.log(classifyNumber(-5));

console.log(classifyNumber(0));

#### Output

Positive

Negative

Zero

#### Trace table

| **Number** | **Positive check** | **Negative check** | **Returned value** |
|------------|--------------------|--------------------|--------------------|
| 10         | true               | --                 | Positive           |
| -5         | false              | true               | Negative           |
| 0          | false              | false              | Zero               |

### Example 2: Determining shipping charges

#### Problem statement

A store charges KSh 200 for deliveries unless the purchase amount is at least KSh 5000.

Purchases of KSh 5000 or more receive free delivery.

Develop a function that returns the applicable delivery charge.

#### Solution

function calculateDelivery(amount) {

if (amount \>= 5000) {

return 0;

}

return 200;

}

#### Test cases

| **Invocation**          | **Returned value** |
|-------------------------|--------------------|
| calculateDelivery(3000) | 200                |
| calculateDelivery(4999) | 200                |
| calculateDelivery(5000) | 0                  |
| calculateDelivery(8000) | 0                  |

#### Why is else unnecessary?

If the condition is true:

return 0;

terminates the function.

The final return statement can only be reached when the condition is false.

## Intermediate examples

### Example 3: Returning discount rates

#### Problem statement

A supermarket uses the following discount policy:

| **Purchase amount** | **Discount** |
|---------------------|--------------|
| Below 1000          | 0%           |
| 1000â€“4999           | 5%           |
| 5000â€“9999           | 10%          |
| 10000 and above     | 15%          |

Create a function that returns the applicable discount rate.

#### Solution

function getDiscountRate(amount) {

if (amount \>= 10000) {

return 15;

}

if (amount \>= 5000) {

return 10;

}

if (amount \>= 1000) {

return 5;

}

return 0;

}

#### Detailed execution reasoning

For:

getDiscountRate(7500)

The first condition is false.

The second condition is true.

The function returns 10 immediately.

The remaining conditions are not evaluated.

#### Trace table

| **Amount** | **First check** | **Second check** | **Third check** | **Return** |
|------------|-----------------|------------------|-----------------|------------|
| 800        | false           | false            | false           | 0          |
| 1000       | false           | false            | true            | 5          |
| 4999       | false           | false            | true            | 5          |
| 5000       | false           | true             | --              | 10         |
| 9999       | false           | true             | --              | 10         |
| 10000      | true            | --               | --              | 15         |

#### Practical application

let amount = 7500;

let rate = getDiscountRate(amount);

let discount = amount \* rate / 100;

let payable = amount - discount;

console.log(payable);

Output:

6750

### Example 4: Returning different calculations

#### Problem statement

A company pays employees their normal hourly rate for up to 40 hours.

Additional hours are paid at 1.5 times the normal hourly rate.

Create a function that returns the employee's salary.

#### Solution

function calculateSalary(hours, rate) {

if (hours \<= 40) {

return hours \* rate;

}

let regularPay = 40 \* rate;

let overtimeHours = hours - 40;

let overtimePay = overtimeHours \* rate \* 1.5;

return regularPay + overtimePay;

}

#### Trace table

| **Hours** | **Rate** | **Regular pay** | **Overtime pay** | **Returned salary** |
|-----------|----------|-----------------|------------------|---------------------|
| 35        | 500      | 17500           | 0                | 17500               |
| 40        | 500      | 20000           | 0                | 20000               |
| 45        | 500      | 20000           | 3750             | 23750               |
| 50        | 500      | 20000           | 7500             | 27500               |

#### Design reasoning

The normal salary calculation can return immediately.

Overtime calculations are only necessary when the working hours exceed 40.

### Example 5: Missing return paths

#### Question

Identify the problem.

function classifyScore(score) {

if (score \>= 80) {

return "Excellent";

}

if (score \>= 50) {

return "Pass";

}

}

console.log(classifyScore(90));

console.log(classifyScore(65));

console.log(classifyScore(30));

#### Output

Excellent

Pass

undefined

#### Explanation

The function does not explicitly return a result when the score is below 50.

#### Corrected solution

function classifyScore(score) {

if (score \>= 80) {

return "Excellent";

}

if (score \>= 50) {

return "Pass";

}

return "Fail";

}

#### Design principle

When designing a function that is expected to produce a result, examine every possible execution path.

# 8. Early Returns and Guard Clauses

## 8.1 Understanding early returns

An early return terminates a function before its remaining instructions execute.

Early returns are particularly useful when:

- Input is invalid.

- A required condition is not satisfied.

- A result has already been determined.

- Further processing is unnecessary.

## 8.2 Understanding guard clauses

A guard clause checks a condition that must be handled before normal processing continues.

Typical structure:

function performOperation(value) {

if (invalidCondition) {

return;

}

// Normal processing

}

## Beginner examples

### Example 1: Preventing division by zero

#### Problem statement

Create a division function that returns null when the divisor is zero.

Otherwise, return the calculated quotient.

#### Solution

function divide(a, b) {

if (b === 0) {

return null;

}

return a / b;

}

#### Test cases

| **a** | **b** | **Returned value** |
|-------|-------|--------------------|
| 20    | 4     | 5                  |
| 15    | 3     | 5                  |
| 10    | 0     | null               |
| 0     | 5     | 0                  |

#### Why return null?

Under these requirements, null represents the absence of a valid calculation result.

JavaScript itself permits numerical division by zero, which can produce Infinity, -Infinity or NaN. The guard clause implements our application's chosen behavior.

### Example 2: Validating withdrawal amounts

#### Problem statement

A withdrawal must be positive and must not exceed the available balance.

Create a function that returns the updated balance for valid withdrawals and null for invalid withdrawals.

#### Solution

function withdraw(balance, amount) {

if (amount \<= 0) {

return null;

}

if (amount \> balance) {

return null;

}

return balance - amount;

}

#### Trace table

| **Balance** | **Amount** | **Positive check fails?** | **Funds check fails?** | **Return** |
|-------------|------------|---------------------------|------------------------|------------|
| 5000        | 1500       | No                        | No                     | 3500       |
| 5000        | 5000       | No                        | No                     | 0          |
| 5000        | 6000       | No                        | Yes                    | null       |
| 5000        | -500       | Yes                       | --                     | null       |
| 5000        | 0          | Yes                       | --                     | null       |

#### Safely applying the returned result

let balance = 5000;

let result = withdraw(balance, 1500);

if (result !== null) {

balance = result;

}

console.log(balance);

Output:

3500

#### Why not use if (result)?

A successful withdrawal can produce a remaining balance of zero.

Zero is falsy.

Using:

if (result !== null)

distinguishes a valid zero balance from the chosen failure value.

## Intermediate examples

### Example 3: Multiple validation requirements

#### Problem statement

A loan application requires:

- A positive requested loan amount.

- A monthly income of at least KSh 20000.

- A requested loan not exceeding three times the monthly income.

Create a function that returns whether the application satisfies these simplified requirements.

#### Solution

function isLoanEligible(income, amount) {

if (amount \<= 0) {

return false;

}

if (income \< 20000) {

return false;

}

if (amount \> income \* 3) {

return false;

}

return true;

}

#### Test cases

| **Income** | **Loan** | **Expected** |
|------------|----------|--------------|
| 30000      | 60000    | true         |
| 30000      | 100000   | false        |
| 15000      | 10000    | false        |
| 30000      | 0        | false        |
| 20000      | 60000    | true         |

#### Expression decomposition

amount \> income \* 3

Multiplication is evaluated before comparison.

For an income of 30000 and requested loan of 100000:

100000 \> 90000

The condition is true, so the function returns false.

#### Alternative implementation

function isLoanEligible(income, amount) {

return amount \> 0 &&

income \>= 20000 &&

amount \<= income \* 3;

}

Both implementations are suitable for these requirements.

Guard clauses become particularly useful when different invalid conditions require different processing or when normal processing is more complex.

### Example 4: Refactoring nested conditions

#### Problem statement

Improve the readability of the following function without changing its behavior.

function calculatePurchase(price, quantity) {

if (price \> 0) {

if (quantity \> 0) {

let total = price \* quantity;

return total;

} else {

return null;

}

} else {

return null;

}

}

#### Refactored solution

function calculatePurchase(price, quantity) {

if (price \<= 0) {

return null;

}

if (quantity \<= 0) {

return null;

}

return price \* quantity;

}

These implementations are equivalent for the intended ordinary numerical inputs.

#### Design reasoning

The original implementation places normal processing inside nested conditional blocks.

The refactored implementation handles invalid cases first.

Normal processing then remains at the main indentation level.

# 9. Returning Values from Loops

## 9.1 Return after a loop versus return inside a loop

The position of return determines when the function terminates.

| **Position**                         | **Typical purpose**                                |
|--------------------------------------|----------------------------------------------------|
| After the loop                       | Return a completed calculation                     |
| Inside the loop                      | Return immediately when a result is found          |
| Inside a conditional within the loop | Terminate when a specific requirement is satisfied |

## Beginner examples

### Example 1: Returning a completed accumulation

#### Problem statement

Create a function that returns the sum of all integers from 1 to a supplied positive integer.

#### Solution

function calculateSum(end) {

let total = 0;

for (let i = 1; i \<= end; i++) {

total += i;

}

return total;

}

console.log(calculateSum(5));

#### Output

15

#### Trace table

| **i** | **Previous total** | **Updated total** |
|-------|--------------------|-------------------|
| 1     | 0                  | 1                 |
| 2     | 1                  | 3                 |
| 3     | 3                  | 6                 |
| 4     | 6                  | 10                |
| 5     | 10                 | 15                |

The function returns after processing every number.

### Example 2: Incorrect return placement

#### Question

Why does this function return 1 instead of 15?

function calculateSum(end) {

let total = 0;

for (let i = 1; i \<= end; i++) {

total += i;

return total;

}

}

console.log(calculateSum(5));

#### Explanation

During the first iteration:

total += i;

Updates total to 1.

The next statement:

return total;

Terminates the entire function.

The remaining four iterations never execute.

#### Correct solution

function calculateSum(end) {

let total = 0;

for (let i = 1; i \<= end; i++) {

total += i;

}

return total;

}

## Intermediate examples

### Example 3: Returning the first qualifying value

#### Problem statement

A factory schedules maintenance on days divisible by seven.

Create a function that receives a starting day and ending day and returns the first maintenance day within that range.

Return -1 when no maintenance day exists.

#### Test cases

| **Start** | **End** | **Expected return** |
|-----------|---------|---------------------|
| 10        | 25      | 14                  |
| 15        | 30      | 21                  |
| 1         | 5       | -1                  |
| 7         | 7       | 7                   |

#### Solution

function findMaintenanceDay(start, end) {

for (let day = start; day \<= end; day++) {

if (day % 7 === 0) {

return day;

}

}

return -1;

}

#### Detailed expression decomposition

day % 7 === 0

Determines whether the current day is divisible by seven.

return day;

Immediately supplies the first qualifying day and terminates the function.

return -1;

Executes only if the loop finishes without finding a qualifying day.

#### Trace table for findMaintenanceDay(10, 25)

| **Day** | **Remainder** | **Qualifies?** | **Action** |
|---------|---------------|----------------|------------|
| 10      | 3             | No             | Continue   |
| 11      | 4             | No             | Continue   |
| 12      | 5             | No             | Continue   |
| 13      | 6             | No             | Continue   |
| 14      | 0             | Yes            | Return 14  |

Days 15 through 25 are never examined.

#### Why is no boolean flag required?

The return statement immediately terminates the search when the first result is found.

There is no need to remember the result for later processing.

### Example 4: Returning whether a qualifying value exists

#### Problem statement

Determine whether a specified range contains any number divisible by both 4 and 6.

Return a boolean.

#### Solution

function hasCommonMultiple(start, end) {

for (let number = start; number \<= end; number++) {

if (number % 4 === 0 && number % 6 === 0) {

return true;

}

}

return false;

}

#### Test cases

| **Start** | **End** | **Expected** |
|-----------|---------|--------------|
| 1         | 10      | false        |
| 1         | 20      | true         |
| 13        | 23      | false        |
| 24        | 24      | true         |

#### Pattern recognition

This is an existence-search pattern.

The question is not asking how many values qualify or what their sum is.

It only asks whether at least one qualifying value exists.

Therefore, returning immediately when a match is found is appropriate.

### Example 5: Returning the last qualifying value

#### Problem statement

Create a function that returns the last number divisible by a specified divisor within a supplied range.

Return -1 when no qualifying number exists.

Assume the range contains only nonnegative integers and the divisor is positive.

#### Solution A: Forward traversal

function findLastMultiple(start, end, divisor) {

let last = -1;

for (let number = start; number \<= end; number++) {

if (number % divisor === 0) {

last = number;

}

}

return last;

}

#### Solution B: Backward traversal

function findLastMultiple(start, end, divisor) {

for (let number = end; number \>= start; number--) {

if (number % divisor === 0) {

return number;

}

}

return -1;

}

#### Trace comparison

For:

findLastMultiple(1, 10, 3)

| **Forward traversal** | **Backward traversal**   |
|-----------------------|--------------------------|
| Examine 1 through 10  | Examine 10, then 9       |
| Remember 3, 6 and 9   | Return 9 immediately     |
| Return 9 after loop   | Terminate on first match |

Both return 9.

The backward traversal avoids examining earlier values when the final qualifying value is all that is required.

## 9.2 Break versus return

### Example 6: Comparing termination behavior

Program A:

function demonstrate() {

for (let i = 1; i \<= 5; i++) {

if (i === 3) {

break;

}

console.log(i);

}

console.log("Completed");

}

demonstrate();

Output:

1

2

Completed

Program B:

function demonstrate() {

for (let i = 1; i \<= 5; i++) {

if (i === 3) {

return;

}

console.log(i);

}

console.log("Completed");

}

demonstrate();

Output:

1

2

| **Behavior**                    | **break** | **return**                   |
|---------------------------------|-----------|------------------------------|
| Terminates the current loop     | Yes       | Yes, by exiting the function |
| Continues after the loop        | Yes       | No                           |
| Terminates the current function | No        | Yes                          |
| Supplies a function result      | No        | Can do so                    |

## Advanced examples

### Example 7: Finding the first month a savings target is reached

#### Problem statement

A customer begins saving a specified amount in the first month.

The monthly contribution increases by a fixed amount every subsequent month.

Create a function that returns the first month when cumulative savings reach or exceed a specified target.

Return -1 if the target is not reached within the specified period.

#### Test cases

| **Initial** | **Increase** | **Months** | **Target** | **Expected** |
|-------------|--------------|------------|------------|--------------|
| 1000        | 200          | 6          | 3000       | 3            |
| 500         | 100          | 3          | 5000       | -1           |
| 2000        | 0            | 5          | 6000       | 3            |
| 1000        | 200          | 6          | 1000       | 1            |

#### Problem decomposition

The function must generate monthly contributions, accumulate savings and search for the first month that satisfies the target condition.

Because only the first qualifying month is required, further accumulation is unnecessary after finding it.

#### Solution

function findTargetMonth(initial, increase, months, target) {

let contribution = initial;

let total = 0;

for (let month = 1; month \<= months; month++) {

total += contribution;

if (total \>= target) {

return month;

}

contribution += increase;

}

return -1;

}

#### Detailed expression decomposition

total += contribution;

Adds the current month's savings before checking the target.

total \>= target

Determines whether the accumulated amount has reached or exceeded the required target.

return month;

Returns the first qualifying month.

contribution += increase;

Prepares the next month's contribution only when another iteration is necessary.

#### Trace table

For:

findTargetMonth(1000, 200, 6, 3000)

| **Month** | **Contribution** | **Accumulated total** | **Target reached?** | **Action** |
|-----------|------------------|-----------------------|---------------------|------------|
| 1         | 1000             | 1000                  | No                  | Continue   |
| 2         | 1200             | 2200                  | No                  | Continue   |
| 3         | 1400             | 3600                  | Yes                 | Return 3   |

#### Interactive execution demonstration

Initial contribution

**1,000**

Monthly increase

**200**

Maximum months

**6**

Savings target

**3,000**

findTargetMonth(1000, 200, 6, 3000);

| Month | Contribution | Total | Action   |
|-------|--------------|-------|----------|
| 1     | 1000         | 1000  | Continue |
| 2     | 1200         | 2200  | Continue |
| 3     | 1400         | 3600  | return 3 |

Returned value

# 3

Function terminates when the target is reached.

### Example 8: Determining whether a number is prime

#### Problem statement

Create a function that determines whether a supplied integer is prime.

A prime number is an integer greater than one that has no positive divisors other than one and itself.

#### Test cases

| **Number** | **Expected** |
|------------|--------------|
| 1          | false        |
| 2          | true         |
| 7          | true         |
| 9          | false        |
| 17         | true         |
| 20         | false        |

#### Problem analysis

A number is not prime if:

- It is less than two.

- A divisor other than one and itself is found.

Finding even one such divisor is sufficient to reject the number.

#### Solution

function isPrime(number) {

if (number \< 2) {

return false;

}

for (let divisor = 2; divisor \< number; divisor++) {

if (number % divisor === 0) {

return false;

}

}

return true;

}

#### Detailed code explanation

if (number \< 2)

Rejects numbers that cannot be prime.

let divisor = 2

Begins testing divisors at two because one divides every integer.

divisor \< number

Excludes the number itself because every nonzero integer divides itself.

number % divisor === 0

Determines whether an additional divisor exists.

return false;

Immediately rejects the number when a divisor is found.

return true;

Executes only when the entire divisor search completes without finding a match.

#### Trace table for isPrime(9)

| **Divisor** | **Remainder** | **Action**   |
|-------------|---------------|--------------|
| 2           | 1             | Continue     |
| 3           | 0             | Return false |

#### Trace table for isPrime(7)

| **Divisor** | **Remainder** | **Action**  |
|-------------|---------------|-------------|
| 2           | 1             | Continue    |
| 3           | 1             | Continue    |
| 4           | 3             | Continue    |
| 5           | 2             | Continue    |
| 6           | 1             | Continue    |
| Exit        | --            | Return true |

#### Optimized implementation

function isPrime(number) {

if (number \< 2) {

return false;

}

for (let divisor = 2; divisor \* divisor \<= number; divisor++) {

if (number % divisor === 0) {

return false;

}

}

return true;

}

#### Why use divisor \* divisor \<= number?

Factors occur in pairs.

For example, the factor pairs of 36 are:

1 Ã— 36

2 Ã— 18

3 Ã— 12

4 Ã— 9

6 Ã— 6

At least one factor in each pair is less than or equal to the square root of 36.

Consequently, testing beyond that boundary is unnecessary.

The optimized implementation assumes integer inputs.

# 10. Function Design and Integrated Problem-Solving

## 10.1 Choosing an appropriate returned value

The result should reflect what the caller needs.

| **Requirement**                       | **Appropriate result**                  |
|---------------------------------------|-----------------------------------------|
| Calculate a salary                    | Number                                  |
| Determine eligibility                 | Boolean                                 |
| Classify a customer                   | String                                  |
| Find a qualifying day                 | Number or a failure indicator           |
| Calculate an invalid operation        | A documented failure value such as null |
| Perform an operation without a result | undefined                               |

The choice is based on the function's intended contract.

A function contract describes what inputs the function expects, what operation it performs and what result it produces.

## Advanced example 1: Inventory forecasting

### Problem statement

A warehouse begins with a specified stock quantity.

Daily demand starts at a specified amount and increases by a fixed quantity every subsequent day.

Create a function that returns the first day when stock is completely exhausted.

If stock is not exhausted during the specified period, return -1.

### Test cases

| **Stock** | **Initial demand** | **Increase** | **Days** | **Expected** |
|-----------|--------------------|--------------|----------|--------------|
| 100       | 20                 | 5            | 7        | 4            |
| 200       | 10                 | 5            | 4        | -1           |
| 60        | 20                 | 0            | 3        | 3            |
| 10        | 20                 | 0            | 5        | 1            |

### Problem analysis

We need to track remaining stock and changing demand.

The desired result is the first exhaustion day, not the total quantity dispatched.

Once exhaustion occurs, continuing the simulation is unnecessary.

### Solution

function findExhaustionDay(initialStock, initialDemand, increase, days) {

let stock = initialStock;

let demand = initialDemand;

for (let day = 1; day \<= days; day++) {

let dispatched = demand;

if (stock \< demand) {

dispatched = stock;

}

stock -= dispatched;

if (stock === 0) {

return day;

}

demand += increase;

}

return -1;

}

### Trace table

| **Day** | **Starting stock** | **Demand** | **Dispatched** | **Remaining stock** | **Action** |
|---------|--------------------|------------|----------------|---------------------|------------|
| 1       | 100                | 20         | 20             | 80                  | Continue   |
| 2       | 80                 | 25         | 25             | 55                  | Continue   |
| 3       | 55                 | 30         | 30             | 25                  | Continue   |
| 4       | 25                 | 35         | 25             | 0                   | Return 4   |

### Design reasoning

if (stock === 0) {

return day;

}

Must appear after the stock update because the current day's dispatch may exhaust the stock.

The function assumes positive initial stock and demand, a nonnegative demand increase and a nonnegative integer operating period.

## Advanced example 2: Loan repayment affordability

### Problem statement

A borrower wants to determine whether a loan can be fully repaid within a specified number of months.

Each month, the borrower makes a fixed repayment.

At the end of each month, interest is charged on any remaining balance.

Create a function that returns whether the loan can be fully repaid within the allowed period.

Assume all amounts are positive, the monthly interest rate is nonnegative, and the final payment cannot exceed the outstanding balance.

### Test cases

| **Loan** | **Payment** | **Monthly interest** | **Months** | **Expected** |
|----------|-------------|----------------------|------------|--------------|
| 10000    | 4000        | 1%                   | 3          | true         |
| 10000    | 2000        | 1%                   | 3          | false        |
| 6000     | 2000        | 0%                   | 3          | true         |

### Solution

function canRepayLoan(loan, payment, interestRate, months) {

let balance = loan;

for (let month = 1; month \<= months; month++) {

if (payment \>= balance) {

return true;

}

balance -= payment;

let interest = balance \* interestRate / 100;

balance += interest;

}

return false;

}

### Detailed expression decomposition

payment \>= balance

Determines whether the current payment can completely settle the outstanding loan.

If true, the loan is fully repayable within the period.

balance -= payment;

Reduces the balance when the current payment cannot settle it completely.

let interest = balance \* interestRate / 100;

Calculates interest on the remaining balance after repayment.

balance += interest;

Adds interest to the outstanding loan.

### Trace table

For:

canRepayLoan(10000, 4000, 1, 3)

| **Month** | **Starting balance** | **Payment** | **Balance after payment** | **Interest** | **Ending balance** |
|-----------|----------------------|-------------|---------------------------|--------------|--------------------|
| 1         | 10000                | 4000        | 6000                      | 60           | 6060               |
| 2         | 6060                 | 4000        | 2060                      | 20.60        | 2080.60            |
| 3         | 2080.60              | 2080.60     | 0                         | 0            | 0                  |

The function returns true during month three.

### Design reasoning

The function returns a boolean because the caller only needs to know whether repayment is possible.

Returning the balance or repayment month would answer a different question.

This is a simplified programming exercise, not a complete financial calculation system.

# 11. Common Errors and Debugging

| **Error**                         | **Cause**                               | **Correction**                                      |
|-----------------------------------|-----------------------------------------|-----------------------------------------------------|
| Unexpected undefined              | Missing return                          | Return the required result                          |
| Unexpected NaN                    | Using a missing numerical result        | Inspect the returned value                          |
| Original variable unchanged       | Returned value ignored                  | Assign the result                                   |
| Loop executes once                | Return placed inside loop prematurely   | Move return after loop                              |
| Missing output                    | Result returned but not displayed       | Use console.log when needed                         |
| Unreachable instructions          | Instructions after unconditional return | Reorganize execution                                |
| Missing classification            | Incomplete return paths                 | Cover remaining conditions                          |
| Unexpected default failure        | Treating zero as a failure value        | Compare with the documented failure value           |
| Unexpected undefined after return | Line break after return                 | Keep expression on the same line or use parentheses |

## Debugging strategy

When a function produces an unexpected result, examine:

1.  The supplied arguments.

2.  The initialized parameters.

3.  The intermediate calculations.

4.  The conditions controlling execution.

5.  The return statement actually reached.

6.  The value returned.

7.  How the caller uses that value.

# 12. Independent Exercises and Solutions

Attempt each problem before reading its solution.

## Beginner exercises

### Exercise 1: Predicting output

function calculate(number) {

console.log(number);

return number \* 2;

console.log(number + 10);

}

let result = calculate(5);

console.log(result);

Show solution

### Exercise 2: Temperature conversion

Create a function that returns the Fahrenheit equivalent of a supplied Celsius temperature.

Formula:

Fahrenheit = Celsius Ã— 9 / 5 + 32

| **Celsius** | **Expected** |
|-------------|--------------|
| 0           | 32           |
| 25          | 77           |
| 100         | 212          |

Show solution

### Exercise 3: Debugging a missing return

function calculateDiscount(amount, rate) {

let discount = amount \* rate / 100;

}

let discount = calculateDiscount(5000, 10);

console.log(discount);

Identify and correct the problem.

Show solution

## Intermediate exercises

### Exercise 4: Customer classification

Create a function that returns a customer's membership category.

| **Points**     | **Category** |
|----------------|--------------|
| Below 100      | Regular      |
| 100â€“499        | Silver       |
| 500â€“999        | Gold         |
| 1000 and above | Platinum     |

Show solution

### Exercise 5: Validated account deposit

Create a function that returns the updated balance after a deposit.

Reject zero or negative deposits by returning null.

The caller must update the original balance only when the deposit is valid.

Show solution

### Exercise 6: Returning the sum of qualifying numbers

Develop a function that returns the sum of all numbers divisible by a supplied divisor within a specified inclusive range.

| **Start** | **End** | **Divisor** | **Expected** |
|-----------|---------|-------------|--------------|
| 1         | 10      | 2           | 30           |
| 1         | 15      | 3           | 45           |
| 1         | 5       | 10          | 0            |

Show solution

### Exercise 7: Comparing return and break

Predict the output.

function search() {

for (let i = 1; i \<= 5; i++) {

if (i === 3) {

return i;

}

console.log(i);

}

console.log("Finished");

return -1;

}

console.log(search());

Show solution

## Advanced exercises

### Exercise 8: Production target forecasting

A factory produces a specified quantity of units on the first day.

Daily production increases by a fixed amount every subsequent day.

Return the first day cumulative production reaches the target.

Return -1 if the target is not reached during the specified period.

| **Initial** | **Increase** | **Days** | **Target** | **Expected** |
|-------------|--------------|----------|------------|--------------|
| 100         | 20           | 5        | 350        | 3            |
| 50          | 10           | 4        | 500        | -1           |
| 100         | 0            | 5        | 500        | 5            |

Show solution

### Exercise 9: Finding a perfect square

Develop a function that determines whether a supplied nonnegative integer is a perfect square using a plain loop.

Do not use Math.sqrt().

| **Number** | **Expected** |
|------------|--------------|
| 0          | true         |
| 1          | true         |
| 16         | true         |
| 20         | false        |
| 49         | true         |

Show solution

### Exercise 10: Integrated challenge â€” Battery endurance

A machine begins with a specified battery capacity.

Its energy consumption starts at a specified amount and increases by a fixed amount every hour.

Determine how many complete hours the machine can operate before its battery becomes insufficient.

The simulation must not exceed the supplied maximum operating period.

#### Test cases

| **Battery** | **Initial consumption** | **Increase** | **Maximum hours** | **Expected** |
|-------------|-------------------------|--------------|-------------------|--------------|
| 100         | 20                      | 5            | 10                | 3            |
| 60          | 20                      | 0            | 5                 | 3            |
| 200         | 10                      | 5            | 4                 | 4            |
| 10          | 20                      | 0            | 5                 | 0            |

Show solution

# 13. Summary and Mastery Assessment

## 13.1 Essential return patterns

| **Pattern**             | **Example**                          |
|-------------------------|--------------------------------------|
| Return a literal        | return 100;                          |
| Return a variable       | return total;                        |
| Return an expression    | return price \* quantity;            |
| Return a boolean        | return age \>= 18;                   |
| Receive a result        | let result = calculate();            |
| Update a variable       | balance = withdraw(balance, amount); |
| Conditional return      | if (valid) return true;              |
| Empty return            | return;                              |
| Completed accumulation  | Return after the loop                |
| First occurrence search | Return inside the loop               |
| Failed search           | Return a documented failure value    |

## 13.2 Selecting the position of return

| **Problem requirement**          | **Return placement**          |
|----------------------------------|-------------------------------|
| Calculate a total                | After processing              |
| Count all qualifying values      | After the loop                |
| Find the first qualifying value  | Inside the matching condition |
| Determine whether a match exists | Immediately when found        |
| Reject invalid information       | Before normal processing      |
| Classify a value                 | Inside the appropriate branch |
| Complete an entire simulation    | After the simulation          |
| Stop when a target is reached    | Inside the target condition   |

## 13.3 Mastery checklist

## Unit 02 mastery

0 of 24

Explain the purpose of return.

Distinguish return from console.log().

Return literals, variables and expressions.

Return numerical, string and boolean values.

Store returned values in variables.

Update existing variables using returned values.

Use returned values in arithmetic expressions.

Use returned values in comparisons and conditions.

Use returned values as arguments.

Use function results during loop processing.

Understand implicit undefined.

Understand empty return statements.

Recognize unreachable code.

Implement conditional returns.

Identify missing return paths.

Implement early returns.

Use guard clauses.

Distinguish break from return.

Return completed accumulations.

Return immediately during searches.

Select appropriate failure values.

Debug incorrect return placement.

Refactor display-based functions into reusable calculations.

Solve unfamiliar integrated problems.

## 13.4 Learning progress

**Module 2: JavaScript Functions**

2 of 8 units

01\. Function fundamentals, parameters and arguments

Covered

02\. Return values

Covered

03\. Scope and variable lifetime

04\. Function interaction and execution

05\. Function expressions and arrow functions

06\. Higher-order functions and callbacks

07\. Closures

08\. Function-based problem-solving, testing and debugging

## Teaching approach applied

This unit uses diverse examples at progressively increasing difficulty rather than imposing a fixed number of examples per concept.

Particular emphasis has been placed on selecting appropriate return values, recognizing return placement, understanding execution flow and combining functions with previously learned loop patterns.

The examples generally assume valid numerical input types unless validation is the specific learning objective. Objects, arrays, comprehensive scope rules, function expressions and asynchronous behavior remain deferred to their respective units.

**Previous:** Unit 01 â€” Function Fundamentals, Parameters and Arguments

**Current:** Unit 02 â€” Return Values

**Next:** Unit 03 â€” Scope and Variable Lifetime

---

## Navigation

- [Previous: Unit 01 - Function Fundamentals, Parameters and Arguments](./01-function-fundamentals.md)
- [Back to Table of Contents](#table-of-contents)
- [Next: Unit 03 - Scope and Variable Lifetime](./03-scope-and-variable-lifetime.md)

---
