This page contains several examples showing usage of the `Multicombination` class.
Each example is a complete C# program with output included as comments.
For complete documentation on the `Kaos.Combinatorics` namespace including this class, see:

https://kaosborn.github.io/help/KaosCombinatorics/

---
First is a basic example of the [`Multicombination`](https://kaosborn.github.io/help/KaosCombinatorics/html/72a8744f-e6b9-06a8-6bd9-bc9d132365da.htm) class.

```cs
using System;
using Kaos.Combinatorics;

namespace ExampleApp
{
    static class McExample01
    {
        static void Main()
        {
            var mc = new Multicombination (choices:4, picks:3);

            Console.WriteLine ("n={0}, k={1}:\n", mc.Choices, mc.Picks);

            foreach (var row in mc.GetRows())
                Console.WriteLine ("{0,2}:  {1}", row.Rank, row);
        }

        /* Output:

        n=4, k=3:

         0:  { 0, 0, 0 }
         1:  { 0, 0, 1 }
         2:  { 0, 0, 2 }
         3:  { 0, 0, 3 }
         4:  { 0, 1, 1 }
         5:  { 0, 1, 2 }
         6:  { 0, 1, 3 }
         7:  { 0, 2, 2 }
         8:  { 0, 2, 3 }
         9:  { 0, 3, 3 }
        10:  { 1, 1, 1 }
        11:  { 1, 1, 2 }
        12:  { 1, 1, 3 }
        13:  { 1, 2, 2 }
        14:  { 1, 2, 3 }
        15:  { 1, 3, 3 }
        16:  { 2, 2, 2 }
        17:  { 2, 2, 3 }
        18:  { 2, 3, 3 }
        19:  { 3, 3, 3 }

        */
    }
}
```
---
Second is an example showing usage of subclassing to get user-friendly output:

```cs
using System;
using System.Linq;
using Kaos.Combinatorics;

namespace ExampleApp
{
    public class LettersXYZ : Multicombination
    {
        static string[] letters = { "X", "Y", "Z" };

        public LettersXYZ() : base (letters.Length)
        { }

        public override string ToString()
        { return String.Concat (from ei in this select letters[ei]); }
    }

    static class McExample02
    {
        static void Main()
        {
            foreach (var row in new LettersXYZ().GetRowsForPicks (1, 4))
                Console.WriteLine ("Rank {0,2}:  {1}", row.Rank, row);
        }

        /* Output:

        Rank  0:  X
        Rank  1:  Y
        Rank  2:  Z
        Rank  0:  XX
        Rank  1:  XY
        Rank  2:  XZ
        Rank  3:  YY
        Rank  4:  YZ
        Rank  5:  ZZ
        Rank  0:  XXX
        Rank  1:  XXY
        Rank  2:  XXZ
        Rank  3:  XYY
        Rank  4:  XYZ
        Rank  5:  XZZ
        Rank  6:  YYY
        Rank  7:  YYZ
        Rank  8:  YZZ
        Rank  9:  ZZZ
        Rank  0:  XXXX
        Rank  1:  XXXY
        Rank  2:  XXXZ
        Rank  3:  XXYY
        Rank  4:  XXYZ
        Rank  5:  XXZZ
        Rank  6:  XYYY
        Rank  7:  XYYZ
        Rank  8:  XYZZ
        Rank  9:  XZZZ
        Rank 10:  YYYY
        Rank 11:  YYYZ
        Rank 12:  YYZZ
        Rank 13:  YZZZ
        Rank 14:  ZZZZ

        */
    }
}
```
---
Next is an example of using the [`Permute`](https://kaosborn.github.io/help/KaosCombinatorics/html/25e33154-6e7c-d7cf-f90b-954878df7e83.htm) method to rearrange items in another class:

```cs
using System;
using Kaos.Combinatorics;

namespace ExampleApp
{
    public class Pastry
    {
        private string name;
        public Pastry (string newName) { name = newName; }
        public override string ToString() { return name; }
    }

    static class McExample03
    {
        static void Main()
        {
            Pastry[] Pastries =
            {
                new Pastry ("danish"),
                new Pastry ("eclair"),
                new Pastry ("strudel"),
                new Pastry ("donut"),
                new Pastry ("croissant")
            };

            // Use k-multicombinations to get rearrangements of other objects:

            foreach (var row in new Multicombination (Pastries.Length, 3).GetRows())
            {
                foreach (var treat in Multicombination.Permute (row, Pastries))
                    Console.Write (treat + " ");
                Console.WriteLine();
            }
        }

        /* Output:

        danish danish danish
        danish danish eclair
        danish danish strudel
        danish danish donut
        danish danish croissant
        danish eclair eclair
        danish eclair strudel
        danish eclair donut
        danish eclair croissant
        danish strudel strudel
        danish strudel donut
        danish strudel croissant
        danish donut donut
        danish donut croissant
        danish croissant croissant
        eclair eclair eclair
        eclair eclair strudel
        eclair eclair donut
        eclair eclair croissant
        eclair strudel strudel
        eclair strudel donut
        eclair strudel croissant
        eclair donut donut
        eclair donut croissant
        eclair croissant croissant
        strudel strudel strudel
        strudel strudel donut
        strudel strudel croissant
        strudel donut donut
        strudel donut croissant
        strudel croissant croissant
        donut donut donut
        donut donut croissant
        donut croissant croissant
        croissant croissant croissant

        */
    }
}
```
---
The next example shows getting and setting the [`Rank`](https://kaosborn.github.io/help/KaosCombinatorics/html/df6a3702-ea23-53c6-754a-a1345e64c05e.htm) property of a `Multicombination`.

```cs
using System;
using Kaos.Combinatorics;

namespace ExampleApp
{
    static class McExample04
    {
        static void Main()
        {
            // Create a k-multicombination of the supplied rank:

            var mc = new Multicombination (choices:6, picks:4, rank:25);
            Console.WriteLine ("{0}  n={1}, k={2}, rank={3}\n", mc, mc.Choices, mc.Picks, mc.Rank);

            // Assign -1 to get the last rank, treat row like a string:

            mc.Rank = -1;
            string text = mc.ToString() + "  n=" + mc.Choices + ", k=" + mc.Picks + ", last=" + mc.Rank;
            Console.WriteLine (text);

            // Rank will always stay in bounds:

            mc.Rank = mc.Rank + 1;
            Console.WriteLine ("\n{0}  n={1}, k={2}, rank={3}", mc, mc.Choices, mc.Picks, mc.Rank);

            // Create a k-multicombination of n=9 from the supplied picks:

            mc = new Multicombination (9, new int[] { 1, 1, 3, 8 });
            Console.WriteLine ("\n{0}  n={1}, k={2}, rank={3}", mc, mc.Choices, mc.Picks, mc.Rank);
        }

        /* Output:

        { 0, 1, 1, 5 }  n=6, k=4, rank=25

        { 5, 5, 5, 5 }  n=6, k=4, last=125

        { 0, 0, 0, 0 }  n=6, k=4, rank=0

        { 1, 1, 3, 8 }  n=9, k=4, rank=185

        */
    }
}
```
---
The last example shows how the [indexer](https://kaosborn.github.io/help/KaosCombinatorics/html/4d07bdcf-7eb9-c211-89e6-9cbc7bccc5d0.htm) can be used to access elements of a `Multicombination`.

```cs
using System;
using System.Linq;
using Kaos.Combinatorics;

namespace ExampleApp
{
    class McExample05
    {
        static void Main()
        {
            // Create a k-multicombination:

            var mc = new Multicombination (choices:9, picks:7, rank:5973);
            Console.WriteLine ("n={0}, k={1}, rank={2}:\n", mc.Choices, mc.Picks, mc.Rank);

            // Access elements using the default enumerator:

            var text = String.Concat (mc.Select (ei => (char) ('A' + ei)));
            Console.WriteLine (text + "\n");

            // Access elements using the indexer:

            for (int i = 0; i < mc.Picks; ++i)
                Console.WriteLine ("Element at {0} is {1}", i, mc[i]);
        }

        /* Output:

        n=9, k=7, rank=5973:

        DEFFFHI

        Element at 0 is 3
        Element at 1 is 4
        Element at 2 is 5
        Element at 3 is 5
        Element at 4 is 5
        Element at 5 is 7
        Element at 6 is 8

        */
    }
}
```
