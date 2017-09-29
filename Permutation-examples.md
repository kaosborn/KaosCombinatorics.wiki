This page contains several examples showing usage of the `Permutation` class.
Each example is a complete C# program with output included as comments.
For complete documentation on the `Kaos.Combinatorics` namespace including this class, see:

https://kaosborn.github.io/help/KaosCombinatorics/

---
Here is a basic example of the [`Permutation`](https://kaosborn.github.io/help/KaosCombinatorics/html/bbaadc50-10fa-dfcf-a4db-8532baaef11e.htm) class that shows the contents of each iteration.

```cs
using System;
using Kaos.Combinatorics;

namespace ExampleApp
{
    static class PnExample01
    {
        static void Main()
        {
            var pn = new Permutation (choices: 4);

            Console.WriteLine ("n={0}:\n", pn.Choices);

            foreach (var row in pn.GetRows())
                Console.WriteLine ("{0,2}:  {1}", row.Rank, row);
        }

        /* Output:
        n=4:
         0:  { 0, 1, 2, 3 }
         1:  { 0, 1, 3, 2 }
         2:  { 0, 2, 1, 3 }
         3:  { 0, 2, 3, 1 }
         4:  { 0, 3, 1, 2 }
         5:  { 0, 3, 2, 1 }
         6:  { 1, 0, 2, 3 }
         7:  { 1, 0, 3, 2 }
         8:  { 1, 2, 0, 3 }
         9:  { 1, 2, 3, 0 }
        10:  { 1, 3, 0, 2 }
        11:  { 1, 3, 2, 0 }
        12:  { 2, 0, 1, 3 }
        13:  { 2, 0, 3, 1 }
        14:  { 2, 1, 0, 3 }
        15:  { 2, 1, 3, 0 }
        16:  { 2, 3, 0, 1 }
        17:  { 2, 3, 1, 0 }
        18:  { 3, 0, 1, 2 }
        19:  { 3, 0, 2, 1 }
        20:  { 3, 1, 0, 2 }
        21:  { 3, 1, 2, 0 }
        22:  { 3, 2, 0, 1 }
        23:  { 3, 2, 1, 0 }
        */
    }
}
```
---

Here is a `Permutation` example where subclassing is used to permute other values:

```cs
using System;
using System.Linq;
using Kaos.Combinatorics;

namespace ExampleApp
{
    // Subclassing is one way to get user-friendly output:
    public class NumberText : Permutation
    {
        static string[] text = { "one", "two", "three" };

        public NumberText() : base (text.Length)
        { }

        public override string ToString()
        { return String.Join (" ", from ei in this select text[ei]); }
    }


    static class PnExample02
    {
        static void Main()
        {
            Console.WriteLine ("All picks:\n");
            foreach (var row in new NumberText().GetRowsForAllPicks())
                Console.WriteLine (row);

            Console.WriteLine ("\nAll choices:\n");
            foreach (var row in new NumberText().GetRowsForAllChoices())
                Console.WriteLine (row);
        }

        /* Output:

        All picks:

        one
        two
        three
        one two
        one three
        two one
        two three
        three one
        three two
        one two three
        one three two
        two one three
        two three one
        three one two
        three two one

        All choices:

        one
        one two
        two one
        one two three
        one three two
        two one three
        two three one
        three one two
        three two one

        */
    }
}
```
---

In the example below, the [`Permute`](https://kaosborn.github.io/help/KaosCombinatorics/html/8628d5f3-cb56-050c-7ae2-348d3299dea5.htm) method is used to rearrange values in another list.

```cs
using System;
using System.Collections.Generic;
using Kaos.Combinatorics;

namespace ExampleApp
{
    public class Furniture
    {
        private string name;
        public Furniture (string newName) { name = newName; }
        public override string ToString() { return name; }
    }

    public class Fruit
    {
        private string name;
        public Fruit (string newName) { name = newName; }
        public override string ToString() { return name; }
    }

    static class PnExample03
    {
        static void Main()
        {
            var things = new List<object>
            {
                new Fruit ("apple"),
                new Furniture ("bench"),
                new Furniture ("chair")
            };

            // Use permutations to get rearrangements of other objects:

            foreach (var row in new Permutation (things.Count).GetRows())
            {
                foreach (var mix in Permutation.Permute (row, things))
                    Console.Write ("{0} ", mix);
                Console.WriteLine();
            }
        }

        /* Output:
        apple bench chair
        apple chair bench
        bench apple chair
        bench chair apple
        chair apple bench
        chair bench apple
        */
    }
}
```
---

The example below shows usage of the [`Rank`](https://kaosborn.github.io/help/KaosCombinatorics/html/d6e911c3-aad5-31c5-55be-9e8918428178.htm) property to both get and set the position in the ordered list of permutations.

```cs
using System;
using Kaos.Combinatorics;

namespace ExampleApp
{
    static class PnExample04
    {
        static void Main()
        {
            // Create a permutation of the supplied rank:

            var pn = new Permutation (choices:8, picks:8, rank: 119);
            Console.WriteLine ("{0}  rank={1}", pn, pn.Rank);

            // Assign -1 to get the last rank, treat row like a string:

            pn.Rank = -1;
            string text = pn.ToString() + "  last=" + pn.Rank;
            Console.WriteLine ("\n" + text);

            // Rank will always stay in bounds:

            pn.Rank = pn.Rank + 1;
            Console.WriteLine ("\n{0}  rank={1}", pn, pn.Rank);

            // Create a permutation from the supplied sequence:

            pn = new Permutation (new int[] { 6, 4, 2, 0, 7, 5, 3, 1 });
            Console.WriteLine ("\n{0}  rank={1}", pn, pn.Rank);
        }

        /* Output:
        { 0, 1, 2, 7, 6, 5, 4, 3 }  rank=119
        { 7, 6, 5, 4, 3, 2, 1, 0 }  last=40319
        { 0, 1, 2, 3, 4, 5, 6, 7 }  rank=0
        { 6, 4, 2, 0, 7, 5, 3, 1 }  rank=33383
        */
    }
}
```
---

Below is an example of generating *k*-permutations (also known as partial permutations).

```cs
using System;
using Kaos.Combinatorics;

namespace ExampleApp
{
    static class PnExample06
    {
        static void Main()
        {
            var pn = new Permutation (choices: 4, picks: 3);

            Console.WriteLine ("n={0}, k={1}, count={2}:\n", pn.Choices, pn.Picks, pn.RowCount);

            foreach (var row in pn.GetRows())
                Console.WriteLine ("{0,2}:  {1}", row.Rank, row);
        }

        /* Output:
        n=4, k=3, count=24:
         0:  { 0, 1, 2 }
         1:  { 0, 1, 3 }
         2:  { 0, 2, 1 }
         3:  { 0, 2, 3 }
         4:  { 0, 3, 1 }
         5:  { 0, 3, 2 }
         6:  { 1, 0, 2 }
         7:  { 1, 0, 3 }
         8:  { 1, 2, 0 }
         9:  { 1, 2, 3 }
        10:  { 1, 3, 0 }
        11:  { 1, 3, 2 }
        12:  { 2, 0, 1 }
        13:  { 2, 0, 3 }
        14:  { 2, 1, 0 }
        15:  { 2, 1, 3 }
        16:  { 2, 3, 0 }
        17:  { 2, 3, 1 }
        18:  { 3, 0, 1 }
        19:  { 3, 0, 2 }
        20:  { 3, 1, 0 }
        21:  { 3, 1, 2 }
        22:  { 3, 2, 0 }
        23:  { 3, 2, 1 }
        */
    }
}
```
---

Lastly, an 8-Queens solution is presented which shows using the [`Backtrack`](https://kaosborn.github.io/help/KaosCombinatorics/html/bd696315-ed10-5d52-763a-d50de8f98397.htm) method.

```cs
//
// This program solves the N-Queens problem using permutations with backtracking.
// This is the most efficient method with the fewest board layouts tried.
//

using System;
using System.Collections.Generic;
using System.Linq;
using Kaos.Combinatorics;

namespace ExampleApp
{
    class NQueens : Permutation
    {
        public static long Tries;

        public NQueens (int count) : base (count)
        { }

        // Returns -1 if no threat; else index of threatened.
        private int GetThreat()
        {
            for (int qx1 = 1; qx1 < Choices; ++qx1)
                for (int qx2 = 0; qx2 < qx1; ++qx2)
                    if (qx1 - qx2 - Math.Abs (this[qx2]-this[qx1]) == 0)
                        return qx1;
            return -1;
        }

        public IEnumerable<NQueens> GetSolutions()
        {
            Tries = 0;
            if (RowCount == 0)
                yield break;

            for (NQueens current = new NQueens (Choices);;)
            {
                ++Tries;
                int qx = current.GetThreat();
                if (qx < 0)
                {
                    yield return current;
                    if (++current.Rank == 0)
                        yield break;
                }
                else
                    // Prune all layouts that include this attack.
                    if (current.Backtrack (qx) < 0)
                        yield break;
            }
        }

        public override string ToString()
        {
            return String.Join (" ",
                Enumerable.Range (0, Choices).Select (x => ((char) ('a'+x)).ToString()+(this[x]+1)));
        }
    }


    static class PnBacktrack
    {
        static void Main()
        {
            // Number of queens:
            int nq = 8;

            Console.WriteLine ("Solve {0}-Queens with backtracking permutations:\n", nq);

            long solutions = 0;
            foreach (var layout in new NQueens (nq).GetSolutions())
            {
                Console.Write (layout);
                if (++solutions % 100 == 0)
                    Console.Write ("  -  {0}", solutions);
                Console.WriteLine();
            }

            Console.WriteLine ("\nmethod=Backtrack, solutions={0}, tries={1}", solutions, NQueens.Tries);
        }

        /* Output:

        Solve 8-Queens with backtracking permutations:

        a1 b5 c8 d6 e3 f7 g2 h4
        a1 b6 c8 d3 e7 f4 g2 h5
        a1 b7 c4 d6 e8 f2 g5 h3
        a1 b7 c5 d8 e2 f4 g6 h3
        a2 b4 c6 d8 e3 f1 g7 h5
        a2 b5 c7 d1 e3 f8 g6 h4
        a2 b5 c7 d4 e1 f8 g6 h3
        a2 b6 c1 d7 e4 f8 g3 h5
        a2 b6 c8 d3 e1 f4 g7 h5
        a2 b7 c3 d6 e8 f5 g1 h4
        a2 b7 c5 d8 e1 f4 g6 h3
        a2 b8 c6 d1 e3 f5 g7 h4
        a3 b1 c7 d5 e8 f2 g4 h6
        a3 b5 c2 d8 e1 f7 g4 h6
        a3 b5 c2 d8 e6 f4 g7 h1
        a3 b5 c7 d1 e4 f2 g8 h6
        a3 b5 c8 d4 e1 f7 g2 h6
        a3 b6 c2 d5 e8 f1 g7 h4
        a3 b6 c2 d7 e1 f4 g8 h5
        a3 b6 c2 d7 e5 f1 g8 h4
        a3 b6 c4 d1 e8 f5 g7 h2
        a3 b6 c4 d2 e8 f5 g7 h1
        a3 b6 c8 d1 e4 f7 g5 h2
        a3 b6 c8 d1 e5 f7 g2 h4
        a3 b6 c8 d2 e4 f1 g7 h5
        a3 b7 c2 d8 e5 f1 g4 h6
        a3 b7 c2 d8 e6 f4 g1 h5
        a3 b8 c4 d7 e1 f6 g2 h5
        a4 b1 c5 d8 e2 f7 g3 h6
        a4 b1 c5 d8 e6 f3 g7 h2
        a4 b2 c5 d8 e6 f1 g3 h7
        a4 b2 c7 d3 e6 f8 g1 h5
        a4 b2 c7 d3 e6 f8 g5 h1
        a4 b2 c7 d5 e1 f8 g6 h3
        a4 b2 c8 d5 e7 f1 g3 h6
        a4 b2 c8 d6 e1 f3 g5 h7
        a4 b6 c1 d5 e2 f8 g3 h7
        a4 b6 c8 d2 e7 f1 g3 h5
        a4 b6 c8 d3 e1 f7 g5 h2
        a4 b7 c1 d8 e5 f2 g6 h3
        a4 b7 c3 d8 e2 f5 g1 h6
        a4 b7 c5 d2 e6 f1 g3 h8
        a4 b7 c5 d3 e1 f6 g8 h2
        a4 b8 c1 d3 e6 f2 g7 h5
        a4 b8 c1 d5 e7 f2 g6 h3
        a4 b8 c5 d3 e1 f7 g2 h6
        a5 b1 c4 d6 e8 f2 g7 h3
        a5 b1 c8 d4 e2 f7 g3 h6
        a5 b1 c8 d6 e3 f7 g2 h4
        a5 b2 c4 d6 e8 f3 g1 h7
        a5 b2 c4 d7 e3 f8 g6 h1
        a5 b2 c6 d1 e7 f4 g8 h3
        a5 b2 c8 d1 e4 f7 g3 h6
        a5 b3 c1 d6 e8 f2 g4 h7
        a5 b3 c1 d7 e2 f8 g6 h4
        a5 b3 c8 d4 e7 f1 g6 h2
        a5 b7 c1 d3 e8 f6 g4 h2
        a5 b7 c1 d4 e2 f8 g6 h3
        a5 b7 c2 d4 e8 f1 g3 h6
        a5 b7 c2 d6 e3 f1 g4 h8
        a5 b7 c2 d6 e3 f1 g8 h4
        a5 b7 c4 d1 e3 f8 g6 h2
        a5 b8 c4 d1 e3 f6 g2 h7
        a5 b8 c4 d1 e7 f2 g6 h3
        a6 b1 c5 d2 e8 f3 g7 h4
        a6 b2 c7 d1 e3 f5 g8 h4
        a6 b2 c7 d1 e4 f8 g5 h3
        a6 b3 c1 d7 e5 f8 g2 h4
        a6 b3 c1 d8 e4 f2 g7 h5
        a6 b3 c1 d8 e5 f2 g4 h7
        a6 b3 c5 d7 e1 f4 g2 h8
        a6 b3 c5 d8 e1 f4 g2 h7
        a6 b3 c7 d2 e4 f8 g1 h5
        a6 b3 c7 d2 e8 f5 g1 h4
        a6 b3 c7 d4 e1 f8 g2 h5
        a6 b4 c1 d5 e8 f2 g7 h3
        a6 b4 c2 d8 e5 f7 g1 h3
        a6 b4 c7 d1 e3 f5 g2 h8
        a6 b4 c7 d1 e8 f2 g5 h3
        a6 b8 c2 d4 e1 f7 g5 h3
        a7 b1 c3 d8 e6 f4 g2 h5
        a7 b2 c4 d1 e8 f5 g3 h6
        a7 b2 c6 d3 e1 f4 g8 h5
        a7 b3 c1 d6 e8 f5 g2 h4
        a7 b3 c8 d2 e5 f1 g6 h4
        a7 b4 c2 d5 e8 f1 g3 h6
        a7 b4 c2 d8 e6 f1 g3 h5
        a7 b5 c3 d1 e6 f8 g2 h4
        a8 b2 c4 d1 e7 f5 g3 h6
        a8 b2 c5 d3 e1 f7 g4 h6
        a8 b3 c1 d6 e2 f5 g7 h4
        a8 b4 c1 d3 e6 f2 g7 h5

        method=Backtrack, solutions=92, tries=3544

        */
    }
}
```