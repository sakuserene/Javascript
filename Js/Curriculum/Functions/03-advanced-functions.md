# Advanced Functions

**Prerequisites:** intermediate functions and array methods. Study recursion before advanced algorithms; practice validation and testing throughout earlier stages.

## Curriculum

### 11.16 Function Composition

```text
+-- Composition fundamentals
|   +-- Combining small functions
|   +-- Compatible inputs and outputs
|   +-- Passing outputs as inputs
|   \-- Building larger operations
|
+-- Sequential composition
|   +-- Executing functions in order
|   +-- Storing intermediate results
|   +-- Passing intermediate results
|   \-- Tracing data flow
|
+-- Nested function invocation
|   +-- Passing function results directly
|   +-- Composing multiple function calls
|   +-- Understanding evaluation order
|   \-- Choosing nested calls versus intermediate variables
|
+-- Function pipelines
|   +-- Sequential data processing
|   +-- Transformation stages
|   +-- Validation stages
|   +-- Filtering stages
|   +-- Aggregation stages
|   \-- Combining processing stages
|
+-- Composition utilities
|   +-- Compose pattern
|   +-- Pipe pattern
|   +-- Composing two functions
|   +-- Composing multiple functions
|   \-- Creating reusable composition utilities
|
+-- Partial application
|   +-- Fixing selected arguments
|   +-- Creating specialized functions
|   +-- Reusing configured operations
|   \-- Basic partial application with closures
|
+-- Currying fundamentals
|   +-- Converting multi-parameter functions
|   +-- Sequential argument application
|   +-- Returning partially configured functions
|   \-- Currying versus partial application
|
\-- Composition problem-solving
    +-- Composing calculation functions
    +-- Composing validation functions
    +-- Composing transformation functions
    +-- Composing data processing functions
    \-- Recognizing composition opportunities
```

### 11.17 Recursive Functions

```text
+-- Recursion fundamentals
|   +-- Understanding recursion
|   +-- Functions calling themselves
|   +-- Recursive problem decomposition
|   +-- Smaller instances of a problem
|   \-- Recursion versus repetition
|
+-- Recursive function anatomy
|   +-- Base case
|   +-- Recursive case
|   +-- Recursive arguments
|   +-- Progress toward termination
|   \-- Returning recursive results
|
+-- Recursive execution
|   +-- Initial invocation
|   +-- Recursive invocation
|   +-- Recursive call stack
|   +-- Reaching the base case
|   +-- Returning through stack frames
|   +-- Stack unwinding
|   \-- Tracing recursive execution
|
+-- Recursive state
|   +-- Local variables per invocation
|   +-- Parameter-controlled state
|   +-- Accumulator parameters
|   +-- Index parameters
|   +-- Returning intermediate results
|   \-- Combining recursive results
|
+-- Recursive problem-solving patterns
|   +-- Repeating operations
|   +-- Counting
|   +-- Accumulation
|   +-- Sequence generation
|   +-- Factorial calculations
|   +-- Power calculations
|   +-- Searching
|   +-- Minimum and maximum
|   +-- Array traversal
|   +-- String traversal
|   +-- Filtering
|   +-- Transformation
|   +-- Nested array traversal
|   \-- Nested object traversal
|
+-- Types of recursion
|   +-- Direct recursion
|   +-- Indirect recursion
|   +-- Mutual recursion
|   +-- Linear recursion
|   +-- Tree recursion
|   \-- Tail recursion
|
+-- Advanced recursive patterns
|   +-- Divide and conquer
|   +-- Branching recursive calls
|   +-- Recursive combinations
|   +-- Recursive tree traversal
|   \-- Introduction to backtracking
|
+-- Recursive termination and errors
|   +-- Missing base cases
|   +-- Incorrect base cases
|   +-- Failure to approach termination
|   +-- Infinite recursion
|   +-- Stack overflow
|   \-- Handling invalid recursive inputs
|
\-- Recursion versus iteration
    +-- Converting loops into recursion
    +-- Converting recursion into loops
    +-- Comparing execution behavior
    +-- Comparing memory usage
    +-- Comparing readability
    +-- Understanding tail-call limitations
    \-- Selecting appropriate approaches
```

### 11.18 Function Error Handling

```text
+-- Function contracts
|   +-- Expected input types
|   +-- Expected input ranges
|   +-- Required inputs
|   +-- Expected output types
|   +-- Preconditions
|   \-- Postconditions
|
+-- Input validation
|   +-- Validating parameter types
|   +-- Validating numeric values
|   +-- Validating strings
|   +-- Validating arrays
|   +-- Validating objects
|   +-- Validating callbacks
|   \-- Validating multiple conditions
|
+-- Edge-case handling
|   +-- Missing arguments
|   +-- Undefined values
|   +-- Null values
|   +-- Empty strings
|   +-- Empty arrays
|   +-- Empty objects
|   +-- Zero and negative values
|   +-- NaN and Infinity
|   +-- Boundary values
|   \-- Unexpected data structures
|
+-- Handling invalid inputs
|   +-- Guard clauses
|   +-- Default values
|   +-- Fallback values
|   +-- Sentinel values
|   +-- Structured error results
|   \-- Rejecting invalid inputs
|
+-- Throwing errors
|   +-- Throw statements
|   +-- Error objects
|   +-- TypeError
|   +-- RangeError
|   +-- Meaningful error messages
|   \-- Choosing when to throw
|
+-- Catching errors
|   +-- Try blocks
|   +-- Catch blocks
|   +-- Finally blocks
|   +-- Accessing error information
|   +-- Recovering from errors
|   \-- Rethrowing errors
|
+-- Error propagation
|   +-- Errors inside functions
|   +-- Errors inside nested function calls
|   +-- Propagating errors to callers
|   +-- Handling errors at appropriate boundaries
|   \-- Avoiding silently ignored errors
|
\-- Defensive programming
    +-- Anticipating invalid inputs
    +-- Protecting function assumptions
    +-- Preventing invalid state
    +-- Failing early
    \-- Designing predictable failure behavior
```

### 11.19 Function Testing and Debugging

```text
+-- Manual function tracing
|   +-- Tracing argument values
|   +-- Tracing parameter values
|   +-- Tracing local variables
|   +-- Tracing conditions
|   +-- Tracing loop iterations
|   +-- Tracing return values
|   +-- Tracing nested function calls
|   +-- Tracing callbacks
|   +-- Tracing closures
|   \-- Tracing recursive functions
|
+-- Trace tables
|   +-- Parameter trace tables
|   +-- Variable trace tables
|   +-- Loop trace tables
|   +-- Return-value trace tables
|   +-- Function call trace tables
|   \-- Recursive call stack trace tables
|
+-- Debugging techniques
|   +-- Using console.log()
|   +-- Inspecting intermediate values
|   +-- Using breakpoints
|   +-- Stepping into functions
|   +-- Stepping over functions
|   +-- Stepping out of functions
|   +-- Inspecting variable scope
|   +-- Inspecting the call stack
|   \-- Reading error stack traces
|
+-- Common function errors
|   +-- Syntax errors
|   +-- Reference errors
|   +-- Type errors
|   +-- Logical errors
|   +-- Incorrect argument ordering
|   +-- Missing return values
|   +-- Incorrect variable scope
|   +-- Incorrect loop boundaries
|   +-- Unintended mutation
|   +-- Incorrect callback invocation
|   \-- Incorrect recursive termination
|
+-- Test case design
|   +-- Normal input cases
|   +-- Boundary cases
|   +-- Empty input cases
|   +-- Invalid input cases
|   +-- Duplicate value cases
|   +-- Extreme value cases
|   \-- Unexpected input cases
|
+-- Function assertions
|   +-- Defining expected results
|   +-- Comparing actual and expected results
|   +-- Testing primitive results
|   +-- Testing array results
|   +-- Testing object results
|   \-- Testing expected errors
|
+-- Unit testing fundamentals
|   +-- Testing individual functions
|   +-- Arranging test inputs
|   +-- Executing functions under test
|   +-- Asserting expected behavior
|   +-- Testing independent cases
|   \-- Introduction to regression testing
|
\-- Testing function behavior
    +-- Testing pure functions
    +-- Testing impure functions
    +-- Testing mutation behavior
    +-- Testing callback-based functions
    +-- Testing closure state
    +-- Testing recursive functions
    \-- Testing cooperating functions
```

### 11.20 Function Design and Best Practices

```text
+-- Function naming
|   +-- Communicating intent
|   +-- Naming actions
|   +-- Naming predicates
|   +-- Naming transformations
|   \-- Maintaining consistent conventions
|
+-- Function interface design
|   +-- Meaningful parameters
|   +-- Appropriate parameter ordering
|   +-- Managing parameter counts
|   +-- Configuration objects
|   +-- Sensible default values
|   +-- Clear return values
|   \-- Predictable input-output contracts
|
+-- Function responsibility
|   +-- Single responsibility
|   +-- Separation of concerns
|   +-- Appropriate abstraction levels
|   +-- Avoiding excessive responsibilities
|   \-- Avoiding unnecessary fragmentation
|
+-- Function readability
|   +-- Meaningful intermediate variables
|   +-- Clear expression structure
|   +-- Consistent formatting
|   +-- Simplifying conditions
|   +-- Reducing unnecessary nesting
|   +-- Using guard clauses
|   \-- Avoiding unnecessarily clever solutions
|
+-- Function reusability
|   +-- Parameterizing behavior
|   +-- Avoiding unnecessary hard-coded values
|   +-- Reducing external dependencies
|   +-- Creating independent operations
|   +-- Designing composable functions
|   \-- Balancing generality and simplicity
|
+-- State management
|   +-- Minimizing global state
|   +-- Managing local state
|   +-- Managing closure state
|   +-- Avoiding unintended mutation
|   +-- Making side effects explicit
|   \-- Preserving predictable behavior
|
+-- Function complexity
|   +-- Managing function length
|   +-- Managing conditional complexity
|   +-- Managing loop complexity
|   +-- Managing nesting depth
|   +-- Managing dependencies
|   \-- Simplifying complex functions
|
+-- Function performance
|   +-- Avoiding unnecessary operations
|   +-- Avoiding redundant calculations
|   +-- Avoiding redundant iterations
|   +-- Using early termination
|   +-- Managing temporary collections
|   +-- Understanding time complexity
|   +-- Understanding space complexity
|   \-- Avoiding premature optimization
|
+-- Function documentation
|   +-- Describing function purpose
|   +-- Documenting parameters
|   +-- Documenting return values
|   +-- Documenting expected errors
|   +-- Documenting mutation behavior
|   +-- Providing usage examples
|   \-- Introduction to JSDoc
|
+-- Function refactoring
|   +-- Improving naming
|   +-- Simplifying interfaces
|   +-- Extracting reusable operations
|   +-- Removing duplicated logic
|   +-- Reducing unnecessary dependencies
|   +-- Preserving existing behavior
|   \-- Verifying refactored functions
|
\-- Independent problem-solving
    +-- Recognizing problem categories
    +-- Selecting appropriate function patterns
    +-- Selecting appropriate function forms
    +-- Selecting appropriate parameters
    +-- Selecting appropriate return structures
    +-- Selecting appropriate abstractions
    +-- Combining multiple function patterns
    +-- Designing complete solutions
    +-- Evaluating alternative solutions
    \-- Improving existing solutions
```

## Further topics in the wider JavaScript roadmap

- Object methods, this, call(), apply(), bind(): objects and function context.
- Constructor and object factory functions: object-oriented programming.
- Generators: iterators and generators.
- Asynchronous callbacks, async functions and async generators: asynchronous JavaScript.
- Memoization: optimization.
- Debouncing and throttling: events and advanced patterns.
- Advanced backtracking: algorithms.
- Advanced currying: functional programming.

## Readiness checklist

- [ ] Compose reusable functions.
- [ ] Trace recursive calls and termination.
- [ ] Validate contracts and handle errors.
- [ ] Test, debug and refactor functions.
- [ ] Evaluate complexity and side effects.

## References

- [MDN Functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions)
- [MDN Function reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions)
- [JavaScript.info](https://javascript.info/)

## Navigation

Previous: [02-intermediate-functions.md](02-intermediate-functions.md)

Next: algorithms and advanced JavaScript.
