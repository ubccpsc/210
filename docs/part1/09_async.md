# Asynchronous Effects and Time

[Chapter 6](./06_state-mutation#side-effects) ended with side effects, changes that reach beyond a function and often beyond the program entirely. Reading from and changing the world outside the program brings a further complication, asynchrony, which affects how we design code. Files and services can also fail, so the code here uses the exceptions of [Chapter 7](./07_errors) and the assertions of [Chapter 8](./08_validation).

Programs become much more useful when they interact with other programs and other users. A weather station that can only summarize readings typed into its source code is a calculator, but a weather station that can load a year of readings from a file, fetch the current conditions from a web service, and make a report accessible over the web is a system. Most software systems need to interact with the world to accomplish their tasks:

> As a weather-station operator, I want to load past readings from a file and fetch current conditions from the regional service, so that my station can publish complete reports without my entering the data by hand.

But the outside world operates at a different pace than a program on a single computer. External interaction does not happen immediately, so programs have to be designed to cope with that slowness. The mechanics are a little tricky, but they let you read and write files and call web services. Those two capabilities are the foundation for a broad collection of common computing tasks.

## How Long Computers Wait

Computer processors are fast: a simple operation takes around a nanosecond. Everything outside the processor is slower, and the further away the data lives from the processor, the slower it gets. The table below gives a sense of how long an action would take if a single instruction on a local processor took one second.

| Operation | Typical time | Scaled: if one instruction took 1 second |
|---|---|---|
| One instruction | 1 ns | 1 second |
| Reading from an SSD | 150 µs | ~2 days |
| Network round trip, same city | 1 ms | ~11 days |
| Reading from a spinning disk | 10 ms | ~4 months |
| Cross-country network round trip | 150 ms | ~5 years |

Touching a disk or a network is between a hundred thousand and a hundred million times slower than computing. From the processor's point of view, asking a distant web service for the temperature and then waiting for the answer wastes time that could be spent on local work.

A call that waits like this is called **blocking**. A blocked function does not return until the slow work finishes, and the program makes no progress of any kind while waiting. For a program with nothing else to do, blocking costs little. For most programs it is a problem, because a program frozen for the duration of a network request cannot respond to its user, accept another request, or get any other work done.

### One Thread at a Time

What a program can do while it waits depends on the language's **threading model**. A **thread** is an independent sequence of executing statements.

Many languages (such as Java and Rust) let a program run several threads at once. This means that one thread can block on the network while the others keep working. Multiple threads are useful, but error-prone. The previous chapter showed how hard it is to reason about one sequence of mutations. With several threads mutating shared objects, it is even harder.

TypeScript makes a different design decision. A TypeScript program runs on a single thread. Exactly one statement is executing at any moment. This means you never have to wonder whether some other thread changed an object between two of your statements. The model is simple to reason about and easy to use.

But a single thread exposes us to the dilemma of waiting. If the only thread blocks while waiting for a file to be read from disk, the entire program appears to have hung. To get around this, TypeScript provides a mechanism for a program to start a slow operation, carry on with other work immediately, and come back to the result when it is ready. Computation that is set aside to run later like this is called **deferred computation**.

<details class="tooltip deep-dive">
<summary>Threads Elsewhere, and Why TypeScript Has One</summary>

In Java, creating a thread is a few lines of code. Large Java systems can run hundreds of them. Programmers must coordinate every access to shared state. Getting this wrong produces bugs such as deadlocks and race conditions, which appear and vanish depending on timing, so they are hard to reproduce and fix.

Rust goes further and uses its type system to rule out data races before the program runs, at the cost of a language that is harder to learn.

Python allows multiple threads, but in its standard implementation only one thread runs Python code at a time. In a simple Python program that uses neither threads nor `asyncio`, a network call or file read blocks: your code waits for the file to be read or the network call to finish.

JavaScript, the language TypeScript is built on, was designed for web browsers, where a page must stay responsive while images and data load. Its designers chose one thread plus deferred computation, a model that keeps a page responsive without the complexity of multiple threads. This has proven to be a durable choice and is the architecture of many of the systems that run the modern web.

</details>

## Callbacks

You have been using deferred computation since the first chapter of the book. Every test does it:

```typescript
test("longest freezing streak spans the early morning", () => {
    expect(longestFreezingStreak(day)).to.equal(2);
});
```

The anonymous function `() => { ... }` is not executed where it is written. It is handed to `test`, which stores it and runs it later, when the test framework decides. The thunks handed to `checkExpect` in the earlier chapters worked the same way. A function passed as an argument to be called later is a **callback**. Callbacks are how TypeScript expresses deferred computation.

One way to see a callback in action is to slow it down. The examples below print with `console.log`. The built-in function `setTimeout` takes a callback and a duration in milliseconds, and executes the callback sometime after the duration has passed:

```typescript
console.log("starting the kettle");

setTimeout(() => {
    console.log("kettle has boiled");
}, 10000);

console.log("getting a mug ready");
```

Run this and the output is:

```
starting the kettle
getting a mug ready
kettle has boiled        <- printed ten seconds later
```

This order breaks the model we have used in every previous chapter, where statements execute in the order they appear in the file. `setTimeout` does not block the program and wait ten seconds. It registers the callback and returns immediately, and the program continues to the next statement. Ten seconds later, when the timer expires, the callback runs.

Asynchronous programming requires a mental shift. While source code lists statements top to bottom, when each one runs is no longer the same as where it was written. This is another way the static and dynamic views of a program, from [Chapter 1](./01_new-language#static-and-dynamic-views), diverge.

Timers are predictable, because you register their duration when you start them. But callbacks are commonly used to allow programs to respond to unpredictable events. User interfaces (UIs) are the everyday example. Suppose the weather station's display has a refresh button. The program cannot know when the button will be clicked, or even whether it will be clicked at all. We could repeatedly check whether the button has been clicked, but checking constantly wastes computation, and checking only every few seconds makes the program slow to respond. Instead, to allow UIs to be responsive, the program registers a callback:

```typescript
// refreshButton is an object representing the on-screen button
refreshButton.addEventListener("click", () => {
    redrawForecast();   // runs once per click, whenever the user clicks
});
```

When the user clicks the refresh button, the runtime raises an **event** and places it on a queue. As soon as the thread is free, the queued callback runs. User interfaces work this way: clicks, keystrokes, touches, and window resizes are all events with callbacks registered to handle them, and between events the thread is free to do other work. This style is called **event-driven programming**, and callbacks are what make it possible.

<details class="tooltip deep-dive">
<summary>Debugging with <code>console.log</code> or a Debugger?</summary>

Printing with `console.log` is itself a side effect, because it changes something outside the program. It is also a common way to watch the order in which a program works, which is why we use it in this chapter, now that when something happens matters.

Printing becomes less useful as programs grow and become distributed. Your IDE's debugger is usually a better choice, because it lets you pause the program at any point and inspect its whole state.

</details>

<details class="tooltip deep-dive">
<summary>Behind the Scenes: The Event Loop</summary>

The runtime keeps a queue of callbacks that are ready to run, for example because a timer expired, a button was clicked, or data arrived from a disk or a network. The single thread runs a continuous cycle called the **event loop**. It takes the callback at the front of the queue, runs it to completion, and then takes the next one. If the queue is empty, the thread sleeps until something is added.

As a simplification, picture every kind of event waiting in one queue (real runtimes keep a few queues with different priorities, but the rules below still hold):

```graphviz
digraph eventLoop {
  rankdir = LR;
  node [shape = box, style = filled, fillcolor = white, fontname = "sans-serif", fontsize = 11];
  edge [fontname = "sans-serif", fontsize = 10];

  timer  [label = "timer\ncallback"];
  click  [label = "button\nclick"];
  data   [label = "disk or network\ndata"];
  queue  [label = "event loop queue", fillcolor = "#eeeeee"];
  thread [label = "single thread", fillcolor = "#cfe8ff"];

  timer  -> queue;
  click  -> queue;
  data   -> queue;
  queue  -> thread [label = "one at a time"];
}
```
<!-- caption="Every event waits in one queue, served by the single thread one at a time." -->

This design has two consequences. First, a callback is never interrupted partway through, so no other code runs until it returns, and single-threaded programs are simple to reason about for that reason. It also means a callback that computes for a long time freezes the rest of the program, because the loop cannot move on until the callback returns. Second, a timer duration such as `10000` means the callback is queued no earlier than ten seconds from now. If the thread is busy when the timer expires, the callback waits in the queue for its turn, so the event loop guarantees the order callbacks run in, but not their exact timing.

</details>

## Promises: A Future Value

Callbacks defer computation, but they do not provide a way to return results. Reading a file produces the file's contents, and fetching from a web service produces a response. The program needs that value, but it will not exist until the slow operation finishes, and the program should not stop while it waits. TypeScript represents a result that will arrive later as an object called a **promise**.

A promise works like a ticket at a busy coffee shop. Instead of standing at the espresso machine until your drink is poured, you are handed a numbered ticket and can sit at a table and check your phone. When your drink is ready, your number is called and you trade the ticket for the drink.

A slow operation returns its promise immediately. Like any other value, a promise can be stored in a variable, passed to a function, or placed in an array.

A promise's type says what it will eventually deliver. A `Promise<string>` will deliver a `string`, and a `Promise<Reading[]>` will deliver an array of readings. This is the same generic notation that `LinkedList<T>` used in [Chapter 2](./02_model-types#playlists).

Promise objects have three possible states. Every promise begins as **pending**, while the work is still underway. When the work it was waiting for is done, the promise completes, or _settles_, in one of two ways. It can be **fulfilled**, holding the delivered value, or **rejected**, holding an error that explains why the value could not be produced. The language maintains two invariants on every promise. A promise settles at most once, and once settled, its state and value never change.

```graphviz
digraph promiseStates {
  rankdir = LR;
  node [shape = box, style = "rounded,filled", fillcolor = white, fontname = "sans-serif", fontsize = 11];
  edge [fontname = "sans-serif", fontsize = 10];

  start [shape = circle, style = filled, fillcolor = black, label = "", width = 0.18];
  done  [shape = doublecircle, label = "", width = 0.16];

  Pending;
  Fulfilled;
  Rejected;

  start -> Pending;
  Pending -> Fulfilled [label = "success"];
  Pending -> Rejected  [label = "failure"];
  Fulfilled -> done;
  Rejected -> done;
}
```
<!-- caption="Promise states. Promises settle once and only once." -->

You will rarely create a promise yourself. Slow operations create them for you, and the file-reading and web-fetching functions later in this chapter all return them.

You will see promises often in return types. When a function's signature says it returns a `Promise<string>`, the call returns immediately, but what it returns does not yet contain the value you want. That value will be available only when the promise settles. Here is what happens when the promise itself is treated as the value:

```typescript
import { readFile } from "fs/promises";

const contents: Promise<string> = readFile("report.txt", "utf8");  // returns immediately
console.log(contents);  // prints "Promise { <pending> }", not the file's text
```

`readFile` returns a `Promise<string>`, so `contents` holds a pending promise. When the `console.log` runs, the disk has not yet finished reading the file. The type checker knows this too. `contents` has the type `Promise<string>`, not `string`, so `contents.length` is a compile error. The type system will not let you use the promise as if it were the value it stands for. The next section shows how to get the value.

<details class="tooltip ts-tips">
<summary>Collecting Promise Values with <code>.then</code></summary>

Every promise has a method named `then`, which accepts a callback. The promise calls that callback with the value once it is fulfilled:

```typescript
readFile("report.txt", "utf8").then((contents: string) => {
    console.log(contents);  // the file's text, printed once it has arrived
});
```

This is how callbacks and promises connect. A promise is an object that runs callbacks for you when its value arrives, and the `await` syntax in the next section is built on this mechanism.

We show `then` here so you will recognize it in documentation and in other people's code, but we will not use it in this course. `await` is _syntactic sugar_ for `then`: syntax that adds no new meaning, but makes the same thing easier to write and read. (In ISL, `(define (f x) ...)` is syntactic sugar for `(define f (lambda (x) ...))` in the same way.)

</details>

## `async` and `await`

Here is a function that reads a file using `readFile`, the promise-returning function from the previous section:

```typescript
import { readFile } from "fs/promises";

/**
 * Reads today's report.
 *
 * @returns {Promise<string>} the text of report.txt.
 */
async function loadReport(): Promise<string> {
    const report: string = await readFile("report.txt", "utf8");
    return report;
}
```

`await` takes a promise and produces the value it delivers. Above, `readFile(...)` is a `Promise<string>`, so `await readFile(...)` is a `string`. When execution reaches the `await`, the function pauses until the promise settles, and then continues with the value as if the file's contents had been returned directly.

The key property of `await` is that it pauses the function, not the program. While `loadReport` is suspended at the `await`, the thread is free, and everything else the program has to do (timers, other deferred work, and other paused functions whose promises have settled) continues.

<details class="tooltip ts-tips">
<summary><code>await</code></summary>

The expression
```typescript
await <expression>
```

where `<expression>` evaluates to a value of `Promise<T>` type, suspends execution until the promise settles. If the promise is fulfilled, `await <expression>` evaluates to the value it delivers, and execution resumes from there. If the promise is rejected, the `await` throws the promise's error instead, as if the awaited call had thrown it, and the exception propagates as described in [Chapter 7](./07_errors#exception-propagation).
</details>

`async` marks a function that may contain `await`, and it changes the function's return type. An `async` function always returns a promise of its result. `loadReport` is declared to return `Promise<string>`, not `string`, even though its body returns a string, because `loadReport` cannot give its caller a `string` immediately. It is itself waiting on `readFile`, so the caller of `loadReport` must in turn await `loadReport`.

The caller gets a ticket of its own and collects it the same way, with `await`. This means asynchrony spreads upward. A function that awaits must be `async`, so any caller that needs its result must await it and be `async` itself, up to the top of the program.

<details class="tooltip ts-tips">
<summary><code>async</code></summary>

The keyword `async` declares that a function may wait on a promise.

```typescript
async function f(x: X, y: Y, z: Z): Promise<T> {
    // function body must return a T
    // or a Promise<T>
}
```

If an `await` expression appears in a function body, that function must be declared `async`.

The body decides how the returned promise settles. When the body returns a value, the promise is fulfilled with it. When the body throws, the promise is rejected with the thrown error.

</details>

`async` and `await` do not make anything run faster, and they do not create threads. There is still exactly one statement executing at any moment. They are a more readable syntax for deferred computation: the same deferral the `setTimeout` example performed with a callback, written so that the code reads top to bottom again.

Promises and `async`/`await` work because the slow part of the work never needed our thread. When `readFile` starts, the request is handed to the language runtime and the operating system, which carry out the operation in the background. Blocking was never necessary, because the thread could not help with that work anyway. With `await`, the thread spends the waiting time running whatever else is ready (or, in a user interface, staying responsive), and the paused function continues when its value arrives.

<details class="tooltip deep-dive">
<summary>Systems Details: Your Program, the Runtime, and the Operating System</summary>

A TypeScript program is the top layer of a stack, and each layer below it does part of the waiting. Beneath your program sits the runtime environment. One of the most common runtimes is [Node](https://nodejs.org/), which executes your compiled code, runs the event loop described earlier in this chapter, and provides functions the language itself does not have, including `setTimeout`, `readFile`, and `fetch`.

Beneath the runtime sits the **operating system**, which manages the machine's hardware on behalf of all running programs at once. Your program never touches a disk or a network card directly. Its requests are passed down this stack.

Consider a single `readFile`. Your function calls `readFile`, the runtime hands the request to one of a few helper threads it keeps for file operations, and that thread, not yours, waits while the operating system and the disk fetch the bytes. Network requests need no helper thread at all: the runtime registers them with the operating system, which records who should be told when data arrives. When the disk finishes, it signals the operating system (using a mechanism called an interrupt), the operating system passes the data up to the runtime, and the runtime fulfills the promise and places your paused function on the event loop's queue. The next time the loop reaches it, your function resumes at the `await` with the value.

The same sequence as a diagram:

```plantuml
@startuml
skinparam monochrome true
skinparam shadowing false
participant "your function" as F
participant "runtime" as R
participant "operating system" as OS
participant "disk" as D

F -> R : readFile(...)
R -> OS : ask for the file
OS -> D : fetch the bytes
R --> F : Promise (pending), returns at once
note over F: thread runs other ready work
D --> OS : bytes ready (interrupt)
OS --> R : hand the data up
R --> F : resume the awaiting function
@enduml
```
<!-- caption="A file read passing down the runtime and operating system and back." -->

A paused function resumes through the same queue that clicks and timer callbacks use. Everything shares that one queue, served by the one thread, which is why a long-running computation delays everything: file results, button clicks, and resumed functions all wait behind it.

This layered design is why a single thread is enough. The waiting is done by the hardware, the operating system and the runtime's helper threads, which can handle thousands of requests at once, and your program's thread is used only for running your code. This is how a Node-based web server can handle thousands of simultaneous connections on a single thread.

</details>

A common mistake in asynchronous code is calling a promise-returning function and forgetting the `await`. Sometimes the type checker catches it, for example when the promise is assigned to a variable declared as `string`. Sometimes the mistake only shows up when the program runs, as in the `console.log` example in the previous section, which printed a pending promise instead of the file's text. When the result is not used at all, the types raise no objection. A bare `loadReport();` on its own line compiles, starts the work, and continues without waiting, which is almost never what the surrounding code intends.

<details class="tooltip ts-tips">
<summary>Testing <code>async</code> Functions</summary>

The function you hand to `test` can be marked `async` too, and then it can await the functions it is testing:

```typescript
test("the report loads", async () => {
    const report: string = await loadReport();
    expect(report.length).to.be.greaterThan(0);
});
```

An `async` test function returns a promise, and the test runner awaits it, so the test does not finish until every `await` inside it has completed. Each async call inside the body still needs its own `await`. Without it, the next line works with a promise rather than the value it delivers, and `expect` compares the promise itself.

When an `async` function fails, the call still returns a promise, which rejects later, so `expect(() => f()).to.throw(...)` from [Chapter 8](./08_validation#from-checkexpect-to-expect) cannot see the failure. `rejects` tells `expect` to wait for the promise and then make its assertion about the rejection:

```typescript
test("reading a missing file rejects the promise", async () => {
    await expect(readFile("no-such-file.txt", "utf8")).rejects.toThrow();
});
```

After `rejects`, the assertion is written `toThrow`, as one word. `to.throw` behaves the same when the test runs, but the type checker does not accept it after `rejects`. The assertion passes if the promise rejects and fails if it fulfills. Like `to.throw`, it accepts a message: `rejects.toThrow("no such file")` also requires the error's message to contain that text. Here the message comes from the operating system, so the test leaves it out. The counterpart of `rejects` is `resolves`, which waits for a promise that should fulfill, as in `await expect(loadReport()).resolves.to.equal("...")`.

Without the `await` in front of `expect`, the test function finishes before the assertion has run. The test is reported as passing, and any failure appears only afterwards, as an unhandled error in the test run.

</details>

<details class="tooltip exercise">
<summary>Check Your Understanding of <code>async</code></summary>

Consider the following piece of code. It uses the promise-returning version of `setTimeout` from Node's `timers/promises` module, which waits the given number of milliseconds and then fulfills with the given value:
```typescript
import { setTimeout } from "timers/promises";

async function slowlyReturnsThree(): Promise<number> {
    const three: number = await setTimeout(10000, 3);
    return three;
}
```
The function is annotated to return `Promise<number>`. However, the `return three` statement returns `three`, a variable whose type is `number`, not `Promise<number>`.

Should the return type of `slowlyReturnsThree` be `number` or `Promise<number>`? Explain why in your own words.

<details class="tooltip deep-dive"><summary>Solution</summary>

`Promise<number>`. An `async` function always returns a promise. `return three` fulfills the function's promise with `3`. The return type describes what the caller receives from the call, which is a promise that delivers a `number` once the ten seconds have passed. The caller gets the `3` by awaiting it.

Writing `number` as the return type is a compile error: `The return type of an async function or method must be the global Promise<T> type. Did you mean to write 'Promise<number>'?` Printing `slowlyReturnsThree()` without `await` shows `Promise { <pending> }`, and `await slowlyReturnsThree()` gives `3`.

</details>

</details>

### Reading and Writing Files

With `async` and `await`, we can now read and write files. Node, the runtime that executes our TypeScript programs, provides a standard library whose file-system module exports the two functions we will use: `readFile`, which delivers a file's contents, and `writeFile`, which replaces them. Both involve the disk latencies from the table at the start of this chapter, so both return promises.

```typescript
import { readFile, writeFile } from "fs/promises";

/**
 * Copies today's report into the station archive.
 * Modifies the file system: creates or replaces archive.txt.
 */
async function archiveReport(): Promise<void> {
    const report: string = await readFile("report.txt", "utf8");
    await writeFile("archive.txt", report);
}
```

The documentation says what the function modifies, as [Chapter 6](./06_state-mutation#side-effects) required. Writing a file is a side effect that outlives the function, and even the entire program. The order of the `await`s also matters. `writeFile` cannot start until the contents have arrived, and the sequence of awaits expresses that dependency. The function pauses at the first `await`, resumes when the contents arrive, pauses at the second, and resumes when the write completes. The rest of the program keeps running throughout.

<details class="tooltip ts-tips">
<summary>Text Encoding (the <code>"utf8"</code> Argument)</summary>

Files on disk are stored as raw bytes. The second argument to `readFile` names the **text encoding** to use when turning those bytes into a string, and `"utf8"` is the standard encoding for text and the one to use in this course. Without the argument, `readFile` delivers raw bytes rather than a `string`.

</details>

### When a File Cannot Be Read

`readFile` rejects its promise when the file does not exist or cannot be read, and the rejection reaches the program at the `await` as an exception. As in [Chapter 7](./07_errors#exception-propagation), the exception propagates up through each `async` caller, at that caller's own `await`, until a `catch` handles it. A function that can [recover](./07_errors#recovering-or-reporting) from a missing file catches the failure itself:

```typescript
/**
 * Reads the station's notes, which are optional.
 *
 * @returns {Promise<string>} the text of notes.txt, or "" when it cannot be read.
 */
async function loadNotes(): Promise<string> {
    try {
        return await readFile("notes.txt", "utf8");
    } catch {
        return "";
    }
}
```

The `catch` handles the rejection only because the `await` is inside the `try`. Written as `return readFile("notes.txt", "utf8")`, the function would hand the pending promise to its caller and leave the `try` before the read finished, so a later rejection would never reach the `catch`.

`loadReport` has no sensible answer when `report.txt` is missing, so it does not catch. The exception propagates to code that knows what to do with it, following the rule in [Chapter 7](./07_errors#results-or-exceptions).

### Throwing from an `async` Function

An error thrown inside an `async` function reaches the caller the way a `readFile` failure does, as a rejected promise. For example, if `loadReport` refuses a report with no text:

```typescript
/**
 * Reads today's report.
 *
 * @returns {Promise<string>} the text of report.txt.
 * @throws {Error} "report.txt is empty" when the file has no text.
 */
async function loadReport(): Promise<string> {
    const report: string = await readFile("report.txt", "utf8");
    if (report.length === 0) {
        throw new Error("report.txt is empty");
    }
    return report;
}
```

A call to `loadReport()` still returns a promise, and the `throw` rejects that promise. The error becomes an exception again at the caller's `await`:

| The body of the `async` function | The promise it returned | The caller's `await` |
|---|---|---|
| returns a value | is fulfilled with that value | evaluates to the value |
| throws an error | is rejected with that error | throws the error |

A caller therefore sees a missing file and an empty file in the same way, and one `try`/`catch` around the `await` handles both of these cases:

```typescript
/**
 * Prints today's report, or a notice when there is no usable report.
 */
async function printReport(): Promise<void> {
    try {
        const report: string = await loadReport();
        console.log(report);
    } catch {
        console.log("no report today");
    }
}
```

`loadReport` can now fail in two ways, so the test for the new failure gives the message to tell them apart:

```typescript
test("an empty report rejects the promise", async () => {
    await writeFile("report.txt", "", "utf8");
    await expect(loadReport()).rejects.toThrow("report.txt is empty");
});
```

Forgetting the `await` is more costly when the call can fail. If `printReport` called `loadReport();` on a line of its own, without the `await`, the `try` block would finish while the promise was still pending, so the `catch` would never run. This means when the promise later rejected, no code would be waiting to catch it. This is called an _unhandled rejection_.

### Converting Text to Numbers

`readFile` returns a string, even if the file holds numbers. A line in a temperature log that represents `-4` arrives as the string `"-4"`, and the compiler will not accept that where it requires a `number`. But we can convert strings to numbers directly in the language:

```typescript
test("text spelling a number converts", () => {
    expect(Number("-4")).to.equal(-4);
    expect(Number("3.5")).to.equal(3.5);
    expect(Number(" 12 ")).to.equal(12);    // surrounding spaces are ignored
});
```

`Number` always returns a number, for any string, so two kinds of text need care. The first is text with nothing in it. An empty string, or a string holding only spaces, converts to `0`:

```typescript
test("an empty string converts to 0", () => {
    expect(Number("")).to.equal(0);
});
```

A blank line in a temperature log would be recorded as a reading of zero degrees.

The second is text that does not represent a valid number, which converts to `NaN`, short for "not a number". `NaN` is a value of type `number`, so the compiler accepts it anywhere a number is expected, but every comparison involving `NaN` is false:

```typescript
const notANumber: number = Number("mild");   // NaN

test("NaN fails every comparison", () => {
    expect(notANumber < 0).to.be.false;
    expect(notANumber > 23).to.be.false;
    expect(notANumber === notANumber).to.be.false;
});
```

The first two assertions show the danger. A range check written as `hour < 0 || hour > 23` finds nothing wrong with `NaN`, so an hour that could not be read would be accepted as valid. The third shows that comparing a value with `NaN` using `===` cannot detect it either. There are two built-in functions that can evaluate `NaN`:

- `Number.isFinite(value)` returns `true` for any valid number. It is `false` for `NaN` and `Infinity`, which is what text spelling a number too large to represent converts to.
- `Number.isInteger(value)` is `true` only for whole numbers, so it is `false` for `6.5` and for `NaN`.

A conversion from text to a number has three steps: refuse empty text, convert it, and check the number before comparing it. Text that is not a valid hour is a routine part of reading data, and the immediate caller should always deal with it. By the criteria of [Chapter 7](./07_errors#results-or-exceptions), that makes a returned failure the better choice, so `toHour` uses the `Result` type from [Chapter 3](./03_checking-invariants#erroneous-outcomes) to report which step failed:

```typescript
/**
 * Converts the text of an hour into a number.
 *
 * @param {string} text the text to convert.
 * @returns {Result<number, string>} ok: true with a whole number from 0 to 23,
 * or ok: false with a description of what was wrong with the text.
 */
function toHour(text: string): Result<number, string> {
    if (text.trim() === "") {
        return { ok: false, error: "hour is empty" };
    }
    const hour: number = Number(text);
    if (Number.isInteger(hour) === false) {
        return { ok: false, error: "hour is not a whole number: " + text };
    }
    if (hour < 0 || hour > 23) {
        return { ok: false, error: "hour is not from 0 to 23: " + text };
    }
    return { ok: true, value: hour };
}

test("an hour in range converts", () => {
    expect(toHour("6")).to.deep.equal({ ok: true, value: 6 });
});

test("a word is refused", () => {
    expect(toHour("noon")).to.deep.equal({
        ok: false,
        error: "hour is not a whole number: noon"
    });
});
```

`text.trim()` removes any spaces at the start and end from `text`, so the first check refuses both an empty string and a string of spaces. The `Number.isInteger` check comes before the range check because it is the one that catches `NaN`.

### Reading and Writing JSON

Programs frequently send and receive data. They save it to files, send it across the network to other machines, and exchange it with programs written in other languages. To do any of that, the data has to be captured in a format that is agreed on ahead of time. A commonly used format is **JSON**, short for *J*ava*S*cript *O*bject *N*otation. You have already seen JSON in this course: the metadata files in the learning activities, such as `package.json` and `tsconfig.json`, are JSON files.

JSON's syntax is almost exactly the object and array literals you have been writing. Every JSON value is one of a small, fixed set of kinds. Four of them are the primitive values you already know, written just as they are in TypeScript:

- `string`, always in double quotes: `"CPSC 210"`
- `number`, with no distinction drawn between integers and decimals: `4`, `-273.15`
- `boolean`: `true` or `false`
- `null`, for the deliberate absence of a value: `null`

The other two kinds are containers that hold other values, so JSON can describe structured data.

A **JSON object** groups related values together inside `{ }`:

```json
{
  "hour": 6,
  "tempCelsius": -4,
  "freezing": true
}
```

Each entry has two parts separated by a `:`. The name on the left, `"hour"`, is the **key**. The value on the right, `6`, is what is recorded for that key. A key is always a string. Each key is unique within an object.

A **JSON array** is an ordered list of values inside `[ ]`:

```json
[ -4, -1, 3, 8, 2, -2 ]
```

The values in an array can be any JSON value, including objects:

```json
[
  { "hour": 6, "tempCelsius": -4 },
  { "hour": 9, "tempCelsius": -1 },
  { "hour": 12, "tempCelsius": 3 }
]
```

JSON is flexible because values nest. The value filed under a key, or sitting in an array, may itself be an object or an array, and those may hold further objects and arrays. That is all of JSON: four primitive values, objects, and arrays, nested as required to describe data.

<details class="tooltip deep-dive">
<summary>A Complete JSON Document</summary>

A full weather-station report brings every kind together at once:

```json
{
  "stationId": "YVR-2",
  "active": true,
  "location": {
    "name": "Vancouver International Airport",
    "latitude": 49.19,
    "longitude": -123.18
  },
  "elevationMetres": 4,
  "readings": [
    { "hour": 6, "tempCelsius": -4, "note": null },
    { "hour": 9, "tempCelsius": -1, "note": "frost reported" }
  ],
  "tags": [ "coastal", "automated" ]
}
```

The whole document is one object. The value under `"location"` is a second object, nested inside the first. The value under `"readings"` is an array of objects, and inside one of those, `"note"` is `null` for the reading with no note and a string for the one that has it. The value under `"tags"` is an array of strings. Every value, at every depth, is one of the kinds above.

</details>

JSON only contains text. It cannot contain functions or variables. This simplicity is why JSON is so widely used. Because JSON is not tied to a specific language, a Python program can produce it, a file can store it, and your TypeScript program can consume it. The two sides only need to agree on the shape of the data. Engineers can also read JSON files without special tools.

Because JSON is text, a program cannot work with it as values directly. Two built-in functions convert between the notation and TypeScript values.

`JSON.stringify` goes from a value to text. Give it any array, object, or primitive and it returns a string in JSON notation:

```typescript
const twoReadings: Reading[] = [
    { hour: 6, tempCelsius: -4 },
    { hour: 12, tempCelsius: 3 }
];

const text: string = JSON.stringify(twoReadings);
// '[{"hour":6,"tempCelsius":-4},{"hour":12,"tempCelsius":3}]'
```

The output is compact and hard to read. When a person has to read it, as with a configuration file, a third argument adds indentation:

```typescript
JSON.stringify(twoReadings, null, 4);   // the same data, indented by four spaces
```

`JSON.parse` transforms data the other way, from text back to a value:

```typescript
const restored: Reading[] = JSON.parse(text);   // our own JSON, so the shape is known
```

`restored` now holds an array of objects, which the array operations from [Chapter 5](./05_arrays) can act on.

Two cautions follow from JSON being nothing but text. The first is that the conversion is lossy in one direction. JSON has no notation for a date, `undefined`, or a function. `JSON.stringify` turns a date into a string, and leaves out object properties whose value is `undefined` or a function, without complaint. A value that goes through `stringify` and back through `parse` equals the original only when everything in it was a kind JSON can express. The second is that `JSON.parse` cannot know what the text contains. The text is not available until the program runs, so the compiler cannot inspect it or give the result a meaningful type. An annotation like the one on `restored` records what we expect, but checks nothing:

```typescript
const readings: Reading[] = JSON.parse(text);   // hoped for, not checked
```

The compiler accepts that line and then checks every later use of `readings` against a type nobody verified. If the text came from a file somebody edited by hand, from another team's program, or from an older version of the format, the values may be nothing like `Reading`, and the compiler has no way to know. JSON your own code produced has a shape you know. Data from somewhere you do not control must be checked before it is trusted.

Together with `readFile` and `writeFile`, `JSON.stringify` and `JSON.parse` let a program save its data to a file and load it back later.

### Checking Parsed Data

A value returned by `JSON.parse` can be checked while the program runs. The first step is to give the value a type that says nothing is known about it yet. That type is `unknown`:

```typescript
const raw: unknown = JSON.parse(text);
raw.hour;                        // compile error: 'raw' is of type 'unknown'
const hour: number = raw;        // compile error: Type 'unknown' is not assignable to type 'number'
```

A value of type `unknown` can be stored and can be passed to a function. The two errors above show why `unknown` exists. If we used  `Reading[]` as the type annotation, the compiler would assume a data shape that had not been verified. With `unknown`, it refuses every use of the value until the code has checked to confirm what the value is.

The check is the `typeof` operator. `typeof x` returns the string name of the kind of value `x` holds:

| Value | `typeof` |
|---|---|
| `6` | `"number"` |
| `"6"` | `"string"` |
| `true` | `"boolean"` |
| `undefined` | `"undefined"` |
| `{ hour: 6 }` | `"object"` |
| `[6, 9]` | `"object"` |
| `null` | `"object"` |

Comparing `typeof` against one of these strings narrows the type, as checking a discriminator did in [Chapter 2](./02_model-types#branching-on-the-case). Inside the `if`, the compiler knows what the value is:

```typescript
const raw: unknown = JSON.parse("21");
if (typeof raw === "number") {
    raw * 2;     // allowed: raw is a number here
}
```

The last three rows of the table require specific care. An object, an array, and `null` all report `"object"`, and JSON text can hold any of the three. Establishing that a value is an object with named fields takes three checks: `typeof` is `"object"`, the value is not `null`, and `Array.isArray`, which is `true` only for an array, is `false`.

After those checks the fields can be read, one at a time, as values that are themselves `unknown`. The type `Record<string, unknown>` describes an object in that state: its keys are strings and nothing is known about its values. It uses the generic notation of `Promise<T>`, with one type for the keys and one for the values.

A converter for one `Reading` puts these pieces together. As `toHour` did, it returns a `Result`, so the caller receives either a reading it can trust or a description of what was wrong:

```typescript
/**
 * Converts a parsed JSON value into a Reading.
 *
 * @param {unknown} raw the parsed value, of unknown shape.
 * @returns {Result<Reading, string>} ok: true with a valid reading, or
 * ok: false with a description of the first problem found.
 */
function toReading(raw: unknown): Result<Reading, string> {
    if (typeof raw !== "object" || raw === null || Array.isArray(raw) === true) {
        return { ok: false, error: "a reading must be a JSON object" };
    }
    const fields: Record<string, unknown> = raw as Record<string, unknown>;

    const hour: unknown = fields.hour;
    if (typeof hour !== "number" || Number.isInteger(hour) === false) {
        return { ok: false, error: "hour is missing or not a whole number" };
    }
    if (hour < 0 || hour > 23) {
        return { ok: false, error: "hour is not from 0 to 23" };
    }

    const tempCelsius: unknown = fields.tempCelsius;
    if (typeof tempCelsius !== "number") {
        return { ok: false, error: "tempCelsius is missing or not a number" };
    }

    return { ok: true, value: { hour: hour, tempCelsius: tempCelsius } };
}
```

<details class="tooltip ts-tips">
<summary>The <code>as</code> Operator</summary>

After the first `if`, the compiler has narrowed `raw` to the type `object`, and that type does not allow a property to be read by name. `raw as Record<string, unknown>` tells the compiler to treat `raw` as the named type, which does.

`as` does not check or convert anything. It is safe on this line only because the three checks above it have already established that the value is an object, is not `null`, and is not an array. Do not use `as` to just make a type error go away as this can cause hidden errors when that assumption proves false (e.g., when a text file is malformed).

</details>

Each field is handled the same way: read it as `unknown`, check it with `typeof`, and only then use it. A field missing in the text reads as `undefined`, whose `typeof` is `"undefined"`, so one comparison against `"number"` refuses a missing field and a field of the wrong type. A field the type does not mention, such as a `note`, is never read and is left out of the result. The returned `Reading` is built from the checked values, and the invariant on `hour` from [Chapter 5](./05_arrays) holds for it because the converter checked that too.

```typescript
test("a well-formed reading converts", () => {
    expect(toReading(JSON.parse('{ "hour": 6, "tempCelsius": -4 }'))).to.deep.equal({
        ok: true,
        value: { hour: 6, tempCelsius: -4 }
    });
});

test("a renamed field is reported", () => {
    expect(toReading(JSON.parse('{ "hour": 6, "temp": -4 }'))).to.deep.equal({
        ok: false,
        error: "tempCelsius is missing or not a number"
    });
});

test("a number sent as text is reported", () => {
    expect(toReading(JSON.parse('{ "hour": "6", "tempCelsius": -4 }'))).to.deep.equal({
        ok: false,
        error: "hour is missing or not a whole number"
    });
});

test("an array is not a reading", () => {
    expect(toReading(JSON.parse("[6, -4]"))).to.deep.equal({
        ok: false,
        error: "a reading must be a JSON object"
    });
});
```

The third test shows why the converter checks the field with `typeof` and does not convert it with `Number`. JSON distinguishes the number `6` from the string `"6"`, and a converter that accepted both would hide a mistake in whatever produced the text.

A field whose type is a union of literals needs one more kind of check, because `typeof` can only establish that the value is a string. Suppose a reading also recorded the sky. `find`, from [Chapter 5](./05_arrays), looks the value up among the allowed ones, and its result is already typed:

```typescript
type Sky = "clear" | "cloud" | "rain";

const SKIES: Sky[] = ["clear", "cloud", "rain"];

/**
 * Converts a value into a Sky.
 *
 * @param {unknown} value the value to convert.
 * @returns {Sky | undefined} the matching Sky, or undefined when the value is not one.
 */
function toSky(value: unknown): Sky | undefined {
    return SKIES.find((sky: Sky) => sky === value);
}

test("a known sky converts", () => {
    expect(toSky("rain")).to.equal("rain");
});

test("an unknown sky does not", () => {
    expect(toSky("hail")).to.be.undefined;
});
```

Converters like `toReading` are tedious to write, and they are only needed where data enters the program. Once a value has been converted, the rest of the code works with a `Reading` and never needs to look at `unknown` again. [Chapter 18](../part3/18_consuming-data#data-without-invariants) applies the same technique to data from services run by other people.

### Calling Web Services

The second capability this chapter introduces is calling web services. A **web service** is a program running on another machine that answers requests over the internet. You send it a request in the form of a URL, and it responds with data. The built-in function `fetch` makes the request and, because the network is slow, returns a promise.

Suppose the regional weather network runs a service that reports current conditions for any station. Asking it for our station's temperature looks like this:

```typescript
type StationReport = {
    stationId: string;
    tempCelsius: number;
};

/**
 * Asks the regional weather service for a station's current temperature.
 *
 * @param {string} stationId the station to ask about.
 * @returns {Promise<number>} the station's current temperature, in degrees Celsius.
 */
async function currentTemperature(stationId: string): Promise<number> {
    const response: Response = await fetch("https://weather.example.org/stations/" + stationId);
    const report: StationReport = await response.json();
    return report.tempCelsius;
}
```

There are two `await`s because the answer arrives in stages. The first delivers the response once the service has begun answering. The second, `response.json()`, delivers the response's body, parsed from JSON text into an object as `JSON.parse` would, which can itself take time for a large reply. After the second `await`, `report` is an ordinary object.

As with `JSON.parse`, the type annotation on `report` states our expectation, but the compiler cannot verify it. The data was produced by another machine at runtime, and the type checker cannot see across a network. If the service changes its reply format, the program will still compile, but will misbehave when it runs.

A service is data from somewhere we do not control. The careful version annotates the parsed body as `unknown` and passes it to a converter written the way `toReading` was:

```typescript
const raw: unknown = await response.json();
```

If the service cannot be reached at all, `fetch` rejects, and the failure arrives at the `await` as an exception, as it does for a missing file. [Chapter 18](../part3/18_consuming-data#three-ways-a-call-fails) covers the other ways a call to a service can fail.

### Waiting in Parallel

Everything so far has waited for one slow operation at a time. Real programs often need several. A weather station keeps a log per instrument, and a report needs all of them. A web page may need several answers from a service before it can display anything. The obvious way to read several files is a loop:

```typescript
/**
 * Reads every file named in paths, one after another.
 *
 * @param {string[]} paths the files to read.
 * @returns {Promise<string[]>} each file's text, in the order of paths.
 */
async function readAllInTurn(paths: string[]): Promise<string[]> {
    const contents: string[] = [];
    for (const path of paths) {
        const text: string = await readFile(path, "utf8");
        contents.push(text);
    }
    return contents;
}
```

This produces the right answer, but inefficiently. The `await` is inside the loop, so the second read cannot begin until the first has finished, and the third waits on the second. At the SSD figure from the table at the start of this chapter, three reads take 450 µs instead of 150 µs, and nineteen files take nineteen times as long. The files are independent of one another, so there is no need to read them one at a time.

Recall that the disk does the waiting, not our thread, and the operating system can handle several requests at once. The loop above sends one request at a time.

The problem is easier to see once you separate two things that `await` combines:

* Calling a promise-returning function starts the work.
* Awaiting the promise collects the result.

`await readFile(...)` does both on one line. This is right when the next step depends on the previous one, which is why `archiveReport` was written that way: the write could not start before the read finished. When the operations are independent, it is wasteful, because each operation starts only after the previous result has been collected.

Instead, we can start all the reads first, and then collect the results:

```typescript
/**
 * Reads every file named in paths, all at once.
 *
 * @param {string[]} paths the files to read.
 * @returns {Promise<string[]>} each file's text, in the order of paths.
 */
async function readAll(paths: string[]): Promise<string[]> {
    const pending: Promise<string>[] = paths.map((path: string) => readFile(path, "utf8"));
    return await Promise.all(pending);
}
```

There is no `await` inside the `map`. Each call to `readFile` starts a read and returns its promise immediately, so by the time `map` finishes, every read has started and the disk is working on them together. `Promise.all` then takes that array of promises and returns a single promise that is fulfilled once all of them have been fulfilled.

```text
readAllInTurn   |--A--|--B--|--C--|     450 µs
readAll         |--A--|                 150 µs
                |--B--|
                |--C--|
```

The total wait is now the time of the slowest operation rather than the sum of all of them, and the difference grows with every file added.

`Promise.all` has two useful properties. First, it turns an array of promises into a promise of an array, `Promise<T>[]` into `Promise<T[]>`, and the results come back in the order you supplied them, not the order they finished. If the second file is small and arrives first, it is still second in the returned array.

Second, the result is an ordinary array, so a function that needs several specific files can read each result by its position:

```typescript
const files: string[] = await Promise.all([
    readFile("current.json", "utf8"),
    readFile("history.csv", "utf8"),
    readFile("calibration.json", "utf8"),
]);
const current: string = files[0];
const history: string = files[1];
const calibration: string = files[2];
```

This approach works well whenever a function needs several specific files or service calls before it can continue.

_When one of them fails._ `Promise.all` rejects as soon as any of its promises rejects, reporting that rejection's reason without waiting for the rest. The other operations are not cancelled. They continue, and their results are discarded. This is usually the behaviour you want: if one required file is missing, the whole operation cannot proceed, and failing immediately with the reason is more useful than continuing. If you need every outcome rather than the first failure, `Promise.allSettled` waits for all of them and reports each one separately, but `Promise.all` is the usual default.

_When a loop is correct._ Running operations concurrently is only correct when they are independent. When each step depends on the one before, a sequential loop is correct and `Promise.all` would be wrong, because you cannot start a request that needs the previous request's answer. Writing to the same file several times in order, or reading a service's pages where each reply names the next page, are both sequential.

<details class="tooltip ts-tips">
<summary>The <code>noAwaitInLoops</code> Lint Rule</summary>

The lint configuration used in this course reports `await` in a loop body as an error. The rule exists because this pattern is usually accidental. It is what you get by writing the synchronous version and then adding `await` where the compiler asks for it, and the resulting code is correct but slow in a way tests rarely detect. When you see the error, ask whether iteration _n_ needs anything from iteration _n − 1_. If it does not, use `map` and `Promise.all` instead.

</details>

<details class="tooltip exercise">
<summary>Check Your Understanding of <code>Promise.all</code></summary>

Consider these two functions, both reading the same three files:

```typescript
async function versionOne(): Promise<number> {
    const a: string = await readFile("a.txt", "utf8");
    const b: string = await readFile("b.txt", "utf8");
    const c: string = await readFile("c.txt", "utf8");
    return a.length + b.length + c.length;
}

async function versionTwo(): Promise<number> {
    const reads: Promise<string>[] = [
        readFile("a.txt", "utf8"),
        readFile("b.txt", "utf8"),
        readFile("c.txt", "utf8"),
    ];
    const results: string[] = await Promise.all(reads);
    return results[0].length + results[1].length + results[2].length;
}
```

1. Both return the same number. Which finishes sooner, and roughly by how much, if each read takes 150 µs?
2. Neither function has a loop, so the lint rule is silent about both. Is `versionOne` nevertheless the same mistake as `readAllInTurn`? <span class="hint">Explain what makes the two equivalent.</span>
3. In `versionTwo`, the three reads all start before the `await` on the line below them. What line does the first read actually start on?
4. Suppose `b.txt` does not exist. In each version, does `a.txt` get read? Does `c.txt`?

<details class="tooltip deep-dive"><summary>Solution</summary>

1. `versionTwo` finishes sooner, in about 150 µs against about 450 µs for `versionOne`. Its three reads overlap, so the wait is the slowest read, not the sum of the three.
2. Yes. Each `await` in `versionOne` waits for one read to finish before the next `readFile` call starts, as in `readAllInTurn`. The loop in `readAllInTurn` is a shorter way to write the same three awaited calls in sequence. The lint rule looks for an `await` inside a loop, so it misses `versionOne`.
3. On the line `readFile("a.txt", "utf8"),` inside the array literal. Calling `readFile` starts the read and returns a promise immediately. By the time the array is built, all three reads have started, and `await Promise.all(reads)` only collects the results.
4. `versionOne` reads `a.txt`, and then the `await` on the read of `b.txt` throws, so `c.txt` is never requested. `versionTwo` starts all three reads before awaiting anything, so `a.txt` and `c.txt` are both read. `Promise.all` rejects as soon as the read of `b.txt` fails, and the other two results are discarded.

</details>

</details>

#### From Mechanics to Abstraction

Mutation introduced state and time inside the program. Asynchrony extends this to the world outside the program, where data lives on disks and other machines and arrives only after a wait. TypeScript's model is single-threaded and deferred. Slow operations return promises, `await` collects their values while the thread does other work, and `async` marks every function that waits. With files, JSON, and web services available, our programs can work with data from outside their own source code.

These operations can also fail in ways pure computation cannot: a file may not exist, a network may be down, or a service may return malformed data. A rejected promise becomes an exception at the `await`, and malformed data becomes a `Result` at its converter, so the design choices of [Chapter 7](./07_errors) apply to asynchronous code as well.

This closes [Part 1](../part1/index), which covered modelling a problem with types, writing contracts and tests, maintaining invariants, managing state, designing for failure, validating behaviour, and interacting with the outside world. [Part 2](../part2/index) builds on these foundational skills and extends them to systems where programs and teams grow beyond what one person can manage, and we can no longer rely on one programmer's discipline to maintain invariants.

<details class="tooltip exercise">
  <summary>Exercise: A Journal on Disk</summary>

Practise using `async` and `await` for reading and writing files on a new kind of data.

> As a journaling app, I want to count a writer's entries, keep a backup of their journal, and restore it on request, so that they can track their progress and recover their work if the file is lost.

The journal is a plain text file, one entry per line.

1. Write `async function lineCount(path: string): Promise<number>` that reads the file at `path` as text (pass `"utf8"` to `readFile`) and returns how many entries it has, ignoring empty lines. (Hint: <span class="hint">`text.split("\n")` gives an array of the lines, and a file that ends with a newline has an empty last line.</span>) Test it with an async test, of the form <span class="hint">`test("...", async () => { expect(await lineCount("entries.txt")).to.equal(...); })`</span>.
2. Write `async function backUp(path: string): Promise<void>` that reads the journal and writes its contents to a new file at `path + ".bak"`. Write the doc comment: <span class="hint">record that the function modifies the file system, as [Chapter 6](./06_state-mutation#side-effects) required.</span> Note that <span class="hint">the two `await`s must run in order: the backup cannot be written before the contents have been read</span>.
3. Write `async function restore(path: string): Promise<void>` that reads the backup <span class="hint">at `path + ".bak"`</span> and writes its contents back to `path`, replacing the journal with the backed-up copy. Write the doc comment: <span class="hint">document the file-system change,</span> and, <span class="hint">as in `backUp`, make sure the read finishes before the write begins</span>.
4. A writer may ask to restore a journal that was never backed up. Write a test showing that `restore` then rejects and leaves the journal unchanged. <span class="hint">Use `await expect(...).rejects.toThrow()`.</span>

<details class="tooltip deep-dive"><summary>Solution</summary>

<CollapsibleCode>

```typescript
import { readFile, writeFile } from "fs/promises";
import { test, expect } from "vitest";

/**
 * Counts the entries in a journal file, one entry per line.
 *
 * @param {string} path the journal file to read.
 * @returns {Promise<number>} the number of non-empty lines in the file.
 */
async function lineCount(path: string): Promise<number> {
    const text: string = await readFile(path, "utf8");
    const lines: string[] = text.split("\n");
    return lines.filter((line: string) => line.length > 0).length;
}

/**
 * Backs up a journal.
 * Modifies the file system: creates or replaces the file at path + ".bak" with a copy of the journal.
 *
 * @param {string} path the journal file to back up.
 */
async function backUp(path: string): Promise<void> {
    const text: string = await readFile(path, "utf8");
    await writeFile(path + ".bak", text);
}

/**
 * Restores a journal from its backup.
 * Modifies the file system: replaces the file at path with the contents of path + ".bak".
 *
 * @param {string} path the journal file to restore.
 */
async function restore(path: string): Promise<void> {
    const text: string = await readFile(path + ".bak", "utf8");
    await writeFile(path, text);
}

test("lineCount counts one entry per line", async () => {
    await writeFile("entries.txt", "Monday: ran\nTuesday: rested\nWednesday: ran again\n");
    expect(await lineCount("entries.txt")).to.equal(3);
});

test("an empty journal has no entries", async () => {
    await writeFile("empty.txt", "");
    expect(await lineCount("empty.txt")).to.equal(0);
});

test("backUp copies the journal to the .bak file", async () => {
    await writeFile("journal.txt", "one\ntwo\n");
    await backUp("journal.txt");
    expect(await readFile("journal.txt.bak", "utf8")).to.equal("one\ntwo\n");
});

test("restore replaces the journal with the backup", async () => {
    await writeFile("diary.txt", "one\ntwo\n");
    await backUp("diary.txt");
    await writeFile("diary.txt", "lost everything\n");
    await restore("diary.txt");
    expect(await readFile("diary.txt", "utf8")).to.equal("one\ntwo\n");
});

test("restore rejects when there is no backup", async () => {
    await writeFile("unsaved.txt", "never backed up\n");
    await expect(restore("unsaved.txt")).rejects.toThrow();
    expect(await readFile("unsaved.txt", "utf8")).to.equal("never backed up\n");
});
```

</CollapsibleCode>

Each test writes the files it needs in its own body, so no test depends on another. `lineCount` ignores empty lines, because a file that ends with a newline splits into one more string than it has entries. The last test also checks that the journal is unchanged: `restore` fails at the `await` on its `readFile`, before it reaches the `writeFile`.

</details>

</details>
