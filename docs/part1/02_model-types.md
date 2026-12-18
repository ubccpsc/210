# Using Types to Model Problems

In the last chapter we used types to describe individual values: a parameter was a `number`, a function returned a `string`, and the compiler checked that we used them consistently. These **primitive** types, whose values are single indivisible facts, are enough when a program passes around single, unrelated values, but real information rarely arrives one value at a time.

Consider a song. A song is not one value. It has its musical content and a lot of metadata associated with it.

<details class="tooltip exercise">
<summary>Exercise: What's in a Song?</summary>

Take a minute to think about what a song is. What core data and metadata might you associate with a song? Does this change based on the application that consumes the song? (For example, does it matter whether one person uses the application, or many users can interact with the same song?)

The data we choose to associate with a song below is one example of how we might represent a song, but it's not the only correct representation of a song.

<details class="tooltip deep-dive">
<summary>Solution</summary>

Core data is the audio itself, or a reference to it. Metadata includes the title, artist, album, duration, release year, genre and track number. What belongs in the model depends on the application: a personal player needs the title, artist and duration shown below; a streaming service shared by many users also needs a stable identifier (two songs can share a title), licensing regions, play counts and per-user state such as whether a listener has liked the song, which belongs to the listener rather than to the song. The representation below is one reasonable choice for one application.
</details>

</details>

For instance, a song has at least a title, an artist, and a duration. These facts only mean something together, when they describe the same song. With only primitive types we would carry these as three separate values and have to remember, everywhere, that they belong to the same song. Nothing would stop us from pairing one song's title with another's duration, or forgetting the duration entirely, or passing an artist where a title was expected (both are strings, so the compiler would stay silent). The information has a _shape_, and primitive annotations cannot capture it.

Other information cannot be expressed with primitives at all. A playlist is either empty or a song followed by another playlist. This spells out two distinct cases, and the playlist can be any length. No single `number` or `string` means "either nothing, or a song and then more songs."

Three tools describe information like this: **compound types** that group related values into one, unions that model alternatives as distinct cases, and self-reference for recursive structure. Writing such a description down as a **data definition** gives the program a shape to follow. It also lets the compiler hold us to that shape, catching whole categories of mistakes before the program runs.

This is the data-definition design you practised in CPSC 110, now written directly in the language and checked by the compiler.

## Assigning Values to Names

Before we build values of any type, we need a way to name them. In TypeScript we assign a value to a name with `const`: the name comes first, then its type, then `=`, then the value.

```typescript
const courseName: string = "CPSC 210";
const credits: number = 4;
```

A name introduced with `const` cannot be reassigned to a different value later: `courseName` will always refer to that one string. Every value in this chapter is named with `const`. Names whose values are meant to change come later, when we look at mutation.

<details class="tooltip ts-tips">
<summary>Declaring Variables with <code>const</code></summary>

The syntax
```typescript
const x: T = e
```
declares a variable `x` of type `T` and initialises it to the value that expression `e` evaluates to. Variables declared with `const` cannot be reassigned to different values later. You also cannot use `const` to declare the same variable twice.

As with other one-line statements, we will put a semicolon `;` after it when writing it in programs.
</details>

<details class="tooltip link-110">
  <summary><code>const</code> vs <code>define</code></summary>

In ISL, you wrote

```racket
(define course-name "CPSC 210")
```

to bind a name to a value. In TypeScript, the same binding is

```typescript
const courseName: string = "CPSC 210";
```

The TypeScript version adds a type annotation that the compiler checks. This is slightly more work, but it lets the compiler catch basic bugs for us. For instance:

```typescript
// static error: Type 'string' is not assignable to type 'number'
const courseNum: number = "210";
```

</details>

## Modelling Data

A data definition is a precise description of which values a type can express. As you design more software systems, you may develop your own process for deriving them.

To get you started in this course, we propose a systematic process to turn a natural-language description of a problem into a type. The main steps are:

1. Identify the main entities.
2. Identify any distinct cases.
3. Determine what information each case needs.
4. Translate into a TypeScript type.
5. Write concrete examples to check your model.
6. Look for generalisation.

The rest of this chapter works through this process on the examples below, each a little more complicated than the last. As we go we will meet the building blocks TypeScript provides for specifying types: primitive values for atomic facts, unions of literals for fixed choices, types that group related values together, and self-reference for recursive structure. We won't grade you on following this process. Its purpose is to give you a way into a design problem when you are stuck.

### Traffic Lights

Consider the natural language description of traffic light data:

> As a driver, I want the intersection's signal to be exactly one of red, yellow, or green, so that I always know whether to stop, slow down, or go.

Applying the systematic process gives one design:

1. _Entities:_ the signal at an intersection.
2. _Cases:_ it shows one of three colours: red, yellow, or green.
3. _Information per case:_ none. A colour is a bare label that carries nothing beyond itself.
4. _Translate:_ a value that is one of a fixed set of labels is exactly a union of string literals.
5. _Concrete examples:_ one valid colour, plus an invalid one to confirm the type is enforced.
6. _Generalisation:_ none. A small enumeration stands on its own.

In step 4, we translate the data definition into the following TypeScript type:

```typescript
type TrafficLight = "red" | "green" | "yellow";
```

For step 5, our concrete examples could be:

```typescript
const light: TrafficLight = "red";   // ok
const broken: TrafficLight = "blue"; // error: "blue" is not a TrafficLight
```

<details class="tooltip ts-tips">
  <summary>Union of Literals</summary>

A union of literal values expresses that variables of that type can take on exactly the specified literal values. The following, where `|` is read as "or":

```typescript
type TypeName = v_1 | v_2 | v_3;
```
expresses that values of type `TypeName` can take on exactly the values `v_1`, or `v_2`, or `v_3`. There can be as many literal values `v_i` as you want.

Above we used strings, but numbers work as literals too, so the same idea models any fixed set of values:

```typescript
type HttpStatus = 200 | 301 | 404 | 500;
```

</details>

### Songs

The song example from the start of the chapter goes through the same process:

> As a listener, I want each song to carry its title, artist, and length, so that I can see what is playing and how long it will last.

1. _Entities:_ the only entity here is a song.
2. _Cases:_ A song has just one case: every song has the same shape, so there are no alternatives to distinguish.
3. _Information per case:_ the description says a song carries three facts: a `title`, an `artist`, and a duration in seconds.
4. _Translate:_
A song's facts belong together, so we describe their shape with an **object type**, which lists named properties and their types. A type describes a shape, but it is not itself a value. `Song` is the shape, and the songs themselves come in step 5.

```typescript
type Song = {
  title: string;
  artist: string;
  // Must be positive.
  durationSeconds: number;
};
```

The type cannot express that a duration must be positive, so we record that constraint in a comment. [Chapter 3](./03_checking-invariants#what-is-an-invariant) and [Chapter 4](./04_maintaining-invariants#constructor-functions) show how to check and enforce constraints like this one.

<details class="tooltip ts-tips">
  <summary>Grouping Values Together with Object Types</summary>

To express a type that groups multiple pieces of data together, we use object type syntax. In particular, the following:
```typescript
type TypeName = {
  prop_1: Type1;
  prop_2: Type2;
  prop_3: Type3;
};
```
declares a type `TypeName` which has 3 pieces of data. Each piece of data has a name (`prop_x`) and a type (`TypeX`).

</details>

5. _Concrete examples:_ An actual song is an **object**: a value that has that shape, an instance of the type. We create an object by writing an **object literal**. Below, `song1` and `song2` are two separate songs that share the `Song` type.

```typescript
const song1: Song = {
  title: "Song A",
  artist: "Artist 1",
  durationSeconds: 200
};

const song2: Song = {
  title: "Song B",
  artist: "Artist 2",
  durationSeconds: 180
};
```

<details class="tooltip ts-tips">
  <summary>Creating Object Values with Object Literals</summary>

The syntax
```typescript
const v: TypeName = {
  prop_1: <expression-1>,
  prop_2: <expression-2>,
  prop_3: <expression-3>
};
```
defines a value `v` of type `TypeName`, setting each `prop_x` to the value of `<expression-x>`. There can be any number of property-expression pairs, but they must match the type.

The TypeScript type checker will check that: (1) each `prop_x` is defined in `TypeName`'s definition, and (2) each `<expression-x>` is of the type that `prop_x` is declared to have in `TypeName`'s definition.

By convention, an object type separates its properties with semicolons, while an object literal must separate them with commas.

</details>

6. _Generalisation:_ A song is a single fixed shape, so there is nothing to generalise.

#### Reading an Object's Properties

Creating an object stores its data, and reading that data back out uses **dot notation**. To do this, write the object's name, followed by `.`, followed by a property name. This evaluates to the value held under that property:

```typescript
song1.title;           // evaluates to "Song A"
song1.durationSeconds; // evaluates to 200
```

The property name is part of the program text, not a string or a variable, and it is checked against the object's type: `song1.length` does not compile, because `Song` declares no `length`. This is the guarantee the type gave us when building the object, now applied to taking it apart.

When a property holds another object, a second `.` reads a property of that result, so accesses chain from left to right. We rely on this in the next example, where a playlist's `first` property holds a `Song` and the song's title is read with `playlist.first.title`.

<details class="tooltip ts-tips">
  <summary>Reading Properties with Dot Notation</summary>

A property is read by naming it after a dot:

```typescript
<object>.<propertyName>
```

The expression evaluates to the value stored under `<propertyName>`. If that value is itself an object, a further property is read from it in the same way, evaluated left to right:

```typescript
<object>.<propertyName>.<propertyName>
```

The name after each dot is fixed in the source and checked against the type of the value on its left, so naming a property the type does not declare is a compile-time error rather than a value that is absent at runtime.

</details>

<details class="tooltip link-110">
  <summary>Object Types and <code>define-struct</code></summary>

The object type we used to define `Song` plays the role of a structure definition. In CPSC 110 you would have defined such a struct with `(define-struct song (title artist duration))`, made an instance with `(make-song title artist duration)`, and read a field with a generated accessor, `(song-title s)`.

TypeScript uses three notations for these tasks: the object type is the definition, the object literal makes an instance directly, and dot notation reads a property, so `(song-title s)` becomes `s.title`.

</details>

### Playlists

This example builds on the `Song` type from above:

> As a listener, I want to build an ordered list of songs of any length, so that I can queue up exactly the music I want to hear.

1. _Entities:_ The nouns give us a playlist, built from the song we just modelled.

2. _Cases:_ A playlist has two distinct cases: it is empty or non-empty.

3. _Information per case:_ The empty case needs no information beyond being empty. The non-empty case needs two things: its first song, and the rest of the playlist after that song. That last piece, the rest, is itself a playlist, so this definition is recursive.

4. _Translate:_
A playlist has cases, so we model it as a **tagged union**: a union of one type per case, where each case carries a shared **discriminator** property (here `kind`) set to a different constant. Checking the discriminator tells both us and the compiler which case we are in, and therefore which properties are available.

```typescript
type Playlist = EmptyPlaylist | NonEmptyPlaylist;

type EmptyPlaylist = {
  kind: "empty";
};

type NonEmptyPlaylist = {
  kind: "songs";
  first: Song;
  rest: Playlist;
};
```

`EmptyPlaylist` carries no song data, and `NonEmptyPlaylist` carries the first `Song` and the rest of the playlist. The `rest` property has type `Playlist` again, and that self-reference lets one type describe a playlist of any length.

The self-reference makes a playlist a chain: each `songs` node holds one `Song` and points at the rest, until the chain ends in `empty`.

```graphviz
digraph Playlist {
  rankdir = LR;

  n1 [shape = record, label = "<k> songs | <f> first: Song | <r> rest: Playlist"];
  n2 [shape = record, label = "<k> songs | <f> first: Song | <r> rest: Playlist"];

  s1 [shape = note, label = "Song A"];
  s2 [shape = note, label = "Song B"];
  e [shape = note, label = "Empty"];

  n1:r -> n2:k;
  n2:r -> e;
  n1:f -> s1;
  n2:f -> s2;
}
```
<!-- caption="A two-song Playlist: each songs node holds one Song and points to the rest, and the chain ends in the empty case." -->

<details class="tooltip ts-tips">
  <summary>Tagged Unions</summary>

Previously we saw unions of literals. Tagged unions have similar syntax, but combine type names rather than literal values:

```typescript
type UnionType = Type1 | Type2 | Type3;
```

Each `TypeX` has a definition that includes the same discriminator property. This book usually names it `kind`; the next chapter's `Result` type uses a boolean `ok` instead:

```typescript
type Type1 = {
  kind: v_1;
  prop_1: T1;
  // ... as many properties as you like
};
```

The type of `kind` is a single literal `v_1`, different in each case, while the other properties can have any type. The `kind` is the "tag" in "tagged union".

Across the whole `UnionType`, the type of `kind` is a union of literals. Within each case, `kind` is one specific literal, so a check on `kind` identifies the case.
</details>

5. _Concrete examples:_ With the type written, we build concrete examples from the songs we already have. If they are easy to construct, the design fits. If they are awkward, the model is probably too complicated. These examples also become the data our tests run against later.

```typescript
const empty: Playlist = { kind: "empty" };

const oneTrack: Playlist = {
  kind: "songs",
  first: song1,
  rest: empty
};

const twoTracks: Playlist = {
  kind: "songs",
  first: song1,
  rest: { kind: "songs", first: song2, rest: empty }
};
```

Because an object is a value like any other, `oneTrack` and `twoTracks` reuse the `empty` object we already named rather than building a new one.

6. _Generalisation:_ A playlist is one instance of a more general shape: a list of any element type. If a program needed lists of several different things, we would write that shape once and let it take the element type as a **type variable**, a name in angle brackets that stands for a type. A type with a type variable is a **generic type**, and one generic definition serves many element types:

```typescript
type LinkedList<T> =
  | { kind: "empty" }
  | { kind: "node"; head: T; tail: LinkedList<T> };
```

A playlist would then be a `LinkedList<Song>` and a leaderboard a `LinkedList<number>`. We keep the concrete `Playlist` from above so its labels stay readable. Apart from the names `songs`, `first` and `rest`, it has the same shape as `LinkedList<Song>`.

<details class="tooltip ts-tips">
  <summary>Generic Types</summary>

In a type definition, `type TypeName<T,S,R> = ...`, the names in angle brackets (here `T`, `S`, and `R`) are type variables. While regular program variables take on concrete values, type variables take on types. They can be used in the definition of `TypeName` as stand-ins for particular types. A type definition can have any number of type variables (`LinkedList` above has one).

We call `TypeName<T,S,R>` a generic type when it has any type variable in its definition.

So far, angle brackets such as `<expression>` have marked a place in a code pattern where something can be filled in, such as any expression (`3`, `3 + 2`, `foo(3)`). In a generic type, the angle brackets are real TypeScript syntax.

For the `LinkedList` example above, the compiler will ensure we are correctly populating the list based on its type:

```typescript
// valid song list
const playlist: LinkedList<Song> = {
  kind: "node",
  head: song1,
  tail: { kind: "node", head: song2, tail: { kind: "empty" } }
};

// invalid song list; the second 'song' is only a song title
const badList: LinkedList<Song> = {
  kind: "node",
  head: song1,
  tail: { kind: "node", head: "song title", tail: { kind: "empty" } }
};
```

The compiler's error for `badList` points at the exact property whose value is not a `Song`:

```
Type 'string' is not assignable to type 'Song'.
```

</details>

Use generics only when you see real duplication in your code. Until then they add abstraction without benefit.

## Functions Follow Data

With the data defined, writing functions over it is far less open-ended than it first appears, because the structure of the code will mirror the structure of the data.

The data definition provides a template. If the data has distinct cases, the function branches on the case, and if the data is recursive, the function is recursive. A function over a `Playlist`, for example, needs one branch for `"empty"` and one for `"songs"`, and the `"songs"` branch calls the function again on `rest`. A precise data definition has already done much of the design of the functions that consume it.

<details class="tooltip link-110">
  <summary>Function Templates</summary>

This section is analogous to the template step of the design recipe. In CPSC 110 the shape of a data definition dictated the shape of the function that consumed it: an itemisation became a `cond` with one clause per case, and a self-referential definition became a natural recursion. The same correspondence holds in TypeScript.

We won't strictly enforce a template step in CPSC 210. But, if you find yourself lost and unsure where to start, you can look at the structure of the type to guide your programming.
</details>

### Branching on the Case

When data has multiple cases, a function analyses which case it has and responds to each. We do this with an `if`/`else` chain: one branch per case, testing the value itself for a union of literals, and the value of the discriminator for a tagged union.

An `if`/`else` chain over a union of literals has one branch per value:

```typescript
function action(light: TrafficLight): string {
  if (light === "red") {
    return "stop";
  } else if (light === "yellow") {
    return "slow down";
  } else {
    return "go";
  }
}
```

The comparisons above use `===` to test a value against each literal. This is the first time we have compared values for equality.

<details class="tooltip ts-tips">
<summary>Evaluating Equality with <code>===</code></summary>

TypeScript has several equality operators, with differing amounts of rigour. We will always use `===` (often called "triple equals") in CPSC 210. Using this operator ensures that two values are **strictly equal**. Here are some examples.

```typescript
test("a number equals itself", checkExpect(() => 1 === 1, true));

test("a boolean equals itself", checkExpect(() => true === true, true));

test("equal strings are equal",
    checkExpect(() => "cpsc210" === "cpsc210", true)
);

1 === "1";        // compile error: the types 'number' and 'string' have no overlap
true === "true";  // compile error: the types 'boolean' and 'string' have no overlap
```

A value of one type is never strictly equal to a value of another, and when TypeScript can see that the types differ, as in the last two lines, it rejects the comparison before the program runs. Comparing a number with a string is almost always a mistake, so TypeScript reports it.

Non-strict equality (`==`) converts its operands to a common type before comparing them, which can be confusing:

```typescript
test("a number loosely equals itself", checkExpect(() => 1 == 1, true));

test("a boolean loosely equals itself",
    checkExpect(() => true == true, true)
);

1 == "1";   // compile error in TypeScript
true == 1;  // compile error in TypeScript
```

TypeScript rejects the last two lines because it can see that the types differ. When the types are not known in advance, for example for data read from a file or a network, `==` still converts the values when the program runs, and the result is often a surprise. Because of this, always use `===` in this course. The course's lint rules report every use of `==` as an error.
</details>

The same idea holds for a tagged union, but we branch on `kind`. After the check, the matching case's properties are available and read with dot notation, so `p.first.title` selects the first song, then its title:

```typescript
function firstTitle(p: Playlist): string | null {
  if (p.kind === "empty") {
    return null;
  } else {
    return p.first.title; // p.first is known to exist here
  }
}
```

An empty playlist has no first title, so `firstTitle` returns `null`. TypeScript has two values that stand for the absence of a value. `null` represents a deliberate "no value here", such as the result of a lookup that finds nothing. `undefined` is the value a name has when nothing has been assigned to it yet. Each is its own type, and both are useful in combination with other types. The return type `string | null` says that `firstTitle` produces either a title or nothing.

```typescript
const noMatch: null = null;
const notSet: undefined = undefined;
```

Checking the discriminator also gives you access to the case's data. This is called **type narrowing**: once a check on `p.kind` has ruled out `"empty"`, the compiler knows that `p.first` and `p.rest` exist in the other branch and lets you use them, while preventing you from accessing properties the `"empty"` case does not have. For instance, the following code would not pass the type checker:

```typescript
function firstTitle(p: Playlist): string {
  if (p.kind === "empty") {
    // Error: Property 'first' does not exist on type 'EmptyPlaylist'
    return p.first.title;
  } else {
    return p.first.title;
  }
}
```

### Recursing on the Structure

A recursive data definition leads to a recursive function. The function handles the base case directly (an empty playlist) and the recursive case by combining the first element with the result of calling itself on the rest. Because every value ends in the empty case, the recursion is guaranteed to terminate.

The same template solves a whole family of problems: counting elements, accumulating a total, and building a new structure all share the shape "handle empty, otherwise combine `first` with the recursion on `rest`."

Here are two functions that count and accumulate over a playlist:

```typescript
function countSongs(p: Playlist): number {
  if (p.kind === "empty") {
    return 0;                       // base case
  } else {
    return 1 + countSongs(p.rest);  // recursive case
  }
}

function totalDuration(p: Playlist): number {
  if (p.kind === "empty") {
    return 0;
  } else {
    return p.first.durationSeconds + totalDuration(p.rest);
  }
}
```

The same template builds a new playlist from an old one, here keeping only the longer songs:

```typescript
function keepLongSongs(p: Playlist, minSeconds: number): Playlist {
  if (p.kind === "empty") {
    return { kind: "empty" };
  } else if (p.first.durationSeconds >= minSeconds) {
    return { kind: "songs", first: p.first, rest: keepLongSongs(p.rest, minSeconds) };
  } else {
    return keepLongSongs(p.rest, minSeconds);
  }
}
```

The shape is not unique to lists. A tree branches into two recursive calls instead of one:

```typescript
type BinaryTree = Leaf | Branch;
type Leaf = { kind: "leaf"; value: number };
type Branch = { kind: "branch"; left: BinaryTree; right: BinaryTree };

function sum(tree: BinaryTree): number {
  if (tree.kind === "leaf") {
    return tree.value;
  } else {
    return sum(tree.left) + sum(tree.right);
  }
}
```

## What the Types Can Catch

Modelling the data this way changes what can go wrong. Because the types describe the exact shape of the information, the compiler rejects code that does not respect that shape, and it does so before the program ever runs.

Given the `Song` and `Playlist` types, each of these is rejected at compile time:

```typescript
// a required property is missing
const bad1: Song = { title: "A", artist: "B" };
// error: property 'durationSeconds' is missing

// a property has the wrong type
const bad2: Song = { title: "A", artist: "B", durationSeconds: "200" };
// error: 'string' is not assignable to 'number'

// accessing data the case may not have
function firstSong(p: Playlist): Song {
  return p.first;
  // error: 'first' does not exist on an empty playlist
}
```

Without the types, none of these would be caught until the program ran, if they were caught at all.

The types rule out whole categories of mistakes statically, but they cannot check that a function computes the right answer. For that we still write tests. As in CPSC 110, we use `checkExpect` to state what a call should produce and have it checked when the program runs.

Using the example playlists from above:

```typescript
test("an empty playlist has no songs",
    checkExpect(() => countSongs(empty), 0)
);

test("a two-track playlist has two songs",
    checkExpect(() => countSongs(twoTracks), 2)
);

test("a two-track playlist totals both durations",
    checkExpect(() => totalDuration(twoTracks), 380)
);
```

These run the functions and confirm they produce the expected values.

#### Modelling Before Coding

A precise data definition is the foundation everything else rests on. It catches mistakes early, mirrors the structure of the problem, and drives the structure of the code that consumes it. In this chapter we followed one modelling process from a simple enumeration, through a song, to a recursive playlist, and the functions over each followed the shape of the data.

<details class="tooltip exercise">
  <summary>Exercise: Modelling a Journey</summary>

Apply the process from this chapter to a new problem, then write functions whose shape follows the data.

> As a commuter, I want to describe a journey as a sequence of legs, each with a mode of travel and a duration, so that I can total the travel time and see how I am getting around.

A journey is either _arrived_ (there are no more legs) or a _leg_: a single mode of travel, a duration in minutes, and the rest of the journey after it. The mode of travel is one of `"walk"`, `"bus"`, `"train"`, or `"bike"`.

1. Model the data. Following the process, write a `Mode` type <span class="hint">as a restricted value (a union of the four literals),</span> and a `Journey` type <span class="hint">as a tagged union with a `kind` discriminator, one case for _arrived_ and one for a _leg_.</span> <span class="hint">`Journey` has the same shape as `Playlist`: an empty case, and a "first thing plus the rest" case.</span>
2. Write two example journeys: one that is only _arrived_, and one with at least two legs.
3. Following the shape of the data, write `totalMinutes(journey: Journey): number`, <span class="hint">using case analysis on `kind` and recursion on the rest.</span>
4. Write `usesTransit(journey: Journey): boolean`, <span class="hint">which is `true` when any leg travels by `"bus"` or `"train"`.</span>
5. Write a `test` holding a single `checkExpect` for each function against your example journeys. Predict each result before you run them.

Bonus task: which step of the modelling process suggests turning `Journey` into a generic type, and what would it become?

<details class="tooltip deep-dive">
<summary>Solution</summary>

<CollapsibleCode>

```typescript
import { test, checkExpect } from "@ubccpsc/210-toolkit/testing";

type Mode = "walk" | "bus" | "train" | "bike";

type Journey = Arrived | Leg;

type Arrived = {
  kind: "arrived";
};

type Leg = {
  kind: "leg";
  mode: Mode;
  minutes: number;
  rest: Journey;
};

const home: Journey = { kind: "arrived" };

const commute: Journey = {
  kind: "leg",
  mode: "walk",
  minutes: 10,
  rest: {
    kind: "leg",
    mode: "bus",
    minutes: 25,
    rest: {
      kind: "leg",
      mode: "walk",
      minutes: 5,
      rest: { kind: "arrived" }
    }
  }
};

const ride: Journey = {
  kind: "leg",
  mode: "bike",
  minutes: 30,
  rest: { kind: "arrived" }
};

function totalMinutes(journey: Journey): number {
  if (journey.kind === "arrived") {
    return 0;
  } else {
    return journey.minutes + totalMinutes(journey.rest);
  }
}

function usesTransit(journey: Journey): boolean {
  if (journey.kind === "arrived") {
    return false;
  } else if (journey.mode === "bus") {
    return true;
  } else if (journey.mode === "train") {
    return true;
  } else {
    return usesTransit(journey.rest);
  }
}

test("an arrived journey takes no time", checkExpect(() => totalMinutes(home), 0));
test("a commute adds up its legs", checkExpect(() => totalMinutes(commute), 40));
test("an arrived journey uses no transit", checkExpect(() => usesTransit(home), false));
test("a commute by bus uses transit", checkExpect(() => usesTransit(commute), true));
test("a bike ride uses no transit", checkExpect(() => usesTransit(ride), false));
```
</CollapsibleCode>

`usesTransit` tests the two transit modes in separate `else if` branches. They could also share one branch, with the condition `journey.mode === "bus" || journey.mode === "train"`. Bonus: step 6, generalisation. A journey is a list of legs, so `Journey` would become `LinkedList<Leg>` with `type Leg = { mode: Mode; minutes: number }`, the same shape as the `LinkedList<T>` in the Generic Types tooltip, with `T` fixed to `Leg`.


</details>



</details>
