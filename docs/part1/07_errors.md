# Designing for Failure

Every function's contract describes both what happens when the function works and what happens when it doesn't work. A function that looks up a course section must also say what happens when the section doesn't exist, and a function that enrols a student in a course must say what happens when they lack a required prerequisite. Failures must be designed as deliberately as successes, so that a design has a consistent failure model. Error handling should then stay out of the way when the system is working, and make it hard to do the wrong thing when it is not.

Recall from [Chapter 3](./03_checking-invariants#erroneous-outcomes) that every function call has either a successful outcome, such as enrolling the student in a section, or an erroneous outcome, such as a section that does not exist. Unlike a bug, an erroneous outcome belongs in the function's contract, so the caller knows it can happen and how to tell when it has. In everyday use, _error_ and _failure_ both mean an erroneous outcome. [Chapter 21](../part3/21_debugging#failures-and-faults) gives _failure_ a narrower meaning for debugging.

A function can communicate an erroneous outcome to its caller in two common ways. It can return its failure as an ordinary value, or it can throw an exception that travels up through its callers until something handles it. Each has strengths and weaknesses.

#### A Student Enrolling in Sections

This chapter will use a running example:

> As a registration system, I want to enrol a student in a chosen set of sections and report the first problem I encounter, so that the student knows exactly what needs fixing.

We model a subset of this problem: a catalogue of sections, each listing the courses it requires first, and a student with a record of the courses they have already completed. A section with no prerequisites has an empty `prerequisite` array.

```typescript
type Section = {
    id: string;
    /** Ids of courses required first; empty if none. */
    prerequisite: string[];
};

type Student = {
    id: string;
    /** Ids of courses already passed. */
    completed: string[];
};

const catalogue: Section[] = [
    { id: "CPSC110", prerequisite: [] },
    { id: "CPSC210", prerequisite: ["CPSC110"] },
    { id: "CPSC213", prerequisite: ["CPSC210"] }
];

const student: Student = { id: "s1", completed: ["CPSC110"] };
```

Enrolling in a section can fail in two predictable ways. The section might not exist in the catalogue, or the student might not have completed a required prerequisite. Our `student` can take `CPSC210` (its prerequisite `CPSC110` is complete) but not `CPSC213` (its prerequisite `CPSC210` is not).

## Returning a Failure Value

The first mechanism for reporting errors was introduced in [Chapter 3](./03_checking-invariants#erroneous-outcomes). The failure is included in the return type, so a function returns either a success or a failure, and the caller must check the returned value to find out which. The `Result` type represents this as a tagged union.

```typescript
type Result<T, E> =
  | { ok: true; value: T }
  | { ok: false; error: E };
```

Each function returns a `Result`. The success case holds the section, and the failure case holds a message explaining what went wrong.

```typescript
/**
 * Finds the section in the catalogue with the given id.
 *
 * @param {Section[]} catalogue the sections to search.
 * @param {string} id the section id to look for.
 * @returns {Result<Section, string>} ok: true with the matching section,
 * or ok: false with the error "no section with id <id>" when none matches.
 */
function findSection(catalogue: Section[], id: string): Result<Section, string> {
    const section: Section | undefined = catalogue.find((s: Section) => s.id === id);
    if (section === undefined) {
        return { ok: false, error: "no section with id " + id };
    }
    return { ok: true, value: section };
}

/**
 * Checks that a student has completed every prerequisite of a section.
 *
 * @param {Student} student the student to check.
 * @param {Section} section the section whose prerequisites are required.
 * @returns {Result<Section, string>} ok: true with the section when every
 * prerequisite is complete, or ok: false with "<section.id> requires <id>"
 * for the first prerequisite the student is missing.
 */
function checkPrerequisite(student: Student, section: Section): Result<Section, string> {
    for (const required of section.prerequisite) {
        if (student.completed.includes(required) === false) {
            return { ok: false, error: section.id + " requires " + required };
        }
    }
    return { ok: true, value: section };
}
```

The main benefit of this approach is that the failure is part of the type. A caller of `findSection` receives a `Result<Section, string>`, not a `Section`, so the compiler will not let them access `.value` without first checking `.ok`.

<details class="tooltip deep-dive">
<summary>Other Ways to Return Failures as Values</summary>

`Result` is not the only way to return an error as a value. A function can return `undefined` when it fails, the way `Array.find` does. This is the _optional_ pattern, in effect a `Result` with no error detail. Older libraries and lower-level languages often use **sentinel values**, a special return value such as the `-1` that `indexOf` returns, or `null` for "not found". Sentinels are error-prone because they are ordinary values that can be used by mistake or collide with real data.
</details>

Since the returned failure is an ordinary value, it can be tested like any other value:

```typescript
const cpsc213: Section = { id: "CPSC213", prerequisite: ["CPSC210"] };

test("a known section is found",
    checkExpect(() => findSection(catalogue, "CPSC210"), {
        ok: true,
        value: { id: "CPSC210", prerequisite: ["CPSC110"] }
    })
);

test("an unknown section returns a failure value",
    checkExpect(() => findSection(catalogue, "NOPE"), {
        ok: false,
        error: "no section with id NOPE"
    })
);

test("a missing prerequisite returns a failure value",
    checkExpect(() => checkPrerequisite(student, cpsc213), {
        ok: false,
        error: "CPSC213 requires CPSC210"
    })
);
```

### The Cost of Interleaving

This mechanism imposes a cost on every caller. The function's return value cannot be used directly. Every caller must first check `.ok`, and only once it has confirmed success may it access `.value`. Even a single call is wrapped in a check, so the code that handles failure is interleaved with the code that handles success. The function below enrols a student in several sections. Because of the error handling design in the functions above, `enrolAll` spends most of its implementation managing failures:

```typescript
/**
 * Enrols a student in the given sections, stopping at the first problem.
 *
 * @param {Section[]} catalogue the sections on offer.
 * @param {Student} student the student enrolling.
 * @param {string[]} ids the ids of the sections to enrol in.
 * @returns {Result<Section[], string>} ok: true with the sections in order,
 * or ok: false carrying the first error from findSection or checkPrerequisite.
 */
function enrolAll(catalogue: Section[], student: Student, ids: string[]): Result<Section[], string> {
    const sections: Section[] = [];
    for (const id of ids) {
        const found: Result<Section, string> = findSection(catalogue, id);
        if (found.ok === false) {
            return found; // pass the failure up, unchanged
        }
        const eligible: Result<Section, string> = checkPrerequisite(student, found.value);
        if (eligible.ok === false) {
            return eligible; // pass the failure up, unchanged
        }
        sections.push(found.value);
    }
    return { ok: true, value: sections };
}
```

Of the nine lines in the loop, six exist only to detect a failure and return it. `enrolAll` cannot do anything useful about an unknown section or a missing prerequisite. Only whatever called `enrolAll` can respond, perhaps by showing the student an error message. But `enrolAll` still has to check each `Result` and hand any failure back to its caller.

This makes the function harder to read. The success path (often called the _happy path_), which runs almost every time, is three steps: "find the section, check the prerequisite, add it to the list". In the design above, a failure check sits between each step. Every layer between the function that detects a problem and the function that handles it must manage the failure, and that handling gets in the way of reading the function's main logic. When detection and handling are next to each other, this cost is small, but when handling is far from where the failure arises, exceptions can be more appropriate.

## Throwing an Exception

The second mechanism, exceptions, keeps the error out of the return type. When an error is encountered, we **throw** an **exception** by executing a `throw` statement. Throwing an exception immediately abandons the rest of the current function and hands the exception to that function's caller. If the caller does not handle it, the exception is handed to its caller, and so on up the call stack.

<details class="tooltip deep-dive">
<summary>What Is a Call Stack?</summary>

When one function calls another, the caller pauses partway through and waits for the called function to return before continuing. The called function may call a third, which pauses it in turn. At any moment there is a chain of paused functions, each waiting on the one it called. That chain is the **call stack**.

It is called a stack because it grows and shrinks at one end only, like a stack of plates. Consider:

```typescript
function a(): void {
    b();                      // a pauses here while b runs
    console.log("a is done");
}

function b(): void {
    c();                      // b pauses here while c runs
    console.log("b is done");
}

function c(): void {
    console.log("c is running");
}

a();
```

<!-- RTH: consider replacing this with a diagram, although it is a classic sidebar for this course  -->

Calling `a` adds a frame for `a` to the stack. `a` calls `b`, adding a frame for `b` on top, and `b` calls `c`, adding `c`. The stack is now `a`, then `b`, then `c`, with `c` on top. When `c` returns, its frame is removed and `b` resumes. When `b` returns, its frame is removed and `a` resumes. Each function returns control to the point in its caller where it paused, so the output is:

```
c is running
b is done
a is done
```

</details>

`requireSection` is a throwing version of `findSection`. When the section does not exist, it signals this to its callers with `throw new Error(...)`. It no longer returns a `Result`. It returns a `Section`, the value from the successful path. The `@throws` annotation in its documentation tells callers what errors to expect.

```typescript
/**
 * Finds the section in the catalogue with the given id.
 *
 * @param {Section[]} catalogue the sections to search.
 * @param {string} id the section id to look for.
 * @returns {Section} the matching section.
 * @throws {Error} "no section with id <id>" when no section matches.
 */
function requireSection(catalogue: Section[], id: string): Section {
    const section: Section | undefined = catalogue.find((s: Section) => s.id === id);
    if (section === undefined) {
        throw new Error("no section with id " + id);
    }
    return section;
}
```

<details class="tooltip ts-tips">
<summary><code>throw</code> Syntax</summary>

`throw` takes an error value, usually one created with `new Error(message)`, which carries a message that describes the problem. [Chapter 10](../part2/10_abstraction#classes-and-constructors) explains `new` in general. The skeleton below shows the effect of `throw`:

```typescript
function attempt(): void {
    // (A)
    throw new Error("a description of what went wrong");
    // (B)
}
```

If `(A)` runs and the `throw` is reached, `(B)` never runs. A `throw` leaves the function immediately, much as `return` does, with two differences. First, the exception carries an error rather than an ordinary value, and the caller does not receive that error as a result. Second, the exception travels up the chain of callers, as described above.
</details>

Communicating errors with exceptions is not unique to TypeScript. The same mechanism, with slightly different syntax, appears in Java, C++, C#, and Python (where `raise` and `except` take the place of `throw` and `catch`), among many others, so what you learn here applies in those languages too.

<details class="tooltip link-110">
<summary>Raising Errors in ISL</summary>

You raised errors in CPSC 110 with `error`, which stopped the program with a message:

```racket
;; require-section : Catalogue String -> Section
(define (require-section catalogue id)
  (cond [(false? (find-section catalogue id)) (error "no section with id" id)]
        [else (find-section catalogue id)]))
```

`throw` is the same idea. CPSC 110 also had `check-error`, which passed only when its expression signalled an error. Its counterpart in this course, `checkError`, appears later in this chapter.

</details>

Here is the rest of our example:

<CollapsibleCode>

```typescript
/**
 * Verifies that a student has completed every prerequisite of a section.
 *
 * @param {Student} student the student to check.
 * @param {Section} section the section whose prerequisites are required.
 * @throws {Error} "<section.id> requires <id>" for the first prerequisite
 * the student is missing.
 */
function requirePrerequisite(student: Student, section: Section): void {
    for (const required of section.prerequisite) {
        if (student.completed.includes(required) === false) {
            throw new Error(section.id + " requires " + required);
        }
    }
}

/**
 * Enrols a student in the given sections, stopping at the first problem.
 *
 * @param {Section[]} catalogue the sections on offer.
 * @param {Student} student the student enrolling.
 * @param {string[]} ids the ids of the sections to enrol in.
 * @returns {Section[]} the sections, in order, when every enrolment succeeds.
 * @throws {Error} the first failure encountered, from requireSection or
 * requirePrerequisite.
 */
function enrolAll(catalogue: Section[], student: Student, ids: string[]): Section[] {
    const sections: Section[] = [];
    for (const id of ids) {
        const section: Section = requireSection(catalogue, id);
        requirePrerequisite(student, section);
        sections.push(section);
    }
    return sections;
}
```

</CollapsibleCode>

Compare this with the `Result` version. The six lines of failure-forwarding are gone. What remains is the success path, "find the section, check the prerequisite, add it to the list", with no error handling between the steps. If `requireSection` throws on the third id, the `throw` abandons `requireSection`, the loop in `enrolAll`, and `enrolAll` itself, without any of them containing code to make that happen. The exception goes directly to the nearest enclosing handler.

## Catching an Exception

A thrown exception is handled with a `try`/`catch` statement. Code that might throw goes in the `try` block. The code to run if it throws goes in the `catch` block.

For example, `enrolStudent` handles a failure from `enrolAll`. It reports the outcome with `console.log`, which prints its argument to the terminal:

```typescript
/**
 * Enrols a student in the given sections and reports the outcome on the
 * console, including the reason when the enrolment cannot be completed.
 *
 * @param {Section[]} catalogue the sections on offer.
 * @param {Student} student the student enrolling.
 * @param {string[]} ids the ids of the sections to enrol in.
 */
function enrolStudent(catalogue: Section[], student: Student, ids: string[]): void {
    try {
        const sections: Section[] = enrolAll(catalogue, student, ids);
        console.log("enrolled in " + sections.length + " sections");
    } catch (error) {
        console.log("enrolment could not be completed:");
        console.log(error);
    }
}
```

<details class="tooltip ts-tips">
<summary><code>try/catch</code> Syntax</summary>

If code in the `try` block throws, control jumps to the `catch` block, which receives the thrown error. In the abstract:

```typescript
try {
    // (A)
} catch (x) {
    // (B)
}
// (C)
```

If `(A)` runs to completion without throwing, the `catch` block `(B)` is skipped and control continues at `(C)`. If anything in `(A)` throws, the rest of `(A)` is abandoned, control jumps to `(B)` with the thrown error bound to the name `x`, and then continues at `(C)`. Either way `(C)` runs. The throw caught in `(B)` need not have happened directly in `(A)`. It may have come from deep inside a function that `(A)` called, because a `try` catches throws from anywhere in the code it encloses.

</details>

A thrown failure interrupts execution rather than coming back as a returned value, so we cannot inspect it with `checkExpect`. Instead, we use `checkError`, which runs the code it is given and passes only if that code throws.

```typescript
test("an unknown section throws",
    checkError(() => enrolAll(catalogue, student, ["NOPE"]))
);

test("a missing prerequisite throws",
    checkError(() => enrolAll(catalogue, student, ["CPSC213"]))
);

test("a valid request enrols in every section",
    checkExpect(
        () => enrolAll(catalogue, student, ["CPSC110", "CPSC210"]).length,
        2
    )
);
```

<details class="tooltip ts-tips">
<summary><code>checkError</code></summary>

`checkError` is provided by the course toolkit alongside `test` and `checkExpect`:

```typescript
import {
    test,
    checkExpect,
    checkError
} from "@ubccpsc/210-toolkit/testing";
```

`checkError` checks only that an error was thrown, not which one, so the test's description should say which failure it expects. You may also see `checkError` given a second argument naming the expected message, as in `checkError(() => requireSection(catalogue, "NOPE"), "no section with id NOPE")`. The toolkit records that message for readers but does not check it.

</details>

<!-- RTH: technically you can use our checkError with Result types too. Not sure if this is worth clarifying (or changing in our error handling libraries). -->

<details class="tooltip deep-dive">
<summary>Details: Implementing <code>checkError</code></summary>

`checkError` is an ordinary function built from `try`/`catch`. Roughly:

```typescript
function checkError(thunk: () => void): () => void {
    return () => {
        try {
            thunk();
        } catch (error) {
            return;     // the call threw, as expected
        }
        throw new Error("expected an error, but none was thrown");
    };
}
```

This has two consequences. First, like `checkExpect`, `checkError` takes a function (the `() =>` thunk) rather than a value. It must run your code inside its own `try`/`catch` so it can observe whether an exception is thrown. Passing it `enrolAll(...)` directly would run that call first, and the exception would escape before `checkError` ever got control. Second, `checkError` does not perform the check itself. It returns the function that will, which is the function we pass to `test` as the body of the test case.

</details>

### The `finally` Block

A `try` may be followed by a `finally` block. A `catch` runs only when the `try` throws, but a `finally` runs on every path out of the `try`, whether it finished normally or threw. Some actions must happen on both paths. Opening a file, for instance, returns a _handle_, a token the operating system grants so the program can read and write that file. Handles are finite, so whether the task succeeds or fails, the program must close the file to give the handle back. A program that keeps opening files and never closing them eventually runs out of handles. This fault is called a _resource leak_.

Exceptions make leaks more likely. If a `throw` interrupts the work between opening a resource and closing it, the closing line is one of the statements that gets abandoned, and the resource is leaked. A `finally` block prevents this, because it runs on the throwing path as well as the normal one.

```typescript
const file: FileHandle = openFile("report.txt"); // an illustration: openFile stands for any function that borrows a resource
try {
    useFile(file);                   // might throw partway through
} finally {
    closeFile(file);                 // runs even if useFile throws, returning the handle
}
```

<details class="tooltip ts-tips">
<summary>Optional <code>finally</code> Block</summary>

In the abstract:

```typescript
try {
    // (A)
} finally {
    // (B)
}
// (C)
```

If `(A)` runs to completion, `(B)` runs and then control continues at `(C)`. If `(A)` throws, `(B)` still runs, and then the exception continues up the call stack, so `(C)` is not reached. A `finally` may also follow a `catch`, written `try { ... } catch (error) { ... } finally { ... }`, in which case the `finally` runs after the `try` and any `catch`, again on every path.
</details>

`finally` blocks are relatively rare, but you will see them whenever code needs to clean up after itself.

The diagram shows every path through `try`, `catch`, and `finally`. An uncaught exception keeps travelling after the `finally` runs:

```plantuml
@startuml

skinparam defaultTextAlignment center

start

:Enter try;

if (throws?) then (yes)
  :Run catch, if present;
else (no)
  :Finish try body;
endif

:Run finally, if present;

if (thrown and not caught?) then (yes)
  :Exception propagates
  up the call stack;
  stop
else (no)
  :Execute the next statement;
  stop
endif

@enduml
```
<!-- caption="Control flow through try, catch, and finally." -->

### Recovering or Reporting

`try`/`catch` makes **recovery** possible. A handler recovers when it catches a failure and adapts so the task can continue. Suppose a student gives a preferred section and a backup to use if the preferred one is unavailable. The handler does not care why the preferred section could not be used, only that it could not. A sensible recovery is to catch the failure and try the backup:

```typescript
/**
 * Finds the preferred section, or the backup when the preferred one cannot be found.
 *
 * @param {Section[]} catalogue the sections to search.
 * @param {string} preferredId the id of the section the student would rather take.
 * @param {string} backupId the id of the section to use instead.
 * @returns {Section} the preferred section if it exists, otherwise the backup.
 * @throws {Error} "no section with id <backupId>" when neither section exists.
 */
function sectionOrBackup(catalogue: Section[], preferredId: string, backupId: string): Section {
    try {
        return requireSection(catalogue, preferredId);
    } catch {
        return requireSection(catalogue, backupId);
    }
}
```

Here the `catch` block recovers, and the program continues with a valid section. If the backup is missing too, the second `requireSection` throws, and since nothing catches it here, the failure propagates to the caller, which is the right outcome.

<details class="tooltip ts-tips">
<summary>Optional <code>catch</code> Binding</summary>

When a handler does not need the caught value, the `catch` parameter can be left out. Writing `catch {` instead of `catch (error) {` shows that the handler does not care which error occurred, only that one did.

For example, a membership test can be built on top of the throwing `requireSection`. It calls `requireSection` and reports whether it returned or threw.

```typescript
/**
 * Reports whether the catalogue contains a section with the given id.
 *
 * @param {Section[]} catalogue the sections to search.
 * @param {string} id the section id to look for.
 * @returns {boolean} true when a section with that id exists.
 */
function hasSection(catalogue: Section[], id: string): boolean {
    try {
        requireSection(catalogue, id);
        return true;
    } catch {
        return false; // an unknown id is the only way to reach here, so the error itself is not needed
    }
}
```

This shorter form can be helpful whenever the handler ignores the error's details, although like the `finally` block this form is relatively rare.

</details>

In practice, many errors cannot be recovered from. Often the most a handler can do is report the failure and stop the operation that cannot proceed. `enrolStudent` is typical. It cannot supply a missing prerequisite, so it catches the error, reports it, and abandons the enrolment. This is still a legitimate use of `try`/`catch`. The alternatives are to let the exception halt the whole program or to fail without saying what went wrong, and both are worse.

An important antipattern for exceptions is to catch an error and silently discard it. An empty `catch` block turns a visible failure into a wrong answer with no sign of what went wrong. If you cannot recover and cannot usefully report, it is almost always better to let the exception propagate up the call stack.

### Exception Propagation

With exceptions, the function that detects a problem and the function that handles it need not know about each other, and the functions between them need no error-handling code.

Consider the unknown-section failure. `enrolStudent` calls `enrolAll`, which calls `requireSection`. `requireSection` notices the bad id and throws. The exception then travels back through that chain. It leaves `requireSection`, passes through `enrolAll`, and arrives at the `try` in `enrolStudent`, where it is caught:

```plantuml
@startuml

hide footbox

participant enrolStudent
participant enrolAll
participant requireSection

enrolStudent -> enrolAll : call
enrolAll -> requireSection : call

group exception propagation
  requireSection --> enrolAll : throw
  enrolAll --> enrolStudent : passes straight through;\nenrolAll does nothing
end

note over enrolStudent
  caught by the try here
end note

@enduml
```
<!-- caption="An exception rising from requireSection to the handler in enrolStudent." -->

`enrolAll` is on the path but does not take part in handling the exception. It neither checks for the error nor forwards it, because propagation is automatic. The `Result` version had to do this forwarding by hand.

<details class="tooltip deep-dive">
<summary>Non-Local Returns</summary>

A normal `return` pops the top frame off the call stack. It hands a value to the immediate caller and removes one frame. A `throw` is different. It removes frames from the stack one at a time until it finds a `try`/`catch`, discarding each paused function without resuming it. So an exception can surface far from where it was thrown.

An exception is therefore a kind of **non-local return**. Where `return` exits to the function that invoked it, a `throw` can exit many levels at once:

```typescript
function deep(): void {
    throw new Error("from deep");
    // nothing after the throw runs in deep, in middle, or in shallow's try block
}

function middle(): void {
    deep();
    console.log("middle after deep");     // skipped
}

function shallow(): void {
    try {
        middle();
        console.log("shallow after middle"); // skipped
    } catch {
        console.log("caught in shallow");    // this runs
    }
}
```

Calling `shallow` prints only `caught in shallow`. The `throw` in `deep` skips the rest of `deep`, all of `middle`, and the rest of the `try` in `shallow`, and lands in its `catch`. Two functions were abandoned partway through.

</details>

### Exceptions Hide Causes

The ability to jump across the call stack reduces error-handling code, but it is also a hazard. Because a `throw` can skip every function between the error and its handler, exceptions are easy to misuse as a way to jump out of deep code, in place of ordinary control flow. They should not be used that way, because overusing exceptions makes a program hard to understand. The cause of a failure can then be far from the code that reports it.

Recall that the static view is the program as written, and the dynamic view is how that program runs on one particular execution. A `throw` and a `try`/`catch` are both visible in the static view. You can read in the source that a function might throw and that some caller might catch. What you cannot read is the connection between the two. Neither the `throw` nor the `catch` names the other, and which `catch` handles a given `throw` is decided only at runtime, by the call stack that exists when the exception is raised.

Without exceptions, you can understand a function by reading it together with the contracts of the functions it calls, and everything you need is local. Exceptions break this in both directions. The error a function raises may be handled far above it, by code it does not know about. And an error raised deep below something it calls may pass through it. Look again at the propagation diagram above. `enrolAll` neither throws nor catches, yet it is on the path of an exception raised in `requireSection` and handled in `enrolStudent`. Nothing in the body of `enrolAll` shows this. Only its `@throws` documentation does. This _non-locality_ keeps the success path clean, but makes failure behaviour hard to trace.

Two habits keep this in check. First, reserve exceptions for errors, so that control jumps only when something has failed. Second, document what each function throws, and under what conditions, in its contract.

## Throwing on a Precondition Violation

[Chapter 3](./03_checking-invariants#precondition-violations) left one kind of failure unreported. A call that breaks a function's precondition is a bug in the calling code, and the function promises nothing about it. `lateFee(5.5)` returned `1.75`, a number with no meaning under the policy, and the caller had no way to tell that anything had gone wrong. With exceptions, a function can check its own precondition and throw when it does not hold, so the bug is reported at the call that caused it:

```typescript
/**
 * Computes the fee (in dollars) for a library book returned
 * daysLate days after its due date: no fee for the first 2 days,
 * then $0.50 for each additional day, to a maximum of $10.
 *
 * Precondition: daysLate is a whole number and daysLate >= 0.
 * Postcondition: the result is between 0 and 10.
 *
 * @param {number} daysLate the number of days past the due date.
 * @returns {number} the fee in dollars, between 0 and 10.
 * @throws {Error} "daysLate must be a whole number" when daysLate is not whole.
 * @throws {Error} "daysLate must not be negative" when daysLate < 0.
 */
function lateFee(daysLate: number): number {
    if (daysLate % 1 !== 0) {
        throw new Error("daysLate must be a whole number");
    }
    if (daysLate < 0) {
        throw new Error("daysLate must not be negative");
    }
    if (daysLate <= 2) {
        return 0;
    }
    const fee: number = 0.5 * (daysLate - 2);
    if (fee > 10) {
        return 10;
    }
    return fee;
}
```

Unlike the other exceptions in this chapter, these are not erroneous outcomes for a caller to handle. A caller that respects the precondition never sees them, so no caller should catch them. The exception usually propagates to the top of the program and stops it, with a message and a stack trace that lead to the call that broke the contract. The same kind of check suits an invariant that a function depends on: if it finds a state that should have been impossible, throwing reports the bug where it was found.

Checking the precondition is part of what the function does, so it is tested like the rest of the contract:

```typescript
test("a negative number of days is refused",
    checkError(() => lateFee(-5))
);

test("a fraction of a day is refused",
    checkError(() => lateFee(5.5))
);
```

Run against the version of `lateFee` from Chapter 3, both tests fail, because `lateFee(-5)` returns `0` and `lateFee(5.5)` returns `1.75`.

Chapter 3's choice between a precondition and an erroneous outcome still applies. A precondition, now enforced by throwing, suits callers you control. A bad value from a user, a file, or another system is an erroneous outcome, reported by one of the two mechanisms in the next section.

## Results or Exceptions?

With two ways to communicate erroneous outcomes, each design has to choose between them.

A **returned failure** is visible to the type checker. It appears in the function's return type, and the compiler forces every caller to handle it. The cost is that every layer between detection and handling must examine the failure, and the checks can obscure the success path. Returning failure is the better choice when the failure is a routine part of the operation that the immediate caller should always deal with.

A **thrown failure** propagates on its own, which keeps the success path clear. The cost is that the failure is invisible in the type. A function that throws has the same signature as one that always succeeds, so it is easy for a caller to forget that handling is needed. Throwing is the better choice when a failure should abort the current operation and be handled much further up, or when passing a `Result` through many layers would obscure the logic.

Choosing between a `Result` and an exception is a design choice that often depends on context. In this book, the classes of [Part 2](../part2/index) throw, mostly from constructors and precondition checks. [Part 3](../part3/index) returns a `Result` where failure is routine and the caller always handles it: converting data from outside the program, calling a service, or making a request that may be refused.

<details class="tooltip deep-dive">
<summary>Checked and Unchecked Exceptions</summary>

Languages differ in how much they ask of a caller. TypeScript uses **unchecked exceptions**. A function's type says nothing about what it might throw, and the compiler never forces a caller to handle a possible exception. The signature of `requireSection` says it returns a `Section`, and gives no sign that it can throw an exception.

Some languages, like Java, offer **checked exceptions**, which must be declared in the signature. The compiler forces every caller either to catch the exception or to declare that it will pass it up the call stack, so a failure cannot be forgotten.

The `Result` type from earlier in this chapter gives the same checked property in a language whose exceptions are unchecked. Because the failure is in the return type, the compiler forces callers to deal with it.
</details>

Where to catch an exception is as much a design decision as when to throw one. A function that cannot do anything useful about an error should let it propagate to a function that has the context to recover or report. A practical rule is to catch where the program knows what to do. A command-line tool might catch at the top level and print the message, and a web server might catch per request and return an error response.

Within a codebase, apply the choice consistently. Error handling that works the same way everywhere is easier to use correctly than a mix where every function does something different.

Whatever the mechanism, check data as soon as it enters your program from a file, a network, or a user, turning it into either a trusted value or a clear error where it enters.

#### Designing for Failure

A well-designed abstraction handles erroneous outcomes as deliberately as successful ones. Erroneous outcomes belong in the contract, and a function communicates them in one of two ways: by returning a value that the type checker makes callers handle, or by throwing an exception that propagates to a handler further up. Choosing between them means weighing visibility in the types against the readability of the success path.

<details class="tooltip exercise">
  <summary>Exercise: Booking a Trip</summary>

You are given the start of a trip-booking system. Each step can fail in a foreseeable way, and a half-booked trip is worse than no booking at all.

> As a traveller, I want to book a flight, a hotel, and a car as a single trip, and be told the first thing that could not be booked, so that I am never left with a partly booked trip.

```typescript
type Trip = { flight: string; hotel: string; car: string };

// Each step succeeds and returns a confirmation code, or fails because the
// item is unavailable. The bodies are placeholders for you to complete.
function bookFlight(route: string): string { return ""; /* ... */ }
function bookHotel(city: string): string { return ""; /* ... */ }
function bookCar(city: string): string { return ""; /* ... */ }

// Cancel a booking made earlier, given its confirmation code.
function cancelFlight(code: string): void { /* ... */ }
function cancelHotel(code: string): void { /* ... */ }

// Books all three, stopping at the first failure and reporting it to the caller.
function bookTrip(route: string, city: string): Trip { return { flight: "", hotel: "", car: "" }; /* ... */ }
```

1. Decide whether each step should _return_ its failure as a value or _throw_ it, and justify the choice using this chapter's trade-offs. <span class="hint">`bookTrip` only orchestrates the steps. Apart from undoing its own partial work, it has nothing useful to do about a failure.</span>
2. Implement the failure signalling in the three step functions, and document it in each contract <span class="hint">(with `@throws` or in the return type)</span>.
3. Write `bookTrip` <span class="hint">so that its success path reads as the three bookings in sequence,</span> <span class="hint">then add a single handler in a caller that reports the first failure.</span>
4. A failure partway through leaves the trip partly booked. If `bookHotel` fails, the flight has already been booked. Change `bookTrip` so that when a later step fails, it cancels the bookings already made and still reports the failure to its caller. <span class="hint">With exceptions, catch the error in `bookTrip`, cancel what was booked, and re-throw it with `throw error`.</span> <span class="hint">A `finally` block is the wrong tool here, because it would also cancel a trip that succeeded.</span>
5. Write tests that validate your design: <span class="hint">one where every booking succeeds</span>, <span class="hint">and one for each way a step can fail</span>. <span class="hint">Use `checkExpect` for successful results and `checkError` for failures</span>.

As you work, compare how far the detection of a failure (inside `bookCar`, for example) is from where it is handled (in the caller of `bookTrip`). The larger that distance, the stronger the case for exceptions.

<details class="tooltip deep-dive">
<summary>Solution</summary>

Part 1: every step throws. The steps are called only from `bookTrip`, which can do nothing useful about an unavailable flight or hotel except undo its own partial work, and the caller of `bookTrip` is the only place that can respond, so detection and handling are two calls apart. Returning `Result` values would put a failure check between every step of `bookTrip`, which is the interleaving cost the chapter described; exceptions let its success path read as the three bookings in sequence.

<CollapsibleCode>

```typescript
type Trip = { flight: string; hotel: string; car: string };

// What is unavailable, for the purposes of this exercise.
const soldOutRoutes: string[] = ["YVR-HNL"];
const fullHotels: string[] = ["Banff"];
const noCars: string[] = ["Tofino"];

// Every cancellation made, so tests can see that partial bookings were undone.
const cancelled: string[] = [];

/**
 * Books a flight on the given route.
 *
 * @param {string} route the route to fly, such as "YVR-YYZ".
 * @returns {string} the confirmation code for the flight.
 * @throws {Error} "no seats on <route>" when the route is sold out.
 */
function bookFlight(route: string): string {
    if (soldOutRoutes.includes(route)) {
        throw new Error("no seats on " + route);
    }
    return "F-" + route;
}

/**
 * Books a hotel in the given city.
 *
 * @param {string} city the city to stay in.
 * @returns {string} the confirmation code for the hotel.
 * @throws {Error} "no rooms in <city>" when every hotel is full.
 */
function bookHotel(city: string): string {
    if (fullHotels.includes(city)) {
        throw new Error("no rooms in " + city);
    }
    return "H-" + city;
}

/**
 * Books a rental car in the given city.
 *
 * @param {string} city the city to collect the car in.
 * @returns {string} the confirmation code for the car.
 * @throws {Error} "no cars in <city>" when none is available.
 */
function bookCar(city: string): string {
    if (noCars.includes(city)) {
        throw new Error("no cars in " + city);
    }
    return "C-" + city;
}

/**
 * Cancels a flight booking. Modifies the cancellation record.
 *
 * @param {string} code the confirmation code of the flight to cancel.
 */
function cancelFlight(code: string): void {
    cancelled.push(code);
}

/**
 * Cancels a hotel booking. Modifies the cancellation record.
 *
 * @param {string} code the confirmation code of the hotel to cancel.
 */
function cancelHotel(code: string): void {
    cancelled.push(code);
}

/**
 * Books a flight, a hotel and a car as one trip. If a later step fails,
 * the bookings already made are cancelled before the failure is reported.
 *
 * @param {string} route the route to fly.
 * @param {string} city the destination city.
 * @returns {Trip} the three confirmation codes when every step succeeds.
 * @throws {Error} the first failure, from bookFlight, bookHotel or bookCar.
 */
function bookTrip(route: string, city: string): Trip {
    const flight: string = bookFlight(route);
    let hotel: string;
    try {
        hotel = bookHotel(city);
    } catch (error) {
        cancelFlight(flight);
        throw error;
    }
    try {
        const car: string = bookCar(city);
        return { flight: flight, hotel: hotel, car: car };
    } catch (error) {
        cancelHotel(hotel);
        cancelFlight(flight);
        throw error;
    }
}

/**
 * Books a trip and reports the outcome on the console, including the
 * first thing that could not be booked.
 *
 * @param {string} route the route to fly.
 * @param {string} city the destination city.
 */
function planTrip(route: string, city: string): void {
    try {
        const trip: Trip = bookTrip(route, city);
        console.log("booked: " + trip.flight + ", " + trip.hotel + ", " + trip.car);
    } catch (error) {
        console.log("the trip could not be booked:");
        console.log(error);
    }
}

test("a trip with everything available books all three",
    checkExpect(() => bookTrip("YVR-YYZ", "Toronto"),
        { flight: "F-YVR-YYZ", hotel: "H-Toronto", car: "C-Toronto" })
);

test("a sold-out flight fails the trip",
    checkError(() => bookTrip("YVR-HNL", "Honolulu"))
);

test("a full hotel fails the trip",
    checkError(() => bookTrip("YVR-YYC", "Banff"))
);

test("a missing car fails the trip",
    checkError(() => bookTrip("YVR-YYJ", "Tofino"))
);

test("a full hotel cancels the flight already booked",
    checkExpect(() => {
        try {
            bookTrip("YVR-YYC", "Banff");
        } catch {
            // the failure is reported to the caller; here we check the clean-up
        }
        return cancelled.includes("F-YVR-YYC");
    }, true)
);

test("a missing car cancels the hotel and the flight already booked",
    checkExpect(() => {
        try {
            bookTrip("YVR-YYJ", "Tofino");
        } catch {
            // as above
        }
        return [cancelled.includes("H-Tofino"), cancelled.includes("F-YVR-YYJ")];
    }, [true, true])
);

test("a successful trip cancels nothing",
    checkExpect(() => {
        bookTrip("YVR-YYZ", "Toronto");
        return cancelled.includes("F-YVR-YYZ");
    }, false)
);
```

</CollapsibleCode>

Before part 4, `bookTrip` is the three bookings and the `return`, with no `try` at all. Part 4 adds the two handlers; each cancels what has been booked so far and re-throws, so the caller still sees the original failure. The `cancelled` array is shared by the tests, which is why each test uses its own route and city and checks with `includes`.

</details>
</details>
