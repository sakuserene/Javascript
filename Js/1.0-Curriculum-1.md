# Complete JavaScript Curriculum

A progressive tree from beginner foundations to advanced language internals and professional engineering. Core ECMAScript precedes browser and server runtime APIs.

## 01. Introduction and programming foundations
- Programming foundations
  - Problem solving: decomposition, algorithms, pseudocode, flowcharts
  - Programming paradigms: procedural, object-oriented, functional, event-driven
- JavaScript introduction
  - History, ECMAScript, standardization, dynamic typing, multi-paradigm design
  - Engines: V8, SpiderMonkey, JavaScriptCore
  - Runtimes: browsers, Node.js, host APIs
- Environment setup
  - Editors, developer tools, console, REPL, script execution

## 02. Syntax and language fundamentals
- Lexical grammar
  - Tokens, identifiers, keywords, comments, whitespace, automatic semicolon insertion
- Variables and declarations
  - `var`, `let`, `const`; declaration, initialization, reassignment
- Data types
  - Primitives: undefined, null, boolean, number, bigint, string, symbol
  - Objects: identity, references, functions, arrays
  - `typeof`, type checking, primitive wrappers
- Literals
  - Numeric, string, boolean, null, object, array, regular expression, template literals
- Type conversion
  - Explicit conversion, implicit coercion, truthiness, falsiness
  - ToPrimitive, numeric and string conversion
- Strict mode

## 03. Operators and expressions
- Arithmetic: addition, subtraction, multiplication, division, remainder, exponentiation
- Assignment: simple, compound, logical assignment
- Comparison: relational, loose equality, strict equality, SameValue, SameValueZero
- Logical: AND, OR, NOT, nullish coalescing, short-circuiting
- Bitwise: AND, OR, XOR, NOT, shifts
- Special operators: conditional, comma, `typeof`, `void`, `delete`, `in`, `instanceof`, `new`, optional chaining
- Precedence, associativity, evaluation order, side effects

## 04. Control flow
- Conditional statements: if, else, switch, conditional expressions
- Loops: for, while, do-while, for-in, for-of
- Control transfer: break, continue, return, throw, labels
- Loop patterns: accumulation, searching, filtering, nested loops, early exits

## 05. Functions
- Function forms: declarations, expressions, arrow functions, methods
- Parameters and arguments: defaults, rest, destructuring, arguments object
- Return values and execution
- First-class functions: callbacks, higher-order functions
- Function patterns: IIFE, factory functions, constructor functions, recursion, composition
- Invocation: direct, method, constructor, `call`, `apply`, `bind`
- Callable versus constructible objects; lexical `this` in arrows

## 06. Strings and text processing
- String creation, immutability, indexing, length
- Methods
  - Search: includes, indexOf, startsWith, endsWith
  - Extraction: slice, substring, at
  - Transformation: replace, replaceAll, split, trim, padStart, padEnd, case conversion, normalization
- Template literals and tagged templates
- Unicode: UTF-16 code units, code points, surrogate pairs, grapheme clusters
- Regular expressions
  - Patterns, character classes, quantifiers, flags
  - Capturing and noncapturing groups, named groups, backreferences
  - Assertions, lookahead, lookbehind, greedy/lazy matching, backtracking
  - match, matchAll, search, replace, test, exec

## 07. Arrays and collections
- Arrays
  - Creation, indexing, length, sparse versus dense arrays
  - Mutation: push, pop, shift, unshift, splice, sort, reverse, fill, copyWithin
  - Nonmutating operations: slice, concat, flat, toSorted, toReversed, toSpliced, with
  - Search: find, findIndex, findLast, includes, indexOf
  - Iteration: forEach, map, filter, reduce, reduceRight, some, every, flatMap
  - Array.from, Array.of, Array.isArray, destructuring, spread, rest
- Map: keys, values, identity, iteration
- Set: uniqueness, union, intersection, difference, symmetric difference, subset/superset tests
- WeakMap and WeakSet: weak references and key restrictions

## 08. Objects and manipulation
- Object literals, computed keys, shorthand, methods
- Property access: dot, bracket, optional chaining
- Getters and setters
- Identity, references, shallow and deep copying, structuredClone (host API)
- Destructuring, spread and rest properties
- Enumeration: Object.keys, values, entries, own property checks
- Property descriptors: writable, enumerable, configurable, accessor descriptors
- Object.defineProperty, defineProperties, getOwnPropertyDescriptors
- Object.assign, fromEntries, groupBy, create
- Extensibility, sealing, freezing

## 09. Scope and execution mechanisms
- Global, function, block, module and lexical scope
- Scope chains, shadowing, identifier resolution
- Hoisting, temporal dead zone, declaration instantiation
- Execution contexts, environment records, call stack
- Closures: lexical capture, private state, loop bindings, lifetime
- `this`: default, implicit, explicit, constructor and lexical binding
- `globalThis` and global environment differences

## 10. Object-oriented programming
- Encapsulation, abstraction, inheritance, polymorphism
- Prototypes: prototype chain, delegation, own versus inherited properties
- Constructor functions, `new`, prototype property
- Classes: constructor, instance/static methods and fields, private fields, static blocks
- Inheritance: extends, super, overriding, subclassing built-ins
- Composition, mixins, factory patterns, delegation versus inheritance

## 11. Standard built-in objects
- Global functions: parseInt, parseFloat, isNaN, isFinite, URI encoding, eval risks
- Number: IEEE 754, precision, NaN, Infinity, negative zero, safe integers
- BigInt: arbitrary precision integer operations and restrictions
- Math: rounding, random, powers, logarithms, trigonometry
- Date: timestamps, time zones, parsing, formatting
- Temporal: instants, plain dates, zoned date-times, durations (check support)
- JSON: parse, stringify, reviver, replacer, serialization limitations
- Symbol: uniqueness, registry, well-known symbols
- Primitive wrapper objects
- Binary data: ArrayBuffer, SharedArrayBuffer, TypedArray, DataView
- Intl: number/date formatting, collation, plural rules, segmentation, relative time

## 12. Functional programming
- Pure functions, side effects, referential transparency
- Immutability, structural sharing, persistent data structures
- Higher-order functions, currying, partial application
- Composition, pipelines, memoization
- Declarative transformations: map, filter, reduce
- Functional state updates
- Advanced abstractions: functors, monads, applicatives, transducers (conceptual patterns)

## 13. Error handling and debugging
- Error types: Error, TypeError, ReferenceError, SyntaxError, RangeError, AggregateError
- throw, try, catch, finally, error cause
- Custom error classes, propagation, recovery
- Debugger, breakpoints, stepping, stack traces, watch expressions
- Defensive programming, validation, assertions, logging

## 14. Asynchronous JavaScript
- Synchronous versus asynchronous execution; concurrency versus parallelism
- Event loop: call stack, tasks, microtasks, host scheduling
- Callbacks, callback nesting, error-first callbacks
- Timers: setTimeout, setInterval, cancellation
- Promises: states, settlement, chaining, resolution, then, catch, finally
  - Combinators: all, allSettled, race, any
  - Promise.resolve, reject, withResolvers, try (check support)
- async/await: return values, error handling, sequential versus concurrent execution
- Advanced patterns: concurrency limits, cancellation with AbortController, timeouts, retries, exponential backoff, debounce, throttle, backpressure

## 15. Iterators and generators
- Iterable and iterator protocols: Symbol.iterator, next, done, value
- Custom iterables, iterator closing, lazy evaluation
- Iterator helpers: map, filter, take, drop, reduce, toArray (check support)
- Generators: function*, yield, yield*, next, return, throw
- Async iterators, async generators, for-await-of

## 16. Modules
- ECMAScript modules: named/default exports, imports, re-exports
- Dynamic import, import.meta, import attributes
- Linking, evaluation, live bindings, cyclic dependencies, top-level await
- Browser module loading, import maps, Node.js module resolution
- CommonJS: require, module.exports, interoperability
- Historical formats: AMD, UMD

## 17. Metaprogramming
- Reflect: property operations, invocation, construction
- Proxy: traps, forwarding, revocable proxies, invariants
- Well-known symbols: iterator, asyncIterator, toPrimitive, hasInstance, toStringTag, species
- Custom coercion: valueOf, toString, Symbol.toPrimitive
- Reactive objects, validation, interception patterns

## 18. Memory and engine internals
- Allocation, reachability, garbage collection, memory leaks
- WeakRef, FinalizationRegistry, nondeterministic collection
- Explicit resource management: using, await using, DisposableStack, AsyncDisposableStack (check support)
- Parsing, abstract syntax trees, interpretation, bytecode, JIT compilation
- Engine-specific optimization: shapes, inline caches, optimization and deoptimization
- Heap snapshots, allocation profiling, memory diagnostics

## 19. Browser JavaScript and Web APIs
- Browser environment: window, document, navigator, location, history
- Script loading: classic scripts, async, defer, modules
- DOM
  - Node tree, selection, traversal, creation, insertion, removal, cloning
  - Attributes, properties, dataset, textContent, innerHTML
  - CSSOM, styles, classes, layout and rendering
- Events: listeners, capture, target, bubbling, delegation, default actions, custom events
- Forms: inputs, FormData, validation, submission
- Document lifecycle: DOMContentLoaded, load, visibility
- Storage: cookies, localStorage, sessionStorage, IndexedDB, Cache API
- Observers: MutationObserver, IntersectionObserver, ResizeObserver
- Web components: custom elements, templates, slots, Shadow DOM
- Workers: dedicated/shared workers, service workers, messaging, structured clone, transferables
- Graphics: Canvas, SVG, WebGL, animation frames
- Files: Blob, File, FileReader, object URLs
- Capabilities: clipboard, geolocation, notifications, permissions
- Accessibility: semantic DOM, focus, keyboard interactions, ARIA

## 20. Networking
- HTTP: methods, status codes, headers, caching, content types
- Fetch API: Request, Response, Headers, body parsing, cancellation, error handling
- URL and URLSearchParams
- REST, GraphQL, pagination, authentication, rate limiting
- Real-time communication: WebSocket, server-sent events, WebRTC
- Streams: readable, writable, transform, piping, backpressure
- XMLHttpRequest and legacy AJAX

## 21. Server-side JavaScript and Node.js
- Node architecture: V8, libuv, event loop phases, thread pool
- Process: arguments, environment variables, signals, exit codes
- Core modules: fs, path, os, url, crypto, buffer, util
- EventEmitter, streams, buffers, pipeline
- HTTP servers, routing, middleware, validation, authentication
- Databases: drivers, queries, transactions, connection pooling
- Worker threads, child processes, interprocess communication
- Operations: configuration, logging, graceful shutdown, deployment, monitoring

## 22. Data structures and algorithms
- Complexity: Big O, time and space, amortized analysis
- Linear structures: arrays, linked lists, stacks, queues, deques, hash tables
- Nonlinear structures: trees, binary search trees, heaps, tries, graphs
- Searching: linear, binary, graph traversal
- Sorting: bubble, selection, insertion, merge, quick, heap sort
- Strategies: recursion, divide and conquer, two pointers, sliding window, greedy, backtracking, dynamic programming
- Advanced algorithms: shortest paths, topological sorting, union-find

## 23. Development tools and ecosystem
- npm, package.json, semantic versioning, lockfiles, dependencies
- Linting and formatting: ESLint, Prettier
- Build tools: bundling, transpilation, tree shaking, source maps, code splitting
- Compatibility: feature detection, polyfills, Babel, browser targets
- Git and collaborative workflows
- Optional extensions: TypeScript, frontend and backend frameworks

## 24. Testing
- Unit, integration, end-to-end, contract and regression tests
- Assertions, fixtures, setup/teardown, mocks, stubs, spies, fakes
- Async testing, fake timers, error paths
- Tools: Node test runner, Jest, Vitest, Playwright
- Coverage, continuous integration, deterministic tests

## 25. Security
- Trust boundaries, threat modeling, input validation, output encoding
- Same-origin policy, CORS, CSP
- XSS, CSRF, prototype pollution, injection, dependency risks
- Authentication, authorization, sessions, secure cookies
- Cryptography: secure randomness, hashing, encryption, signatures, Web Crypto and Node crypto
- Secure practices: secret management, least privilege, dependency auditing

## 26. Performance
- Measurement: profiling, benchmarks, performance marks and measures
- Execution: algorithmic efficiency, allocation, hot paths
- Rendering: layout, paint, compositing, layout thrashing
- Loading: lazy loading, caching, bundling, code splitting
- Metrics: Core Web Vitals, latency, throughput, memory usage
- Server performance: event loop blocking, streaming, caching, load testing

## 27. Architecture and design patterns
- SOLID principles, separation of concerns, cohesion, coupling
- Creational: factory, builder, singleton
- Structural: adapter, decorator, facade, proxy, composite
- Behavioral: observer, strategy, command, mediator, state
- JavaScript patterns: module, revealing module, pub/sub, dependency injection
- Architecture: layered, MVC, component-based, clean architecture
- State management: local/global state, reducers, reactive state, unidirectional data flow
- Maintainability: refactoring, contracts, documentation, boundaries

## 28. Advanced ECMAScript specification
- Lexical and syntactic grammar, early errors
- Language types versus specification types
- Abstract operations: coercion, equality, property access, invocation
- Internal slots and methods, ordinary and exotic objects
- Realms, agents, agent clusters, jobs and host hooks
- Shared memory, Atomics, memory model, synchronization
- Completion records, execution semantics
- TC39 proposal process, specification reading, implementation compatibility

## 29. Practical projects
- Beginner: calculator, quiz, number guessing game
- Intermediate: to-do application, shopping cart, persistent notes
- Advanced: API dashboard, real-time chat, REST API with database
- Expert: educational Promise implementation, custom iterators, reactive system, router, scheduler, cache, interpreter
- Professional delivery: requirements, architecture, tests, security, accessibility, performance, deployment and documentation

## Progressive learning path

```text
Foundations (01â€“04)
â””â”€â”€ Programming logic (05â€“06)
    â””â”€â”€ Data manipulation (07â€“08)
        â””â”€â”€ Deep language mechanisms (09â€“13)
            â””â”€â”€ Advanced language features (14â€“18)
                â”œâ”€â”€ Browser and networking track (19â€“20)
                â”œâ”€â”€ Server track (21)
                â””â”€â”€ Professional and expert engineering (22â€“29)
```

## Per-concept study template

- Definition and purpose
- Syntax and terminology
- Observable behavior and examples
- Internal mechanisms and specification semantics
- Practical use cases
- Edge cases and common mistakes
- Related concepts and prerequisites
- Engineering implications and best practices
- Exercises, assessment and implementation

## Documentation and references

- [MDN JavaScript Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)
- [MDN JavaScript Reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference)
- [ECMA-262: ECMAScript Language Specification](https://tc39.es/ecma262/)
- [ECMA-402: Internationalization API](https://tc39.es/ecma402/)
- [JavaScript.info](https://javascript.info/)
- [MDN Web APIs](https://developer.mozilla.org/en-US/docs/Web/API)
- [WHATWG HTML Standard](https://html.spec.whatwg.org/)
- [WHATWG DOM Standard](https://dom.spec.whatwg.org/)
- [WHATWG Fetch Standard](https://fetch.spec.whatwg.org/)
- [Node.js documentation](https://nodejs.org/docs/latest/api/)
- [Exploring JavaScript](https://exploringjs.com/)
- [You Don't Know JS Yet](https://github.com/getify/You-Dont-Know-JS)
- [V8 documentation](https://v8.dev/docs)
- [TC39 proposals](https://github.com/tc39/proposals)

## Scope and limitations

This curriculum prioritizes essential concepts rather than every individual API method or grammar production. ECMAScript language features, host APIs, and third-party ecosystem tools are distinct domains. Check compatibility for newer features. The curriculum is vanilla-JavaScript-first; frameworks and TypeScript are optional extensions.
