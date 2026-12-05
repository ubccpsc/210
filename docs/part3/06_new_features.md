# Adding New Features

The previous chapter dealt with behaviour that was supposed to work but didn't. This chapter looks at adding new behaviour that does not yet exist. Requests for new behaviour will keep arriving for as long as people use any system, and are a sign the system is useful.

Adding a feature draws on everything in Part 3. Most of the work is reasoning: working out what is actually being requested, building a model of the system as it exists, deciding where and how the current design can accommodate the addition, making the change without degrading the system in some unexpected way, and knowing when you are finished. After coming up with a plan, the code change itself is often relatively straightforward.

#### Two Requests

Our tracker has been in production for a year, and two requests arrive in the same week.

> As a shopper, I want parcels from a sixth carrier to appear alongside the others, so that I still have one place to look.

> As a shopper, I want to be told when a parcel is delayed, so that I can act before it becomes a problem.

In terms of difficulty, these changes look similar. A plan that estimated both as taking a couple of days to implement would seem reasonable. In practice, for our current system, one of them will take a couple of hours, and the other will take much longer. Most of the difference comes from our current design, not from one of the feature requests being inherently more difficult than the other.

## Feature Requests

A _request_ states a need. It is neither a specification nor a design.

People who make requests usually cannot judge what they will cost. The reason for that is structural. Software has no physical form that shows its structure. If someone asks to move a wall in a building, everyone in the room understands that this is a bigger request than moving a desk. The difficulty of code change has no similar physical analogy. As text, every line looks equally easy to edit. Only someone who knows the code can determine whether a request fits what the system was built to accommodate.

<details class="tooltip deep-dive">
<summary>Changeability and Invisibility</summary>

Software can be changed in ways a building cannot, and that is its main advantage. But being able to edit any line is not the same as being able to change any behaviour cheaply, and the difference is invisible from outside the code. Fred Brooks, whose distinction between essential and accidental complexity appeared in the [introduction](../why-this-course), counted both of these properties among the essential difficulties of building software. He called them _changeability_, because software is always under pressure to change, and _invisibility_, because its structure cannot be seen. Better tools will not remove either one, because both come from software having no physical form.

</details>

Most features requests do not neatly map to a code change. For instance, "tell me when a parcel is delayed" leaves several decisions underspecified:

- What counts as delayed? It could be later than the carrier's estimate, no movement for two days, or an explicit exception status.
- How do we tell the shopper? We could do it via email, push notification, or a badge in the app.
- How often do we tell the shopper? If the parcel is delayed for a week, do we notify multiple times?
- Which parcels should we notify for? Should it be every parcel? Or only the ones the shopper has asked to watch?

If the requester does not make these decisions, and a developer guesses which ones to make without consultation, it is possible the feature won't meet the requester's needs at all. This is a fundamental issue between the precision of natural language and of code. 

### User Stories

Many chapters of this textbook have used a _user story_, which states a role, a goal, and a benefit. To turn a request into something buildable, we start by writing a user story, and acceptance criteria that are concrete enough to tell us when we are done. In writing a user story, we should consider:

- Who is this for, and what will they do differently once they have it?
- What does success look like, stated as something observable?
- What is explicitly not included (i.e., beyond the scope of this feature)?

It's easy to skip the last question, but a feature with no stated boundary can grow far beyond the original need, because every related improvement looks small from inside the work.

For the delay request, suppose the conversation settles the open decisions this way: a parcel counts as delayed when its carrier reports an `exception` status, the shopper is told once each time a parcel becomes delayed, through the existing notification channel, and other ways of being late are not included for now. 

These answers provide acceptance criteria we can turn into tests: the first lookup that finds a parcel delayed sends exactly one message, and later lookups of the same delayed parcel send none.

"This should not be built here" is also a legitimate answer. A request that would add a payment provider to a parcel tracker, or that duplicates something another team already publishes, is better answered with a conversation than with code.
 
<details class="tooltip deep-dive">
<summary>Consulting Humans</summary>

An important role in a software development team is someone who interacts with users in a systematic way, to plan user stories and acceptance criteria that actually meet users' needs. If you want to learn more, you may want to take CPSC 344 or 444. 
</details>
 
## Reading Unfamiliar Code

Assume you did not write the system. This is actually the normal case, as systems we work on often predate our involvement in them. However, you don't need to understand the whole software system before working on a new feature: you need a good model of the parts you'll touch when making the change. On any realistic software system, if you wait until you understand everything to start, you'll probably never start.

Here are a few approaches for learning unfamiliar code, listed roughly in order of how much they return for the time spent:

_Follow one real path from start to finish._ Pick one operation a user performs, start at the entry point, and trace it through to where it produces a result. You may use a debugger or logging for this observation. One complete path teaches you more about how a system is organised than an hour of reading files in whatever order the editor lists them.

_Read the tests._ A test suite is an executable description of what the code promises, written by somebody who had to be specific. Tests also show the intended way to construct objects and use the system, which is often easier to learn from than the implementation. The tracker's tests show that a `ParcelTracker` is built from a list of carriers, and that a `StubCarrier` can stand in for a real one.

_Read the types and data definitions._ The shapes of the data constrain what the logic can do. A `Shipment` with three fields tells you a lot about what the tracker can and cannot report before you read a single function.

_Follow the dependency graph, not the file listing._ The dependency arrows from [Chapter 17](./01_coupling#what-coupling-is) show what depends on what, and that is the structure to learn. For the tracker, the graph is small: `ParcelTracker` depends on `CarrierClient`, and each adapter implements it.

<!---_Run it in the debugger._ Watching one path execute with real values corrects a mental model faster than reading does. The previous chapter's reproduction, a single call to `carrier.track`, is a convenient place for a first breakpoint.
--->

Let's look at the "follow one real path" approach on our tracker. Recall from [Chapter 19](./03_api_design#easy-to-use-hard-to-misuse) that a client looks a parcel up by passing `locate` a request. Following one lookup from the user interface to the carrier takes four steps:

1. The user interface calls `tracker.locate({ trackingNumber: "Z2200417" })`.
2. The request names no carrier, so `locate` asks each `CarrierClient` in its list in turn. Each of those is an adapter for one carrier's web service.
3. The adapter that recognizes this number, `CarrierCClient`, builds a URL, calls `fetch`, and converts the response, mapping the carrier's own status words to the `ShipmentStatus` values the rest of the system uses.
4. The adapter returns a `Result<Shipment, TrackingError>`, and `locate` returns the first successful result, or one of the `TrackingError` cases from [Chapter 19](./03_api_design#designing-the-failures) when no carrier has the parcel.

After four files, we have built a foundational understanding of the system:

- A carrier is named in exactly two places: its adapter, and the list of carriers in `createTracker`.
- A raw status is converted to a `ShipmentStatus` in one place for each carrier, inside its adapter.
- A shipment first exists as a value this system understands when an adapter returns it, which is the earliest point where anything about it could be noticed.

The first feature request (adding a new carrier) will only need the first of these facts. The second feature request (adding a delay notification) needs the third.

If during analysis, you notice disagreements between a test and a comment, trust the test, because a comment can be years out of date but a passing test describes what the code does today. If you notice the code disagreeing with its documentation, write the disagreement down. It is either a defect or a place where the documentation misled you, and both matter to the next reader.

<details class="tooltip link-110">
<summary>The Wish List, Again</summary>

CPSC 110 gave you a technique for working on something you cannot finish yet. When a function needed a helper that did not exist, you wrote the helper's signature and purpose on a wish list, called it as though it were finished, and continued with the function you had set out to write.

Reading an unfamiliar system needs a similar discipline. You will often encounter things you do not understand, and investigating each one immediately turns a two-hour orientation into a two-day one that ends nowhere near the change you came to make. 

Instead of aiming to understand all the details at once, keep a list of what you need. Note what the thing appears to do, note that you have not checked it, and continue along the path you were following. Many entries on your list may not matter for the change at hand, and you can investigate the few that do once you know _why_ you need them.

</details>

## Extension Points

Once you have a model of the relevant parts, the design question is where the change belongs. A useful way to ask it is: where did the existing design anticipate a change of this kind?

Such a place is an extension point, the term [Chapter 16](../part2/07_ocp#the-axis-of-change) used for a place where behaviour can be varied by adding code rather than editing existing code. That chapter looked at extension points from the point of view of the person creating one, who chooses an axis of change and decides whether the indirection is justified. This chapter looks at them from the point of view of someone who has inherited a design and needs to know what changes it will accept. Much of the industry literature uses a closely related term, _seam_, for a place where behaviour can be changed without editing the code around it.

The last two parts of the textbook have built several kinds of extension point, which you should be able to recognize:

- An interface with more than one implementation. New behaviour is added as a new implementation.
- An abstract class with subclasses, where the base class defines a sequence of steps and leaves some of them for subclasses to fill in.
- A collaborator passed in through a constructor rather than created internally, which can be replaced with a different one.
- A composition root, the one place where concrete classes are chosen and connected, from [Chapter 18](./02_consuming_data#supplying-the-dependency). 

All four rely on separation of concerns, from [Chapter 17](./01_coupling#cohesion-and-coupling). An extension point exists wherever a concern has been given its own place behind a contract, such as delivery over a channel, retrieval from a carrier, or formatting a message. A concern with its own boundary can be replaced through that boundary. A concern tangled into a class that does three other things cannot be changed without changing the other three.

When a request fits an extension point, the work is small. The sixth carrier is such a request, and the change is one new class:

```typescript
class CarrierFClient implements CarrierClient {
    /** The name a TrackingRequest uses for this carrier. */
    public readonly id: string = "carrier-f";
    /** The root URL of this carrier's web service. */
    private readonly baseUrl: string;

    /**
     * Creates a client for the carrier's web service at `baseUrl`.
     *
     * @param {string} baseUrl the root URL of the carrier's web service.
     */
    public constructor(baseUrl: string) {
        this.baseUrl = baseUrl;
    }

    public async track(trackingNumber: string): Promise<Result<Shipment, TrackingError>> {
        // this carrier's URL scheme, its JSON, its status vocabulary
    }
}
```

and one line where the system is assembled:

```typescript
// in createTracker, the library's composition root
const tracker: ParcelTracker = new ParcelTracker([
    new CarrierAClient("https://api.carrier-a.example"),
    // ... four more ...
    new CarrierFClient("https://api.carrier-f.example")
]);
```

Overall, the change is one new file, one line added where the list of carriers is assembled, and one new test file. `ParcelTracker`, the existing adapters and the existing tests are all unchanged, and the existing suite still passes. The Open/Closed Principle from [Chapter 16](../part2/07_ocp#open-and-closed) promised this benefit. We were able to grow the system by addition alone, and only write new tests for the new carrier.

This change was cheap because of work we did earlier: defining `CarrierClient` instead of calling carriers directly, and the refactoring from [Chapter 20](./04_refactoring#working-in-small-steps), wheere we moved the status vocabulary back out of the middle of the system.

## No Extension Point

The notification request has no such extension point, and this is the usual case. A design that tries to anticipate every change would end up unclear and buried in indirection.

### Forcing the Change In

Our tracker has no concept of a shipment being watched over time, no point at which "something happened to this parcel" is treated as an event, and no place from which a message could be sent. One obvious way to force the feature in is:

```typescript
class ParcelTracker {
    public async locate(request: TrackingRequest, notifier?: Notifier): Promise<Result<Shipment, TrackingError>> {
        // ... find the shipment as before ...
        if (notifier !== undefined && found.ok === true && found.value.status === "exception") {
            notifier.send("Your parcel is delayed");
        }
        return found;
    }
}
```

This works, but it contains three separate mistakes.

First, it gives `locate` a side effect. **Command-query separation** is the guideline that a method should either return a value or change something, but not both: a query answers a question and changes nothing, and a command changes something and returns nothing.

`locate` was a query, so we could call it twice, from a test, in a loop, or not at all, and nothing visible changed. Now any caller that passes a `Notifier` sends a message every time it looks up a delayed parcel. If the screen that refreshes every thirty seconds passes one, the shopper is told about the same delay every thirty seconds.

Second, it passes a parameter through code that does not need it. Any code that wants notifications has to get a `Notifier` to every place that calls `locate`, so code between the screen and the tracker has to carry a `Notifier` it never uses. This is how the scattering from [Chapter 17](./01_coupling#cohesion-and-coupling) is created, one parameter at a time.

Third, it puts the delay rule in the wrong place. What counts as delayed is a policy, and it now lives inside the tracker's lookup method, where the next policy question will be added beside it as another conditional. When a feature seems to require a query to start changing things, that change usually belongs somewhere else.

### Refactoring First

The alternative is the sequence [Chapter 20](./04_refactoring#refactoring-as-preparation) recommended: make the change easy, then make the easy change. That means two pieces of work in a deliberate order, and the first one adds no feature at all.

_First, create the extension point._ Our tracker needs a place where it announces each shipment it observes, and anything interested in those observations needs a contract to implement. This is the `PlayObserver` design from [Chapter 17](./01_coupling#cycle-fix-2-invert-one-direction-with-an-interface), used here so that the tracker does not need to know what anyone does with the information:

```typescript
/**
 * Notified whenever the current state of a shipment has been retrieved.
 */
interface ShipmentObserver {
    /**
     * Called after a shipment has been successfully looked up.
     *
     * @param {Shipment} shipment the state the carrier reported.
     */
    shipmentObserved(shipment: Shipment): void;
}
```

```typescript
class ParcelTracker {
    /** The carriers to ask, in the order they are asked. */
    private readonly carriers: CarrierClient[];
    /** Told about every shipment this tracker successfully looks up. */
    private readonly observers: ShipmentObserver[];

    /**
     * Creates a tracker that asks the given carriers and reports each shipment it finds to the observers.
     *
     * @param {CarrierClient[]} carriers the carriers to ask.
     * @param {ShipmentObserver[]} observers the observers to notify; none by default.
     */
    public constructor(carriers: CarrierClient[], observers: ShipmentObserver[] = []) {
        this.carriers = carriers;
        this.observers = observers;
    }

    public async locate(request: TrackingRequest): Promise<Result<Shipment, TrackingError>> {
        // ... find the shipment exactly as before ...
        if (found.ok === true) {
            for (const observer of this.observers) {
                observer.shipmentObserved(found.value);
            }
        }
        return found;
    }
}
```

With no observers supplied, the loop runs zero times, and the system behaves exactly as it did before. The existing suite confirms this by passing unchanged, which is the evidence that this commit was a refactoring. For every current caller, `locate` is still a query.

_Then, make the easy change._ The feature is now a class that implements the contract. It holds whatever state the delay rule needs, and it sends messages through the `Notifier` channel from [Chapter 14](../part2/05_boundaries#declaring-an-interface):

```typescript
class DelayAlerter implements ShipmentObserver {
    /** Where delay messages are sent. */
    private readonly channel: Notifier;
    /** For each tracking number observed so far, the status it was last observed with. */
    private readonly lastSeen: Map<string, ShipmentStatus>;

    /**
     * Creates an alerter that sends delay messages over `channel`.
     *
     * @param {Notifier} channel the channel to send delay messages over.
     */
    public constructor(channel: Notifier) {
        this.channel = channel;
        this.lastSeen = new Map<string, ShipmentStatus>();
    }

    /**
     * Sends one message when a shipment becomes delayed, and nothing while it stays delayed.
     *
     * @param {Shipment} shipment the state the carrier reported.
     */
    public shipmentObserved(shipment: Shipment): void {
        const previous: ShipmentStatus | undefined = this.lastSeen.get(shipment.trackingNumber);
        this.lastSeen.set(shipment.trackingNumber, shipment.status);

        if (previous === "exception") {
            return; // already told them
        }
        if (shipment.status === "exception") {
            this.channel.send("Your parcel " + shipment.trackingNumber + " is delayed.");
        }
    }
}
```

The only other change is one line at the composition root, where the `DelayAlerter` is passed in alongside the carriers.

Compare this result with the version we forced in:

- `locate` no longer decides whether to send anything. It announces what it observed.
- A repeated lookup of a delayed parcel does not produce repeated messages, because `DelayAlerter` remembers what it has already reported.
- No caller carries a `Notifier` it does not use.
- The delay policy lives in one class named for it, so changing what counts as delayed means editing that class and nothing else.
- The tracker knows nothing about notifications, so the next observer, such as an analytics recorder or an audit log, is another new class, registered at the composition root.

This design leaves two things to settle:

- _A delay is noticed only when something looks the parcel up._ If only the shopper's screen calls `locate`, the shopper learns of a delay while already looking at it, so the composition root also needs a scheduled job that looks up each tracked parcel, for example every hour.
- _`locate` is no longer a pure query._ Once a `DelayAlerter` is registered, a lookup can send a message. What the observer design changes is who owns that effect and how often it happens: no caller asks for a message, and looking up a delayed parcel once or a hundred times sends one message.

`RecordingNotifier` from [Chapter 14](../part2/05_boundaries#test-doubles) and `StubCarrier` from [Chapter 18](./02_consuming_data#testing-without-the-network) let the feature be tested without a network or a real channel:

```typescript
describe("DelayAlerter", () => {
    test("a delayed parcel is reported once, however often it is looked up", async () => {
        const delayed: Shipment = { trackingNumber: "Z2200417", status: "exception", lastSeenAt: 1000 };
        const channel: RecordingNotifier = new RecordingNotifier();
        const tracker: ParcelTracker = new ParcelTracker(
            [new StubCarrier({ ok: true, value: delayed })],
            [new DelayAlerter(channel)]
        );

        await tracker.locate({ trackingNumber: "Z2200417" });
        await tracker.locate({ trackingNumber: "Z2200417" });

        expect(channel.sent).to.deep.equal(["Your parcel Z2200417 is delayed."]);
    });
});
```

As a diff, the notification feature is larger than the new carrier was. The new carrier changed no existing class. This feature adds a new contract and edits `ParcelTracker` to announce observations through it, although no existing caller or test has to change, because the new constructor parameter has a default value.

That structural work changes no behaviour, so it goes in its own commit, separate from the commit that adds `DelayAlerter`. As [Chapter 20](./04_refactoring#what-refactoring-is) argued, two commits that each make one kind of change can be reviewed, and if necessary reverted, one at a time.

For clients of the published library, the change adds one export and one optional parameter. Like the new operations and optional parameters in [Chapter 19](./03_api_design#breaking-changes)'s table, both are safe additions, so the change ships as a minor version. The forced-in version would also have passed that test, so compatibility alone does not show that a change is well designed.

<details class="tooltip deep-dive">
<summary>When the Refactoring Is Too Large</summary>

The advice to refactor first assumes that the refactoring is in proportion to the feature. Sometimes it is not. For example, creating the extension point a feature needs might take three weeks, while the feature is only worth two days.

This situation requires a decision, and the decision should be made deliberately rather than discovered halfway through the work. The options are to build the feature awkwardly and record the debt, to schedule the restructuring as its own piece of work with the feature waiting for it, or to decline the feature until something else makes the restructuring worthwhile.

Whichever option you choose, make the choice visible. Taking the awkward route knowingly, with the reason written down where the next person will find it, is ordinary engineering. Taking it because nobody considered the alternative is how a system ends up in the state described at the start of [Chapter 20](./04_refactoring).

</details>

## Making the Change

Both routes follow the same overall process:

```plantuml
@startuml
skinparam defaultTextAlignment center
skinparam activityDiamondBackgroundColor #fff3c4
start
:Feature request;
:Read the code, build a model
of the parts it touches;
if (Does the design
anticipate this change?) then (Yes)
else (No)
  :Refactor to create
an extension point; <<#ffd6d6>>
endif
:Add the new behaviour,
leaving working code untouched; <<#d6f5d6>>
:Verify the new behaviour works
and the old behaviour still does;
stop
@enduml
```
<!-- caption="Adding a feature. The design either anticipated the change or it must first be made to. The red step changes structure without adding behaviour; the green step adds behaviour without changing working code." -->

Before changing anything, find out who else is affected. Other callers, other teams, and anything published all limit what you can do. For our tracker, that is every client of the published library, which is why we added the observer parameter with a default value. If the change affects a published API, apply the compatibility analysis from [Chapter 19](./03_api_design#breaking-changes) before writing any code.

Then break the work into steps that each leave the system working and tested, as Chapter 20 did for structural change. Do the uncertain parts early, while there is still time to change approach. If the delay rule turns out to need data the carriers do not provide, it is much better to discover that on the first afternoon than the last.

## When a Feature Is Done

Working code is only part of a finished feature, and features are often shipped half-finished because the rest is skipped. A feature is done when:

- The new behaviour has tests, including tests for its failure cases. What happens when the notification channel is unavailable is part of the feature.
- The whole regression suite passes.
- Documentation and contracts are updated. If a class gained state, as `DelayAlerter` did with its record of each parcel's last status, its invariant is stated. If a published surface changed, its documentation changed with it.
- No new code smells were introduced, by the standards of [Chapter 20](./04_refactoring#reading-the-symptoms).
- The next feature is not harder because of this one.

The last criterion distinguishes a feature that was added cleanly from one that was forced in. Our tracker now has an observer extension point it did not have before, so the next request of this kind will be cheap. If we had forced the notification in as a parameter and a conditional, the system would have been slightly worse afterwards, and the next request slightly more expensive. Repeated over many features, this is how a codebase becomes one that nobody wants to work in.

#### Conclusion

[Part 1](../part1/index) was about making programs correct: modelling information as types, stating contracts, maintaining invariants, and validating behaviour with tests. [Part 2](../part2/index) was about abstraction: bundling state with the operations that protect it, decomposing systems into cohesive classes, hiding what varies, and depending on contracts rather than implementations. [Part 3](../part3/index) was about evolution: managing dependencies, working across boundaries you do not control, and changing systems that already exist.


Constructing correct software with change in mind is the crux of this course. 
We introduced invariants, cohesion, encapsulation, interfaces, polymorphism, low coupling, small published surfaces, and regression suites for their own reasons. But they all affect how easily a design and its underlying implementation can change. A class that protects its invariant can be modified without checking the whole program. A small contract is a promise you can honour while changing an implementation. A test suite makes any change checkable to ensure its behaviour remains consistent. Several of these ideas also help a program be correct, but together they determine how amenable the program is to change.

We chose to close the textbook on debugging and adding new features because these activities draw on all of these prior ideas. Fixing bugs and adding new features, it turns out, makes up most professional software development.

LLM-based tools make code faster to write, but programming is not the hard part of software construction. You decide precisely what should be built, using the types, contracts, and acceptance criteria you have practised in this course. You direct how it is built: which invariants must hold, what the design's boundaries are, and how it supports future evolution. And you establish what correct means, and whether the result meets that definition.

The [introduction](../why-this-course) to this textbook argued that the skill of software construction matters, whoever or whatever writes the code. If this course has done its job, you can now read code and reason about designs you did not create, state precisely what it should do, and change it with confidence. Later courses build on this for larger systems, more people, and over longer timeframes.

<details class="tooltip exercise">
  <summary>Exercise: A Feature for the Library System</summary>

You have inherited a library lending system. It tracks members, holdings, and loans, and it works.

```typescript
interface OverdueRule {
    isOverdue(loan: Loan, now: number): boolean;
}

class LendingDesk {
    private readonly loans: LoanStore;
    private readonly rule: OverdueRule;

    public constructor(loans: LoanStore, rule: OverdueRule) { /* ... */ }

    public checkOut(memberId: string, holdingId: string, now: number): Result<Loan, string> { /* ... */ }
    public renew(loanId: string, now: number): Result<Loan, string> { /* ... */ }
    public checkIn(loanId: string, now: number): Result<Loan, string> { /* ... */ }
    public overdueLoans(now: number): Loan[] { /* ... */ }
}
```

Two requests arrive.

> As a librarian, I want short-loan items to become overdue after two days instead of three weeks, so that high-demand books circulate faster.

> As a member, I want to be told when an item I have reserved becomes available, so that I do not have to keep checking.

Work through the following:

1. _Sharpen the requests._ For each, write the questions you would need answered before building it, and say which answers would change the design rather than only the implementation. Give an acceptance criterion for each that is concrete enough to test.
2. _Predict the cost._ Before designing anything, say which request you expect to be cheap and which you expect to be expensive. Justify your answer using the code above rather than the wording of the requests.
3. _Use the extension point._ One request fits an extension point this design already has. Identify it, and describe the change in terms of which files are created and which existing files are edited.
4. _Find the missing extension point._ The other request has no extension point. Write the version that forces it in, then name at least three specific problems with it, drawing on this chapter and earlier ones.
5. _Create the extension point, then use it._ Describe the two commits: the structural one that adds no feature, and the behavioural one that adds it. Say exactly what evidence would show that the first commit changed no behaviour.
6. _Judge completion._ List what would have to be true for you to call the second request done. Then answer the long-term question: is the next feature of this kind cheaper or more expensive than it was before you started?

<details class="tooltip deep-dive">
<summary>Solution</summary>

<CollapsibleCode>

```typescript
import { describe, test, expect } from "vitest";

// Chapter 22 exercise: A Feature for the Library System (steps 3 to 5)

type Result<T, E> = { ok: true; value: T } | { ok: false; error: E };

type Loan = {
    /** The loan's identifier. */
    id: string;
    memberId: string;
    holdingId: string;
    /** When the item was checked out, in milliseconds since the epoch. */
    checkedOutAt: number;
};

interface LoanStore {
    add(loan: Loan): void;
    find(loanId: string): Loan | undefined;
    remove(loanId: string): void;
    all(): Loan[];
}

interface OverdueRule {
    isOverdue(loan: Loan, now: number): boolean;
}

const dayMs: number = 24 * 60 * 60 * 1000;

/** The existing rule: three weeks for everything. */
class StandardRule implements OverdueRule {
    public isOverdue(loan: Loan, now: number): boolean {
        return now > loan.checkedOutAt + 21 * dayMs;
    }
}

// Step 3: the first request uses the OverdueRule extension point. One new file, one line
// in the composition root. The rule needs to know which holdings are short-loan, so it is
// given that list when it is built; LendingDesk, Loan and LoanStore do not change.
class ShortLoanRule implements OverdueRule {
    /** The holdings that circulate on the short-loan period. */
    private readonly shortLoanHoldings: string[];
    /** The rule for every other holding. */
    private readonly otherwise: OverdueRule;

    /**
     * Creates a rule that gives short-loan holdings two days and defers to another rule for the rest.
     *
     * @param {string[]} shortLoanHoldings the identifiers of the short-loan holdings.
     * @param {OverdueRule} otherwise the rule for every other holding.
     */
    public constructor(shortLoanHoldings: string[], otherwise: OverdueRule) {
        this.shortLoanHoldings = shortLoanHoldings;
        this.otherwise = otherwise;
    }

    public isOverdue(loan: Loan, now: number): boolean {
        if (this.shortLoanHoldings.includes(loan.holdingId)) {
            return now > loan.checkedOutAt + 2 * dayMs;
        }
        return this.otherwise.isOverdue(loan, now);
    }
}

// Step 5, first commit: the extension point. LendingDesk announces each returned item to
// observers it is given; with none, nothing changes.
/**
 * Notified when a loan ends.
 */
interface LoanObserver {
    /**
     * Called after an item has been checked in.
     *
     * @param {Loan} loan the loan that just ended.
     * @param {number} now when it ended, in milliseconds since the epoch.
     */
    loanEnded(loan: Loan, now: number): void;
}

class LendingDesk {
    private readonly loans: LoanStore;
    private readonly rule: OverdueRule;
    private readonly observers: LoanObserver[];
    /** The number for the next loan's identifier; it only increases, so no identifier is reused. */
    private counter: number = 1;
    /**
     * Creates a desk over a loan store.
     *
     * @param {LoanStore} loans where loans are kept.
     * @param {OverdueRule} rule decides when a loan is overdue.
     * @param {LoanObserver[]} observers told when a loan ends; none by default.
     */
    public constructor(loans: LoanStore, rule: OverdueRule, observers: LoanObserver[] = []) {
        this.loans = loans;
        this.rule = rule;
        this.observers = observers;
    }

    public checkOut(memberId: string, holdingId: string, now: number): Result<Loan, string> {
        for (const existing of this.loans.all()) {
            if (existing.holdingId === holdingId) {
                return { ok: false, error: "holding " + holdingId + " is already on loan" };
            }
        }
        const loan: Loan = { id: "L" + (this.counter++), memberId: memberId, holdingId: holdingId, checkedOutAt: now };
        this.loans.add(loan);
        return { ok: true, value: loan };
    }

    /**
     * Checks in an item and tells every observer that the loan has ended.
     * An observer that fails does not stop the check-in.
     *
     * @param {string} loanId the loan to end.
     * @param {number} now when the item came back, in milliseconds since the epoch.
     * @returns {Result<Loan, string>} ok: true with the loan that ended, or
     * ok: false when there is no such loan.
     */
    public checkIn(loanId: string, now: number): Result<Loan, string> {
        const loan: Loan | undefined = this.loans.find(loanId);
        if (loan === undefined) {
            return { ok: false, error: "no loan " + loanId };
        }
        this.loans.remove(loanId);
        for (const observer of this.observers) {
            try {
                observer.loanEnded(loan, now);
            } catch (error) {
                console.log("Loan observer failed:");
                console.log(error);
            }
        }
        return { ok: true, value: loan };
    }

    public overdueLoans(now: number): Loan[] {
        const overdue: Loan[] = [];
        for (const loan of this.loans.all()) {
            if (this.rule.isOverdue(loan, now)) {
                overdue.push(loan);
            }
        }
        return overdue;
    }
}

// Step 5, second commit: the feature, as an observer. Nothing in LendingDesk changes.
interface Notifier {
    send(memberId: string, message: string): void;
}

interface ReservationStore {
    /** The members waiting for a holding, first in line first; empty when nobody is waiting. */
    waitingFor(holdingId: string): string[];
}

class ReservationNotifier implements LoanObserver {
    private readonly reservations: ReservationStore;
    private readonly notifier: Notifier;

    /**
     * Creates an observer that tells the first member in line when a reserved item comes back.
     *
     * @param {ReservationStore} reservations who is waiting for what.
     * @param {Notifier} notifier how members are told.
     */
    public constructor(reservations: ReservationStore, notifier: Notifier) {
        this.reservations = reservations;
        this.notifier = notifier;
    }

    public loanEnded(loan: Loan, now: number): void {
        const waiting: string[] = this.reservations.waitingFor(loan.holdingId);
        if (waiting.length > 0) {
            this.notifier.send(waiting[0], "The item you reserved (" + loan.holdingId + ") is available.");
        }
    }
}

// Test doubles
class MemoryLoans implements LoanStore {
    private readonly loans: Loan[] = [];
    public add(loan: Loan): void { this.loans.push(loan); }
    public find(loanId: string): Loan | undefined { return this.loans.find((l: Loan) => l.id === loanId); }
    public remove(loanId: string): void {
        const index: number = this.loans.findIndex((l: Loan) => l.id === loanId);
        if (index !== -1) { this.loans.splice(index, 1); }
    }
    public all(): Loan[] { return this.loans.slice(0, this.loans.length); }
}

class RecordingNotifier implements Notifier {
    public readonly sent: string[] = [];
    public send(memberId: string, message: string): void { this.sent.push(memberId + ": " + message); }
}
class FailingNotifier implements Notifier {
    public send(memberId: string, message: string): void {
        throw new Error("Notification channel unavailable");
    }
}

class FixedReservations implements ReservationStore {
    private readonly queue: { [holdingId: string]: string[] };
    public constructor(queue: { [holdingId: string]: string[] }) { this.queue = queue; }
    public waitingFor(holdingId: string): string[] {
        const waiting: string[] | undefined = this.queue[holdingId];
        if (waiting === undefined) { return []; }
        return waiting;
    }
}

describe("ShortLoanRule", () => {
    test("a short-loan item is overdue after two days, a regular one after three weeks", () => {
        const rule: OverdueRule = new ShortLoanRule(["H7"], new StandardRule());
        const short: Loan = { id: "L1", memberId: "m1", holdingId: "H7", checkedOutAt: 0 };
        const regular: Loan = { id: "L2", memberId: "m1", holdingId: "H8", checkedOutAt: 0 };
        expect(rule.isOverdue(short, 2 * dayMs)).to.equal(false);
        expect(rule.isOverdue(short, 2 * dayMs + 1)).to.equal(true);
        expect(rule.isOverdue(regular, 2 * dayMs + 1)).to.equal(false);
        expect(rule.isOverdue(regular, 21 * dayMs + 1)).to.equal(true);
    });
});

describe("LendingDesk with observers", () => {
    
    test("with no observers, a desk behaves as before", () => {
        const desk: LendingDesk = new LendingDesk(new MemoryLoans(), new StandardRule());
        const loan: Result<Loan, string> = desk.checkOut("m1", "H7", 0);
        expect(loan.ok).to.equal(true);
        expect(desk.overdueLoans(22 * dayMs).length).to.equal(1);
        expect(desk.checkIn("L1", 22 * dayMs).ok).to.equal(true);
        expect(desk.overdueLoans(22 * dayMs).length).to.equal(0);
    });

    test("the first member in line is told when a reserved item is returned", () => {
        const notifier: RecordingNotifier = new RecordingNotifier();
        const desk: LendingDesk = new LendingDesk(new MemoryLoans(), new StandardRule(), [
            new ReservationNotifier(new FixedReservations({ H7: ["m2", "m3"] }), notifier)
        ]);
        desk.checkOut("m1", "H7", 0);
        desk.checkIn("L1", dayMs);
        expect(notifier.sent).to.deep.equal(["m2: The item you reserved (H7) is available."]);
    });

    test("nobody is told when nobody is waiting", () => {
        const notifier: RecordingNotifier = new RecordingNotifier();
        const desk: LendingDesk = new LendingDesk(new MemoryLoans(), new StandardRule(), [
            new ReservationNotifier(new FixedReservations({}), notifier)
        ]);
        desk.checkOut("m1", "H9", 0);
        desk.checkIn("L1", dayMs);
        expect(notifier.sent).to.deep.equal([]);
    });
    test("check-in succeeds even when notification fails", () => {
        const loans: LoanStore = new MemoryLoans();
        const desk: LendingDesk = new LendingDesk(
            loans,
            new StandardRule(),
            [
                new ReservationNotifier(
                    new FixedReservations({ H7: ["m2"] }),
                    new FailingNotifier()
                )
            ]
        );

        desk.checkOut("m1", "H7", 0);

        expect(desk.checkIn("L1", dayMs).ok).to.equal(true);
        expect(loans.find("L1")).to.equal(undefined);
    });
    test("loan identifiers remain unique after check-in", () => {
        const loans: LoanStore = new MemoryLoans();
        const desk: LendingDesk = new LendingDesk(
            loans, new StandardRule()
        );

        desk.checkOut("m1", "H7", 0);
        desk.checkOut("m2", "H8", 0);
        desk.checkIn("L1", dayMs);
        desk.checkOut("m3", "H9", dayMs);

        expect(loans.all().map((loan: Loan) => loan.id))
            .to.deep.equal(["L2", "L3"]);
    });
});
```

</CollapsibleCode>






Model answers for the discussion parts.

1. _Sharpen the requests._
   - Short loans: which holdings are short-loan, and who decides (a flag on the holding, or a list the library keeps)? Is the period two calendar days or two opening days? Do loans already out change when the rule changes? Does a renewal get two days too? The design-changing answer is whether a loan knows its holding's category: a `Loan` carries only a `holdingId`, so either `Loan` gains the category or the rule has to be told. Acceptance: a short-loan item checked out at time `t` is not overdue at `t` plus two days and is overdue one millisecond later, while a regular item at both times is not.
   - Reservations: what is a reservation and where is one kept (nothing today)? Does available mean returned, or returned and set aside? Who is told when several members reserved the same item, through which channel, and for how long is it held? The design-changing answers are that reservations and a notification channel do not exist, and that nothing marks the moment an item becomes available. Acceptance: when a holding with a reservation is checked in, the first member in line receives one message naming the item; with no reservation, no message.
2. _Predict the cost._ Short loans are cheap: `OverdueRule` is an interface the desk receives through its constructor, so the change is a new implementation and one line where the desk is built. Reservations are expensive: the desk has `checkIn`, but it announces nothing, and there is no reservation store, no notifier, and no concept of an item becoming available.
3. _Use the extension point._ See `ShortLoanRule` above. Created: `ShortLoanRule.ts` and its test file. Edited: one line in the composition root, where `new StandardRule()` becomes `new ShortLoanRule(shortLoanHoldings, new StandardRule())`. `LendingDesk`, `Loan` and `LoanStore` do not change.
4. _Find the missing extension point._ Forced in: `checkIn(loanId: string, now: number, reservations?: ReservationStore, notifier?: Notifier)`, which after removing the loan looks up the holding's queue and sends a message. Problems:
   - `checkIn` is now a command that also runs a notification policy, so who is told and what is said live in the desk, where the next policy question will be added beside them.
   - Two parameters travel through every caller of `checkIn`, carried by code that never uses them (scattering, [Chapter 17](./01_coupling#cohesion-and-coupling)).
   - Every test of `checkIn` now has to consider notifications, and testing a notification needs a whole desk.
   - The desk gains two concrete collaborators it did not need (coupling, [Chapter 17](./01_coupling#what-coupling-is)).
   - Because both parameters are optional, some callers will notify and others will not, and nothing reports the difference.
5. _Create the extension point, then use it._ First commit: `LoanObserver`, an `observers` constructor parameter with a default of `[]`, and a loop in `checkIn` that tells each observer. No feature is added. The evidence that nothing changed: the existing suite passes with no test edited, and a new test (the first `LendingDesk` test above) shows a desk built with no observers behaves as before, because the loop runs zero times. Second commit: `ReservationNotifier`, its two collaborators' contracts, the tests above, and one line in the composition root.
6. _Judge completion._ Done when: the notifier has tests for a waiting member, for nobody waiting, and for a channel that fails; the whole suite passes; `LendingDesk`'s documentation says it tells its observers when a loan ends, and `ReservationStore` and `Notifier` are documented; no new smells (the desk did not grow a conditional); and the composition root wires it in. The next feature of this kind, such as telling staff when an overdue item comes back or updating a display, is cheaper than before: it is one more `LoanObserver`.

</details>
</details>
