# JavaScript: Searching and Extreme Values

Part 1 of 7. Companion notes. All examples use plain loops.

## 1. Finding minimum and maximum

Initialize with the first element of a nonempty array, then compare the remaining elements. Store the entire object if associated information is needed.

### Example 1: Cheapest product

```javascript
const prices = [450, 200, 750, 150, 300];
let minimum = prices[0];
for (let i = 1; i < prices.length; i++) {
  if (prices[i] < minimum) {
    minimum = prices[i];
  }
}
console.log(minimum); // 150
```

`prices[0]` is 450. Start at index 1 because index 0 has already been used. `prices[i] < minimum` becomes `200 < 450`, which is true, so the assignment replaces 450 with 200.

| i | Price | Before | Condition | After |
|---|---|---|---|---|
| 1 | 200 | 450 | true | 200 |
| 2 | 750 | 200 | false | 200 |
| 3 | 150 | 200 | true | 150 |
| 4 | 300 | 150 | false | 150 |

### Example 2: Highest temperature

```javascript
const temperatures = [-8, -3, -12, -1, -6];
let maximum = temperatures[0];
for (let i = 1; i < temperatures.length; i++) {
  if (temperatures[i] > maximum) {
    maximum = temperatures[i];
  }
}
console.log(maximum); // -1
```

`temperatures[1] > maximum` becomes `-3 > -8`, true. Initializing to zero would be incorrect because every temperature is negative.

| i | Temperature | Before | Condition | After |
|---|---|---|---|---|
| 1 | -3 | -8 | true | -3 |
| 2 | -12 | -3 | false | -3 |
| 3 | -1 | -3 | true | -1 |
| 4 | -6 | -1 | false | -1 |

### Example 3: Cheapest and most expensive products

```javascript
const products = [
  { name: "Keyboard", price: 2500 },
  { name: "Mouse", price: 800 },
  { name: "Monitor", price: 15000 },
  { name: "Headphones", price: 3500 }
];
let cheapest = products[0];
let expensive = products[0];
for (let i = 1; i < products.length; i++) {
  const current = products[i];
  if (current.price < cheapest.price) {
    cheapest = current;
  }
  if (current.price > expensive.price) {
    expensive = current;
  }
}
console.log(cheapest.name, cheapest.price); // Mouse 800
console.log(expensive.name, expensive.price); // Monitor 15000
```

`products[1]` retrieves the Mouse object. `current.price < cheapest.price` becomes `800 < 2500`, true. Store the object, not just the price. The two comparisons are independent.

| i | Product | Price | Cheapest | Expensive |
|---|---|---|---|---|
| Initial | Keyboard | 2500 | Keyboard | Keyboard |
| 1 | Mouse | 800 | Mouse | Keyboard |
| 2 | Monitor | 15000 | Mouse | Monitor |
| 3 | Headphones | 3500 | Mouse | Monitor |

Strict comparisons retain the first tied result; non-strict comparisons retain the last. Check array length before initialization. Time O(n), extra space O(1).

## 2. Finding a value

Store the matching element and use break to stop. An undefined or null initial result indicates no match, assuming those are not valid matching values.

### Example 1: Product code

```javascript
const codes = [101, 102, 103, 104];
const target = 103;
let result;
for (let i = 0; i < codes.length; i++) {
  if (codes[i] === target) {
    result = codes[i];
    break;
  }
}
console.log(result); // 103
```

`codes[2] === 103` becomes `103 === 103`, true. Strict equality compares type and value. Store the element and stop.

| i | Code | Match | Result |
|---|---|---|---|
| 0 | 101 | false | undefined |
| 1 | 102 | false | undefined |
| 2 | 103 | true | 103 |

### Example 2: Affordable product

```javascript
const prices = [1200, 800, 450, 300];
const budget = 500;
let affordable;
for (let i = 0; i < prices.length; i++) {
  if (prices[i] <= budget) {
    affordable = prices[i];
    break;
  }
}
console.log(affordable); // 450
```

`prices[2] <= 500` becomes `450 <= 500`, true. This finds the first acceptable price, not the minimum.

| i | Price | Match | Affordable |
|---|---|---|---|
| 0 | 1200 | false | undefined |
| 1 | 800 | false | undefined |
| 2 | 450 | true | 450 |

### Example 3: Active customer

```javascript
const customers = [
  { id: 201, name: "John", active: true },
  { id: 202, name: "Mary", active: false },
  { id: 202, name: "Mary", active: true }
];
let customer = null;
for (let i = 0; i < customers.length; i++) {
  const current = customers[i];
  if (current.id === 202 && current.active) {
    customer = current;
    break;
  }
}
console.log(customer);
```

At index 1, `202 === 202 && false` is false. At index 2, `true && true` is true. Store the active Mary object.

| i | ID | Active | Match | Result |
|---|---|---|---|---|
| 0 | 201 | true | false | null |
| 1 | 202 | false | false | null |
| 2 | 202 | true | true | Mary, active |

## 3. Finding an index

Store i rather than array[i]. Initialize to -1 because zero is a valid index.

### Example 1: Product position

```javascript
const products = ["Bread", "Milk", "Sugar", "Rice"];
let foundIndex = -1;
for (let i = 0; i < products.length; i++) {
  if (products[i] === "Sugar") {
    foundIndex = i;
    break;
  }
}
console.log(foundIndex); // 2
```

| i | Product | Match | foundIndex |
|---|---|---|---|
| 0 | Bread | false | -1 |
| 1 | Milk | false | -1 |
| 2 | Sugar | true | 2 |

### Example 2: Updating stock

```javascript
const codes = [101, 102, 103];
const stock = [12, 8, 20];
let foundIndex = -1;
for (let i = 0; i < codes.length; i++) {
  if (codes[i] === 102) {
    foundIndex = i;
    break;
  }
}
if (foundIndex !== -1) {
  stock[foundIndex] += 5;
}
console.log(stock); // [12, 13, 20]
```

`stock[foundIndex] += 5` becomes `stock[1] = stock[1] + 5`, then `stock[1] = 13`.

| i | Code | Match | foundIndex |
|---|---|---|---|
| 0 | 101 | false | -1 |
| 1 | 102 | true | 1 |

### Example 3: Appointment

```javascript
const appointments = [
  { hour: 9, available: true },
  { hour: 10, available: false },
  { hour: 11, available: true },
  { hour: 12, available: true }
];
let foundIndex = -1;
for (let i = 0; i < appointments.length; i++) {
  const appointment = appointments[i];
  if (appointment.hour >= 10 && appointment.available) {
    foundIndex = i;
    break;
  }
}
if (foundIndex !== -1) {
  console.log(appointments[foundIndex].hour);
} else {
  console.log("No appointment available");
}
```

At index 2, `11 >= 10 && true` is true. `appointments[2].hour` is 11.

| i | Hour | Available | Match | foundIndex |
|---|---|---|---|---|
| 0 | 9 | true | false | -1 |
| 1 | 10 | false | false | -1 |
| 2 | 11 | true | true | 2 |

## 4. First occurrence

Traverse forward and break after the first match.

### Example 1: Failed payment

```javascript
const payments = ["paid", "failed", "paid", "failed"];
let first = -1;
for (let i = 0; i < payments.length; i++) {
  if (payments[i] === "failed") {
    first = i;
    break;
  }
}
console.log(first); // 1
```

| i | Payment | Match | first |
|---|---|---|---|
| 0 | paid | false | -1 |
| 1 | failed | true | 1 |

### Example 2: Low stock

```javascript
const stock = [15, 8, 3, 2, 10];
let firstLow = -1;
for (let i = 0; i < stock.length; i++) {
  if (stock[i] < 5) {
    firstLow = i;
    break;
  }
}
console.log(firstLow); // 2
```

`stock[2] < 5` becomes `3 < 5`, true. Later lower values are not examined.

| i | Stock | Match | firstLow |
|---|---|---|---|
| 0 | 15 | false | -1 |
| 1 | 8 | false | -1 |
| 2 | 3 | true | 2 |

### Example 3: Qualifying application

```javascript
const applications = [
  { name: "John", income: 25000, debt: 0 },
  { name: "Mary", income: 45000, debt: 5000 },
  { name: "Peter", income: 35000, debt: 0 },
  { name: "Jane", income: 50000, debt: 0 }
];
let firstQualified = null;
for (let i = 0; i < applications.length; i++) {
  const current = applications[i];
  if (current.income >= 30000 && current.debt === 0) {
    firstQualified = current;
    break;
  }
}
console.log(firstQualified.name); // Peter
```

For Mary, `true && false` is false. For Peter, `true && true` is true. Check for null before accessing the result in production.

| i | Name | Income OK | No debt | Match |
|---|---|---|---|---|
| 0 | John | false | true | false |
| 1 | Mary | true | false | false |
| 2 | Peter | true | true | true |

## 5. Last occurrence

Traverse forward without break, or backward with break.

### Example 1: Failed transaction

```javascript
const transactions = ["success", "failed", "success", "failed"];
let last = -1;
for (let i = 0; i < transactions.length; i++) {
  if (transactions[i] === "failed") {
    last = i;
  }
}
console.log(last); // 3
```

| i | Transaction | Match | Before | After |
|---|---|---|---|---|
| 0 | success | false | -1 | -1 |
| 1 | failed | true | -1 | 1 |
| 2 | success | false | 1 | 1 |
| 3 | failed | true | 1 | 3 |

### Example 2: Last available seat

```javascript
const seats = ["taken", "free", "free", "taken"];
let lastFree = -1;
for (let i = seats.length - 1; i >= 0; i--) {
  if (seats[i] === "free") {
    lastFree = i;
    break;
  }
}
console.log(lastFree); // 2
```

`seats.length - 1` is 3. `i >= 0` includes index zero; `i--` moves backward.

| i | Seat | Match | lastFree |
|---|---|---|---|
| 3 | taken | false | -1 |
| 2 | free | true | 2 |

### Example 3: Recent successful login

```javascript
const logs = [
  { user: "John", time: "08:00", success: true },
  { user: "Mary", time: "09:00", success: true },
  { user: "John", time: "10:00", success: true },
  { user: "John", time: "11:00", success: false }
];
let latest = null;
for (let i = logs.length - 1; i >= 0; i--) {
  const log = logs[i];
  if (log.user === "John" && log.success) {
    latest = log;
    break;
  }
}
console.log(latest.time); // 10:00
```

At index 3, `true && false` is false; at index 2, `true && true` is true. This finds the most recent login because the input is chronological.

| i | User | Time | Success | Match |
|---|---|---|---|---|
| 3 | John | 11:00 | false | false |
| 2 | John | 10:00 | true | true |

## 6. All occurrences

Collect every match without break. Declare the result array outside the loop.

### Example 1: Absence indexes

```javascript
const attendance = ["present", "absent", "present", "absent", "absent"];
const indexes = [];
for (let i = 0; i < attendance.length; i++) {
  if (attendance[i] === "absent") {
    indexes[indexes.length] = i;
  }
}
console.log(indexes); // [1, 3, 4]
```

`indexes[indexes.length] = i` appends without push. Initially length is 0, so `indexes[0] = 1`. The next match writes `indexes[1] = 3`. Const permits changing array contents.

| i | Attendance | Match | indexes |
|---|---|---|---|
| 0 | present | false | [] |
| 1 | absent | true | [1] |
| 2 | present | false | [1] |
| 3 | absent | true | [1, 3] |
| 4 | absent | true | [1, 3, 4] |

### Example 2: Overdue invoices

```javascript
const invoices = [
  { amount: 500, overdue: true },
  { amount: 800, overdue: false },
  { amount: 1200, overdue: true },
  { amount: 300, overdue: false }
];
const overdueAmounts = [];
for (let i = 0; i < invoices.length; i++) {
  const invoice = invoices[i];
  if (invoice.overdue) {
    overdueAmounts[overdueAmounts.length] = invoice.amount;
  }
}
console.log(overdueAmounts); // [500, 1200]
```

At index 2, `invoice.overdue` is true, so `overdueAmounts[1] = 1200`. Collect the property rather than the entire object.

| i | Amount | Overdue | Result |
|---|---|---|---|
| 0 | 500 | true | [500] |
| 1 | 800 | false | [500] |
| 2 | 1200 | true | [500, 1200] |
| 3 | 300 | false | [500, 1200] |

### Example 3: Matching products

```javascript
const products = [
  { name: "Mouse", category: "electronics", price: 800, stock: 5 },
  { name: "Monitor", category: "electronics", price: 15000, stock: 3 },
  { name: "Chair", category: "furniture", price: 4000, stock: 4 },
  { name: "Keyboard", category: "electronics", price: 2500, stock: 0 },
  { name: "Speaker", category: "electronics", price: 3500, stock: 2 }
];
const matches = [];
for (let i = 0; i < products.length; i++) {
  const product = products[i];
  if (
    product.category === "electronics" &&
    product.price <= 5000 &&
    product.stock > 0
  ) {
    matches[matches.length] = product.name;
  }
}
console.log(matches); // ["Mouse", "Speaker"]
```

For Speaker, `"electronics" === "electronics" && 3500 <= 5000 && 2 > 0` becomes `true && true && true`, true.

| i | Product | Category OK | Price OK | Stock OK | Matches |
|---|---|---|---|---|---|
| 0 | Mouse | true | true | true | [Mouse] |
| 1 | Monitor | true | false | true | [Mouse] |
| 2 | Chair | false | true | true | [Mouse] |
| 3 | Keyboard | true | true | false | [Mouse] |
| 4 | Speaker | true | true | true | [Mouse, Speaker] |

The table shows logical truth values; JavaScript short-circuits && after a false operand.

## Summary

| Pattern | Store | Update | Break? |
|---|---|---|---|
| Minimum | Value or object | Smaller value | No |
| Maximum | Value or object | Larger value | No |
| Find value | Element | Match | Yes |
| Find index | i | Match | Yes |
| First occurrence | Value or index | First match | Yes |
| Last occurrence forward | Value or index | Every match | No |
| Last occurrence backward | Value or index | First reverse match | Yes |
| All occurrences | Array | Append every match | No |

Worst-case time O(n). Single-result extra space O(1); all occurrences up to O(n).

Next: Part 2 - Boolean flags.
