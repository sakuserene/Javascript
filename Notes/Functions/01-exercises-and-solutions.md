# 11. Independent Exercises and Solutions

Attempt each question independently before reading its solution.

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

### Solution

```text
A
B
C
D
B
C
```

Declaring `display` does not execute its body. Each invocation executes both statements before control returns to the caller.

| Step | Operation | Output |
|---|---|---|
| 1 | Declare function | None |
| 2 | Outer log | A |
| 3 | First invocation | B, C |
| 4 | Outer log | D |
| 5 | Second invocation | B, C |

### Exercise 2: Fuel cost calculator

A vehicle consumes a specified number of litres of fuel.

Develop a reusable function that calculates the fuel cost using the quantity consumed and price per litre.

| **Litres** | **Price per litre** | **Expected output** |
|------------|---------------------|---------------------|
| 20         | 180                 | 3600                |
| 35         | 190                 | 6650                |
| 0          | 180                 | 0                   |

### Solution

```javascript
function calculateFuelCost(litres, pricePerLitre) {
  const cost = litres * pricePerLitre;
  console.log(cost);
}

calculateFuelCost(20, 180);
calculateFuelCost(35, 190);
calculateFuelCost(0, 180);
```

```text
3600
6650
0
```

`litres` and `pricePerLitre` are parameters. Multiplying quantity by unit price gives the total cost. `cost` stores the calculation for display. The parameters allow the same function to handle different inputs.

| Litres | Price | Expression | Cost |
|---:|---:|---|---:|
|20|180|20 * 180|3600|
|35|190|35 * 190|6650|
|0|180|0 * 180|0|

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

### Solution

```javascript
function calculateArea(length, width) {
  console.log(length * width);
}

calculateArea(10, 5);
calculateArea(20, 8);
calculateArea(7, 7);
```

```text
50
160
49
```

Replace the hardcoded local declarations with parameters. Each invocation supplies its own dimensions. The calculation remains unchanged, but the function becomes reusable.

| Invocation | length | width | Area |
|---|---:|---:|---:|
| calculateArea(10, 5) |10|5|50|
| calculateArea(20, 8) |20|8|160|
| calculateArea(7, 7) |7|7|49|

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

### Solution

```javascript
function calculateElectricityBill(units) {
  let bill = 100;

  if (units <= 50) {
    bill += units * 10;
  } else if (units <= 100) {
    bill += 50 * 10 + (units - 50) * 15;
  } else {
    bill += 50 * 10 + 50 * 15 + (units - 100) * 20;
  }

  console.log(bill);
}

calculateElectricityBill(30);
calculateElectricityBill(75);
calculateElectricityBill(120);
```

```text
400
975
1750
```

`bill = 100` includes the fixed service charge once. The conditional branches select the appropriate tariff. For 75 units, `units - 50` gives the 25 units in the second tier. For 120 units, `units - 100` gives the 20 units in the final tier. Each tier charges only its applicable units, not the entire consumption.

| Units | First tier | Second tier | Third tier | Service | Total |
|---:|---:|---:|---:|---:|---:|
|30|300|0|0|100|400|
|75|500|375|0|100|975|
|120|500|750|400|100|1750|

### Exercise 5: Counting and accumulating qualifying numbers

Develop a function that receives a starting number, ending number and divisor.

Display both the number of qualifying values and their sum.

A value qualifies if it is divisible by the supplied divisor.

| **Start** | **End** | **Divisor** | **Expected count** | **Expected sum** |
|-----------|---------|-------------|--------------------|------------------|
| 1         | 10      | 2           | 5                  | 30               |
| 1         | 15      | 3           | 5                  | 45               |
| 1         | 5       | 10          | 0                  | 0                |

### Solution

```javascript
function displayQualifyingNumbers(start, end, divisor) {
  let count = 0;
  let sum = 0;

  for (let number = start; number <= end; number++) {
    if (number % divisor === 0) {
      count++;
      sum += number;
    }
  }

  console.log("Count:", count);
  console.log("Sum:", sum);
}

displayQualifyingNumbers(1, 10, 2);
displayQualifyingNumbers(1, 15, 3);
displayQualifyingNumbers(1, 5, 10);
```

```text
Count: 5
Sum: 30
Count: 5
Sum: 45
Count: 0
Sum: 0
```

Assume integer bounds and a nonzero integer divisor. Initialize both trackers to zero because no values have been processed. `number <= end` includes the final number. `number % divisor === 0` tests divisibility. Only qualifying numbers increase the counter and accumulator. `sum += number` means `sum = sum + number`.

| Number | Remainder (divisor 2) | Count | Sum |
|---:|---:|---:|---:|
|1|1|0|0|
|2|0|1|2|
|3|1|1|2|
|4|0|2|6|
|5|1|2|6|
|6|0|3|12|
|7|1|3|12|
|8|0|4|20|
|9|1|4|20|
|10|0|5|30|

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

### Solution

```javascript
function calculateSavings(amount, months) {
  let total = 0;

  for (let month = 1; month <= months; month++) {
    total += amount;
  }

  console.log(total);
}

calculateSavings(500, 4);
```

```text
2000
```

The first error is `month < months`, which excludes the final month. Use `month <= months`. The second is `total = amount`, which replaces the previous total rather than accumulating it. Use `total += amount`, equivalent to `total = total + amount`.

| Month | Total before | Amount | Total after |
|---:|---:|---:|---:|
|1|0|500|500|
|2|500|500|1000|
|3|1000|500|1500|
|4|1500|500|2000|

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

### Solution

```text
30
10
35
10
```

Default parameters are used when an argument is omitted or explicitly `undefined`. Zero is a supplied value, so it does not trigger a default. Parameters are initialized from left to right, allowing `c = a + b` to use the initialized values of `a` and `b`.

| Invocation | a | b | c | Expression | Output |
|---|---:|---:|---:|---|---:|
| calculate(5) |5|10|15|5 + 10 + 15|30|
| calculate(5, 0) |5|0|5|5 + 0 + 5|10|
| calculate(5, undefined, 20) |5|10|20|5 + 10 + 20|35|
| calculate(5, 2, 3) |5|2|3|5 + 2 + 3|10|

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

### Solution

```javascript
function analyzeProduction(initialProduction, dailyIncrease, days, target) {
  let dailyProduction = initialProduction;
  let total = 0;
  let targetDay = -1;
  let achieved = false;

  for (let day = 1; day <= days; day++) {
    total += dailyProduction;

    if (!achieved && total >= target) {
      targetDay = day;
      achieved = true;
    }

    dailyProduction += dailyIncrease;
  }

  console.log("Total production:", total);
  if (achieved) {
    console.log("Target day:", targetDay);
  } else {
    console.log("Target day: Not reached");
  }
  console.log("Achieved:", achieved);
}

analyzeProduction(100, 20, 5, 350);
analyzeProduction(50, 10, 4, 500);
```

```text
Total production: 700
Target day: 3
Achieved: true
Total production: 260
Target day: Not reached
Achieved: false
```

`dailyProduction` begins at the supplied first-day amount. Add it to `total` before increasing it for the following day. `targetDay = -1` represents a target not yet reached. `!achieved && total >= target` requires both that the target has not previously been reached and that cumulative production now meets it. Setting `achieved = true` prevents later iterations from overwriting the first qualifying day. Do not use `break`: the total must include every day.

| Day | Daily production | Total | Target day | Achieved |
|---:|---:|---:|---:|---|
|1|100|100|-1|false|
|2|120|220|-1|false|
|3|140|360|3|true|
|4|160|520|3|true|
|5|180|700|3|true|

Second test:

| Day | Daily production | Total | Achieved |
|---:|---:|---:|---|
|1|50|50|false|
|2|60|110|false|
|3|70|180|false|
|4|80|260|false|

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

### Solution

```javascript
function simulateLoan(loan, monthlyRepayment, months) {
  let balance = loan;
  let totalPaid = 0;
  let payments = 0;

  for (let month = 1; month <= months && balance > 0; month++) {
    let payment = monthlyRepayment;

    if (balance < payment) {
      payment = balance;
    }

    balance -= payment;
    totalPaid += payment;
    payments++;
  }

  console.log("Total paid:", totalPaid);
  console.log("Remaining balance:", balance);
  console.log("Payments:", payments);
}

simulateLoan(10000, 3000, 6);
simulateLoan(10000, 2000, 3);
simulateLoan(6000, 2000, 3);
```

Assume nonnegative loan and period, a whole number of months, and a positive monthly repayment. The loop continues only while both the month limit and positive-balance conditions hold. Each iteration starts with the normal payment; `balance < payment` caps it to avoid overpayment. Subtract the actual payment from the balance, accumulate the amount paid and count the payment.

| Month | Balance before | Payment | Balance after | Total paid | Payments |
|---:|---:|---:|---:|---:|---:|
|1|10000|3000|7000|3000|1|
|2|7000|3000|4000|6000|2|
|3|4000|3000|1000|9000|3|
|4|1000|1000|0|10000|4|

| Loan | Monthly repayment | Limit | Total paid | Remaining | Payments |
|---:|---:|---:|---:|---:|---:|
|10000|3000|6|10000|0|4|
|10000|2000|3|6000|4000|3|
|6000|2000|3|6000|0|3|

The first case stops early because the balance reaches zero. The second stops at the month limit. The third reaches zero exactly at the limit.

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

### Solution

```javascript
function simulateWarehouse(initialStock, dailyDemand, reorderThreshold, replenishmentQuantity, days) {
  let stock = initialStock;
  let totalSold = 0;
  let totalReplenished = 0;
  let replenishments = 0;

  for (let day = 1; day <= days; day++) {
    let sold = dailyDemand;

    if (stock < sold) {
      sold = stock;
    }

    stock -= sold;
    totalSold += sold;

    if (stock < reorderThreshold) {
      stock += replenishmentQuantity;
      totalReplenished += replenishmentQuantity;
      replenishments++;
    }
  }

  console.log("Total sold:", totalSold);
  console.log("Total replenished:", totalReplenished);
  console.log("Replenishments:", replenishments);
  console.log("Final stock:", stock);
}

simulateWarehouse(50, 20, 15, 40, 5);
```

```text
Total sold: 100
Total replenished: 80
Replenishments: 2
Final stock: 30
```

`stock` tracks available inventory across days. The three trackers start at zero. `sold` is determined afresh each day and capped at available stock, preventing negative inventory. `stock -= sold` updates inventory before checking the reorder condition. The strict comparison `stock < reorderThreshold` means stock equal to the threshold does not trigger replenishment. The replenishment block adds one delivery per qualifying day and updates both replenishment trackers.

| Day | Opening stock | Sold | Stock after sale | Replenished | Closing stock | Total sold | Total replenished | Replenishments |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
|1|50|20|30|0|30|20|0|0|
|2|30|20|10|40|50|40|40|1|
|3|50|20|30|0|30|60|40|1|
|4|30|20|10|40|50|80|80|2|
|5|50|20|30|0|30|100|80|2|

Verify the final stock using the inventory relationship: initial stock + total replenished - total sold = 50 + 80 - 100 = 30. The solution combines conditional selection, accumulation, counting and state updates in a single loop. Sales must precede replenishment because the question specifies replenishment at the end of each day.
