# Part 2: Boolean Flags in JavaScript Loops

**Previous:** Part 1 - Searching and extreme values  
**Next:** Part 3 - Data collection and organization

## Table of contents

1. Introduction to Boolean flags
2. Existence checking
3. Any-match checking
4. All-match checking
5. No-match checking
6. Comparing Boolean flag patterns
7. Variable initialization and placement
8. Common mistakes
9. Practice exercises with solutions
10. Summary and pattern selection

# 1. Introduction to Boolean flags

A Boolean flag is a variable that stores either `true` or `false` to represent a condition, situation, status or result. It allows a program to remember whether something has happened during the execution of a loop.

```javascript
const stock = [12, 8, 0, 15];
let outOfStock = false;
for (let i = 0; i < stock.length; i++) {
  if (stock[i] === 0) {
    outOfStock = true;
    break;
  }
}
console.log(outOfStock); // true
```

Initialize the flag, examine each element, update the flag when the condition succeeds, and consume the result after the loop. The flag is outside the loop so that it retains its value.

| Pattern | Question being answered |
|---|---|
| Existence checking | Does a particular value exist? |
| Any-match checking | Does at least one element satisfy a condition? |
| All-match checking | Does every element satisfy a condition? |
| No-match checking | Does no element satisfy a condition? |

# 2. Existence checking

Existence checking determines whether a particular value, record or entity exists within a collection. Unlike ordinary searching, it does not need to return the matching element or its index.

```javascript
let exists = false;
for (let i = 0; i < items.length; i++) {
  if (items[i] === target) {
    exists = true;
    break;
  }
}
```

## Example 1: Checking whether a product exists

**Difficulty:** Beginner

Determine whether product code 103 exists.

```javascript
const codes = [101, 105, 103, 108];
const target = 103;
let exists = false;
for (let i = 0; i < codes.length; i++) {
  if (codes[i] === target) {
    exists = true;
    break;
  }
}
console.log(exists);
```

Output: `true`.

`let i = 0` begins at the first element; `i < codes.length` prevents invalid access; `i++` advances the index. `let` permits reassignment. Strict equality compares value and type. At index 2:

```javascript
codes[i] === target
codes[2] === 103
103 === 103
true
```

| i | codes[i] | Target | Match? | Flag before | Flag after |
|---:|---:|---:|---|---|---|
| 0 | 101 | 103 | false | false | false |
| 1 | 105 | 103 | false | false | false |
| 2 | 103 | 103 | true | false | true |

Index 3 is not visited because `break` terminates the loop.

## Example 2: Preventing duplicate usernames

**Difficulty:** Intermediate

```javascript
const usernames = ["john", "peter", "mary", "jane"];
const newUsername = "mary";
let usernameExists = false;
for (let i = 0; i < usernames.length; i++) {
  if (usernames[i] === newUsername) {
    usernameExists = true;
    break;
  }
}
if (usernameExists) {
  console.log("Username already exists");
} else {
  console.log("Username is available");
}
```

Output: `Username already exists`.

At index 2, `usernames[2] === "mary"` becomes `"mary" === "mary"`, which is true. `if (usernameExists)` is equivalent here to `if (usernameExists === true)`. String comparison is case-sensitive; normalize both strings if case-insensitive comparison is required.

| i | Username | Match? | usernameExists |
|---:|---|---|---|
| 0 | john | false | false |
| 1 | peter | false | false |
| 2 | mary | true | true |

## Example 3: Checking whether an employee record exists

**Difficulty:** Advanced

```javascript
const employees = [
  { id: 101, department: "Sales" },
  { id: 102, department: "Finance" },
  { id: 103, department: "IT" },
  { id: 102, department: "IT" }
];
const targetId = 102;
const targetDepartment = "IT";
let employeeExists = false;
for (let i = 0; i < employees.length; i++) {
  const employee = employees[i];
  if (employee.id === targetId && employee.department === targetDepartment) {
    employeeExists = true;
    break;
  }
}
console.log(employeeExists);
```

Output: `true`.

`employee` is temporary and belongs inside the loop. At index 1, `102 === 102 && "Finance" === "IT"` becomes `true && false`, then false. At index 3, both comparisons are true. Logical AND requires both conditions.

| i | ID | Department | ID matches | Department matches | Flag after |
|---:|---:|---|---|---|---|
| 0 | 101 | Sales | false | false | false |
| 1 | 102 | Finance | true | false | false |
| 2 | 103 | IT | false | true | false |
| 3 | 102 | IT | true | true | true |

The table shows logical truth; `&&` skips its second operand when the first is false. Worst-case time O(n), additional space O(1).

# 3. Any-match checking

Any-match checking determines whether at least one element satisfies a condition. Initialize false, set true on the first match, and break.

## Example 1: Checking for low-stock products

```javascript
const stock = [12, 8, 3, 15];
let hasLowStock = false;
for (let i = 0; i < stock.length; i++) {
  if (stock[i] < 5) {
    hasLowStock = true;
    break;
  }
}
console.log(hasLowStock);
```

Output: `true`. At index 0, `12 < 5` is false. At index 2, `stock[2] < 5` becomes `3 < 5`, then true. The condition describes the current element; the flag remembers whether it has ever succeeded.

| i | Stock | Stock < 5 | Flag before | Flag after |
|---:|---:|---|---|---|
| 0 | 12 | false | false | false |
| 1 | 8 | false | false | false |
| 2 | 3 | true | false | true |

## Example 2: Checking for overdue invoices

```javascript
const invoices = [
  { amount: 500, daysOverdue: 10, paid: false },
  { amount: 800, daysOverdue: 45, paid: true },
  { amount: 1200, daysOverdue: 35, paid: false },
  { amount: 300, daysOverdue: 5, paid: false }
];
let hasOverdueInvoice = false;
for (let i = 0; i < invoices.length; i++) {
  const invoice = invoices[i];
  if (invoice.daysOverdue > 30 && !invoice.paid) {
    hasOverdueInvoice = true;
    break;
  }
}
if (hasOverdueInvoice) {
  console.log("Payment reminder required");
} else {
  console.log("No payment reminder required");
}
```

Output: `Payment reminder required`. The NOT operator reverses a Boolean. At index 1, `45 > 30 && !true` becomes `true && false`, then false. At index 2, `35 > 30 && !false` becomes `true && true`, then true.

| i | Days overdue | Paid | Above 30 days? | Unpaid? | Match | Flag after |
|---:|---:|---|---|---|---|---|
| 0 | 10 | false | false | true | false | false |
| 1 | 45 | true | true | false | false | false |
| 2 | 35 | false | true | true | true | true |

## Example 3: Detecting suspicious transactions

```javascript
const transactions = [
  { amount: 20000, knownDevice: true, attempts: 1 },
  { amount: 70000, knownDevice: true, attempts: 2 },
  { amount: 15000, knownDevice: false, attempts: 4 },
  { amount: 90000, knownDevice: false, attempts: 1 }
];
let requiresReview = false;
for (let i = 0; i < transactions.length; i++) {
  const transaction = transactions[i];
  const highRiskAmount = transaction.amount > 50000 && !transaction.knownDevice;
  const repeatedAttempts = transaction.attempts > 3;
  if (highRiskAmount || repeatedAttempts) {
    requiresReview = true;
    break;
  }
}
console.log(requiresReview);
```

Output: `true`. Break complex conditions into smaller Boolean expressions. At index 2, `15000 > 50000 && !false` is false; `4 > 3` is true; `false || true` is true. OR requires at least one true operand. Overall state belongs outside the loop; temporary per-element state usually belongs inside.

| i | Amount | Known device | Attempts | High-risk amount | Repeated attempts | Flag after |
|---:|---:|---|---:|---|---|---|
| 0 | 20000 | true | 1 | false | false | false |
| 1 | 70000 | true | 2 | false | false | false |
| 2 | 15000 | false | 4 | false | true | true |

# 4. All-match checking

Every element must satisfy the condition. Initialize true, search for a counterexample, set false and break at the first violation.

## Example 1: Checking whether all students passed

```javascript
const scores = [65, 72, 48, 81];
let allPassed = true;
for (let i = 0; i < scores.length; i++) {
  if (scores[i] < 50) {
    allPassed = false;
    break;
  }
}
console.log(allPassed);
```

Output: `false`. For valid numeric scores, the requirement `scores[i] >= 50` is violated by `scores[i] < 50`. At index 2, `48 < 50` is true, so the flag becomes false.

| i | Score | Passed? | Violation? | Flag before | Flag after |
|---:|---:|---|---|---|---|
| 0 | 65 | true | false | true | true |
| 1 | 72 | true | false | true | true |
| 2 | 48 | false | true | true | false |

## Example 2: Checking whether an order can be fulfilled

```javascript
const order = [
  { name: "Keyboard", requested: 2, stock: 5 },
  { name: "Mouse", requested: 4, stock: 4 },
  { name: "Monitor", requested: 3, stock: 2 },
  { name: "Speaker", requested: 1, stock: 8 }
];
let canFulfillOrder = true;
for (let i = 0; i < order.length; i++) {
  const product = order[i];
  if (product.stock < product.requested) {
    canFulfillOrder = false;
    break;
  }
}
if (canFulfillOrder) {
  console.log("Order approved");
} else {
  console.log("Insufficient stock");
}
```

Output: `Insufficient stock`. For Mouse, `4 < 4` is false, so stock is sufficient. For Monitor, `2 < 3` is true, so the entire order cannot be fulfilled.

| i | Product | Requested | Stock | Insufficient? | Flag after |
|---:|---|---:|---:|---|---|
| 0 | Keyboard | 2 | 5 | false | true |
| 1 | Mouse | 4 | 4 | false | true |
| 2 | Monitor | 3 | 2 | true | false |

## Example 3: Validating employee training requirements

```javascript
const employees = [
  { name: "John", completed: true, score: 85, certified: true },
  { name: "Mary", completed: true, score: 75, certified: true },
  { name: "Peter", completed: true, score: 90, certified: false },
  { name: "Jane", completed: true, score: 80, certified: true }
];
let allQualified = true;
for (let i = 0; i < employees.length; i++) {
  const employee = employees[i];
  const qualified = employee.completed && employee.score >= 70 && employee.certified;
  if (!qualified) {
    allQualified = false;
    break;
  }
}
console.log(allQualified);
```

Output: `false`. For Peter, `true && 90 >= 70 && false` becomes `true && true && false`, then false. `!qualified` becomes `!false`, then true. De Morgan's law: `!(A && B && C)` is equivalent to `!A || !B || !C`.

| i | Employee | Completed | Score OK | Certified | qualified | allQualified |
|---:|---|---|---|---|---|---|
| 0 | John | true | true | true | true | true |
| 1 | Mary | true | true | true | true | true |
| 2 | Peter | true | true | false | false | false |

An empty array produces true because no element violates the condition (vacuous truth). Worst-case time O(n), additional space O(1).

# 5. No-match checking

Determine whether zero elements satisfy an unwanted condition. Initialize true; set false and break when an unwanted match is found.

## Example 1: Checking whether there are no failed payments

```javascript
const payments = ["paid", "paid", "failed", "paid"];
let noFailedPayments = true;
for (let i = 0; i < payments.length; i++) {
  if (payments[i] === "failed") {
    noFailedPayments = false;
    break;
  }
}
console.log(noFailedPayments);
```

Output: `false`. At index 2, `payments[2] === "failed"` becomes `"failed" === "failed"`, then true. The statement that there are no failed payments is false.

| i | Payment | Is failed? | Flag before | Flag after |
|---:|---|---|---|---|
| 0 | paid | false | true | true |
| 1 | paid | false | true | true |
| 2 | failed | true | true | false |

## Example 2: Checking for expired products

```javascript
const products = [
  { name: "Product A", daysRemaining: 30 },
  { name: "Product B", daysRemaining: 12 },
  { name: "Product C", daysRemaining: 5 },
  { name: "Product D", daysRemaining: 60 }
];
let noExpiredProducts = true;
for (let i = 0; i < products.length; i++) {
  const product = products[i];
  if (product.daysRemaining <= 0) {
    noExpiredProducts = false;
    break;
  }
}
if (noExpiredProducts) {
  console.log("No expired products found");
} else {
  console.log("Expired products detected");
}
```

Output: `No expired products found`. `30 <= 0` and `5 <= 0` are false. Every element must be examined unless an unwanted match is found.

| i | Product | Days remaining | Expired? | Flag before | Flag after |
|---:|---|---:|---|---|---|
| 0 | Product A | 30 | false | true | true |
| 1 | Product B | 12 | false | true | true |
| 2 | Product C | 5 | false | true | true |
| 3 | Product D | 60 | false | true | true |

## Example 3: Checking for scheduling conflicts

```javascript
const bookings = [
  { start: 9, end: 10 },
  { start: 10, end: 11 },
  { start: 11.5, end: 13 },
  { start: 14, end: 15 }
];
const newStart = 11;
const newEnd = 12;
let noConflict = true;
for (let i = 0; i < bookings.length; i++) {
  const booking = bookings[i];
  const overlaps = newStart < booking.end && newEnd > booking.start;
  if (overlaps) {
    noConflict = false;
    break;
  }
}
if (noConflict) {
  console.log("Booking approved");
} else {
  console.log("Scheduling conflict detected");
}
```

Output: `Scheduling conflict detected`. Two valid same-day intervals overlap when the new start is before the existing end and the new end is after the existing start. Touching boundaries do not overlap. At index 0, `11 < 10 && 12 > 9` is false. At index 1, `11 < 11 && 12 > 10` is false. At index 2, `11 < 13 && 12 > 11.5` is true. The overlap is 11:30 to 12:00.

| i | Start | End | New start < end | New end > start | Overlaps | noConflict |
|---:|---:|---:|---|---|---|---|
| 0 | 9 | 10 | false | true | false | true |
| 1 | 10 | 11 | false | true | false | true |
| 2 | 11.5 | 13 | true | true | true | false |

# 6. Comparing Boolean flag patterns

For `const scores = [65, 80, 45, 90];`:

| Pattern | Question | Result |
|---|---|---|
| Existence | Does score 80 exist? | true |
| Any-match | Is any score at least 80? | true |
| All-match | Are all scores at least 50? | false |
| No-match | Are there no scores below 50? | false |

| Pattern | Initial flag | Look for | Update to | Empty array |
|---|---|---|---|---|
| Existence | false | Specific match | true | false |
| Any-match | false | Qualifying element | true | false |
| All-match | true | Violating element | false | true |
| No-match | true | Unwanted match | false | true |

For a nonempty collection requirement:

```javascript
const stock = [];
let allAvailable = stock.length > 0;
for (let i = 0; i < stock.length; i++) {
  if (stock[i] <= 0) {
    allAvailable = false;
    break;
  }
}
console.log(allAvailable); // false
```

`stock.length > 0` becomes `0 > 0`, then false.

# 7. Variable initialization and placement

Persistent flags belong outside the loop. Temporary conditions belong inside the loop.

```javascript
const scores = [45, 80, 65];
let anyPassed = false;
for (let i = 0; i < scores.length; i++) {
  const passed = scores[i] >= 50;
  if (passed) {
    anyPassed = true;
  }
}
console.log(anyPassed); // true
```

| i | Score | Expression | Temporary passed | Persistent anyPassed |
|---:|---:|---|---|---|
| 0 | 45 | 45 >= 50 | false | false |
| 1 | 80 | 80 >= 50 | true | true |
| 2 | 65 | 65 >= 50 | true | true |

`break` is intentionally omitted to demonstrate persistence.

# 8. Common mistakes

1. Resetting an any-match flag to false on a later nonmatch. For scores `[80,30,40]`, this incorrectly produces false. Remove the else assignment and break on success.
2. Initializing an all-match flag to false. For `[80,90,70]`, this incorrectly produces false. Initialize true and set false only on violation.
3. Declaring the overall flag inside the loop. Accessing it after the loop causes a ReferenceError because `let` is block-scoped.
4. Placing `break` outside the matching condition. This stops the loop after the first element regardless of whether it matches.
5. Confusing assignment with comparison. `if (found = true)` assigns true. Use `if (found === true)` or `if (found)`.

| Operator | Meaning |
|---|---|
| `=` | Assignment |
| `===` | Strict equality |
| `!==` | Strict inequality |
| `!` | Logical negation |

# 9. Practice exercises with solutions

## Exercise 1: Checking whether a number exists

```javascript
const numbers = [12, 7, 19, 4, 25];
let exists = false;
for (let i = 0; i < numbers.length; i++) {
  if (numbers[i] === 10) {
    exists = true;
    break;
  }
}
console.log(exists); // false
```

At index 2, `numbers[2] === 10` becomes `19 === 10`, then false. No match exists.

| i | Number | Match | exists |
|---:|---:|---|---|
| 0 | 12 | false | false |
| 1 | 7 | false | false |
| 2 | 19 | false | false |
| 3 | 4 | false | false |
| 4 | 25 | false | false |

## Exercise 2: Checking for high electricity consumption

```javascript
const consumption = [8, 12, 9, 17, 11];
let hasHighConsumption = false;
for (let i = 0; i < consumption.length; i++) {
  if (consumption[i] > 15) {
    hasHighConsumption = true;
    break;
  }
}
console.log(hasHighConsumption); // true
```

At index 3, `consumption[3] > 15` becomes `17 > 15`, then true.

| i | Consumption | Above 15? | Flag after |
|---:|---:|---|---|
| 0 | 8 | false | false |
| 1 | 12 | false | false |
| 2 | 9 | false | false |
| 3 | 17 | true | true |

## Exercise 3: Validating product prices

```javascript
const prices = [500, 800, 0, 1200];
let allValid = true;
for (let i = 0; i < prices.length; i++) {
  if (prices[i] <= 0) {
    allValid = false;
    break;
  }
}
console.log(allValid); // false
```

The requirement is `prices[i] > 0`; the violation is `prices[i] <= 0`. At index 2, `0 <= 0` is true.

| i | Price | Valid? | Violation? | allValid |
|---:|---:|---|---|---|
| 0 | 500 | true | false | true |
| 1 | 800 | true | false | true |
| 2 | 0 | false | true | false |

## Exercise 4: Checking for blocked customers

```javascript
const customers = [
  { name: "John", blocked: false },
  { name: "Mary", blocked: false },
  { name: "Peter", blocked: false }
];
let noBlockedCustomers = true;
for (let i = 0; i < customers.length; i++) {
  const customer = customers[i];
  if (customer.blocked) {
    noBlockedCustomers = false;
    break;
  }
}
console.log(noBlockedCustomers); // true
```

At index 1, `customers[1].blocked` is false, so the flag remains true.

| i | Customer | Blocked | noBlockedCustomers |
|---:|---|---|---|
| 0 | John | false | true |
| 1 | Mary | false | true |
| 2 | Peter | false | true |

## Exercise 5: Combining multiple Boolean flags

Determine whether any score is at least 80, every score is at least 50, and any score is below 30.

```javascript
const scores = [65, 85, 25, 72];
let hasExcellentScore = false;
let allPassed = true;
let hasVeryLowScore = false;
for (let i = 0; i < scores.length; i++) {
  const score = scores[i];
  if (score >= 80) {
    hasExcellentScore = true;
  }
  if (score < 50) {
    allPassed = false;
  }
  if (score < 30) {
    hasVeryLowScore = true;
  }
}
console.log(hasExcellentScore);
console.log(allPassed);
console.log(hasVeryLowScore);
```

Output: true, false, true. At index 2, `25 >= 80` is false, `25 < 50` is true, and `25 < 30` is true. Each flag represents a separate requirement; breaking after one condition succeeds could prevent other requirements from being evaluated.

| i | Score | hasExcellentScore | allPassed | hasVeryLowScore |
|---|---:|---|---|---|
| Initial | - | false | true | false |
| 0 | 65 | false | true | false |
| 1 | 85 | true | true | false |
| 2 | 25 | true | false | true |
| 3 | 72 | true | false | true |

Advanced optimization: add this condition at the end of the loop body:

```javascript
if (hasExcellentScore && !allPassed && hasVeryLowScore) {
  break;
}
```

At index 2, `true && !false && true` becomes `true && true && true`, then true. All flags have reached irreversible final states.

| i | Score | Excellent | All passed | Very low | Break? |
|---:|---:|---|---|---|---|
| 0 | 65 | false | true | false | No |
| 1 | 85 | true | true | false | No |
| 2 | 25 | true | false | true | Yes |

# 10. Summary and pattern selection

| Requirement keywords | Pattern |
|---|---|
| Exists, contains, present | Existence checking |
| Any, some, at least one | Any-match checking |
| All, every, each must | All-match checking |
| None, no, without any | No-match checking |
| How many | Counting |
| Which element | Searching |
| At which position | Finding an index |
| Collect every matching element | Filtering |

Initialize false when searching for supporting evidence. Initialize true when searching for contradictory evidence. For the same predicate, `noMatch = !anyMatch` and `allMatch = !anyViolation`.

| Plain loop pattern | Built-in equivalent |
|---|---|
| Existence | includes() for ordinary primitive values |
| Any-match | some() |
| All-match | every() |
| No-match | Negated some() |

Built-in methods may handle NaN and sparse arrays differently.

- Declare persistent flags outside the loop.
- Declare temporary per-element conditions inside the loop.
- Initialize existence and any-match flags to false.
- Initialize all-match and no-match flags to true.
- Update only when relevant evidence is discovered.
- Do not reset a completed Boolean result.
- Use break when the final answer is known.
- Use the flag after the loop to make decisions.
- Consider empty collections.
- Select the pattern based on the requirement rather than memorizing code alone.

The fundamental idea behind Boolean flags is remembering information across iterations without needing to collect every value.
