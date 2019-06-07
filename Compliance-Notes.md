Diagonal movement IS supported
Cost is 6 (vs 4)
Unimpeded unless there is something in the destination cell
AI is one-at-a-time, so pathfinding could be up to say 0.5s each

Go for 1 bit = side; 3 bits = direction - where the source direction is excluded and `000`
means empty (side=0) or blockage (side=1). Computation of this should only be
needed once two paths connect, and of course when stepping. This does mean ~50x4
reads to connect, but that should be fine.

The end path can just be stored in 25 bytes, or whatever is suitable. If a
shorter path component is needed, we can save a few writes, but it's not likely
to be very beneficial.

Currently running based on cost to date + move cost; this works well EXCEPT
where the other side has just moved, for which the move cost is actually one
greater. e.g.

```
S - - - F
S s - - F (cost = 4)
S s - f F (cost = 8)
S s s f F (cost = 12)
S s s f F (connected, cost = 16)
```

Versus

```
S - - F
S s - F (cost = 4)
S s f F (cost = 8)
S s f F (connected, cost = 12)
```

```
04 | 00 | 04 | xx
---+----+----+---
06 | xx | xx | 10
---+----+----+---
   | 06 | 04 | 06
---+----+----+---
08 | 04 | 00 | xx
```

Here, t=4 runs connect at +6 (t=10) despite there being an existing connection
at t=6. The same could have been true of t=4 connecting at +4. At this point it
never would have detected the 6-6 connection, so the write needs to be deferred
or marked. In principle, we defer. In practice, we mark. It should be fine to
leave the position assigned to one or the other (or, frankly, both) and let it
get picked up at the t=10 (+6) cycle.

A mess, in short.

Offending length was 20, best length 18.

```
- 0 - x
6 x x -
- 6 - -
- - 6 x
```

This is test 12.

## Test 1 failure

```
- - -
0 - 0
x x x
```

Really one of the simplest cases here, coming out as:

```
4 4 -      - - -
0 - 6  vs  0 4 4
x x x      x x x
```

Previously it jumped too early but made the correct connection (all in round 1).
Now it produces the following at end of round 1:

```
L4 | R6 | R4
---+----+---
L0 | R4 | R0
---+----+---
XX | XX | XX
```

This leaves L and R capable of making a link, but L now can only do so from the
top.

```
.... 1 + |x| + x + y
-1 0 1
+1 0 3
0 -1 0
0 +1 2
```

```
..... |x| + x + (|y| + y)/2
-1 -1 0
+1 +1 3
+1 -1 2
-1 +1 1
```