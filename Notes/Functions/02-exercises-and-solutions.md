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

### Solution

```text
10
30
```

`first(10)` executes first, displays 10 and returns `10 + 5`, which is 15. That value becomes the argument to `second(15)`, which returns `15 * 2`, or 30. The final `console.log(result)` displays 30.

| Operation | Displayed | Returned |
|---|---:|---:|
| first(10) | 10 | 15 |
| second(15) | â€” | 30 |
| console.log(result) | 30 | undefined |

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

### Solution

```javascript
function calculateImageBytes(width, height, bytesPerPixel) {
  return width * height * bytesPerPixel;
}

console.log(calculateImageBytes(100, 100, 3));
console.log(calculateImageBytes(200, 150, 4));
console.log(calculateImageBytes(50, 50, 1));
```

```text
30000
120000
2500
```

`width * height` determines the number of pixels. Multiplying by `bytesPerPixel` determines the total storage in bytes. A direct return is appropriate because no intermediate state is required.

| Pixels | Bytes per pixel | Returned bytes |
|---:|---:|---:|
| 10000 | 3 | 30000 |
| 30000 | 4 | 120000 |
| 2500 | 1 | 2500 |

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

### Solution

```javascript
function isLeapYear(year) {
  if (year % 400 === 0) {
    return true;
  }

  if (year % 100 === 0) {
    return false;
  }

  return year % 4 === 0;
}

console.log(isLeapYear(2024));
console.log(isLeapYear(2025));
console.log(isLeapYear(1900));
console.log(isLeapYear(2000));
```

```text
true
false
false
true
```

The remainder operator `%` produces zero when a number is exactly divisible by another. Check divisibility by 400 first because years divisible by 400 are exceptions to the century rule. Reject other century years, then return the boolean result of the divisibility-by-four test.

| Year | Divisible by 400? | Divisible by 100? | Divisible by 4? | Return |
|---:|---|---|---|---|
| 2024 | No | No | Yes | true |
| 2025 | No | No | No | false |
| 1900 | No | Yes | Not needed | false |
| 2000 | Yes | Not needed | Not needed | true |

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

### Solution

```javascript
function countDigits(number) {
  let count = 1;

  while (number >= 10) {
    let lastDigit = number % 10;
    number = (number - lastDigit) / 10;
    count++;
  }

  return count;
}

console.log(countDigits(125));
console.log(countDigits(7));
console.log(countDigits(9000));
console.log(countDigits(0));
```

```text
3
1
4
1
```

Initialize `count` to 1 because every non-negative integer, including zero, has at least one digit. `number % 10` extracts the final digit. Subtracting that digit and dividing by 10 removes it without needing rounding methods. Each removal increases the count. Return after the loop finishes.

| Number before | Last digit | Number after | Count |
|---:|---:|---:|---:|
| 125 | 5 | 12 | 2 |
| 12 | 2 | 1 | 3 |

When `number` becomes 1, the condition is false and the function returns 3.

## Intermediate Exercise 5: Determining the greatest common divisor

### Question

Write a function that returns the greatest positive integer that divides two positive integers without a remainder.

| **First number** | **Second number** | **Expected result** |
|------------------|-------------------|---------------------|
| 12               | 18                | 6                   |
| 20               | 30                | 10                  |
| 7                | 13                | 1                   |
| 15               | 15                | 15                  |

### Solution

```javascript
function greatestCommonDivisor(a, b) {
  let smaller = a;

  if (b < a) {
    smaller = b;
  }

  for (let divisor = smaller; divisor >= 1; divisor--) {
    if (a % divisor === 0 && b % divisor === 0) {
      return divisor;
    }
  }
}

console.log(greatestCommonDivisor(12, 18));
console.log(greatestCommonDivisor(20, 30));
console.log(greatestCommonDivisor(7, 13));
console.log(greatestCommonDivisor(15, 15));
```

```text
6
10
1
15
```

No common divisor can exceed the smaller positive integer. Search downwards from that number. The `&&` operator requires both remainder tests to be true. The first matching divisor is therefore the greatest. For valid positive integer inputs, 1 always qualifies, so a return is guaranteed.

| Divisor | 12 % divisor | 18 % divisor | Match? |
|---:|---:|---:|---|
| 12 | 0 | 6 | No |
| 11 | 1 | 7 | No |
| 10 | 2 | 8 | No |
| 9 | 3 | 0 | No |
| 8 | 4 | 2 | No |
| 7 | 5 | 4 | No |
| 6 | 0 | 0 | Yes â€” return 6 |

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

### Solution

```javascript
function countEvenDigits(number) {
  if (number === 0) {
    return 1;
  }

  let count = 0;

  while (number > 0) {
    let digit = number % 10;

    if (digit % 2 === 0) {
      count++;
    }

    number = (number - digit) / 10;
  }

  return count;
}

console.log(countEvenDigits(123456));
console.log(countEvenDigits(1357));
console.log(countEvenDigits(2048));
console.log(countEvenDigits(0));
```

```text
3
0
4
1
```

The guard clause handles zero because the loop would otherwise never execute for that input. Initialize the counter to zero because no digits have been examined. Extract the last digit using `% 10`, test whether it is even using `% 2 === 0`, and remove it. Return the count only after all digits have been examined.

| Number before | Digit | Even? | Count | Number after |
|---:|---:|---|---:|---:|
| 2048 | 8 | Yes | 1 | 204 |
| 204 | 4 | Yes | 2 | 20 |
| 20 | 0 | Yes | 3 | 2 |
| 2 | 2 | Yes | 4 | 0 |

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

### Solution

The original function returns false immediately when divisor 2 fails. It never examines divisor 3, which divides 15 exactly.

```javascript
function hasDivisor(number, limit) {
  for (let divisor = 2; divisor <= limit; divisor++) {
    if (number % divisor === 0) {
      return true;
    }
  }

  return false;
}

console.log(hasDivisor(15, 5));
console.log(hasDivisor(17, 5));
```

```text
true
false
```

| Divisor | 15 % divisor | Action |
|---:|---:|---|
| 2 | 1 | Continue searching |
| 3 | 0 | Return true |

One successful match is enough to return true. One unsuccessful match is not enough to return false. The false return must occur after all candidates have failed.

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

### Solution

```javascript
function findReserveFailureDay(energy, dailyUsage, extraUsage, reserve, days) {
  if (energy < reserve) {
    return 0;
  }

  for (let day = 1; day <= days; day++) {
    energy -= dailyUsage;

    if (day % 3 === 0) {
      energy -= extraUsage;
    }

    if (energy < reserve) {
      return day;
    }
  }

  return -1;
}

console.log(findReserveFailureDay(500, 60, 30, 100, 10));
console.log(findReserveFailureDay(500, 60, 30, 100, 3));
console.log(findReserveFailureDay(80, 60, 30, 100, 5));
```

```text
6
-1
0
```

The guard clause checks the initial state. `energy -= dailyUsage` subtracts normal consumption each day. `day % 3 === 0` identifies diagnostic days. Check the reserve after both deductions. Use a strict less-than comparison because energy equal to the reserve is acceptable. Return the first failing day immediately; return -1 only if the entire period passes without failure.

| Day | Starting energy | Normal usage | Extra usage | Remaining | Action |
|---:|---:|---:|---:|---:|---|
| 1 | 500 | 60 | 0 | 440 | Continue |
| 2 | 440 | 60 | 0 | 380 | Continue |
| 3 | 380 | 60 | 30 | 290 | Continue |
| 4 | 290 | 60 | 0 | 230 | Continue |
| 5 | 230 | 60 | 0 | 170 | Continue |
| 6 | 170 | 60 | 30 | 80 | Return 6 |

## Advanced Exercise 9: Reversing a positive integer

### Question

Write a function that reverses the decimal digits of a non-negative integer without converting it into a string.

| **Input** | **Expected result** |
|-----------|---------------------|
| 1234      | 4321                |
| 507       | 705                 |
| 1200      | 21                  |
| 0         | 0                   |

### Solution

```javascript
function reverseNumber(number) {
  let reversed = 0;

  while (number > 0) {
    let digit = number % 10;
    reversed = reversed * 10 + digit;
    number = (number - digit) / 10;
  }

  return reversed;
}

console.log(reverseNumber(1234));
console.log(reverseNumber(507));
console.log(reverseNumber(1200));
console.log(reverseNumber(0));
```

```text
4321
705
21
0
```

`reversed * 10` shifts the accumulated digits one decimal position to the left, making room for the extracted digit. Adding `digit` places it in the units position. For example, `43 * 10 + 2` produces 432. Remove the extracted digit from the original number before the next iteration.

| Number before | Digit | Reversed before | Reversed after | Number after |
|---:|---:|---:|---:|---:|
| 1234 | 4 | 0 | 4 | 123 |
| 123 | 3 | 4 | 43 | 12 |
| 12 | 2 | 43 | 432 | 1 |
| 1 | 1 | 432 | 4321 | 0 |

Leading zeros in a reversed numeric result are not retained, so 1200 becomes 21. Zero returns zero without entering the loop.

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

### Solution

```javascript
// Reuse reverseNumber from Exercise 9.
function isPalindrome(number) {
  return number === reverseNumber(number);
}

console.log(isPalindrome(1221));
console.log(isPalindrome(1234));
console.log(isPalindrome(707));
console.log(isPalindrome(10));
console.log(isPalindrome(0));
```

```text
true
false
true
false
true
```

The call to `reverseNumber(number)` must finish before the strict equality comparison is evaluated. For 1221, the expression becomes `1221 === 1221`, which returns true. The original parameter is unchanged because the numeric argument is passed by value.

| Number | Reversed number | Returned boolean |
|---:|---:|---|
| 1221 | 1221 | true |
| 1234 | 4321 | false |
| 707 | 707 | true |
| 10 | 1 | false |
| 0 | 0 | true |

Reusing the earlier function avoids duplicating the digit-reversal logic.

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

### Solution

```javascript
function calculateTransportCapacity(vehicles, capacity, tripsPerDay, days) {
  return vehicles * capacity * tripsPerDay * days;
}

function findMinimumVehicles(packages, capacity, tripsPerDay, days, maxVehicles) {
  if (packages === 0) {
    return 0;
  }

  for (let vehicles = 1; vehicles <= maxVehicles; vehicles++) {
    let transported = calculateTransportCapacity(
      vehicles, capacity, tripsPerDay, days
    );

    if (transported >= packages) {
      return vehicles;
    }
  }

  return -1;
}

console.log(findMinimumVehicles(950, 50, 3, 2, 5));
console.log(findMinimumVehicles(1500, 50, 2, 2, 5));
console.log(findMinimumVehicles(200, 50, 2, 2, 5));
```

```text
4
-1
1
```

The capacity function multiplies the number of vehicles by the capacity per trip, trips per day and number of days. For one vehicle in the first test, `1 * 50 * 3 * 2` gives 300 packages. The search starts at one and increases the number of vehicles until the returned capacity is at least the required quantity. Because candidates are examined in ascending order, the first successful candidate is the minimum. If no candidate succeeds, return -1. The guard clause handles zero packages.

| Vehicles | Capacity over period | At least 950? | Action |
|---:|---:|---|---|
| 1 | 300 | No | Continue |
| 2 | 600 | No | Continue |
| 3 | 900 | No | Continue |
| 4 | 1200 | Yes | Return 4 |

For the second test, five vehicles can transport only `5 * 50 * 2 * 2 = 1000` packages, so the function returns -1. For the third test, one vehicle can transport exactly 200 packages, so it returns 1.

Direct arithmetic could solve this simplified capacity problem more efficiently, but the ascending search demonstrates reusable functions, early returns and minimum-configuration search patterns.
