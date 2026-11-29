# JavaScript Plain Loops â€” Practical Loop Patterns

Learn to solve practical problems using plain loops, without array processing methods.

## Table of contents

1. [Repeating operations](#1-repeating-operations)

2. [Generating sequences](#2-generating-sequences)

3. [Collecting values in arrays](#3-collecting-values-in-arrays)

4. [Counting](#4-counting)

5. [Accumulation](#5-accumulation)

6. [Calculating averages](#6-calculating-averages)

7. [Finding minimum and maximum values](#7-finding-minimum-and-maximum-values)

8. [Searching](#8-searching)

9. [Boolean flags](#9-boolean-flags)

10. [Filtering](#10-filtering)

11. [Transforming values](#11-transforming-values)

12. [Partitioning](#12-partitioning)

13. [Combining loop patterns](#13-combining-loop-patterns)

14. [Recognizing and selecting loop patterns](#14-recognizing-and-selecting-loop-patterns)

15. [Interactive loop pattern practice (static equivalent)](#15-interactive-loop-pattern-practice-static-equivalent)

16. [Mastering variable placement](#16-mastering-variable-placement)

17. [Applying patterns to different plain loops](#17-applying-patterns-to-different-plain-loops)

18. [Common mistakes](#18-common-mistakes)

19. [Master reference sheet](#19-master-reference-sheet)

## 1. Repeating operations

Repeat an action a fixed number of times or once for each item.

### Example 1.1 â€” Payment reminders

**Problem:** Payment reminders. Use a plain loop to produce the required result.

**Solution:**

```javascript
for (let i = 0; i < 3; i++) {
  console.log("Payment reminder");
}
```

**Output:**

```text
Payment reminder
Payment reminder
Payment reminder
```

**Detailed code explanation and expression decomposition:**

i starts at zero; i < 3 allows three iterations; i++ advances the counter.

- `i = 0` initializes the loop variable; `i < 3` is checked before each iteration; `i++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | i |
| --- | --- | --- |
| 1 | Iteration â€” before | `0` |
| 2 | Iteration â€” after | `0` |
| 3 | Iteration â€” before | `1` |
| 4 | Iteration â€” after | `1` |
| 5 | Iteration â€” before | `2` |
| 6 | Iteration â€” after | `2` |
| 7 | Final state | â€” |

The final state is shown in the output above.

### Example 1.2 â€” Processing orders

**Problem:** Processing orders. Use a plain loop to produce the required result.

**Solution:**

```javascript
const orders = ["ORD101", "ORD102", "ORD103"];
for (let i = 0; i < orders.length; i++) {
  console.log(orders[i]);
}
```

**Output:**

```text
ORD101
ORD102
ORD103
```

**Detailed code explanation and expression decomposition:**

orders.length is the number of orders; orders[i] accesses the current order.

- `i = 0` initializes the loop variable; `i < orders.length` is checked before each iteration; `i++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | orders[i] | i |
| --- | --- | --- | --- |
| 1 | Iteration â€” before | `"ORD101"` | `0` |
| 2 | Iteration â€” after | `"ORD101"` | `0` |
| 3 | Iteration â€” before | `"ORD102"` | `1` |
| 4 | Iteration â€” after | `"ORD102"` | `1` |
| 5 | Iteration â€” before | `"ORD103"` | `2` |
| 6 | Iteration â€” after | `"ORD103"` | `2` |
| 7 | Final state | â€” | â€” |

The final state is shown in the output above.

### Example 1.3 â€” Warehouse shelves

**Problem:** Warehouse shelves. Use a plain loop to produce the required result.

**Solution:**

```javascript
for (let aisle = 1; aisle <= 3; aisle++) {
  for (let shelf = 1; shelf <= 2; shelf++) {
    console.log(aisle, shelf);
  }
}
```

**Output:**

```text
1 1
1 2
2 1
2 2
3 1
3 2
```

**Detailed code explanation and expression decomposition:**

The inner loop restarts for each aisle. Three aisles multiplied by two shelves gives six operations.

- `aisle = 1` initializes the loop variable; `aisle <= 3` is checked before each iteration; `aisle++` advances it after the body.

- `shelf = 1` initializes the loop variable; `shelf <= 2` is checked before each iteration; `shelf++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | aisle | shelf |
| --- | --- | --- | --- |
| 1 | Loop 1 â€” before | `1` | â€” |
| 2 | Loop 2 â€” before | `1` | `1` |
| 3 | Loop 2 â€” after | `1` | `1` |
| 4 | Loop 2 â€” before | `1` | `2` |
| 5 | Loop 2 â€” after | `1` | `2` |
| 6 | Loop 1 â€” after | `1` | â€” |
| 7 | Loop 1 â€” before | `2` | â€” |
| 8 | Loop 2 â€” before | `2` | `1` |
| 9 | Loop 2 â€” after | `2` | `1` |
| 10 | Loop 2 â€” before | `2` | `2` |
| 11 | Loop 2 â€” after | `2` | `2` |
| 12 | Loop 1 â€” after | `2` | â€” |
| 13 | Loop 1 â€” before | `3` | â€” |
| 14 | Loop 2 â€” before | `3` | `1` |
| 15 | Loop 2 â€” after | `3` | `1` |
| 16 | Loop 2 â€” before | `3` | `2` |
| 17 | Loop 2 â€” after | `3` | `2` |
| 18 | Loop 1 â€” after | `3` | â€” |
| 19 | Final state | â€” | â€” |

The final state is shown in the output above.

---

## 2. Generating sequences

Generate values using a predictable rule.

### Example 2.1 â€” Invoice numbers

**Problem:** Invoice numbers. Use a plain loop to produce the required result.

**Solution:**

```javascript
for (let i = 1001; i <= 1005; i++) {
  console.log(i);
}
```

**Output:**

```text
1001
1002
1003
1004
1005
```

**Detailed code explanation and expression decomposition:**

The counter itself is the invoice number. The inclusive upper bound includes 1005.

- `i = 1001` initializes the loop variable; `i <= 1005` is checked before each iteration; `i++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | i |
| --- | --- | --- |
| 1 | Iteration â€” before | `1001` |
| 2 | Iteration â€” after | `1001` |
| 3 | Iteration â€” before | `1002` |
| 4 | Iteration â€” after | `1002` |
| 5 | Iteration â€” before | `1003` |
| 6 | Iteration â€” after | `1003` |
| 7 | Iteration â€” before | `1004` |
| 8 | Iteration â€” after | `1004` |
| 9 | Iteration â€” before | `1005` |
| 10 | Iteration â€” after | `1005` |
| 11 | Final state | â€” |

The final state is shown in the output above.

### Example 2.2 â€” Appointment times

**Problem:** Appointment times. Use a plain loop to produce the required result.

**Solution:**

```javascript
for (let minutes = 0; minutes <= 120; minutes += 30) {
  const hour = 9 + Math.floor(minutes / 60);
  const minute = minutes % 60;
  console.log(`${hour}:${minute === 0 ? "00" : minute}`);
}
```

**Output:**

```text
9:00
9:30
10:00
10:30
11:00
```

**Detailed code explanation and expression decomposition:**

minutes / 60 converts elapsed minutes to hours; Math.floor removes the fractional part. The remainder gives minutes within the hour. The ternary formats zero as 00.

- `minutes = 0` initializes the loop variable; `minutes <= 120` is checked before each iteration; `minutes += 30` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | minutes | hour | minute |
| --- | --- | --- | --- | --- |
| 1 | Iteration â€” before | `0` | â€” | â€” |
| 2 | Iteration â€” after | `0` | `9` | `0` |
| 3 | Iteration â€” before | `30` | â€” | â€” |
| 4 | Iteration â€” after | `30` | `9` | `30` |
| 5 | Iteration â€” before | `60` | â€” | â€” |
| 6 | Iteration â€” after | `60` | `10` | `0` |
| 7 | Iteration â€” before | `90` | â€” | â€” |
| 8 | Iteration â€” after | `90` | `10` | `30` |
| 9 | Iteration â€” before | `120` | â€” | â€” |
| 10 | Iteration â€” after | `120` | `11` | `0` |
| 11 | Final state | â€” | â€” | â€” |

The final state is shown in the output above.

### Example 2.3 â€” Employee rotation

**Problem:** Employee rotation. Use a plain loop to produce the required result.

**Solution:**

```javascript
const employees = ["John", "Mary", "Peter"];
for (let i = 0; i < 7; i++) {
  const position = i % employees.length;
  console.log(employees[position]);
}
```

**Output:**

```text
John
Mary
Peter
John
Mary
Peter
John
```

**Detailed code explanation and expression decomposition:**

The remainder of i divided by 3 cycles through 0, 1, 2. employees[position] retrieves the corresponding employee.

- `i = 0` initializes the loop variable; `i < 7` is checked before each iteration; `i++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | i | position |
| --- | --- | --- | --- |
| 1 | Iteration â€” before | `0` | â€” |
| 2 | Iteration â€” after | `0` | `0` |
| 3 | Iteration â€” before | `1` | â€” |
| 4 | Iteration â€” after | `1` | `1` |
| 5 | Iteration â€” before | `2` | â€” |
| 6 | Iteration â€” after | `2` | `2` |
| 7 | Iteration â€” before | `3` | â€” |
| 8 | Iteration â€” after | `3` | `0` |
| 9 | Iteration â€” before | `4` | â€” |
| 10 | Iteration â€” after | `4` | `1` |
| 11 | Iteration â€” before | `5` | â€” |
| 12 | Iteration â€” after | `5` | `2` |
| 13 | Iteration â€” before | `6` | â€” |
| 14 | Iteration â€” after | `6` | `0` |
| 15 | Final state | â€” | â€” |

The final state is shown in the output above.

---

## 3. Collecting values in arrays

Keep generated or extracted values for later use. Declare the result outside the loop.

### Example 3.1 â€” Ticket numbers

**Problem:** Ticket numbers. Use a plain loop to produce the required result.

**Solution:**

```javascript
const tickets = [];
for (let i = 1; i <= 5; i++) {
  tickets[tickets.length] = i;
}
console.log(tickets);
```

**Output:**

```text
[ 1, 2, 3, 4, 5 ]
```

**Detailed code explanation and expression decomposition:**

tickets.length is the next free index. Assignment adds a value without push().

- `i = 1` initializes the loop variable; `i <= 5` is checked before each iteration; `i++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | tickets | i |
| --- | --- | --- | --- |
| 1 | Iteration â€” before | `[]` | `1` |
| 2 | Iteration â€” after | `[1]` | `1` |
| 3 | Iteration â€” before | `[1]` | `2` |
| 4 | Iteration â€” after | `[1,2]` | `2` |
| 5 | Iteration â€” before | `[1,2]` | `3` |
| 6 | Iteration â€” after | `[1,2,3]` | `3` |
| 7 | Iteration â€” before | `[1,2,3]` | `4` |
| 8 | Iteration â€” after | `[1,2,3,4]` | `4` |
| 9 | Iteration â€” before | `[1,2,3,4]` | `5` |
| 10 | Iteration â€” after | `[1,2,3,4,5]` | `5` |
| 11 | Final state | `[1,2,3,4,5]` | â€” |

The final state is shown in the output above.

### Example 3.2 â€” Extracting prices

**Problem:** Extracting prices. Use a plain loop to produce the required result.

**Solution:**

```javascript
const products = [{name:"Bread",price:60},{name:"Milk",price:80},{name:"Rice",price:150}];
const prices = [];
for (let i = 0; i < products.length; i++) {
  prices[prices.length] = products[i].price;
}
console.log(prices);
```

**Output:**

```text
[ 60, 80, 150 ]
```

**Detailed code explanation and expression decomposition:**

products[i] selects an object; .price extracts its price; prices.length selects the insertion index.

- `i = 0` initializes the loop variable; `i < products.length` is checked before each iteration; `i++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | products[i] | prices | i |
| --- | --- | --- | --- | --- |
| 1 | Iteration â€” before | `{"name":"Bread","price":60}` | `[]` | `0` |
| 2 | Iteration â€” after | `{"name":"Bread","price":60}` | `[60]` | `0` |
| 3 | Iteration â€” before | `{"name":"Milk","price":80}` | `[60]` | `1` |
| 4 | Iteration â€” after | `{"name":"Milk","price":80}` | `[60,80]` | `1` |
| 5 | Iteration â€” before | `{"name":"Rice","price":150}` | `[60,80]` | `2` |
| 6 | Iteration â€” after | `{"name":"Rice","price":150}` | `[60,80,150]` | `2` |
| 7 | Final state | â€” | `[60,80,150]` | â€” |

The final state is shown in the output above.

### Example 3.3 â€” Flattening transactions

**Problem:** Flattening transactions. Use a plain loop to produce the required result.

**Solution:**

```javascript
const days = [[100,200],[300],[150,250]];
const transactions = [];
for (let i = 0; i < days.length; i++) {
  for (let j = 0; j < days[i].length; j++) {
    transactions[transactions.length] = days[i][j];
  }
}
console.log(transactions);
```

**Output:**

```text
[ 100, 200, 300, 150, 250 ]
```

**Detailed code explanation and expression decomposition:**

days[i] selects a day; days[i][j] selects a transaction within that day. The result persists across both loops.

- `i = 0` initializes the loop variable; `i < days.length` is checked before each iteration; `i++` advances it after the body.

- `j = 0` initializes the loop variable; `j < days[i].length` is checked before each iteration; `j++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | days[i] | transactions | i | j |
| --- | --- | --- | --- | --- | --- |
| 1 | Loop 1 â€” before | `[100,200]` | `[]` | `0` | â€” |
| 2 | Loop 2 â€” before | `[100,200]` | `[]` | `0` | `0` |
| 3 | Loop 2 â€” after | `[100,200]` | `[100]` | `0` | `0` |
| 4 | Loop 2 â€” before | `[100,200]` | `[100]` | `0` | `1` |
| 5 | Loop 2 â€” after | `[100,200]` | `[100,200]` | `0` | `1` |
| 6 | Loop 1 â€” after | `[100,200]` | `[100,200]` | `0` | â€” |
| 7 | Loop 1 â€” before | `[300]` | `[100,200]` | `1` | â€” |
| 8 | Loop 2 â€” before | `[300]` | `[100,200]` | `1` | `0` |
| 9 | Loop 2 â€” after | `[300]` | `[100,200,300]` | `1` | `0` |
| 10 | Loop 1 â€” after | `[300]` | `[100,200,300]` | `1` | â€” |
| 11 | Loop 1 â€” before | `[150,250]` | `[100,200,300]` | `2` | â€” |
| 12 | Loop 2 â€” before | `[150,250]` | `[100,200,300]` | `2` | `0` |
| 13 | Loop 2 â€” after | `[150,250]` | `[100,200,300,150]` | `2` | `0` |
| 14 | Loop 2 â€” before | `[150,250]` | `[100,200,300,150]` | `2` | `1` |
| 15 | Loop 2 â€” after | `[150,250]` | `[100,200,300,150,250]` | `2` | `1` |
| 16 | Loop 1 â€” after | `[150,250]` | `[100,200,300,150,250]` | `2` | â€” |
| 17 | Final state | â€” | `[100,200,300,150,250]` | â€” | â€” |

The final state is shown in the output above.

---

## 4. Counting

Count how many items satisfy a condition. Initialize a counter to zero.

### Example 4.1 â€” Completed orders

**Problem:** Completed orders. Use a plain loop to produce the required result.

**Solution:**

```javascript
const statuses = ["completed","pending","completed","completed"];
let count = 0;
for (let i = 0; i < statuses.length; i++) {
  if (statuses[i] === "completed") count++;
}
console.log(count);
```

**Output:**

```text
3
```

**Detailed code explanation and expression decomposition:**

Strict equality tests the status. count++ adds one only when the condition is true.

- `i = 0` initializes the loop variable; `i < statuses.length` is checked before each iteration; `i++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | statuses[i] | count | i |
| --- | --- | --- | --- | --- |
| 1 | Iteration â€” before | `"completed"` | `0` | `0` |
| 2 | Iteration â€” after | `"completed"` | `1` | `0` |
| 3 | Iteration â€” before | `"pending"` | `1` | `1` |
| 4 | Iteration â€” after | `"pending"` | `1` | `1` |
| 5 | Iteration â€” before | `"completed"` | `1` | `2` |
| 6 | Iteration â€” after | `"completed"` | `2` | `2` |
| 7 | Iteration â€” before | `"completed"` | `2` | `3` |
| 8 | Iteration â€” after | `"completed"` | `3` | `3` |
| 9 | Final state | â€” | `3` | â€” |

The final state is shown in the output above.

### Example 4.2 â€” Marks in a range

**Problem:** Marks in a range. Use a plain loop to produce the required result.

**Solution:**

```javascript
const marks = [45,65,80,72,50,90];
let count = 0;
for (let i = 0; i < marks.length; i++) {
  if (marks[i] >= 50 && marks[i] < 80) count++;
}
console.log(count);
```

**Output:**

```text
3
```

**Detailed code explanation and expression decomposition:**

Both comparisons must be true. 50 is included and 80 is excluded.

- `i = 0` initializes the loop variable; `i < marks.length` is checked before each iteration; `i++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | marks[i] | count | i |
| --- | --- | --- | --- | --- |
| 1 | Iteration â€” before | `45` | `0` | `0` |
| 2 | Iteration â€” after | `45` | `0` | `0` |
| 3 | Iteration â€” before | `65` | `0` | `1` |
| 4 | Iteration â€” after | `65` | `1` | `1` |
| 5 | Iteration â€” before | `80` | `1` | `2` |
| 6 | Iteration â€” after | `80` | `1` | `2` |
| 7 | Iteration â€” before | `72` | `1` | `3` |
| 8 | Iteration â€” after | `72` | `2` | `3` |
| 9 | Iteration â€” before | `50` | `2` | `4` |
| 10 | Iteration â€” after | `50` | `3` | `4` |
| 11 | Iteration â€” before | `90` | `3` | `5` |
| 12 | Iteration â€” after | `90` | `3` | `5` |
| 13 | Final state | â€” | `3` | â€” |

The final state is shown in the output above.

### Example 4.3 â€” Stock categories

**Problem:** Stock categories. Use a plain loop to produce the required result.

**Solution:**

```javascript
const stock = [0,5,20,0,8,15];
let empty = 0, low = 0, sufficient = 0;
for (let i = 0; i < stock.length; i++) {
  if (stock[i] === 0) empty++;
  else if (stock[i] < 10) low++;
  else sufficient++;
}
console.log(empty, low, sufficient);
```

**Output:**

```text
2 2 2
```

**Detailed code explanation and expression decomposition:**

The if/else chain assigns each quantity to exactly one category.

- `i = 0` initializes the loop variable; `i < stock.length` is checked before each iteration; `i++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | stock[i] | empty | low | sufficient | i |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Iteration â€” before | `0` | `0` | `0` | `0` | `0` |
| 2 | Iteration â€” after | `0` | `1` | `0` | `0` | `0` |
| 3 | Iteration â€” before | `5` | `1` | `0` | `0` | `1` |
| 4 | Iteration â€” after | `5` | `1` | `1` | `0` | `1` |
| 5 | Iteration â€” before | `20` | `1` | `1` | `0` | `2` |
| 6 | Iteration â€” after | `20` | `1` | `1` | `1` | `2` |
| 7 | Iteration â€” before | `0` | `1` | `1` | `1` | `3` |
| 8 | Iteration â€” after | `0` | `2` | `1` | `1` | `3` |
| 9 | Iteration â€” before | `8` | `2` | `1` | `1` | `4` |
| 10 | Iteration â€” after | `8` | `2` | `2` | `1` | `4` |
| 11 | Iteration â€” before | `15` | `2` | `2` | `1` | `5` |
| 12 | Iteration â€” after | `15` | `2` | `2` | `2` | `5` |
| 13 | Final state | â€” | `2` | `2` | `2` | â€” |

The final state is shown in the output above.

---

## 5. Accumulation

Combine values into a running total, rather than adding one per match.

### Example 5.1 â€” Daily sales

**Problem:** Daily sales. Use a plain loop to produce the required result.

**Solution:**

```javascript
const sales = [100,250,150,300];
let total = 0;
for (let i = 0; i < sales.length; i++) {
  total += sales[i];
}
console.log(total);
```

**Output:**

```text
800
```

**Detailed code explanation and expression decomposition:**

total += sales[i] means total = total + sales[i]. The total must survive each iteration.

- `i = 0` initializes the loop variable; `i < sales.length` is checked before each iteration; `i++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | sales[i] | total | i |
| --- | --- | --- | --- | --- |
| 1 | Iteration â€” before | `100` | `0` | `0` |
| 2 | Iteration â€” after | `100` | `100` | `0` |
| 3 | Iteration â€” before | `250` | `100` | `1` |
| 4 | Iteration â€” after | `250` | `350` | `1` |
| 5 | Iteration â€” before | `150` | `350` | `2` |
| 6 | Iteration â€” after | `150` | `500` | `2` |
| 7 | Iteration â€” before | `300` | `500` | `3` |
| 8 | Iteration â€” after | `300` | `800` | `3` |
| 9 | Final state | â€” | `800` | â€” |

The final state is shown in the output above.

### Example 5.2 â€” Shopping cart

**Problem:** Shopping cart. Use a plain loop to produce the required result.

**Solution:**

```javascript
const cart = [{price:50,quantity:2},{price:120,quantity:3},{price:80,quantity:1}];
let total = 0;
for (let i = 0; i < cart.length; i++) {
  const subtotal = cart[i].price * cart[i].quantity;
  total += subtotal;
}
console.log(total);
```

**Output:**

```text
540
```

**Detailed code explanation and expression decomposition:**

Multiply unit price by quantity first. Add the temporary subtotal to the persistent total.

- `i = 0` initializes the loop variable; `i < cart.length` is checked before each iteration; `i++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | cart[i] | total | i | subtotal |
| --- | --- | --- | --- | --- | --- |
| 1 | Iteration â€” before | `{"price":50,"quantity":2}` | `0` | `0` | â€” |
| 2 | Iteration â€” after | `{"price":50,"quantity":2}` | `100` | `0` | `100` |
| 3 | Iteration â€” before | `{"price":120,"quantity":3}` | `100` | `1` | â€” |
| 4 | Iteration â€” after | `{"price":120,"quantity":3}` | `460` | `1` | `360` |
| 5 | Iteration â€” before | `{"price":80,"quantity":1}` | `460` | `2` | â€” |
| 6 | Iteration â€” after | `{"price":80,"quantity":1}` | `540` | `2` | `80` |
| 7 | Final state | â€” | `540` | â€” | â€” |

The final state is shown in the output above.

### Example 5.3 â€” Running balance

**Problem:** Running balance. Use a plain loop to produce the required result.

**Solution:**

```javascript
const transactions = [500,-200,300,-150];
let balance = 1000;
for (let i = 0; i < transactions.length; i++) {
  balance += transactions[i];
  console.log(balance);
}
```

**Output:**

```text
1500
1300
1600
1450
```

**Detailed code explanation and expression decomposition:**

Negative transactions subtract from the balance. Logging after the update shows the new balance, in either a for or while loop.

- `i = 0` initializes the loop variable; `i < transactions.length` is checked before each iteration; `i++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | transactions[i] | balance | i |
| --- | --- | --- | --- | --- |
| 1 | Iteration â€” before | `500` | `1000` | `0` |
| 2 | Iteration â€” after | `500` | `1500` | `0` |
| 3 | Iteration â€” before | `-200` | `1500` | `1` |
| 4 | Iteration â€” after | `-200` | `1300` | `1` |
| 5 | Iteration â€” before | `300` | `1300` | `2` |
| 6 | Iteration â€” after | `300` | `1600` | `2` |
| 7 | Iteration â€” before | `-150` | `1600` | `3` |
| 8 | Iteration â€” after | `-150` | `1450` | `3` |
| 9 | Final state | â€” | `1450` | â€” |

The final state is shown in the output above.

---

## 6. Calculating averages

Accumulate a numerator and determine the correct denominator.

### Example 6.1 â€” Average marks

**Problem:** Average marks. Use a plain loop to produce the required result.

**Solution:**

```javascript
const marks = [60,80,70,90];
let total = 0;
for (let i = 0; i < marks.length; i++) total += marks[i];
const average = marks.length === 0 ? null : total / marks.length;
console.log(average);
```

**Output:**

```text
75
```

**Detailed code explanation and expression decomposition:**

Divide the sum by the number of marks after the loop. The ternary avoids division by zero.

- `i = 0` initializes the loop variable; `i < marks.length` is checked before each iteration; `i++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | marks[i] | total | i | average |
| --- | --- | --- | --- | --- | --- |
| 1 | Iteration â€” before | `60` | `0` | `0` | â€” |
| 2 | Iteration â€” after | `60` | `60` | `0` | â€” |
| 3 | Iteration â€” before | `80` | `60` | `1` | â€” |
| 4 | Iteration â€” after | `80` | `140` | `1` | â€” |
| 5 | Iteration â€” before | `70` | `140` | `2` | â€” |
| 6 | Iteration â€” after | `70` | `210` | `2` | â€” |
| 7 | Iteration â€” before | `90` | `210` | `3` | â€” |
| 8 | Iteration â€” after | `90` | `300` | `3` | â€” |
| 9 | Final state | â€” | `300` | â€” | `75` |

The final state is shown in the output above.

### Example 6.2 â€” Valid ratings

**Problem:** Valid ratings. Use a plain loop to produce the required result.

**Solution:**

```javascript
const ratings = [5,0,4,3,8,4];
let total = 0, count = 0;
for (let i = 0; i < ratings.length; i++) {
  if (ratings[i] >= 1 && ratings[i] <= 5) {
    total += ratings[i];
    count++;
  }
}
console.log(count === 0 ? null : total / count);
```

**Output:**

```text
4
```

**Detailed code explanation and expression decomposition:**

Only valid ratings contribute to both numerator and denominator.

- `i = 0` initializes the loop variable; `i < ratings.length` is checked before each iteration; `i++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | ratings[i] | total | count | i |
| --- | --- | --- | --- | --- | --- |
| 1 | Iteration â€” before | `5` | `0` | `0` | `0` |
| 2 | Iteration â€” after | `5` | `5` | `1` | `0` |
| 3 | Iteration â€” before | `0` | `5` | `1` | `1` |
| 4 | Iteration â€” after | `0` | `5` | `1` | `1` |
| 5 | Iteration â€” before | `4` | `5` | `1` | `2` |
| 6 | Iteration â€” after | `4` | `9` | `2` | `2` |
| 7 | Iteration â€” before | `3` | `9` | `2` | `3` |
| 8 | Iteration â€” after | `3` | `12` | `3` | `3` |
| 9 | Iteration â€” before | `8` | `12` | `3` | `4` |
| 10 | Iteration â€” after | `8` | `12` | `3` | `4` |
| 11 | Iteration â€” before | `4` | `12` | `3` | `5` |
| 12 | Iteration â€” after | `4` | `16` | `4` | `5` |
| 13 | Final state | â€” | `16` | `4` | â€” |

The final state is shown in the output above.

### Example 6.3 â€” Weighted purchase price

**Problem:** Weighted purchase price. Use a plain loop to produce the required result.

**Solution:**

```javascript
const purchases = [{price:100,quantity:2},{price:150,quantity:3},{price:200,quantity:5}];
let total = 0, quantity = 0;
for (let i = 0; i < purchases.length; i++) {
  total += purchases[i].price * purchases[i].quantity;
  quantity += purchases[i].quantity;
}
console.log(quantity === 0 ? null : total / quantity);
```

**Output:**

```text
165
```

**Detailed code explanation and expression decomposition:**

The denominator is total units, not the number of purchase records.

- `i = 0` initializes the loop variable; `i < purchases.length` is checked before each iteration; `i++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | purchases[i] | total | quantity | i |
| --- | --- | --- | --- | --- | --- |
| 1 | Iteration â€” before | `{"price":100,"quantity":2}` | `0` | `0` | `0` |
| 2 | Iteration â€” after | `{"price":100,"quantity":2}` | `200` | `2` | `0` |
| 3 | Iteration â€” before | `{"price":150,"quantity":3}` | `200` | `2` | `1` |
| 4 | Iteration â€” after | `{"price":150,"quantity":3}` | `650` | `5` | `1` |
| 5 | Iteration â€” before | `{"price":200,"quantity":5}` | `650` | `5` | `2` |
| 6 | Iteration â€” after | `{"price":200,"quantity":5}` | `1650` | `10` | `2` |
| 7 | Final state | â€” | `1650` | `10` | â€” |

The final state is shown in the output above.

---

## 7. Finding minimum and maximum values

Keep the best value encountered so far. For nonempty arrays, initialize from the first item.

### Example 7.1 â€” Cheapest price

**Problem:** Cheapest price. Use a plain loop to produce the required result.

**Solution:**

```javascript
const prices = [450,200,350,150,300];
let min = prices[0];
for (let i = 1; i < prices.length; i++) {
  if (prices[i] < min) min = prices[i];
}
console.log(min);
```

**Output:**

```text
150
```

**Detailed code explanation and expression decomposition:**

Start at index 1 because index 0 is already the initial minimum.

- `i = 1` initializes the loop variable; `i < prices.length` is checked before each iteration; `i++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | prices[i] | min | i |
| --- | --- | --- | --- | --- |
| 1 | Iteration â€” before | `200` | `450` | `1` |
| 2 | Iteration â€” after | `200` | `200` | `1` |
| 3 | Iteration â€” before | `350` | `200` | `2` |
| 4 | Iteration â€” after | `350` | `200` | `2` |
| 5 | Iteration â€” before | `150` | `200` | `3` |
| 6 | Iteration â€” after | `150` | `150` | `3` |
| 7 | Iteration â€” before | `300` | `150` | `4` |
| 8 | Iteration â€” after | `300` | `150` | `4` |
| 9 | Final state | â€” | `150` | â€” |

The final state is shown in the output above.

### Example 7.2 â€” Temperature extremes

**Problem:** Temperature extremes. Use a plain loop to produce the required result.

**Solution:**

```javascript
const temperatures = [-8,-3,-12,-1,-6];
let min = temperatures[0], max = temperatures[0];
for (let i = 1; i < temperatures.length; i++) {
  if (temperatures[i] < min) min = temperatures[i];
  if (temperatures[i] > max) max = temperatures[i];
}
console.log(min,max);
```

**Output:**

```text
-12 -1
```

**Detailed code explanation and expression decomposition:**

Two independent comparisons maintain both extremes. Starting max at zero would be incorrect for all-negative data.

- `i = 1` initializes the loop variable; `i < temperatures.length` is checked before each iteration; `i++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | temperatures[i] | min | max | i |
| --- | --- | --- | --- | --- | --- |
| 1 | Iteration â€” before | `-3` | `-8` | `-8` | `1` |
| 2 | Iteration â€” after | `-3` | `-8` | `-3` | `1` |
| 3 | Iteration â€” before | `-12` | `-8` | `-3` | `2` |
| 4 | Iteration â€” after | `-12` | `-12` | `-3` | `2` |
| 5 | Iteration â€” before | `-1` | `-12` | `-3` | `3` |
| 6 | Iteration â€” after | `-1` | `-12` | `-1` | `3` |
| 7 | Iteration â€” before | `-6` | `-12` | `-1` | `4` |
| 8 | Iteration â€” after | `-6` | `-12` | `-1` | `4` |
| 9 | Final state | â€” | `-12` | `-1` | â€” |

The final state is shown in the output above.

### Example 7.3 â€” Best employee

**Problem:** Best employee. Use a plain loop to produce the required result.

**Solution:**

```javascript
const employees = [{name:"John",sales:500},{name:"Mary",sales:900},{name:"Peter",sales:700}];
let best = employees[0];
for (let i = 1; i < employees.length; i++) {
  if (employees[i].sales > best.sales) best = employees[i];
}
console.log(best);
```

**Output:**

```text
{ name: 'Mary', sales: 900 }
```

**Detailed code explanation and expression decomposition:**

Compare the sales property but retain the entire employee object. Strict > preserves the first employee in a tie.

- `i = 1` initializes the loop variable; `i < employees.length` is checked before each iteration; `i++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | employees[i] | best | i |
| --- | --- | --- | --- | --- |
| 1 | Iteration â€” before | `{"name":"Mary","sales":900}` | `{"name":"John","sales":500}` | `1` |
| 2 | Iteration â€” after | `{"name":"Mary","sales":900}` | `{"name":"Mary","sales":900}` | `1` |
| 3 | Iteration â€” before | `{"name":"Peter","sales":700}` | `{"name":"Mary","sales":900}` | `2` |
| 4 | Iteration â€” after | `{"name":"Peter","sales":700}` | `{"name":"Mary","sales":900}` | `2` |
| 5 | Final state | â€” | `{"name":"Mary","sales":900}` | â€” |

The final state is shown in the output above.

For empty arrays, handle the absence of a minimum or maximum explicitly, for example by returning null.

---

## 8. Searching

Locate a target and optionally stop once found.

### Example 8.1 â€” Find an index

**Problem:** Find an index. Use a plain loop to produce the required result.

**Solution:**

```javascript
const codes = [101,105,103,108];
let foundIndex = -1;
for (let i = 0; i < codes.length; i++) {
  if (codes[i] === 103) {
    foundIndex = i;
    break;
  }
}
console.log(foundIndex);
```

**Output:**

```text
2
```

**Detailed code explanation and expression decomposition:**

-1 cannot be a normal array index, so it signals not found. break exits the loop immediately.

- `i = 0` initializes the loop variable; `i < codes.length` is checked before each iteration; `i++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | codes[i] | foundIndex | i |
| --- | --- | --- | --- | --- |
| 1 | Iteration â€” before | `101` | `-1` | `0` |
| 2 | Iteration â€” after | `101` | `-1` | `0` |
| 3 | Iteration â€” before | `105` | `-1` | `1` |
| 4 | Iteration â€” after | `105` | `-1` | `1` |
| 5 | Iteration â€” before | `103` | `-1` | `2` |
| 6 | break â€” exit | `103` | `2` | `2` |
| 7 | Final state | â€” | `2` | â€” |

The final state is shown in the output above.

### Example 8.2 â€” Find a customer

**Problem:** Find a customer. Use a plain loop to produce the required result.

**Solution:**

```javascript
const customers = [{id:201,name:"John"},{id:202,name:"Mary"},{id:203,name:"Peter"}];
let found = null;
for (let i = 0; i < customers.length; i++) {
  if (customers[i].id === 202) {
    found = customers[i];
    break;
  }
}
console.log(found);
```

**Output:**

```text
{ id: 202, name: 'Mary' }
```

**Detailed code explanation and expression decomposition:**

null means no object found yet. Compare the ID but save the object.

- `i = 0` initializes the loop variable; `i < customers.length` is checked before each iteration; `i++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | customers[i] | found | i |
| --- | --- | --- | --- | --- |
| 1 | Iteration â€” before | `{"id":201,"name":"John"}` | `null` | `0` |
| 2 | Iteration â€” after | `{"id":201,"name":"John"}` | `null` | `0` |
| 3 | Iteration â€” before | `{"id":202,"name":"Mary"}` | `null` | `1` |
| 4 | break â€” exit | `{"id":202,"name":"Mary"}` | `{"id":202,"name":"Mary"}` | `1` |
| 5 | Final state | â€” | `{"id":202,"name":"Mary"}` | â€” |

The final state is shown in the output above.

### Example 8.3 â€” Find warehouse location

**Problem:** Find warehouse location. Use a plain loop to produce the required result.

**Solution:**

```javascript
const warehouse = [["A101","A102"],["B101","B102"],["C101","C102"]];
let row = -1, column = -1;
for (let i = 0; i < warehouse.length; i++) {
  for (let j = 0; j < warehouse[i].length; j++) {
    if (warehouse[i][j] === "B102") {
      row = i; column = j; break;
    }
  }
  if (row !== -1) break;
}
console.log(row,column);
```

**Output:**

```text
1 1
```

**Detailed code explanation and expression decomposition:**

The first break exits the inner loop. The second exits the outer loop after a match.

- `i = 0` initializes the loop variable; `i < warehouse.length` is checked before each iteration; `i++` advances it after the body.

- `j = 0` initializes the loop variable; `j < warehouse[i].length` is checked before each iteration; `j++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | warehouse[i] | row | column | i | j |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Loop 1 â€” before | `["A101","A102"]` | `-1` | `-1` | `0` | â€” |
| 2 | Loop 2 â€” before | `["A101","A102"]` | `-1` | `-1` | `0` | `0` |
| 3 | Loop 2 â€” after | `["A101","A102"]` | `-1` | `-1` | `0` | `0` |
| 4 | Loop 2 â€” before | `["A101","A102"]` | `-1` | `-1` | `0` | `1` |
| 5 | Loop 2 â€” after | `["A101","A102"]` | `-1` | `-1` | `0` | `1` |
| 6 | Loop 1 â€” after | `["A101","A102"]` | `-1` | `-1` | `0` | â€” |
| 7 | Loop 1 â€” before | `["B101","B102"]` | `-1` | `-1` | `1` | â€” |
| 8 | Loop 2 â€” before | `["B101","B102"]` | `-1` | `-1` | `1` | `0` |
| 9 | Loop 2 â€” after | `["B101","B102"]` | `-1` | `-1` | `1` | `0` |
| 10 | Loop 2 â€” before | `["B101","B102"]` | `-1` | `-1` | `1` | `1` |
| 11 | break â€” exit | `["B101","B102"]` | `1` | `1` | `1` | `1` |
| 12 | break â€” exit | `["B101","B102"]` | `1` | `1` | `1` | â€” |
| 13 | Final state | â€” | `1` | `1` | â€” | â€” |

The final state is shown in the output above.

---

## 9. Boolean flags

Store whether a condition has been met. Any starts false; all starts true.

### Example 9.1 â€” Any overdue payment

**Problem:** Any overdue payment. Use a plain loop to produce the required result.

**Solution:**

```javascript
const payments = ["paid","paid","overdue","paid"];
let hasOverdue = false;
for (let i = 0; i < payments.length; i++) {
  if (payments[i] === "overdue") { hasOverdue = true; break; }
}
console.log(hasOverdue);
```

**Output:**

```text
true
```

**Detailed code explanation and expression decomposition:**

One matching payment is sufficient to establish true.

- `i = 0` initializes the loop variable; `i < payments.length` is checked before each iteration; `i++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | payments[i] | hasOverdue | i |
| --- | --- | --- | --- | --- |
| 1 | Iteration â€” before | `"paid"` | `false` | `0` |
| 2 | Iteration â€” after | `"paid"` | `false` | `0` |
| 3 | Iteration â€” before | `"paid"` | `false` | `1` |
| 4 | Iteration â€” after | `"paid"` | `false` | `1` |
| 5 | Iteration â€” before | `"overdue"` | `false` | `2` |
| 6 | break â€” exit | `"overdue"` | `true` | `2` |
| 7 | Final state | â€” | `true` | â€” |

The final state is shown in the output above.

### Example 9.2 â€” All items available

**Problem:** All items available. Use a plain loop to produce the required result.

**Solution:**

```javascript
const quantities = [10,5,0,12];
let allAvailable = true;
for (let i = 0; i < quantities.length; i++) {
  if (quantities[i] <= 0) { allAvailable = false; break; }
}
console.log(allAvailable);
```

**Output:**

```text
false
```

**Detailed code explanation and expression decomposition:**

One unavailable item disproves the all condition. An empty array leaves the flag true.

- `i = 0` initializes the loop variable; `i < quantities.length` is checked before each iteration; `i++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | quantities[i] | allAvailable | i |
| --- | --- | --- | --- | --- |
| 1 | Iteration â€” before | `10` | `true` | `0` |
| 2 | Iteration â€” after | `10` | `true` | `0` |
| 3 | Iteration â€” before | `5` | `true` | `1` |
| 4 | Iteration â€” after | `5` | `true` | `1` |
| 5 | Iteration â€” before | `0` | `true` | `2` |
| 6 | break â€” exit | `0` | `false` | `2` |
| 7 | Final state | â€” | `false` | â€” |

The final state is shown in the output above.

### Example 9.3 â€” Password character checks

**Problem:** Password character checks. Use a plain loop to produce the required result.

**Solution:**

```javascript
const password = "shopA7";
let hasDigit = false, hasUppercase = false;
for (let i = 0; i < password.length; i++) {
  const ch = password[i];
  if (ch >= "0" && ch <= "9") hasDigit = true;
  if (ch >= "A" && ch <= "Z") hasUppercase = true;
}
console.log(hasDigit && hasUppercase);
```

**Output:**

```text
true
```

**Detailed code explanation and expression decomposition:**

The comparisons check ASCII character ranges. Both flags must be true. This is not a complete password security policy.

- `i = 0` initializes the loop variable; `i < password.length` is checked before each iteration; `i++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | hasDigit | hasUppercase | i | ch |
| --- | --- | --- | --- | --- | --- |
| 1 | Iteration â€” before | `false` | `false` | `0` | â€” |
| 2 | Iteration â€” after | `false` | `false` | `0` | `"s"` |
| 3 | Iteration â€” before | `false` | `false` | `1` | â€” |
| 4 | Iteration â€” after | `false` | `false` | `1` | `"h"` |
| 5 | Iteration â€” before | `false` | `false` | `2` | â€” |
| 6 | Iteration â€” after | `false` | `false` | `2` | `"o"` |
| 7 | Iteration â€” before | `false` | `false` | `3` | â€” |
| 8 | Iteration â€” after | `false` | `false` | `3` | `"p"` |
| 9 | Iteration â€” before | `false` | `false` | `4` | â€” |
| 10 | Iteration â€” after | `false` | `true` | `4` | `"A"` |
| 11 | Iteration â€” before | `false` | `true` | `5` | â€” |
| 12 | Iteration â€” after | `true` | `true` | `5` | `"7"` |
| 13 | Final state | `true` | `true` | â€” | â€” |

The final state is shown in the output above.

---

## 10. Filtering

Collect only items that satisfy a condition.

### Example 10.1 â€” Affordable prices

**Problem:** Affordable prices. Use a plain loop to produce the required result.

**Solution:**

```javascript
const prices = [100,350,200,450,150];
const affordable = [];
for (let i = 0; i < prices.length; i++) {
  if (prices[i] <= 200) affordable[affordable.length] = prices[i];
}
console.log(affordable);
```

**Output:**

```text
[ 100, 200, 150 ]
```

**Detailed code explanation and expression decomposition:**

The condition selects values; the result length provides a consecutive insertion index.

- `i = 0` initializes the loop variable; `i < prices.length` is checked before each iteration; `i++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | prices[i] | affordable | i |
| --- | --- | --- | --- | --- |
| 1 | Iteration â€” before | `100` | `[]` | `0` |
| 2 | Iteration â€” after | `100` | `[100]` | `0` |
| 3 | Iteration â€” before | `350` | `[100]` | `1` |
| 4 | Iteration â€” after | `350` | `[100]` | `1` |
| 5 | Iteration â€” before | `200` | `[100]` | `2` |
| 6 | Iteration â€” after | `200` | `[100,200]` | `2` |
| 7 | Iteration â€” before | `450` | `[100,200]` | `3` |
| 8 | Iteration â€” after | `450` | `[100,200]` | `3` |
| 9 | Iteration â€” before | `150` | `[100,200]` | `4` |
| 10 | Iteration â€” after | `150` | `[100,200,150]` | `4` |
| 11 | Final state | â€” | `[100,200,150]` | â€” |

The final state is shown in the output above.

### Example 10.2 â€” Eligible applicants

**Problem:** Eligible applicants. Use a plain loop to produce the required result.

**Solution:**

```javascript
const applicants = [{name:"John",years:3,qualified:true},{name:"Mary",years:1,qualified:true},{name:"Peter",years:5,qualified:false},{name:"Jane",years:2,qualified:true}];
const eligible = [];
for (let i = 0; i < applicants.length; i++) {
  if (applicants[i].years >= 2 && applicants[i].qualified) eligible[eligible.length] = applicants[i];
}
console.log(eligible);
```

**Output:**

```text
[
  { name: 'John', years: 3, qualified: true },
  { name: 'Jane', years: 2, qualified: true }
]
```

**Detailed code explanation and expression decomposition:**

Both experience and qualification are required. The original object is collected.

- `i = 0` initializes the loop variable; `i < applicants.length` is checked before each iteration; `i++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | applicants[i] | eligible | i |
| --- | --- | --- | --- | --- |
| 1 | Iteration â€” before | `{"name":"John","years":3,"qualified":true}` | `[]` | `0` |
| 2 | Iteration â€” after | `{"name":"John","years":3,"qualified":true}` | `[{"name":"John","years":3,"qualified":true}]` | `0` |
| 3 | Iteration â€” before | `{"name":"Mary","years":1,"qualified":true}` | `[{"name":"John","years":3,"qualified":true}]` | `1` |
| 4 | Iteration â€” after | `{"name":"Mary","years":1,"qualified":true}` | `[{"name":"John","years":3,"qualified":true}]` | `1` |
| 5 | Iteration â€” before | `{"name":"Peter","years":5,"qualified":false}` | `[{"name":"John","years":3,"qualified":true}]` | `2` |
| 6 | Iteration â€” after | `{"name":"Peter","years":5,"qualified":false}` | `[{"name":"John","years":3,"qualified":true}]` | `2` |
| 7 | Iteration â€” before | `{"name":"Jane","years":2,"qualified":true}` | `[{"name":"John","years":3,"qualified":true}]` | `3` |
| 8 | Iteration â€” after | `{"name":"Jane","years":2,"qualified":true}` | `[{"name":"John","years":3,"qualified":true},{"name":"Jane","years":2,"qualified":true}]` | `3` |
| 9 | Final state | â€” | `[{"name":"John","years":3,"qualified":true},{"name":"Jane","years":2,"qualified":true}]` | â€” |

The final state is shown in the output above.

### Example 10.3 â€” Remove duplicate IDs

**Problem:** Remove duplicate IDs. Use a plain loop to produce the required result.

**Solution:**

```javascript
const ids = [101,102,101,103,102];
const unique = [];
for (let i = 0; i < ids.length; i++) {
  let exists = false;
  for (let j = 0; j < unique.length; j++) {
    if (unique[j] === ids[i]) { exists = true; break; }
  }
  if (!exists) unique[unique.length] = ids[i];
}
console.log(unique);
```

**Output:**

```text
[ 101, 102, 103 ]
```

**Detailed code explanation and expression decomposition:**

Reset exists inside the outer loop for each candidate. !exists means the ID has not been found in the result.

- `i = 0` initializes the loop variable; `i < ids.length` is checked before each iteration; `i++` advances it after the body.

- `j = 0` initializes the loop variable; `j < unique.length` is checked before each iteration; `j++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | ids[i] | unique | i | exists | j |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Loop 1 â€” before | `101` | `[]` | `0` | â€” | â€” |
| 2 | Loop 1 â€” after | `101` | `[101]` | `0` | `false` | â€” |
| 3 | Loop 1 â€” before | `102` | `[101]` | `1` | â€” | â€” |
| 4 | Loop 2 â€” before | `102` | `[101]` | `1` | `false` | `0` |
| 5 | Loop 2 â€” after | `102` | `[101]` | `1` | `false` | `0` |
| 6 | Loop 1 â€” after | `102` | `[101,102]` | `1` | `false` | â€” |
| 7 | Loop 1 â€” before | `101` | `[101,102]` | `2` | â€” | â€” |
| 8 | Loop 2 â€” before | `101` | `[101,102]` | `2` | `false` | `0` |
| 9 | break â€” exit | `101` | `[101,102]` | `2` | `true` | `0` |
| 10 | Loop 1 â€” after | `101` | `[101,102]` | `2` | `true` | â€” |
| 11 | Loop 1 â€” before | `103` | `[101,102]` | `3` | â€” | â€” |
| 12 | Loop 2 â€” before | `103` | `[101,102]` | `3` | `false` | `0` |
| 13 | Loop 2 â€” after | `103` | `[101,102]` | `3` | `false` | `0` |
| 14 | Loop 2 â€” before | `103` | `[101,102]` | `3` | `false` | `1` |
| 15 | Loop 2 â€” after | `103` | `[101,102]` | `3` | `false` | `1` |
| 16 | Loop 1 â€” after | `103` | `[101,102,103]` | `3` | `false` | â€” |
| 17 | Loop 1 â€” before | `102` | `[101,102,103]` | `4` | â€” | â€” |
| 18 | Loop 2 â€” before | `102` | `[101,102,103]` | `4` | `false` | `0` |
| 19 | Loop 2 â€” after | `102` | `[101,102,103]` | `4` | `false` | `0` |
| 20 | Loop 2 â€” before | `102` | `[101,102,103]` | `4` | `false` | `1` |
| 21 | break â€” exit | `102` | `[101,102,103]` | `4` | `true` | `1` |
| 22 | Loop 1 â€” after | `102` | `[101,102,103]` | `4` | `true` | â€” |
| 23 | Final state | â€” | `[101,102,103]` | â€” | â€” | â€” |

The final state is shown in the output above.

---

## 11. Transforming values

Produce a new value for each input.

### Example 11.1 â€” Dollars to cents

**Problem:** Dollars to cents. Use a plain loop to produce the required result.

**Solution:**

```javascript
const dollars = [2,5,10];
const cents = [];
for (let i = 0; i < dollars.length; i++) cents[cents.length] = dollars[i] * 100;
console.log(cents);
```

**Output:**

```text
[ 200, 500, 1000 ]
```

**Detailed code explanation and expression decomposition:**

Multiply each dollar value by 100 and append the transformed value.

- `i = 0` initializes the loop variable; `i < dollars.length` is checked before each iteration; `i++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | dollars[i] | cents | i |
| --- | --- | --- | --- | --- |
| 1 | Iteration â€” before | `2` | `[]` | `0` |
| 2 | Iteration â€” after | `2` | `[200]` | `0` |
| 3 | Iteration â€” before | `5` | `[200]` | `1` |
| 4 | Iteration â€” after | `5` | `[200,500]` | `1` |
| 5 | Iteration â€” before | `10` | `[200,500]` | `2` |
| 6 | Iteration â€” after | `10` | `[200,500,1000]` | `2` |
| 7 | Final state | â€” | `[200,500,1000]` | â€” |

The final state is shown in the output above.

### Example 11.2 â€” Discounted prices

**Problem:** Discounted prices. Use a plain loop to produce the required result.

**Solution:**

```javascript
const prices = [100,250,500];
const discounted = [];
for (let i = 0; i < prices.length; i++) discounted[discounted.length] = prices[i] * 0.9;
console.log(discounted);
```

**Output:**

```text
[ 90, 225, 450 ]
```

**Detailed code explanation and expression decomposition:**

0.9 represents the 90% remaining after a 10% discount.

- `i = 0` initializes the loop variable; `i < prices.length` is checked before each iteration; `i++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | prices[i] | discounted | i |
| --- | --- | --- | --- | --- |
| 1 | Iteration â€” before | `100` | `[]` | `0` |
| 2 | Iteration â€” after | `100` | `[90]` | `0` |
| 3 | Iteration â€” before | `250` | `[90]` | `1` |
| 4 | Iteration â€” after | `250` | `[90,225]` | `1` |
| 5 | Iteration â€” before | `500` | `[90,225]` | `2` |
| 6 | Iteration â€” after | `500` | `[90,225,450]` | `2` |
| 7 | Final state | â€” | `[90,225,450]` | â€” |

The final state is shown in the output above.

### Example 11.3 â€” Invoice objects

**Problem:** Invoice objects. Use a plain loop to produce the required result.

**Solution:**

```javascript
const cart = [{product:"Bread",price:60,quantity:2},{product:"Milk",price:80,quantity:3},{product:"Rice",price:150,quantity:1}];
const invoice = [];
for (let i = 0; i < cart.length; i++) {
  invoice[invoice.length] = {product:cart[i].product,total:cart[i].price * cart[i].quantity};
}
console.log(invoice);
```

**Output:**

```text
[
  { product: 'Bread', total: 120 },
  { product: 'Milk', total: 240 },
  { product: 'Rice', total: 150 }
]
```

**Detailed code explanation and expression decomposition:**

Create a new object containing the product name and computed line total.

- `i = 0` initializes the loop variable; `i < cart.length` is checked before each iteration; `i++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | cart[i] | invoice | i |
| --- | --- | --- | --- | --- |
| 1 | Iteration â€” before | `{"product":"Bread","price":60,"quantity":2}` | `[]` | `0` |
| 2 | Iteration â€” after | `{"product":"Bread","price":60,"quantity":2}` | `[{"product":"Bread","total":120}]` | `0` |
| 3 | Iteration â€” before | `{"product":"Milk","price":80,"quantity":3}` | `[{"product":"Bread","total":120}]` | `1` |
| 4 | Iteration â€” after | `{"product":"Milk","price":80,"quantity":3}` | `[{"product":"Bread","total":120},{"product":"Milk","total":240}]` | `1` |
| 5 | Iteration â€” before | `{"product":"Rice","price":150,"quantity":1}` | `[{"product":"Bread","total":120},{"product":"Milk","total":240}]` | `2` |
| 6 | Iteration â€” after | `{"product":"Rice","price":150,"quantity":1}` | `[{"product":"Bread","total":120},{"product":"Milk","total":240},{"product":"Rice","total":150}]` | `2` |
| 7 | Final state | â€” | `[{"product":"Bread","total":120},{"product":"Milk","total":240},{"product":"Rice","total":150}]` | â€” |

The final state is shown in the output above.

**In-place transformation:**

```javascript
const values = [1, 2, 3];
for (let i = 0; i < values.length; i++) {
  values[i] *= 2;
}
console.log(values); // [2, 4, 6]
```

---

## 12. Partitioning

Separate items into multiple collections according to conditions.

### Example 12.1 â€” Pass and fail

**Problem:** Pass and fail. Use a plain loop to produce the required result.

**Solution:**

```javascript
const marks = [45,70,30,85,50];
const passed = [], failed = [];
for (let i = 0; i < marks.length; i++) {
  if (marks[i] >= 50) passed[passed.length] = marks[i];
  else failed[failed.length] = marks[i];
}
console.log(passed,failed);
```

**Output:**

```text
[ 70, 85, 50 ] [ 45, 30 ]
```

**Detailed code explanation and expression decomposition:**

Each mark goes into exactly one result array.

- `i = 0` initializes the loop variable; `i < marks.length` is checked before each iteration; `i++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | marks[i] | passed | failed | i |
| --- | --- | --- | --- | --- | --- |
| 1 | Iteration â€” before | `45` | `[]` | `[]` | `0` |
| 2 | Iteration â€” after | `45` | `[]` | `[45]` | `0` |
| 3 | Iteration â€” before | `70` | `[]` | `[45]` | `1` |
| 4 | Iteration â€” after | `70` | `[70]` | `[45]` | `1` |
| 5 | Iteration â€” before | `30` | `[70]` | `[45]` | `2` |
| 6 | Iteration â€” after | `30` | `[70]` | `[45,30]` | `2` |
| 7 | Iteration â€” before | `85` | `[70]` | `[45,30]` | `3` |
| 8 | Iteration â€” after | `85` | `[70,85]` | `[45,30]` | `3` |
| 9 | Iteration â€” before | `50` | `[70,85]` | `[45,30]` | `4` |
| 10 | Iteration â€” after | `50` | `[70,85,50]` | `[45,30]` | `4` |
| 11 | Final state | â€” | `[70,85,50]` | `[45,30]` | â€” |

The final state is shown in the output above.

### Example 12.2 â€” Transaction categories

**Problem:** Transaction categories. Use a plain loop to produce the required result.

**Solution:**

```javascript
const transactions = [500,-200,0,300,-100];
const positive = [], negative = [], zero = [];
for (let i = 0; i < transactions.length; i++) {
  if (transactions[i] > 0) positive[positive.length] = transactions[i];
  else if (transactions[i] < 0) negative[negative.length] = transactions[i];
  else zero[zero.length] = transactions[i];
}
console.log(positive,negative,zero);
```

**Output:**

```text
[ 500, 300 ] [ -200, -100 ] [ 0 ]
```

**Detailed code explanation and expression decomposition:**

The sign determines which of three arrays receives the transaction.

- `i = 0` initializes the loop variable; `i < transactions.length` is checked before each iteration; `i++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | transactions[i] | positive | negative | zero | i |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Iteration â€” before | `500` | `[]` | `[]` | `[]` | `0` |
| 2 | Iteration â€” after | `500` | `[500]` | `[]` | `[]` | `0` |
| 3 | Iteration â€” before | `-200` | `[500]` | `[]` | `[]` | `1` |
| 4 | Iteration â€” after | `-200` | `[500]` | `[-200]` | `[]` | `1` |
| 5 | Iteration â€” before | `0` | `[500]` | `[-200]` | `[]` | `2` |
| 6 | Iteration â€” after | `0` | `[500]` | `[-200]` | `[0]` | `2` |
| 7 | Iteration â€” before | `300` | `[500]` | `[-200]` | `[0]` | `3` |
| 8 | Iteration â€” after | `300` | `[500,300]` | `[-200]` | `[0]` | `3` |
| 9 | Iteration â€” before | `-100` | `[500,300]` | `[-200]` | `[0]` | `4` |
| 10 | Iteration â€” after | `-100` | `[500,300]` | `[-200,-100]` | `[0]` | `4` |
| 11 | Final state | â€” | `[500,300]` | `[-200,-100]` | `[0]` | â€” |

The final state is shown in the output above.

### Example 12.3 â€” Dynamic order grouping

**Problem:** Dynamic order grouping. Use a plain loop to produce the required result.

**Solution:**

```javascript
const orders = [{id:1,status:"pending"},{id:2,status:"shipped"},{id:3,status:"pending"},{id:4,status:"delivered"}];
const groups = Object.create(null);
for (let i = 0; i < orders.length; i++) {
  const status = orders[i].status;
  if (!groups[status]) groups[status] = [];
  const group = groups[status];
  group[group.length] = orders[i];
}
console.log(groups);
```

**Output:**

```text
[Object: null prototype] {
  pending: [ { id: 1, status: 'pending' }, { id: 3, status: 'pending' } ],
  shipped: [ { id: 2, status: 'shipped' } ],
  delivered: [ { id: 4, status: 'delivered' } ]
}
```

**Detailed code explanation and expression decomposition:**

Bracket notation uses the status as a dynamic key. Create an array only when the group is absent. group references the same array stored in groups.

- `i = 0` initializes the loop variable; `i < orders.length` is checked before each iteration; `i++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | orders[i] | groups | i | status | group |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Iteration â€” before | `{"id":1,"status":"pending"}` | `{}` | `0` | â€” | â€” |
| 2 | Iteration â€” after | `{"id":1,"status":"pending"}` | `{"pending":[{"id":1,"status":"pending"}]}` | `0` | `"pending"` | `[{"id":1,"status":"pending"}]` |
| 3 | Iteration â€” before | `{"id":2,"status":"shipped"}` | `{"pending":[{"id":1,"status":"pending"}]}` | `1` | â€” | â€” |
| 4 | Iteration â€” after | `{"id":2,"status":"shipped"}` | `{"pending":[{"id":1,"status":"pending"}],"shipped":[{"id":2,"status":"shipped"}]}` | `1` | `"shipped"` | `[{"id":2,"status":"shipped"}]` |
| 5 | Iteration â€” before | `{"id":3,"status":"pending"}` | `{"pending":[{"id":1,"status":"pending"}],"shipped":[{"id":2,"status":"shipped"}]}` | `2` | â€” | â€” |
| 6 | Iteration â€” after | `{"id":3,"status":"pending"}` | `{"pending":[{"id":1,"status":"pending"},{"id":3,"status":"pending"}],"shipped":[{"id":2,"status":"shipped"}]}` | `2` | `"pending"` | `[{"id":1,"status":"pending"},{"id":3,"status":"pending"}]` |
| 7 | Iteration â€” before | `{"id":4,"status":"delivered"}` | `{"pending":[{"id":1,"status":"pending"},{"id":3,"status":"pending"}],"shipped":[{"id":2,"status":"shipped"}]}` | `3` | â€” | â€” |
| 8 | Iteration â€” after | `{"id":4,"status":"delivered"}` | `{"pending":[{"id":1,"status":"pending"},{"id":3,"status":"pending"}],"shipped":[{"id":2,"status":"shipped"}],"delivered":[{"id":4,"status":"delivered"}]}` | `3` | `"delivered"` | `[{"id":4,"status":"delivered"}]` |
| 9 | Final state | â€” | `{"pending":[{"id":1,"status":"pending"},{"id":3,"status":"pending"}],"shipped":[{"id":2,"status":"shipped"}],"delivered":[{"id":4,"status":"delivered"}]}` | â€” | â€” | â€” |

The final state is shown in the output above.

---

## 13. Combining loop patterns

Maintain multiple independent pieces of state, or run dependent patterns in separate passes.

### Example 13.1 â€” Sales summary

**Problem:** Sales summary. Use a plain loop to produce the required result.

**Solution:**

```javascript
const sales = [100,300,200,400];
let total = 0, count = 0, max = sales[0];
for (let i = 0; i < sales.length; i++) {
  total += sales[i]; count++;
  if (sales[i] > max) max = sales[i];
}
console.log(total,count,total/count,max);
```

**Output:**

```text
1000 4 250 400
```

**Detailed code explanation and expression decomposition:**

Accumulation, counting and maximum selection share one traversal. Average is calculated afterward.

- `i = 0` initializes the loop variable; `i < sales.length` is checked before each iteration; `i++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | sales[i] | total | count | max | i |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Iteration â€” before | `100` | `0` | `0` | `100` | `0` |
| 2 | Iteration â€” after | `100` | `100` | `1` | `100` | `0` |
| 3 | Iteration â€” before | `300` | `100` | `1` | `100` | `1` |
| 4 | Iteration â€” after | `300` | `400` | `2` | `300` | `1` |
| 5 | Iteration â€” before | `200` | `400` | `2` | `300` | `2` |
| 6 | Iteration â€” after | `200` | `600` | `3` | `300` | `2` |
| 7 | Iteration â€” before | `400` | `600` | `3` | `300` | `3` |
| 8 | Iteration â€” after | `400` | `1000` | `4` | `400` | `3` |
| 9 | Final state | â€” | `1000` | `4` | `400` | â€” |

The final state is shown in the output above.

### Example 13.2 â€” Available cart invoice

**Problem:** Available cart invoice. Use a plain loop to produce the required result.

**Solution:**

```javascript
const cart = [{product:"Bread",price:100,quantity:2,available:true},{product:"Milk",price:80,quantity:3,available:false},{product:"Rice",price:200,quantity:2,available:true}];
const invoice = [];
let total = 0, count = 0;
for (let i = 0; i < cart.length; i++) {
  if (!cart[i].available) continue;
  const subtotal = cart[i].price * cart[i].quantity * 0.9;
  invoice[invoice.length] = {product:cart[i].product,total:subtotal};
  total += subtotal; count++;
}
console.log(invoice,total,count);
```

**Output:**

```text
[ { product: 'Bread', total: 180 }, { product: 'Rice', total: 360 } ] 540 2
```

**Detailed code explanation and expression decomposition:**

continue skips unavailable items. The remaining items are transformed, collected, counted and accumulated.

- `i = 0` initializes the loop variable; `i < cart.length` is checked before each iteration; `i++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | cart[i] | invoice | total | count | i | subtotal |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Iteration â€” before | `{"product":"Bread","price":100,"quantity":2,"available":true}` | `[]` | `0` | `0` | `0` | â€” |
| 2 | Iteration â€” after | `{"product":"Bread","price":100,"quantity":2,"available":true}` | `[{"product":"Bread","total":180}]` | `180` | `1` | `0` | `180` |
| 3 | Iteration â€” before | `{"product":"Milk","price":80,"quantity":3,"available":false}` | `[{"product":"Bread","total":180}]` | `180` | `1` | `1` | â€” |
| 4 | continue â€” next | `{"product":"Milk","price":80,"quantity":3,"available":false}` | `[{"product":"Bread","total":180}]` | `180` | `1` | `1` | â€” |
| 5 | Iteration â€” before | `{"product":"Rice","price":200,"quantity":2,"available":true}` | `[{"product":"Bread","total":180}]` | `180` | `1` | `2` | â€” |
| 6 | Iteration â€” after | `{"product":"Rice","price":200,"quantity":2,"available":true}` | `[{"product":"Bread","total":180},{"product":"Rice","total":360}]` | `540` | `2` | `2` | `360` |
| 7 | Final state | â€” | `[{"product":"Bread","total":180},{"product":"Rice","total":360}]` | `540` | `2` | â€” | â€” |

The final state is shown in the output above.

### Example 13.3 â€” Classroom report

**Problem:** Classroom report. Use a plain loop to produce the required result.

**Solution:**

```javascript
const students = [{name:"John",marks:[60,80,70]},{name:"Mary",marks:[90,80,100]},{name:"Peter",marks:[30,40,50]}];
let classTotal = 0, bestStudent = null;
const passed = [], failed = [];
for (let i = 0; i < students.length; i++) {
  let total = 0;
  for (let j = 0; j < students[i].marks.length; j++) total += students[i].marks[j];
  const average = total / students[i].marks.length;
  const report = {name:students[i].name,average};
  classTotal += average;
  if (bestStudent === null || average > bestStudent.average) bestStudent = report;
  if (average >= 50) passed[passed.length] = report;
  else failed[failed.length] = report;
}
console.log(classTotal/students.length,bestStudent,passed,failed);
```

**Output:**

```text
66.66666666666667 { name: 'Mary', average: 90 } [ { name: 'John', average: 70 }, { name: 'Mary', average: 90 } ] [ { name: 'Peter', average: 40 } ]
```

**Detailed code explanation and expression decomposition:**

Reset total for each student. The inner loop sums marks. Short-circuit OR avoids accessing a property on null. This assumes nonempty marks and gives each student equal weight.

- `i = 0` initializes the loop variable; `i < students.length` is checked before each iteration; `i++` advances it after the body.

- `j = 0` initializes the loop variable; `j < students[i].marks.length` is checked before each iteration; `j++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | students[i] | classTotal | bestStudent | passed | failed | i | total | j | average | report |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Loop 1 â€” before | `{"name":"John","marks":[60,80,70]}` | `0` | `null` | `[]` | `[]` | `0` | â€” | â€” | â€” | â€” |
| 2 | Loop 2 â€” before | `{"name":"John","marks":[60,80,70]}` | `0` | `null` | `[]` | `[]` | `0` | `0` | `0` | â€” | â€” |
| 3 | Loop 2 â€” after | `{"name":"John","marks":[60,80,70]}` | `0` | `null` | `[]` | `[]` | `0` | `60` | `0` | â€” | â€” |
| 4 | Loop 2 â€” before | `{"name":"John","marks":[60,80,70]}` | `0` | `null` | `[]` | `[]` | `0` | `60` | `1` | â€” | â€” |
| 5 | Loop 2 â€” after | `{"name":"John","marks":[60,80,70]}` | `0` | `null` | `[]` | `[]` | `0` | `140` | `1` | â€” | â€” |
| 6 | Loop 2 â€” before | `{"name":"John","marks":[60,80,70]}` | `0` | `null` | `[]` | `[]` | `0` | `140` | `2` | â€” | â€” |
| 7 | Loop 2 â€” after | `{"name":"John","marks":[60,80,70]}` | `0` | `null` | `[]` | `[]` | `0` | `210` | `2` | â€” | â€” |
| 8 | Loop 1 â€” after | `{"name":"John","marks":[60,80,70]}` | `70` | `{"name":"John","average":70}` | `[{"name":"John","average":70}]` | `[]` | `0` | `210` | â€” | `70` | `{"name":"John","average":70}` |
| 9 | Loop 1 â€” before | `{"name":"Mary","marks":[90,80,100]}` | `70` | `{"name":"John","average":70}` | `[{"name":"John","average":70}]` | `[]` | `1` | â€” | â€” | â€” | â€” |
| 10 | Loop 2 â€” before | `{"name":"Mary","marks":[90,80,100]}` | `70` | `{"name":"John","average":70}` | `[{"name":"John","average":70}]` | `[]` | `1` | `0` | `0` | â€” | â€” |
| 11 | Loop 2 â€” after | `{"name":"Mary","marks":[90,80,100]}` | `70` | `{"name":"John","average":70}` | `[{"name":"John","average":70}]` | `[]` | `1` | `90` | `0` | â€” | â€” |
| 12 | Loop 2 â€” before | `{"name":"Mary","marks":[90,80,100]}` | `70` | `{"name":"John","average":70}` | `[{"name":"John","average":70}]` | `[]` | `1` | `90` | `1` | â€” | â€” |
| 13 | Loop 2 â€” after | `{"name":"Mary","marks":[90,80,100]}` | `70` | `{"name":"John","average":70}` | `[{"name":"John","average":70}]` | `[]` | `1` | `170` | `1` | â€” | â€” |
| 14 | Loop 2 â€” before | `{"name":"Mary","marks":[90,80,100]}` | `70` | `{"name":"John","average":70}` | `[{"name":"John","average":70}]` | `[]` | `1` | `170` | `2` | â€” | â€” |
| 15 | Loop 2 â€” after | `{"name":"Mary","marks":[90,80,100]}` | `70` | `{"name":"John","average":70}` | `[{"name":"John","average":70}]` | `[]` | `1` | `270` | `2` | â€” | â€” |
| 16 | Loop 1 â€” after | `{"name":"Mary","marks":[90,80,100]}` | `160` | `{"name":"Mary","average":90}` | `[{"name":"John","average":70},{"name":"Mary","average":90}]` | `[]` | `1` | `270` | â€” | `90` | `{"name":"Mary","average":90}` |
| 17 | Loop 1 â€” before | `{"name":"Peter","marks":[30,40,50]}` | `160` | `{"name":"Mary","average":90}` | `[{"name":"John","average":70},{"name":"Mary","average":90}]` | `[]` | `2` | â€” | â€” | â€” | â€” |
| 18 | Loop 2 â€” before | `{"name":"Peter","marks":[30,40,50]}` | `160` | `{"name":"Mary","average":90}` | `[{"name":"John","average":70},{"name":"Mary","average":90}]` | `[]` | `2` | `0` | `0` | â€” | â€” |
| 19 | Loop 2 â€” after | `{"name":"Peter","marks":[30,40,50]}` | `160` | `{"name":"Mary","average":90}` | `[{"name":"John","average":70},{"name":"Mary","average":90}]` | `[]` | `2` | `30` | `0` | â€” | â€” |
| 20 | Loop 2 â€” before | `{"name":"Peter","marks":[30,40,50]}` | `160` | `{"name":"Mary","average":90}` | `[{"name":"John","average":70},{"name":"Mary","average":90}]` | `[]` | `2` | `30` | `1` | â€” | â€” |
| 21 | Loop 2 â€” after | `{"name":"Peter","marks":[30,40,50]}` | `160` | `{"name":"Mary","average":90}` | `[{"name":"John","average":70},{"name":"Mary","average":90}]` | `[]` | `2` | `70` | `1` | â€” | â€” |
| 22 | Loop 2 â€” before | `{"name":"Peter","marks":[30,40,50]}` | `160` | `{"name":"Mary","average":90}` | `[{"name":"John","average":70},{"name":"Mary","average":90}]` | `[]` | `2` | `70` | `2` | â€” | â€” |
| 23 | Loop 2 â€” after | `{"name":"Peter","marks":[30,40,50]}` | `160` | `{"name":"Mary","average":90}` | `[{"name":"John","average":70},{"name":"Mary","average":90}]` | `[]` | `2` | `120` | `2` | â€” | â€” |
| 24 | Loop 1 â€” after | `{"name":"Peter","marks":[30,40,50]}` | `200` | `{"name":"Mary","average":90}` | `[{"name":"John","average":70},{"name":"Mary","average":90}]` | `[{"name":"Peter","average":40}]` | `2` | `120` | â€” | `40` | `{"name":"Peter","average":40}` |
| 25 | Final state | â€” | `200` | `{"name":"Mary","average":90}` | `[{"name":"John","average":70},{"name":"Mary","average":90}]` | `[{"name":"Peter","average":40}]` | â€” | â€” | â€” | â€” | â€” |

The final state is shown in the output above.

---

## 14. Recognizing and selecting loop patterns

Identify the desired output, state, initialization, condition, update, stopping rule and final result.

### Example 14.1 â€” Large transactions

**Problem:** Large transactions. Use a plain loop to produce the required result.

**Solution:**

```javascript
const transactions = [200,700,500,900];
let count = 0;
for (let i = 0; i < transactions.length; i++) {
  if (transactions[i] > 500) count++;
}
console.log(count);
```

**Output:**

```text
2
```

**Detailed code explanation and expression decomposition:**

How many means counting. The strict comparison excludes 500.

- `i = 0` initializes the loop variable; `i < transactions.length` is checked before each iteration; `i++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | transactions[i] | count | i |
| --- | --- | --- | --- | --- |
| 1 | Iteration â€” before | `200` | `0` | `0` |
| 2 | Iteration â€” after | `200` | `0` | `0` |
| 3 | Iteration â€” before | `700` | `0` | `1` |
| 4 | Iteration â€” after | `700` | `1` | `1` |
| 5 | Iteration â€” before | `500` | `1` | `2` |
| 6 | Iteration â€” after | `500` | `1` | `2` |
| 7 | Iteration â€” before | `900` | `1` | `3` |
| 8 | Iteration â€” after | `900` | `2` | `3` |
| 9 | Final state | â€” | `2` | â€” |

The final state is shown in the output above.

### Example 14.2 â€” Affordable product summary

**Problem:** Affordable product summary. Use a plain loop to produce the required result.

**Solution:**

```javascript
const products = [{name:"Bread",price:100},{name:"Rice",price:350},{name:"Milk",price:150},{name:"Sugar",price:200}];
const names = [];
let total = 0;
for (let i = 0; i < products.length; i++) {
  if (products[i].price <= 200) {
    names[names.length] = products[i].name;
    total += products[i].price;
  }
}
console.log(names,total);
```

**Output:**

```text
[ 'Bread', 'Milk', 'Sugar' ] 450
```

**Detailed code explanation and expression decomposition:**

Names require filtering and transformation; combined cost requires accumulation.

- `i = 0` initializes the loop variable; `i < products.length` is checked before each iteration; `i++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | products[i] | names | total | i |
| --- | --- | --- | --- | --- | --- |
| 1 | Iteration â€” before | `{"name":"Bread","price":100}` | `[]` | `0` | `0` |
| 2 | Iteration â€” after | `{"name":"Bread","price":100}` | `["Bread"]` | `100` | `0` |
| 3 | Iteration â€” before | `{"name":"Rice","price":350}` | `["Bread"]` | `100` | `1` |
| 4 | Iteration â€” after | `{"name":"Rice","price":350}` | `["Bread"]` | `100` | `1` |
| 5 | Iteration â€” before | `{"name":"Milk","price":150}` | `["Bread"]` | `100` | `2` |
| 6 | Iteration â€” after | `{"name":"Milk","price":150}` | `["Bread","Milk"]` | `250` | `2` |
| 7 | Iteration â€” before | `{"name":"Sugar","price":200}` | `["Bread","Milk"]` | `250` | `3` |
| 8 | Iteration â€” after | `{"name":"Sugar","price":200}` | `["Bread","Milk","Sugar"]` | `450` | `3` |
| 9 | Final state | â€” | `["Bread","Milk","Sugar"]` | `450` | â€” |

The final state is shown in the output above.

### Example 14.3 â€” Above-average sales

**Problem:** Above-average sales. Use a plain loop to produce the required result.

**Solution:**

```javascript
const sales = [100,400,200,500];
let total = 0;
for (let i = 0; i < sales.length; i++) total += sales[i];
const average = total / sales.length;
const above = [];
for (let i = 0; i < sales.length; i++) {
  if (sales[i] > average) above[above.length] = sales[i];
}
console.log(average,above);
```

**Output:**

```text
300 [ 400, 500 ]
```

**Detailed code explanation and expression decomposition:**

The second pass depends on the completed average from the first pass. Filtering before the average is known would be incorrect.

- `i = 0` initializes the loop variable; `i < sales.length` is checked before each iteration; `i++` advances it after the body.

- `i = 0` initializes the loop variable; `i < sales.length` is checked before each iteration; `i++` advances it after the body.

**Trace table (before and after each loop body):**

| Step | Phase | sales[i] | total | i | average | above |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Loop 1 â€” before | `100` | `0` | `0` | â€” | â€” |
| 2 | Loop 1 â€” after | `100` | `100` | `0` | â€” | â€” |
| 3 | Loop 1 â€” before | `400` | `100` | `1` | â€” | â€” |
| 4 | Loop 1 â€” after | `400` | `500` | `1` | â€” | â€” |
| 5 | Loop 1 â€” before | `200` | `500` | `2` | â€” | â€” |
| 6 | Loop 1 â€” after | `200` | `700` | `2` | â€” | â€” |
| 7 | Loop 1 â€” before | `500` | `700` | `3` | â€” | â€” |
| 8 | Loop 1 â€” after | `500` | `1200` | `3` | â€” | â€” |
| 9 | Loop 2 â€” before | `100` | `1200` | `0` | `300` | `[]` |
| 10 | Loop 2 â€” after | `100` | `1200` | `0` | `300` | `[]` |
| 11 | Loop 2 â€” before | `400` | `1200` | `1` | `300` | `[]` |
| 12 | Loop 2 â€” after | `400` | `1200` | `1` | `300` | `[400]` |
| 13 | Loop 2 â€” before | `200` | `1200` | `2` | `300` | `[400]` |
| 14 | Loop 2 â€” after | `200` | `1200` | `2` | `300` | `[400]` |
| 15 | Loop 2 â€” before | `500` | `1200` | `3` | `300` | `[400]` |
| 16 | Loop 2 â€” after | `500` | `1200` | `3` | `300` | `[400,500]` |
| 17 | Final state | â€” | `1200` | â€” | `300` | `[400,500]` |

The final state is shown in the output above.

---

## 15. Interactive loop pattern practice (static equivalent)

Use `[20,70,40,90,60]` to practice choosing the correct pattern.

| Pattern | Update | Answer |
| --- | --- | --- |
| Count >= 50 | `count++` | 3 |
| Sum | `total += value` | 280 |
| Maximum | `if (value > max) max = value` | 90 |
| Filter >= 50 | Append matching value | [70,90,60] |
| Transform | Append value Ã— 2 | [40,140,80,180,120] |
| Any >= 50 | Set flag true | true |

## 16. Mastering variable placement

Declare persistent state outside the loop. Declare temporary values inside the loop. In nested loops, declare per-group state inside the outer loop but outside the inner loop.

```javascript
let total = 0;
for (let i = 0; i < 3; i++) {
  total += 10;
}
console.log(total); // 30

for (let i = 0; i < 3; i++) {
  let total = 0;
  total += 10;
  console.log(total); // 10 each time
}
```

```javascript
const groups = [[10,20],[30,40]];
let grandTotal = 0;
for (let i = 0; i < groups.length; i++) {
  let groupTotal = 0;
  for (let j = 0; j < groups[i].length; j++) {
    groupTotal += groups[i][j];
  }
  grandTotal += groupTotal;
}
console.log(grandTotal); // 100
```

| Group | Group total | Grand total |
| --- | --- | --- |
| 0 | 30 | 30 |
| 1 | 70 | 100 |

A temporary discounted price such as `const finalPrice = price * 0.9` belongs inside the loop when it is used only for the current item.

## 17. Applying patterns to different plain loops

```javascript
const values = [10,20,30];
let total = 0;
for (let i = 0; i < values.length; i++) total += values[i];
console.log(total); // 60
```

```javascript
const values = [10,20,30];
let total = 0;
let i = 0;
while (i < values.length) {
  total += values[i];
  i++;
}
console.log(total); // 60
```

```javascript
const values = [10,20,30];
let total = 0;
let i = 0;
if (values.length > 0) {
  do {
    total += values[i];
    i++;
  } while (i < values.length);
}
console.log(total); // 60
```

```javascript
const values = [10,20,30];
let total = 0;
for (const value of values) total += value;
console.log(total); // 60
```

```javascript
const sales = {monday:100,tuesday:200,wednesday:300};
let total = 0;
for (const day in sales) {
  if (Object.hasOwn(sales, day)) total += sales[day];
}
console.log(total); // 600
```

| Loop | When to use |
| --- | --- |
| for | Known iteration count or index needed |
| while | Condition-controlled repetition |
| do...while | Body must run at least once; guard empty inputs when needed |
| for...of | Values of an iterable |
| for...in | Enumerable object keys |

## 18. Common mistakes

- Resetting persistent variables inside the loop.
- Confusing counting (`count++`) with accumulation (`total += value`).
- Using the original index when filtering, creating holes.
- Initializing maximum to zero for negative data.
- Resetting a flag after a match.
- Dividing by the wrong denominator.
- Confusing break (exit) with continue (skip).
- Printing before an update when the updated value is required.

## 19. Master reference sheet

| Pattern | Initialization | Update |
| --- | --- | --- |
| Repetition | `i = 0` | `i++` |
| Sequence | Starting value | Step |
| Collection | `[]` | `result[result.length] = value` |
| Count | `0` | `count++` |
| Sum | `0` | `total += value` |
| Product | `1` | `product *= value` |
| Average | Sum and count | Divide after loop |
| Minimum/maximum | First item | Conditional replacement |
| Search | `-1` or `null` | Save match and break |
| Any | `false` | Set true on match |
| All | `true` | Set false on failure |
| Filter | `[]` | Append if condition true |
| Transform | `[]` | Append transformed value |
| Partition | Multiple arrays | Append to appropriate group |

### Mastery checklist

- [ ] Repeat operations

- [ ] Generate sequences

- [ ] Collect values without push()

- [ ] Count matches

- [ ] Accumulate totals

- [ ] Calculate averages

- [ ] Find minimum and maximum

- [ ] Search for values

- [ ] Use Boolean flags

- [ ] Filter values

- [ ] Transform values

- [ ] Partition values

- [ ] Combine patterns

- [ ] Select the correct pattern

- [ ] Place variables correctly

- [ ] Choose an appropriate loop

The central skill is managing state across iterations. Indexed for loops are used as the primary teaching approach, with nested loops introduced progressively and equivalent plain loops shown afterward.
