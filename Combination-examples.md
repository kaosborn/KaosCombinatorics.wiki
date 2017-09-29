This page shows several examples of using the `Combination` class.
Each example is a complete C# program with output included as comments.
For complete documentation on the `Kaos.Combinatorics` namespace including this class, see:

https://kaosborn.github.io/help/KaosCombinatorics/

---
First is a basic example of the [`Combination`](https://kaosborn.github.io/help/KaosCombinatorics/html/ea7aeb63-8536-c09a-036f-2d8afe643a96.htm) class.

```cs
using System;
using Kaos.Combinatorics;

namespace ExampleApp
{
    static class CnExample01
    {
        static void Main()
        {
            var cn = new Combination (choices:6, picks:3);

            Console.WriteLine ("n={0}, k={1}:\n", cn.Choices, cn.Picks);

            foreach (var row in cn.GetRows())
                Console.WriteLine ("{0,2}:  {1}", row.Rank, row);
        }

        /* Output:

        n=6, k=3:

         0:  { 0, 1, 2 }
         1:  { 0, 1, 3 }
         2:  { 0, 1, 4 }
         3:  { 0, 1, 5 }
         4:  { 0, 2, 3 }
         5:  { 0, 2, 4 }
         6:  { 0, 2, 5 }
         7:  { 0, 3, 4 }
         8:  { 0, 3, 5 }
         9:  { 0, 4, 5 }
        10:  { 1, 2, 3 }
        11:  { 1, 2, 4 }
        12:  { 1, 2, 5 }
        13:  { 1, 3, 4 }
        14:  { 1, 3, 5 }
        15:  { 1, 4, 5 }
        16:  { 2, 3, 4 }
        17:  { 2, 3, 5 }
        18:  { 2, 4, 5 }
        19:  { 3, 4, 5 }

        */
    }
}
```
---
Second is an example of using subclassing to rearrange values.
This also demonstrates the [GetRowsForAllPicks](https://kaosborn.github.io/help/KaosCombinatorics/html/e4eeff47-90ba-1616-e742-b1a709b8f38e.htm) enumerator.

```cs
using System;
using System.Linq;
using Kaos.Combinatorics;

namespace ExampleApp
{
    // Subclassing is one way to get user-friendly output:
    public class Fruit : Combination
    {
        string[] choices;

        public Fruit (string[] list) : base (list.Length)
        { this.choices = list; }

        public override string ToString()
        { return String.Join (" ", from ei in this select choices[ei]); }
    }

    static class CnExample02
    {
        static void Main()
        {
            string[] names = { "apple", "banana", "cherry", "durian" };

            foreach (var basket in new Fruit (names).GetRowsForAllPicks())
                Console.WriteLine (basket);
        }

        /* Output:

        apple
        banana
        cherry
        durian
        apple banana
        apple cherry
        apple durian
        banana cherry
        banana durian
        cherry durian
        apple banana cherry
        apple banana durian
        apple cherry durian
        banana cherry durian
        apple banana cherry durian

        */
    }
}
```
---
The next example shows using the [`Permute`](https://kaosborn.github.io/help/KaosCombinatorics/html/dbadb6fe-3a27-e596-13f1-455ec103de4c.htm) method to rearrange values in another list.
```cs
using System;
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

    static class CnExample03
    {
        static void Main()
        {
            object[] things =
            {
                new Fruit ("apple"),
                new Furniture ("bench"),
                new Furniture ("chair"),
                new Fruit ("durian"),
                new Fruit ("eggplant")
            };

            // Use k-combinations to get rearrangements of other objects:

            foreach (var row in new Combination (things.Length, 3).GetRows())
            {
                foreach (var thing in Combination.Permute (row, things))
                    Console.Write (thing + " ");
                Console.WriteLine();
            }
        }

        /* Output:

        apple bench chair
        apple bench durian
        apple bench eggplant
        apple chair durian
        apple chair eggplant
        apple durian eggplant
        bench chair durian
        bench chair eggplant
        bench durian eggplant
        chair durian eggplant

        */
    }
}
```
---
Next is an example of getting and setting the [`Rank`](https://kaosborn.github.io/help/KaosCombinatorics/html/3c71ee9b-0a94-901e-1906-cb62d3127f23.htm) property.

```cs
using System;
using Kaos.Combinatorics;

namespace ExampleApp
{
    static class CnExample04
    {
        static void Main()
        {
            // Create a k-combination of the supplied rank:

            var cn = new Combination (choices:6, picks:4, rank:2);
            Console.WriteLine ("{0}  n={1}, k={2}, rank={3}\n", cn, cn.Choices, cn.Picks, cn.Rank);

            // Assign -1 to get the last rank, treat row like a string:

            cn.Rank = -1;
            string text = cn.ToString() + "  n=" + cn.Choices + ", k=" + cn.Picks + ", last=" + cn.Rank;
            Console.WriteLine (text);

            // Rank will always stay in bounds:

            cn.Rank = cn.Rank + 1;
            Console.WriteLine ("\n{0}  n={1}, k={2}, rank={3}", cn, cn.Choices, cn.Picks, cn.Rank);

            // Create a k-combination of n=9 from the supplied picks:

            cn = new Combination (9, new int[] { 2, 4, 6, 8 });
            Console.WriteLine ("\n{0}  n={1}, k={2}, rank={3}", cn, cn.Choices, cn.Picks, cn.Rank);
        }

        /* Output:

        { 0, 1, 2, 5 }  n=6, k=4, rank=2

        { 2, 3, 4, 5 }  n=6, k=4, last=14

        { 0, 1, 2, 3 }  n=6, k=4, rank=0

        { 2, 4, 6, 8 }  n=9, k=4, rank=105

        */
    }
}
```
---
The next example shows using the [indexer](https://kaosborn.github.io/help/KaosCombinatorics/html/d27ab957-03a8-e2e2-1610-45707c61b778.htm) to access individual elements of a combination.

```cs
using System;
using System.Linq;
using Kaos.Combinatorics;

namespace ExampleApp
{
    static class CnExample05
    {
        static void Main()
        {
            // Create a k-combination:

            var cn = new Combination (choices:10, picks:7, rank:110);
            Console.WriteLine ("n={0}, k={1}, rank={2}:\n", cn.Choices, cn.Picks, cn.Rank);

            // Access elements using the default enumerator:

            var text = String.Concat (cn.Select (ei => (char) ('A' + ei)));
            Console.WriteLine (text + "\n");

            // Access elements using the indexer:

            for (int i = 0; i < cn.Picks; ++i)
                Console.WriteLine ("Element at {0} is {1}", i, cn[i]);
        }

        /* Output:

        n=10, k=7, rank=110:

        BDFGHIJ

        Element at 0 is 1
        Element at 1 is 3
        Element at 2 is 5
        Element at 3 is 6
        Element at 4 is 7
        Element at 5 is 8
        Element at 6 is 9

        */
    }
```

