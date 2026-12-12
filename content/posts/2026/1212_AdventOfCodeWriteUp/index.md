---
title: 'Advent of Code 2026 in Kotlin Write-Up'
description: 'A journey through code, and showing off my favorite programming language.'
date: 2026-12-12
category: 'Programming'
tags: [ 'kotlin' ]
---

I've been doing [Advent of Code](https://adventofcode.com) for a while, and thought it would be nice to make a write-up
about this year.
As always, I will be completing it in [Kotlin](https://kotlinlang.org/).

<!--more-->

## Foreword

In this article, I will show you how I solved the puzzles, some insights that helped, as well as some of Kotlin's cool
features that play nicely with them.
It is suited for beginners and intermediates alike, but I hope everyone will enjoy it!

The code we'll read today can be found in [my repo](https://github.com/Jadarma/advent-of-code-kotlin-solutions).
The snippets are slightly altered to make more sense in context or readability.
Over the years I've been developing some helper utils for common recurring tasks, such as working with grids,
coordinates, search algorithms, and so on.
If you don't recognize a function name, have a look in the `util` package.

If you want to try your hand at it, or participate next year, I will shamelessly plug my
[AocKt](https://github.com/Jadarma/advent-of-code-kotlin) test library.
This is just for conveniently running the puzzles against examples and inputs via unit tests.
The custom utils exist just in my solutions repo, and you should make your own, that's half the fun!

For brevity, I will present the final code directly, as if we know what part two is ahead of time.
I will also apologize in advance that the simple syntax highlighting used here does not comprehend some advanced
Kotlin syntax.
If there's one thing I can critique about it, parsing Kotlin seems to be an 
[unsolved computer science problem](https://github.com/alecthomas/chroma/issues/884)
outside of IntelliJ, unfortunately.

So without further ado, let's get into it!

## Day 1: Dusty Shed

_[\[source\]](https://github.com/Jadarma/advent-of-code-kotlin-solutions/blob/main/solutions/aockt/y2026/Y2026D01.kt)_

The first day is the gentle introduction, and this is one of the easiest problems in AoC history.
All we need to do is count up how many of each ID shows up in our input, then return the product of the least, and most
rare respectively.
This is easily done with the standard lib, so I will take the opportunity to show you the full code:

```kotlin
object Y2026D01 : Solution {

    private fun parseInput(input: String): List<Long> = parse {
        input
            .lineSequence()
            .map(String::toLong)
            .toList()
    }

    private fun List<Long>.solve(least: Boolean): Long =
        groupingBy { it }
            .eachCount()
            .entries.sortedBy { it.value }
            .run { if (least) take(3) else takeLast(3) }
            .map { it.key }
            .reduce(Long::times)

    override fun partOne(input: String): Long = parseInput(input).solve(false)
    override fun partTwo(input: String): Long = parseInput(input).solve(true)
}
```

Here are the quirks of my basic puzzle scaffolding.
The parts are functions that expect the `input` as a parameter and can return `Any`, but I like to type it explicitly.
I also like keeping the `parseInput` function separate, so that I can map it to nicer Kotlin constructs.
Pay no attention to the custom `parse {}` lambda, that is just an error wrapper, basically a `runCatching` block to
catch any parsing errors, like we can get in `String.toLong()`.
That being said, Eric always gives valid inputs, so the error is on us processing it.
Anyway.

This is where I get to show off a nice feature in Kotlin's standard library:
[groupings](https://kotlinlang.org/docs/collection-grouping.html).
They trivialize today's problem since we don't need to write any logic.
The `groupingBy { it }.eachCount()` takes care of counting for us.
You can imagine it as the equivalent of:

```kotlin
val counts = mutableMapOf<Int, Int>()
for(n in list) {
    counts[n] = 1 + counts[n] ?: 0
}
```

Kotlin has very nice functional-style helpers so that we only need to write iteratively when needed.
Sorting gets handled in much the same way, a one-liner.

The `run` function is here because we need to change which we care about depending on which part we solve.
It is a [scoping function](https://kotlinlang.org/docs/scope-functions.html) that makes the lambda have the receiver
_(our ordered boxes)_ as `this`, so we can call either `take` or `takeLast` depending on our parameter.

Finally, we keep only the ID values _(keys)_ and drop the occurrences, which we no longer need, and finally, we
`reduce` over all of them by multiplying them together.
In such cases, I like Kotlin's [::reference](https://kotlinlang.org/docs/lambdas.html#callable-reference) notation.

We can see that these generic constructs build well together, but a good developer should note when they produce better
results.
These look clean and are good enough for most applications, but if you want to hyper-optimize, consider writing
bespoke code.
If speed alone is your target, avoid them, as they create intermediary copies _(Kotlin strives for immutability)_.
Also, the _best_ algorithm is rarely a standard lib function.
For example here, you don't _need_ to actually sort them, you can just run the first three iterations of an
[Insertion Sort](https://en.wikipedia.org/wiki/Insertion_sort): _O(3n)_ beats _O(n * log(n))_!
I choose to always stick to as much standard lib as possible, unless the runtime exceeds one second, as I value
being able to clearly read the code later more than improving its runtime by a few percentages.

## Day 2: Fulminating Farmland

_[\[source\]](https://github.com/Jadarma/advent-of-code-kotlin-solutions/blob/main/solutions/aockt/y2026/Y2026D02.kt)_

The second day gives us something to model!
I like to map the concepts of the problems in Kotlin domain classes.

Here, we have an endless repeat of colored waypoints, what better way to represent them than with an enum?
I also advise you to read the problem and break it up into smaller tasks you can _"automate"_ before actually solving
anything, it helps you write up the first debug draft.
In this example, we have the concept of distance between each color, which we can predetermine because we know the
order as defined by the enum.
We also need to calculate the total distance based on some instructions we don't know yet, let's model it:

```kotlin
enum class Waypoint {
    Red, Orange, Yellow, Green, Blue, Violet;

    fun distanceTo(next: Waypoint): Int =
        if (this.ordinal < next.ordinal) next.ordinal - this.ordinal
        else next.ordinal + Waypoint.entries.size - this.ordinal

    fun travel(waypoints: Iterable<Waypoint>): Long =
        waypoints
            .fold(0L to this) { (distance, current), next ->
                (distance + current.distanceTo(next)) to next
            }
            .first
}
```

Here we get to see two more syntactic sugar from Kotlin:
[expression functions](https://kotlinlang.org/docs/functions.html#single-expression-functions)
lets us use an `=` instead of brackets and `return` for single-expression functions; and yes!
In Kotlin, `if` is an expression!

When traveling, we use a `fold` to keep track of a pair of the current total distance and waypoint.
To label them nicely, we can use [destructuring](https://kotlinlang.org/docs/destructuring-declarations.html) right in
our lambda parameter notation, preventing the need to do something ugly like `acc.first` and `acc.second`.

Back to the problem, before we can solve it, we need to parse it:

```kotlin
fun parseInput(input: String): List<Waypoint> = parse {
    input.map {
        when (it) {
            'r' -> Waypoint.Red
            'o' -> Waypoint.Orange
            'y' -> Waypoint.Yellow
            'g' -> Waypoint.Green
            'b' -> Waypoint.Blue
            'v' -> Waypoint.Violet
            else -> error("Invalid input: '$it'.")
        }
    }
}
```

Our enum doesn't contain the letter, because we don't need it.
Parsing happens only here, and from then on we're in domain-driven land!
We use the `when` to switch over possible inputs and map them manually;
it is exhaustive so we must cover the `else` branch, which is good because it makes code safer.

Actually, we already solved part one by having all the pieces!

```kotlin
fun partOne(input: String): Long =
    Waypoint.Red.travel(parseInput(input))
```

For part two, we are asked to use the same inputs but in a different order, so let's pre-emptively solve it:

```kotlin
fun partTwo(input: String): Long =
    Waypoint.Red.travel(rearrange(parseInput(input)))
```

Now all that's left is to implement the rearranging.
Yesterday's puzzle was a _hint_!
It taught us to count how many of each we have.
So let's take the input and turn it into an instruction pool, counting how many of each we have.

To maximize the distance, we should force the robot to always take the furthest waypoint away.
Basically, the priority list for it is the color it's on, if not the color behind it, and so on.
We can easily generate this with modulo indexing on our enum entries!

So then, basically, we start from a red waypoint, and always choose the next best candidate, if it is available in our
instruction pool:

```kotlin
fun rearrange(instructions: List<Waypoint>): List<Waypoint> {
    val instructionPool = instructions.groupingBy { it }.eachCount().toMutableMap()
    fun takeIfAvailable(waypoint: Waypoint): Boolean {
        val remaining = instructionPool[waypoint]?.takeIf { it > 0 } ?: return false
        instructionPool[waypoint] = remaining - 1
        return true
    }

    fun Waypoint.ideals(): Sequence<Waypoint> = sequence {
        val total = Waypoint.entries.size
        for (next in total downTo 1) {
            yield(Waypoint.entries[(ordinal + next) % total])
        }
    }

    return buildList(capacity = instructions.size) {
        var current = Waypoint.Red
        repeat(instructions.size) {
            current = current.ideals().first(::takeIfAvailable).also(::add)
        }
    }
}
```

I do it like this to show you two cool features:
[local functions](https://kotlinlang.org/docs/functions.html#local-functions)
are basically lambdas on steroids.
You can scope them to the function you'll be needing them in, and the closure allows you to reuse parameters _(here,
we reference the `instructions` parameter)_ without passing them down.

Secondly,
[builder functions](https://kotlinlang.org/docs/constructing-collections.html#create-with-collection-builder-functions)
allow you to return immutable views of collections while giving you access to a mutable scope to build them in.
I love this pattern and I use it a lot!

## Day 3: Foggy Forest

_[\[source\]](https://github.com/Jadarma/advent-of-code-kotlin-solutions/blob/main/solutions/aockt/y2026/Y2026D03.kt)_

This is the first puzzle with a grid input!
Here, I make use of some utils, so you should provide your own way of reading a 2D string into a 2D array.
I don't want to bore you with how I did it
_(basically I read as one array and use the `width * y + x` trick for indexing)_,
but you should note that I keep my origin point in the **bottom-left**, and _not_ top-left.
Why?
Well, I think of grid space as the pen and paper math notebooks I used back in school, and I also like the concept of
`Down` to yield smaller numbers.

Today we need to count squares!
And _(spoiler!)_ for part two we need to account for rotation, so the boilerplate looks like this:

```kotlin
fun parseInput(input: String): Grid<Boolean> = parse {
    Grid(input) { it == '#' }
}

fun solve(forest: Grid<Boolean>, withRotation: Boolean): Int =
    TODO()

fun partOne(input: String): Int =
    solve(parseInput(input), withRotation = false)

fun partTwo(input: String): Int =
    solve(parseInput(input), withRotation = true)
```

You don't have to do this on the first try, but when possible, I refactor my solutions to share code after I get the
stars and before I upload my solution to GitHub.

How do we count squares?
Well, a square is uniquely identified by its top segment, we just find pairs of points that are on the same height,
take the difference between them, and see if there exist another point at that same distance below.

But for part two, we need to allow for rotation too, which means this time we do not limit the pairs to be on the same
line.
The delta therefore will have both `x` and `y` components, and not just distance between them.
Instead of going down, we go down and left.

Here's the code:

```kotlin
fun solve(forest: Grid<Boolean>, withRotation: Boolean): Int =
    sequence {
        for (y in forest.height - 1 downTo 0) {
            for (x in 0 until forest.width) {
                if (forest[x, y]) yield(Point(x, y))
            }
        }
    }.asIterable()
        .distinctPairs()
        .filter { (a, b) -> a.x < b.x && withRotation || a.y == b.y }
        .count { (a, b) ->
            val dx = b.x - a.x
            val dy = a.y - b.y
            val c = Point(b.x - dy, b.y - dx)
            val d = Point(a.x - dy, a.y - dx)
            forest.getOrNull(c) == true && forest.getOrNull(d) == true
        }
```

Oh look, we have a [sequence generator](https://kotlinlang.org/docs/sequences.html#from-chunks) that iterates through
the points in the specified order.
We said we find top segments, so we start from the max height, and work downwards.

The `distinctPairs()` is a combinatorics util, it basically gives back unique pairs of elements from that iterable, I
will inline it here, as it shows the same sequence building concept:

```kotlin
fun <T : Any> Iterable<T>.distinctPairs(): Sequence<Pair<T, T>> =
    sequence {
        val iter = this@distinctPairs.iterator()
        if (!iter.hasNext()) return@sequence
        val previous = mutableListOf(iter.next())
        while(iter.hasNext()) {
            val second = iter.next()
            for (first in previous) yield(first to second)
            previous.add(second)
        }
    }
```

We need to filter these pairs so that the `x` component is larger for the second point.
Otherwise, when detecting angled squares, we might consider the _"top"_ edge to be the one leaning left, when we only
want to count the ones leaning right _(just convention)_, otherwise we would double count the same square!

If we are allowing for rotation, take any such pair, otherwise only keep the ones at the same height, to keep this
solution compatible with part one as well.

Then, we simply calculate the delta and test for a point at that position.
Be mindful that some pairs of points would draw the square outside the grid, so when looking, we should use safe
indexes to avoid `IndexOutOfBound` errors.

## Day 4: Perilous Pier

_[\[source\]](https://github.com/Jadarma/advent-of-code-kotlin-solutions/blob/main/solutions/aockt/y2026/Y2026D04.kt)_

This puzzle is about reverse engineering damaged barcodes.
Assuming the codes were labeled with good error tolerance, we are asked to find the smallest pattern that matches what
is left legible.

Since we need to optimal solution, there is nothing better to do here than brute force starting from the smallest.
Assuming our pattern is `?`, we iterate through our barcode, again using modulo indexing.

We will either find:

- A `?` in the code, which is fine but doesn't give us any new information;
- The same color in both the code and pattern, which is fine and we may continue;
- Some color in the code, while our pattern is `?`, which is great because this tells us that our pattern _must_ have
  that same color at that index in order to satisfy the barcode, so we can update it;
- Different colors, which means the pattern breaks, and we must stop.

When we stop, we extend the length of the pattern by one and try again, so it would become `??`.
There is an optimization we can make though:
since we know at which index we last stopped, we know that unless that same color is in the pattern, it will break again
so we can actually initialize it with that last color set _(e.g.: `r?`)_.

We keep trying until we reach the end of the barcode, which means we find out pattern.
We also need to account for the edge case where a smaller pattern doesn't exist because the barcode does not repeat.
In that case, the barcode's length itself is the answer.

To put it in code:

```kotlin
fun solve(barcode: String): Int {
    var pattern = charArrayOf('?')
    loop@ while (pattern.size < barcode.length) {
        for (index in barcode.indices) {
            val color = barcode[index]
            val patternIndex = index % pattern.size
            val patternColor = pattern[patternIndex]
            when {
                color == '?' || color == patternColor -> continue
                patternColor == '?' -> pattern[patternIndex] = color
                else -> {
                    pattern = CharArray(pattern.size + 1) { '?' }
                    pattern[index % pattern.size] = color
                    continue@loop
                }
            }
        }
        return pattern.size
    }
    return barcode.length
}
```

This is one of those times when I wrote the algorithm from pure primitives, and wanted to show off another Kotlin
feature: [jumps](https://kotlinlang.org/docs/returns.html).
We can label the for loops, and scope our `continue` calls to them.
Here, I use it to skip to the next length patter from the inner `for` iterating through the barcode.
In traditional languages, `break` and `continue` always refer to the innermost scope.

Some may like this, some may see it as _"GOTO considered harmful"_.
Heck, even my blog's syntax highlighting doesn't like it!
But used sparringly can make code much nicer, and the compiler makes you be explicit when using them, and only in local
contexts, so don't be afraid of it!

Part two we get for free, as we just need to run the same code on the concatenated input.

## Day 5: Rhythmic Factory

_[\[source\]](https://github.com/Jadarma/advent-of-code-kotlin-solutions/blob/main/solutions/aockt/y2026/Y2026D05.kt)_

In this puzzle we need to emulate a _fancy_ microwave touchpad, each button having its own logic, like a calculator.
Let's begin by mapping them:

```kotlin
sealed class Button(private val transform: (Int) -> Int) {

    fun press(display: Int): Int = transform(display)

    data object Backspace : Button({ it / 10 })
    data object Octal : Button({ it.toString(radix = 8).toInt() })
    class Append(n: Int) : Button({ if (it == 0) n else "$it$n".toInt() })
    class Divide(n: Int) : Button({ it / n })
    class Multiply(n: Int) : Button({ it * n })
    class Replace(o: Int, n: Int) : Button({
        it.toString().replace(o.toString(), n.toString()).toInt()
    })
}
```

Each button has a function mapping the current display value, and they are easy enough to implement.
This time it isn't an enum, since some buttons take parameters, others don't.
When you have a limited subset of types, that share behavior but not shape, use
[sealed classes](https://kotlinlang.org/docs/sealed-classes.html).

Then, to parse them, this time I assume the input is valid instead of developing some regex, because the code is
shorter and shows off some nice string manipulation helpers in the standard library:

```kotlin
fun parseInput(input: String): Set<Button> = parse {
    input
        .splitToSequence(" ")
        .map { it.removeSurrounding("[", "]") }
        .map {
            when {
                it == "bksp" -> Backspace
                it == "oct" -> Octal
                it.startsWith("/") -> Divide(it.removePrefix("/").toInt())
                it.startsWith("*") -> Multiply(it.removePrefix("*").toInt())
                it.contains("->") -> it.split("->", limit = 2).let { (a, b) ->
                    Replace(a.toInt(), b.toInt())
                }
                else -> Append(it.toInt())
            }
        }
        .toSet()
}
```

The hard part is over, we now just need to brute force all combinations and collect the unique results.
Since we only need three buttons, a nested loop is just fine.
Keep it simple!

```kotlin
fun partOne(input: String): Int {
    val buttons = parseInput(input)
    val results = mutableSetOf<Int>()

    for (x in buttons) {
        for (y in buttons) {
            for (z in buttons) {
                results += x.press(y.press(z.press(0)))
            }
        }
    }

    return results.sum()
}
```

For part two we are interested in all possible outcomes, so we must use recursion.
Our stopping condition would be reaching a number greater than `9999`, which would overflow the microwave's four-digit
display.
Since we keep track of unique values, we can stop early if we reach a number we've already computed, any further
calculation would be duplicated, as we have already processed any further combinations the first time we recursed.

```kotlin
fun partTwo(input: String): Int {
    val buttons = parseInput(input)
    val results = mutableSetOf<Int>()

    fun recurse(display: Int): Unit =
        if (display > 9999 || !results.add(display)) return
        else buttons.forEach { recurse(it.press(display)) }
    recurse(0)

    return results.sum()
}
```

I like _"hiding"_ recursive functions as local helpers inside normal functions.
Usually, recursion is dangerous, so you want to make sure you call it right.
This way, you keep any mutable state fully contained within the function, and the callees of you code won't even know
it uses recursion under the hood!

## Day 6: Obscured Airfield

_[\[source\]](https://github.com/Jadarma/advent-of-code-kotlin-solutions/blob/main/solutions/aockt/y2026/Y2026D06.kt)_

At the halfway point, we are greeted with a big difficulty spike, we need to untangle a grid of decorative bulbs.
For part two, we will get some more hardcoded values, but they are _different_ depending on whether you run against the
small example or your large actual input.
I choose to have it as part of my input parsing, and hardcode them based on the number of bulbs.

The input is given as a list of links, but they are not bidirectional, so we need to also register the reverse
relationship.
All in all, it looks like this: 

```kotlin
data class ChristmasLights(
    val wiring: Map<Int, Set<Int>>,
    val id1: Point,
    val id2: Point,
    val id3: Point,
    val target: Int,
)

fun parseInput(input: String): ChristmasLights = parse {
    val wiring = buildMap {
        for ((lhs, rhs) in input.lineSequence().map { it.split('-', limit = 2) }) {
            val left = lhs.toInt()
            val rhs = rhs.split(',').map(String::toInt)
            val leftSet = getOrPut(left) { mutableSetOf() }
            for (connection in rhs) {
                leftSet.add(connection)
                getOrPut(connection) { mutableSetOf() }.add(left)
            }
        }
    }
    val example = wiring.size < 10
    ChristmasLights(
        wiring = wiring,
        id1 = if(example) Point(11, 20) else Point(47, 30),
        id2 = if(example) Point(10, 22) else Point(29, 59),
        id3 = if(example) Point(12, 20) else Point(56, 35),
        target = if(example) 7 else 2026,
    )
}
```

For part one we need to find the ID of the center light.
We only have a graph, and no coordinates at this point, so we need to use logic.
We know the wiring is a rectangle _(square, even)_, and every light is placed on a grid, fully connected to adjacent
ones.
The center of the lattice will be the point that is equally distant from all four corners.

We can find the distance from a point to every other point by using a
[breadth-first search](https://en.wikipedia.org/wiki/Breadth-first_search) like so:

```kotlin
fun distancesFrom(source: Int): Map<Int, Int> = buildMap {
    val seen = mutableSetOf<Int>()
    val queue = ArrayDeque<Pair<Int, Int>>()
    queue.add(source to 0)

    while (queue.isNotEmpty()) {
        val (node, depth) = queue.removeFirst()
        if (!seen.add(node)) continue
        put(node, depth)
        wiring.getValue(node).forEach { queue.addLast(it to depth + 1) }
    }
}
```

Instead of testing each light, it's much easier to compute distances from only the four corners.
But first, we must find them, which is quite easy: they are the only ones that connect to exactly two other lights.

To prepare for part two, I want these corners in a specific order: top-left, top-right, bottom-right, bottom-left.
We don't know the orientation yet, so we just choose one, the closest next will be the second, the furthest will be the
third.
Ugly code ahead, I get these corners on initializing our class, which doubles as input validation, in a way.

```kotlin
data class ChristmasLights(/* ... */) {
    
    val corners: List<Int>
    val gridSize: Int

    init {
        val a = wiring.filter { it.value.size == 2 }.keys.first()
        val distanceToOtherCorners = distancesFrom(a)
            .filterKeys { it != a && wiring.getValue(it).size == 2 }
            .entries.sortedBy { it.value }
        check(distanceToOtherCorners.size == 3) { "Did not find four corners." }
        val (b, distB) = distanceToOtherCorners[0]
        val (d, distD) = distanceToOtherCorners[1]
        val (c, distC) = distanceToOtherCorners[2]
        check(distB == distD && distC == distB * 2) { "The grid is not square." }
        gridSize = distB
        corners = listOf(a, b, c, d)
    }
}       
```

Then to find the center it's as easy as:

```kotlin
corners
    .map { distancesFrom(it) }
    .let { distances ->
        wiring.keys.first { node ->
            distances.map { it.getValue(node) }.toSet().size == 1
        }
    }
```

Part two though, is hard.
We are given the coordinates of three points, and asked to find a fourth.
We need to somehow figure out what configuration the corners are in based on these coordinates, and where the corner
origin is.

There are actually eight possible configurations: four rotations, and four reflections.
Few enough we can hard-code now that we identified the corners in the correct square order:

```kotlin
fun orientations(): Set<List<Int>> = buildSet {
    val (a, b, c, d) = corners
    add(listOf(a, b, c, d))
    add(listOf(d, a, b, c))
    add(listOf(c, d, a, b))
    add(listOf(b, c, d, a))
    add(listOf(b, a, d, c))
    add(listOf(c, b, a, d))
    add(listOf(d, c, b, a))
    add(listOf(a, d, c, b))
}
```

What can we do about figuring out which is right?
We have no coordinate system, outside the given points;
all we have is a way to calculate distances.

Because the lattice is a grid with no diagonal wiring, the distance from the corners is actually also a
[Manhattan Distance](https://en.wikipedia.org/wiki/Taxicab_geometry).
We already have the function that computes distances from a point, let's use it again, but instead of corners, let's
start from the IDs we know.

Try to visualize this.
Take a point inside a square, and compute the distance to the top two corners _(let's call them `A`, and `B`.)_
The Manhattan distance will go up towards the edge, then left towards `A` or right towards `B`.
The left and right portions sum up to the grid size _(which we calculated when retrieving the corners)_.
The distance from the point to the edge is double counted, since we go there twice.
From this, we can derive that distance to the top edge as:
 
`top(x) = (d(x, A) + d(x, B) - d(A, B)) / 2`.

Identically, considering the distance from corner `A` to the one below it, `D`, will give us the distance from that
point towards the left edge.
Meaning we have discovered an offset!
We know where bulb `1` is, have the offset to top and left edges, we can calculate where point `A` falls.
If we chose the right corner orientation, then _all_ three lights _must_ place point `A` at the same coordinates.
If they differ, then we discard and try the next orientation until we find it.

Finally, now that we know where `A` definitely is, we use the same formula of top and left offsets to find out where
our target `2026` bulb is, since we know the distance, but not the coordinates, we calculate the offsets and add them
to `A`.

```kotlin
for ((a, b, _, d) in orientations()) {
    val dist1 = distancesFrom(1)
    val dist2 = distancesFrom(2)
    val dist3 = distancesFrom(3)
    val distT = distancesFrom(target)

    val origin = Point(
        x = id1.x - (dist1.getValue(a) + dist1.getValue(d) - gridSize) / 2,
        y = id1.y + (dist1.getValue(a) + dist1.getValue(b) - gridSize) / 2,
    )
    val origin2 = Point(
        x = id2.x - (dist2.getValue(a) + dist2.getValue(d) - gridSize) / 2,
        y = id2.y + (dist2.getValue(a) + dist2.getValue(b) - gridSize) / 2,
    )
    val origin3 = Point(
        x = id3.x - (dist3.getValue(a) + dist3.getValue(d) - gridSize) / 2,
        y = id3.y + (dist3.getValue(a) + dist3.getValue(b) - gridSize) / 2,
    )

    if (origin != origin2 || origin != origin3) continue

    return Point(
        x = origin.x + (distT.getValue(a) + distT.getValue(d) - gridSize) / 2,
        y = origin.y - (distT.getValue(a) + distT.getValue(b) - gridSize) / 2,
    )
}
```

And that's our answer!
This is a problem that is really hard unless you figure out a trick, but once you do, it's very satisfying.

## Day 7: Lava Flows

_[\[source\]](https://github.com/Jadarma/advent-of-code-kotlin-solutions/blob/main/solutions/aockt/y2026/Y2026D07.kt)_

Spacial deduction is not over!
We have a geometry problem yet again.
This time, instead of grids, our points are arbitrary;
we get their positions as formulas instead.
As the story goes let us parse them first, nothing fancy:

```kotlin
interface Instruction {
    val name: String

    data class KnownPosition(override val name: String, val position: Point) : Instruction
    data class AtOffset(override val name: String, val from: String, val offset: Point) : Instruction
    data class Between(override val name: String, val first: String, val second: String) : Instruction
}

fun parseInput(input: String): List<Instruction> = parse {
    val knownRegex = Regex("""^(\w+) is at (\d+),(\d+)$""")
    val atOffsetRegex = Regex("""^(\w+) is ([+-]\d+),([+-]\d+) from (\w+)$""")
    val betweenRegex = Regex("""^(\w+) is between (\w+) and (\w+)$""")

    input
        .lineSequence()
        .map { line ->
            when {
                "at" in line -> {
                    val (name, x, y) = knownRegex.matchEntire(line)!!.destructured
                    KnownPosition(name, Point(x.toLong(), y.toLong()))
                }

                "from" in line -> {
                    val (name, x, y, ref) = atOffsetRegex.matchEntire(line)!!.destructured
                    AtOffset(name, ref, Point(x.toLong(), y.toLong()))
                }

                "between" in line -> {
                    val (name, first, second) = betweenRegex.matchEntire(line)!!.destructured
                    Between(name, first, second)
                }

                else -> error("Invalid instruction: $line")
            }
        }
        .toList()
}
```

For part one, we need to find the `SHOVEL` node.
We have the formula for it, and its terms have other formulas, and so on.
It makes a lot of sense to use recursion again, and write our own `eval` function for this.
Whenever we have the location of a point, we can replace its formula with a constant `KnownPosition`.
With this memoization in place, we can reuse a _variable_ without recomputing it.

```kotlin
fun partOne(input: String): String {
    val instructions = parseInput(input)
    val memo = instructions.associateBy { it.name }.toMutableMap()

    fun update(name: String, location: Point): Point {
        memo[name] = KnownPosition(name, location)
        return location
    }

    fun eval(name: String): Point = when (val expr = memo.getValue(name)) {
        is KnownPosition -> expr.position
        is Between -> {
            val (ax, ay) = eval(expr.first)
            val (bx, by) = eval(expr.second)
            update(name, Point((ax + bx) / 2, (ay + by) / 2))
        }
        is AtOffset -> {
            val (dx, dy) = expr.offset
            val (x, y) = eval(expr.from)
            update(name, Point(x + dx, y + dy))
        }
    }

    return eval("SHOVEL").let { "${it.x},${it.y}" }
}
```

Working with the formulas is very nice thanks to Kotlin smart casting our exhaustive `when` call.

For part2, we need to do the same thing, but to find `X`.
Surely it cannot be that easy?
And indeed, it was not.
The function chain of `X` is more complicated, containing variable terms that are not defined by their own formula.
Instead, they can be deduced from appearing in multiple formulas, which define some constraints.

I looked at this from all directions, all I see is a system of linear equations.
I don't know how to solve those.
You _could_ implement your own [Gaussian elimination](https://en.wikipedia.org/wiki/Gaussian_elimination) lib, but...
I didn't want to.

With great shame, I turned to [Z3](https://en.wikipedia.org/wiki/Z3_Theorem_Prover).
Perhaps I shall revisit it, but at least it has a Java API that I can use from Kotlin effortlessly.
If you are interested, here is the code:

```kotlin
fun partTwo(input: String): String {
    val instructions = parseInput(input)
    return Context().use { ctx ->
        val solver = ctx.mkSolver()
        val vars = mutableMapOf<String, Pair<RealExpr, RealExpr>>()
        val two = ctx.mkReal(2)

        fun point(name: String) = vars.getOrPut(name) {
            ctx.mkRealConst("${name}_x") to ctx.mkRealConst("${name}_y")
        }

        for (instruction in instructions) {
            when (instruction) {
                is KnownPosition -> {
                    val (x, y) = point(instruction.name)
                    solver.add(ctx.mkEq(x, ctx.mkReal(instruction.position.x)))
                    solver.add(ctx.mkEq(y, ctx.mkReal(instruction.position.y)))
                }
                is AtOffset -> {
                    val (ax, ay) = point(instruction.name)
                    val (bx, by) = point(instruction.from)
                    solver.add(
                        ctx.mkEq(ax, ctx.mkAdd(bx, ctx.mkReal(instruction.offset.x)))
                    )
                    solver.add(
                        ctx.mkEq(ay, ctx.mkAdd(by, ctx.mkReal(instruction.offset.y)))
                    )
                }
                is Between -> {
                    val (cx, cy) = point(instruction.name)
                    val (ax, ay) = point(instruction.first)
                    val (bx, by) = point(instruction.second)
                    solver.add(ctx.mkEq(ctx.mkMul(cx, two), ctx.mkAdd(ax, bx)))
                    solver.add(ctx.mkEq(ctx.mkMul(cy, two), ctx.mkAdd(ay, by)))
                }
            }
        }

        val z3Error = "Not even Z3 can save you now!"
        check(solver.check() == Status.SATISFIABLE) { z3Error }
        fun Expr<*>.toLong(): Long {
            assume(this is RatNum) { z3Error }
            return numerator.int64 / denominator.int64
        }

        val model = solver.model
        val (px, py) = point("X")
        Point(
            x = model.eval(px, true).toLong(),
            y = model.eval(py, true).toLong(),
        )
    }.let { "${it.x},${it.y}" }
}
```

I hope there is some trick I missed, as I really dislike involving third party dependencies.
Time will tell.

## Day 8: Word Pass

_[\[source\]](https://github.com/Jadarma/advent-of-code-kotlin-solutions/blob/main/solutions/aockt/y2026/Y2026D08.kt)_

Never mind all that, today we have a _fantastic_ puzzle, perhaps my favorite this year.
Both parts have a shared solution, as the only difference is an offset.

What we need to do is build a [key derivation function](https://en.wikipedia.org/wiki/Key_derivation_function).
We are given a seed and some parameters, and we need to find out the password that produces.
The seed is extended with reflections of its segments, we just need to extend it enough and then read a substring from
an offset.

Only problem is, that offset will be **HUGE** for part two, a number big enough that you'd need a datacenter PC to
contain, so brute force is out of the question.
This becomes a reverse engineering puzzle.
We must find a way to calculate the n^th^ _"digit"_ without generating the string, by exploiting some properties of the
generating formula.

We notice that the seed is extended by `1`, then `2`, then `3`, which means that the suffix added grows according to
[triangular numbers](https://en.wikipedia.org/wiki/Triangular_number), which have formulas!

Let's work with the index inside the extension, ignoring the seed, by subtracting its length.
We can calculate the triangular root of that number, to figure out what extension step generated that index.
From the root we can apply the normal triangular number formula to calculate the total length of the extension.
We can subtract our local index from it, to see how far it is from the end.
The string is extending by reversing some characters from the beginning, if you look closely at the working example in
the puzzle, that position is `2 * step + fromEnd` _(this time in global index!)_.

We have found out where the character at position `n` was copied from, which is a smaller number.
We repeat the process, going backwards until we find the _original_ copy, an index that falls within the bounds of our
seed.

In code, it looks like this:

```kotlin
fun wordPass(seed: String, start: Long, length: Int): String =
    buildString(capacity = length) {
        tailrec fun charAt(index: Long): Char {
            check(index >= 0) { "Oops! Underflow detected!" }
            if (index < seed.length) return seed[index.toInt()]
            val extIndex = index - seed.length
            val step = (sqrt(8 * extIndex + 1.0).toLong() - 1) / 2
            val fromEnd = step * (step + 1) / 2 - extIndex
            return charAt(2 * step + fromEnd)
        }
    
        repeat(length) { index -> append(charAt(start + index)) }
    }
```

This code is so neat and beautiful, and lets me show a feature I rarely get to use in Kotlin:
[tail recursion](https://kotlinlang.org/docs/functions.html#tail-recursive-functions).
A tail recursive function is any recursive function that calls itself and returns as the last expression.
This special case may be desugared into a `while` loop instead of actually using recursion, which means you don't pay
the cost of the recursive function stack.
It also means you will replace a `StackOverflowException` with an infinite loop so be careful.

This is also the fastest puzzle runtime this year, measured in _microseconds_!

## Day 9: Peaceful Parlor

_[\[source\]](https://github.com/Jadarma/advent-of-code-kotlin-solutions/blob/main/solutions/aockt/y2026/Y2026D09.kt)_

As always, the ice cream machine broke.
It's up to us to fix it!

I found this problem is more complex to implement than it is to understand its solution.
The model for it is easy: an enum of traces, configured with their base print time and possible connections.
An obstruction cannot connect to anything, a damaged trace can connect with anything, depending on which other trace it
is replaced with.
For me, it looks like this _(I'll leave the grid parsing to your imagination)_.

```kotlin
enum class Trace(val connections: Set<Direction>, val basePrintTime: Int) {
    Obstruction(emptySet(), 0),
    Damaged(Direction.all.toSet(), 0),
    Vertical(setOf(Down, Up), 2),
    Horizontal(setOf(Left, Right), 3),
    CornerDR(setOf(Down, Right), 5),
    CornerDL(setOf(Down, Left), 7),
    CornerUR(setOf(Up, Right), 11),
    CornerUL(setOf(Up, Left), 13),
}
```

Part one requires us to make all the forced moves: those that are trivial and self-evident, like putting corners on the
PCB corners, or putting the correct trace on damaged cells that have two incoming inputs.
It's a bit of work to code the scaffolding, but it's nothing special.

Printing time can be calculated as such
_(didn't forget the base `1`, it cancels out with the `height - 1`, since indexing is zero-based)_:

```kotlin
fun printCost(): Long = traces.points().sumOf { (loc, value) ->
    value.basePrintTime * (traces.height - loc.y + loc.x * 1000L)
}
```

The real fun is in part two, where we need to fix the _entire_ board.
We are given one more constraint: all the traces need to form a single loop.
If you are familiar with graphs, this is called a [Hamiltonian cycle](https://en.wikipedia.org/wiki/Hamiltonian_path),
and finding one is famously an _NP-complete_ problem: the hardest problems to solve that can be quickly verified.
Given that our input is made out of about twenty thousand nodes.
Even with the forced deductions, there are some two thousand left, so backtracking is simply not feasible.

Fortunately, it can be done deterministically.
In order to create one single loop, we must ensure that we never close a loop early.
The problem is our traces are severed, so we only have shorter runs available.
Let's treat this as a [graph coloring](https://en.wikipedia.org/wiki/Graph_coloring) problem.
We assign each contiguous region a different ID, with this bodgy code:

```kotlin
val groups = mutableMapOf<Point, Int>()
var group = 0
val seen = mutableSetOf<Point>()

for ((position, _) in traces.points().filter { it.value.connections.size == 2 }) {
    if (position in seen) continue
    val queue = ArrayDeque<Point>().apply { add(position) }
    while (queue.isNotEmpty()) {
        val cell = queue.removeFirst()
        val trace = traces.getOrNull(cell)
        check(trace != null && trace.connections.size == 2)
        seen.add(cell)
        groups[cell] = group
        traces[cell]
            .connections
            .map(cell::move)
            .filter { it in traces && it !in seen }
            .filter { traces[it].connections.size == 2 }
            .forEach(queue::add)
    }
    group++
}

require(groups.isNotEmpty()) { "No undamaged traces given, this PCB is trash!" }
```

As we fill in damaged traces, we might end up connecting two disjoint groups.
In that case, they become a single group, by convention I keep the smaller of the IDs.
That update function looks like this:

```kotlin
fun update(point: Point, trace: Trace) {
    check(trace.connections.size == 2) { "Don't damage the PCB further!" }
    traces[point] = trace

    val first = point
        .move(trace.connections.first())
        .takeIf { it in traces && traces[it].connections.size == 2 }
        ?.let(groups::get)
    val second = point
        .move(trace.connections.last())
        .takeIf { it in traces && traces[it].connections.size == 2 }
        ?.let(groups::get)

    when {
        first == null && second != null -> groups[point] = second
        first != null && second == null -> groups[point] = first
        first != null && second != null -> {
            val group = minOf(first, second)
            for (cell in groups.filterValues { it == first || it == second }.keys) {
                groups[cell] = group
            }
            groups[point] = group
        }

        else -> groups[point] = groups.maxOf { it.value } + 1
    }
}
```

Since we are interested in neighboring connections, let's also get that util out of the way first.
This function returns the adjacent possible connections, either all possible spaces, or only the forced ones due to
already existing connections:

```kotlin
fun neighbourConnections(point: Point, forced: Boolean): Set<Direction> =
    Direction.all
        .filter { direction ->
            traces.getOrNull(point.move(direction)).let { neighbor ->
                neighbor != null &&
                (!forced || neighbor.connections.size == 2) &&
                direction.opposite in neighbor.connections
            }
        }
        .toSet()
```

Instead of making `forced` a parameter, I'm sure there's a better way to return them contextually, but hey!
It was part of my initial explorative algorithm, and it worked, and so I left it like this, it's good enough.

Now we have all the pieces in place... well, except the pieces we actually need to place ourselves.
So let's get back to solving the problem.
Turns out, we can do it deterministically, looping over the damaged traces, and repairing them one by one.
For part one, we ignore the third rule, and stop when no more traces can be repaired.

The rules are as follows:

1. If there are only two possible connections left, we know the trace.
2. If two neighboring undamaged traces connect into this cell, we know the trace.
3. If the cell has _one_ forced connection from an undamaged neighbor, consider the options, and reject those that
   would force the loop to reconnect to itself.

Let us visualize the last rule on the corner of the small example.
On the left, we have the actual PCB, on the right we have the group coloring:

```text
F..J    0..1
L..7    0..2
F...    3...
L-J#    333#
```

If we consider the candidate just right of F _(3^rd^ row)_, it can only go up or right.
If it goes to the right, then that cell _(just above J)_ would have a connection from the left and from below, so it
could be traced by force, like in part one.
Doing so would connect something in group `3` with something else in group `3`, which is a loop, which is invalid.
Therefore, the cell _must_ go up.
And so, the cell above it will have a downward connection to 3, and a leftward connection to 0, it's valid,
we can keep going.

Using this extra rule deterministically rules out everything, so there's no guessing or recursive backtracking;
just checking the neighbor's neighbors is enough.
I'm not sure if this is true for all such cases, or the inputs were specially crafted in this way, though.

```kotlin
fun deduce(singleLoop: Boolean) {
    fun forcedDirections(point: Point): Set<Direction>? {
        val available = neighbourConnections(point, false)
        if (available.size == 2) return available

        val forced = neighbourConnections(point, true)
        if (forced.size == 2) return forced

        if (!singleLoop || forced.size != 1) return null

        val input = forced.single()
        val candidates = available - input
        val possible = candidates.filter { direction ->
            val next = point.move(direction)
            val forcedOfNext = neighbourConnections(next, true)
            if (forcedOfNext.isEmpty()) return@filter true
            if (forcedOfNext.size == 2) return@filter false

            val previousGroup = groups[point.move(input)]
            val nextGroup = groups[next.move(forcedOfNext.single())]
            previousGroup != nextGroup
        }

        return if (possible.size == 1) setOf(possible.single(), input)
        else null
    }

    val deductions = Trace.entries
        .filter { it.connections.size == 2 }
        .associateBy { it.connections }

    var modified: Boolean
    do {
        modified = false
        traces.points()
            .filter { it.value == Damaged }
            .map { it.position }
            .forEach { cell ->
                forcedDirections(cell)?.let { forced ->
                    update(cell, deductions.getValue(forced))
                    modified = true
                }
            }
    } while (modified)
}
```

## Day 10: Icy Expanse

_[\[source\]](https://github.com/Jadarma/advent-of-code-kotlin-solutions/blob/main/solutions/aockt/y2026/Y2026D10.kt)_

I was wondering when actual pathfinding will come into play!
All things considered, it's one of the easier days!

Today I count my blessings, because the puzzle mentions that the robots and shelters are all isolated.
Indeed, if you look at the input there are full vertical walls dividing them.
Which is amazing, since that means there are no collisions to try to ignore.

Part one can be solved with any algorithm you'd like, but in the spirit of reusing concepts we've used already, we can
once again calculate the distances starting from the shelters.
The regions are isolated, and therefore all cell values will correctly relate to their own respective shelters.

```kotlin
enum class Cell { Crystal, Path, Robot, Shelter }

fun distances(maze: Grid<Cell>): Map<Point, Int> = buildMap {
    val shelters = maze.points()
        .filter { it.value == Shelter }
        .map { it.position }

    for (shelter in shelters) {
        val seen = mutableSetOf<Point>()
        val queue = ArrayDeque<Pair<Point, Int>>()
        queue.add(shelter to 0)
        while (queue.isNotEmpty()) {
            val (node, depth) = queue.removeFirst()
            if (!seen.add(node)) continue
            this[node] = depth
            Direction.all
                .map(node::move)
                .filter { it in maze && maze[it] != Crystal }
                .map { it to depth + 1 }
                .forEach(queue::addLast)
        }
    }
}

fun partOne(input: String): Long = parseInput(input).map { maze ->
        val distances = distances(maze)
        maze
            .points()
            .filter { it.value == Robot }
            .map { it.position }
            .sumOf { robot -> distances.getValue(robot).toLong() }
    }.reduce(Long::times)
```

Doing it like this, searching from the shelters is technically slower than searching from robot to shelter using
[Dijkstra's algorithm](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm), but I do it on purpose, since we will
need those distances for part two.

The requirement of part two **screamed** at me as soon as I saw the inputs.
Now, instead of each robot finding its optimal solution, we need to find a sequence of instructions that can be
broadcasted to all robots such that they all end up on a shelter tile _simultaneously_.

Our search state now has to handle the position of all robots.
The problem is, we cannot just blindly try moving.
If we were to try random positions, we could end up shuffling the robots back and forth.
Brute forcing it this way will work for the examples, but the actual input is too large.

To make it work, we add an asterisk -- turning Dijkstra into [A*](https://en.wikipedia.org/wiki/A*_search_algorithm).
If we can find a heuristic to nudge the robots in the right direction, we might prune the search state enough to get to
the solution quickly.

This is where the precomputed distances from the shelters come into play.
Whenever a direction command is broadcasted, all robots move.
We want them to get closer, but not all of them can at the same time.
Some of the time, some robots will walk against walls and corners, waiting for the others.
The only thing we do not want them to do is get further from the goal.

An `A*` heuristic is just a number that gets added to the travel cost
_(which since we only care for number of inputs, is always just `1`)_.
It is supposed to represent a lower bound: an estimate of reaching the destination from the current state.
It's important to not over-estimate, as that might lead to a non-optimal solution.
Fortunately, we have the perfect estimate: the robots' distance to the shelter.
We take the cost of the furthest robot to reach its shelter as in part one.
It never overestimates because for that robot, it's already the best case scenario; it cannot go lower than that.
In the worst case scenario, it's at least that, because we would have to spend some extra moves navigating the others.

Based on this heuristic, moves that would negate already made progress, or turn robots away are deprioritized, and we
end up finding the solution before even exploring them.

```kotlin
fun partTwo(input: String): Long = parseInput(input).map { maze ->
    val distances = distances(maze)
    search(
        goalFunction = { state -> state.all { maze[it] == Shelter } },
        heuristic = { state -> state.maxOf { distances.getValue(it) } },
        start = maze.points()
            .filter { it.value == Robot }
            .map { it.position }.toList(),
        neighbours = { state: List<Point> ->
            Direction.all.map { direction ->
                state.map { robot: Point ->
                    robot
                        .move(direction)
                        .takeIf { it in maze && maze[it] != Crystal }
                        ?: robot
                } to 1
            }
        },
    )?.cost?.toLong() ?: error("Cant find it.")
}.reduce(Long::times)
```

The `search` function is my own, a reused util again.
I encourage you to implement one on your own _(but if you're
[curious](https://github.com/Jadarma/advent-of-code-kotlin-solutions/blob/main/solutions/aockt/util/Pathfinding.kt)
...)_

So yeah, today is just a manner of parsing the grid and proving you can apply a _"standard"_ search algorithm on it.

## Day 11: Sprawling Warehouse

_[\[source\]](https://github.com/Jadarma/advent-of-code-kotlin-solutions/blob/main/solutions/aockt/y2026/Y2026D11.kt)_

This day was interesting, and very fun, let's tackle the problem in our usual progression.
For parsing the input, I finally made use of proper regexes.
It's very easy to do, especially with Kotlin's named group support.
I used the names of `add` and `sub` to determine the operation, and checked which named group the immediate value comes
from to set the addition flag or not.
For the condition, a tristate boolean will let us know if we need to check against the comparator, and if so, in which
direction.

```kotlin
data class Instruction(
    val add: Boolean,
    val delta: Long,
    val condition: Boolean?,
    val conditionValue: Long,
)

fun parseInput(input: String): List<Instruction> = parse {
    val instructionRegex =
        Regex("""^acc = (?:acc \+ (?<add>-?\d+)|(?<sub>-?\d+) - acc)(?: if acc (?<cmp>[<>]) (?<imd>-?\d+))?$""")
    input
        .lineSequence()
        .map { instructionRegex.matchEntire(it)!!.groups }
        .map { groups ->
            val add = groups["add"]?.value?.toLong()
            val sub = groups["sub"]?.value?.toLong()
            val cmp = groups["cmp"]?.value?.let { it == ">" }
            val imd = groups["imd"]?.value?.toLong()
            Instruction(
                add = add != null,
                delta = add ?: sub ?: error("Invalid instruction."),
                condition = cmp,
                conditionValue = imd ?: 0L,
            )
        }
        .toList()
}
```

Now we just need to write the evaluation function, which is not complicated at all.
First we check if we need to evaluate a condition, then if it passes, we add or subtract the delta.

```kotlin
data class Instruction(/*...*/) {
    fun eval(acc: Long): Long {
        when (condition) {
            null -> Unit
            false -> if (acc >= conditionValue) return acc
            true -> if (acc <= conditionValue) return acc
        }
        return if (add) acc + delta else delta - acc
    }
}
```

With this implemented, part one already falls in our hands!
It's just a matter of folding over the input.

```kotlin
fun partOne(input: String): Long =
    parseInput(input).fold(2026L) { acc, instruction ->
        instruction.eval(acc)
    }
```

For part two, we need to do the same, in reverse!
It asks us to find all input values that would output `2026`.
Of course, brute force is out of the question, because the register is an unbounded 64-bit integer.
We must instead find a way to work backwards to the input starting from the answer.

Reversing an unconditional instruction is easy enough, but to handle the conditional, we need to introduce the concept
of ranges.
We notice that the only operations are addition and subtraction, so contiguous inputs would form contiguous outputs.
The conditionals have a chance to "break" them apart, since some inputs would get shifted, while others not, and just
pass through the instruction as a NOOP.
We would get the answer much quicker if we start from the final range of `[2026..2026]`, and work our way up, to see
which ranges of inputs would lead here, after being split by the conditionals.

Let's work out the rules of the _"back propagation"_.
If there were no condition, the range would just shift by the instruction delta.
We call this `prev`.
If there is a condition, the instruction breaks the number line in half, depending on the comparator used.
For example, `if acc < 1000` would apply the instruction on all values from `[MIN_VALUE..1000]`, and would do nothing
for values from `[1001..MAX_VALUE]`.
We call these `applyRange` and `noopRange` respectively.
In order to fall under the target range, we have two choices:
either our inputs are from `prev` that also intersect `applyRange`, or are from the target range that intersect the
`noopRange`.

```kotlin
infix fun LongRange.intersectWith(other: LongRange): LongRange =
    maxOf(this.first, other.first)..minOf(this.last, other.last)

data class Instruction(/*...*/) {
    // ...
    fun backPropagation(range: LongRange): List<LongRange> {
        val prev =
            if (add) (range.first - delta)..(range.last - delta)
            else (delta - range.last)..(delta - range.first)

        if(condition == null) return listOf(prev)

        val noopRange =
            if(condition) Long.MIN_VALUE..conditionValue
            else conditionValue..Long.MAX_VALUE
        val applyRange =
            if(condition) conditionValue.inc()..Long.MAX_VALUE
            else Long.MIN_VALUE..conditionValue.dec()

        return listOf(
            prev intersectWith applyRange,
            range intersectWith noopRange,
        )
    }
}
```

Quick shoutout to Kotlin's [infix](https://kotlinlang.org/docs/functions.html#infix-notation) modifier, which let us
basically define custom operators and remove some `.` and `()` noise.

Sadly, we're not done yet, since those ranges might overlap as we expand further, so we need a util to remove them,
otherwise our final tally will double-count the intersections.
This is relatively easy to do by first sorting them from left to right first, then iterating through them.
Because they are sorted, the next range will always intersect the last one we kept, if at all.
Upon overlap, we merge them together in a bigger last range, otherwise we add it as the new head.

We can do one more optimization: ranges such as `[1..2]` and `[3..5]` do not overlap, but are contiguous.
In such cases it's better to treat them as overlapping, and merge them in `[1..5]` instead.
Even without it, the example passes, but the `-1` in the next snippet is the difference between being able to compute
your actual input or not.

```kotlin
fun Iterable<LongRange>.removeOverlaps(): List<LongRange> = buildList {
    val ranges = this@removeOverlaps
        .filterNot(LongRange::isEmpty)
        .sortedBy(LongRange::first)
    add(ranges.firstOrNull() ?: return@buildList)

    for (range in ranges) {
        val last = last()
        if (last.last >= range.first - 1) {
            this[lastIndex] = last.first..maxOf(last.last, range.last)
        } else {
            addLast(range)
        }
    }
}
```

We have all the pieces in place, let's assemble them and get our answer:

```kotlin
fun partTwo(input: String): Long =
    parseInput(input)
        .asReversed()
        .fold(listOf(2026L..2026L)) { acc, instruction ->
            acc
                .flatMap(instruction::backPropagation)
                .removeOverlaps()
        }
        .sumOf { it.last - it.first + 1 }
```

Mine was in the hundreds of trillions, all of them computed in about _100 milliseconds_.
So satisfying!

## Day 12: Unfathomable Workshop

_[\[source\]](https://github.com/Jadarma/advent-of-code-kotlin-solutions/blob/main/solutions/aockt/y2026/Y2026D12.kt)_

Quite a head-scratcher!
Another pathfinding problem that adds recursion in the mix.

Analyzing the input, we see that the only entrances and exits of the mundane layouts always go through the middle.
This is one assumption that we will make for all recursive steps.
I am unsure if it follows as necessity, or the input is carefully crafted to hold the rule, but relying on it greatly
simplifies our solution.

I make this assumption as such:

```kotlin
val Grid<*>.entrances: Map<Direction, Point>
    get() {
        require(width == height) { "Expected square grid." }
        require(width % 2 == 1) { "Expected odd-sized grid." }
        return mapOf(
            Up to Point(x = width / 2L, y = height - 1L),
            Right to Point(x = width - 1L, y = height / 2L),
            Down to Point(x = width / 2L, y = 0L),
            Left to Point(x = 0L, y = height / 2L),
        )
    }
```

The mundane layout cannot be used to actually generate a larger gird, since our computers would explode.
So let's precompute the possible choices.
Luckily, we can use the same concept of direction sets from day 9, and again BFS through it
_(It's like the third time this year I had to do BFS, I should write a generic util for it later...)_.
I also add a `+1` at the end to account for stepping into the next room, instead of stopping at the edge.

```kotlin
fun mundaneOf(layout: Grid<Char>): Map<Set<Direction>, Long> {

    fun distances(from: Point): Map<Point, Long> = buildMap {
        val seen = mutableSetOf<Point>()
        val queue = ArrayDeque<Pair<Point, Long>>()
        queue.add(from to 0L)
        while (queue.isNotEmpty()) {
            val (node, depth) = queue.removeFirst()
            if (!seen.add(node)) continue
            this[node] = depth
            Direction.all
                .map(node::move)
                .filter { it in layout && layout[it] == '.' }
                .map { it to depth + 1 }
                .forEach(queue::addLast)
        }
    }

    return buildMap {
        val entrances = layout.entrances
        for (enter in entrances.keys) {
            val cost = distances(entrances.getValue(enter))
            for (exit in entrances.keys) {
                if (enter == exit) continue
                val distance = cost[entrances.getValue(exit)] ?: continue
                this[setOf(enter, exit)] = distance + 1
            }
        }
    }
}
```

With this here, time to parse the input and check our progress.
I debug printed it and manually double-checked that the costs for navigating the four example cells worked properly.

```kotlin
data class Room(
    val name: Char,
    val layout: Grid<Char>,
    val cost: Map<Set<Direction>, Long>,
)

fun parseInput(input: String): List<Room> = parse {
    val labelRegex = Regex("""^Room "([a-zA-Z0-9])":$""")
    input
        .splitToSequence("\n\n\n")
        .map { it.split("\n\n") }
        .map { (label, recursive, mundane) ->
            Room(
                name = labelRegex.matchEntire(label)!!.groupValues[1].single(),
                layout = Grid(recursive),
                cost = Grid(mundane).let(::mundaneOf),
            )
        }
        .toList()
}
```

But now how to solve this recursively?
The workshop is fractal in nature, and the room layout never changes.
Once we compute the distance costs for a cell, according to the layout of the layer below it, we can cache that result
and reuse it for all other occurrences in the current level.
For the first iteration, those will be the mundane paths, which is why we pre-computed them when parsing the input, to
bring them in the shape we  need them to.

For recursive cells, it's not simply a matter of trying directions from a given cell;
we need to keep track of exactly where we enter from, and where we exit to.
The mundane layouts are not all interconnected, some are partitioned, others outright dead ends, so directionality is
important.

Even so, since the size of the layout does not change, it means the room is still small enough to execute BFS on it.
We just need to make some adjustments to encode directionality in the search state, and ignore neighboring cells we
cannot reach through our precomputed cost maps.

```kotlin
fun solve(
    layout: Grid<Char>,
    cost: Map<Char, Map<Set<Direction>, Long>>,
): Map<Set<Direction>, Long> {

    val entrances = layout.entrances
    val exits = entrances.values.toSet()

    fun distances(enter: Direction): Map<Direction, Long> = buildMap {
        val seen = mutableSetOf<Point>()
        val queue = ArrayDeque<Triple<Direction, Point, Long>>()
        queue.add(Triple(enter, entrances.getValue(enter), 0L))

        while (queue.isNotEmpty()) {
            val (enterFrom, node, costSoFar) = queue.removeFirst()
            if (!seen.add(node)) continue

            val currentRoom = layout[node]
            val currentCost = cost
                .getValue(currentRoom)
                .filterKeys { enterFrom in it }

            if (costSoFar != 0L && node in exits) {
                val exitTo = entrances.entries.first { it.value == node }.key
                val exitCost = currentCost[setOf(enterFrom, exitTo)]
                if (exitCost != null) {
                    val currentExit = costSoFar + exitCost
                    val currentBest = this[exitTo] ?: Long.MAX_VALUE
                    this[exitTo] = minOf(currentExit, currentBest)
                }
            }

            Direction.all
                .asSequence()
                .filter { node.move(it) in layout }
                .mapNotNull { exitTo ->
                    setOf(enterFrom, exitTo)
                        .takeIf { it in currentCost }
                        ?.let { path ->
                            Triple(
                                exitTo.opposite,
                                node.move(exitTo),
                                costSoFar + currentCost.getValue(path),
                            )
                    }
                }
                .forEach(queue::addLast)
        }
    }

    return buildMap {
        for (start in entrances.keys) {
            val cost = distances(start)
            for (end in entrances.keys) {
                if (start == end) continue
                val distance = cost[end] ?: continue
                this[setOf(start, end)] = distance
            }
        }
    }
}
```

That's quite a mouthful of generics, but it gets the job done!
Now we just need to iterate over them to make out eight recursion levels.
We iterate through all the rooms, compute their costs, and them use the new set of costs for the next iteration.

The off-by-one error scared me, but I remembered we don't need to exit out of the workshop, just reach the edge, so we
should undo the last `+1`, which yields our final answer!

```kotlin
fun partOne(input: String): Any {
    val schematics = parseInput(input)
    val rooms = schematics.map { it.name }.toSet()
    val layout = schematics.associate { it.name to it.layout }
    var costs = schematics.associate { it.name to it.cost }

    repeat(8) {
        costs = rooms.associateWith { solve(layout.getValue(it), costs) }
    }

    return solve(layout.getValue('T'), costs)
        .getValue(setOf(Left, Right))
        .dec()
}
```

There is no part two for the last day, instead we need to collect all the other stars to get it, which we have!

## Conclusion

We are all done, let us admire the art together!

{{< figure src="calendar.webp" alt="The calendar ASCII art for the 2026 Advent of Code event, depicting a train." >}}

Big thanks to [Eric](https://was.tl/) for another successful event!

I really enjoyed this year's set of puzzles, and I noticed that the examples were way higher quality.
If my solution passed on the examples, it passed on my input.
This year there were no edge cases or guesses when submitting answers, every star was retrieved on the _first try_!

Have a wonderful end of the year, and may the next one be better!
🥂
