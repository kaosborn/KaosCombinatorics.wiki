This page shows several examples of using the `Product` class.
Each example is a complete C# program with output included as comments.
For complete documentation on the `Kaos.Combinatorics` namespace including this class, see:

https://kaosborn.github.io/help/KaosCombinatorics/

---
First is a basic example of using the [`Product`](https://kaosborn.github.io/help/KaosCombinatorics/html/bff6e165-81a6-534b-d46f-42782326a7cd.htm) class.

```
using System;
using Kaos.Combinatorics;

namespace ExampleApp
{
    static class PtExample01
    {
        static void Main()
        {
            int[] sizes = { 2, 4, 3 };

            var pt = new Product (sizes);

            Console.WriteLine ("    ( " + String.Join (", ", sizes) + " )\n");

            foreach (var row in pt.GetRows())
                Console.WriteLine ("{0,2}: {1}", row.Rank, row);
        }

        /* Output:

            ( 2, 4, 3 )

         0: { 0, 0, 0 }
         1: { 0, 0, 1 }
         2: { 0, 0, 2 }
         3: { 0, 1, 0 }
         4: { 0, 1, 1 }
         5: { 0, 1, 2 }
         6: { 0, 2, 0 }
         7: { 0, 2, 1 }
         8: { 0, 2, 2 }
         9: { 0, 3, 0 }
        10: { 0, 3, 1 }
        11: { 0, 3, 2 }
        12: { 1, 0, 0 }
        13: { 1, 0, 1 }
        14: { 1, 0, 2 }
        15: { 1, 1, 0 }
        16: { 1, 1, 1 }
        17: { 1, 1, 2 }
        18: { 1, 2, 0 }
        19: { 1, 2, 1 }
        20: { 1, 2, 2 }
        21: { 1, 3, 0 }
        22: { 1, 3, 1 }
        23: { 1, 3, 2 }

        */
    }
}
```
---
Next is an example showing subclassing to rearrange values in another list.

```
using System;
using Kaos.Combinatorics;

namespace ExamleApp
{
    // Subclassing is one way to get user-friendly output:
    public class FullName : Product
    {
        static string[] first = { "Alice", "Bob", "Carol", "David" };
        static string[] last = { "Smith", "Jones" };
        static string[][] nameRows = { first, last };
        static int[] sizes = { first.Length, last.Length };

        public FullName() : base (sizes)
        { }

        public override string ToString()
        {
            string result = "";
            for (int column = 0; column < Width; ++column)
            {
                if (column > 0)
                    result += " ";
                result += nameRows[column][this[column]];
            }
            return result;
        }
    }

    static class PtExample02
    {
        static void Main()
        {
            foreach (var full in new FullName().GetRows())
                Console.WriteLine (full);
        }

        /* Output:

        Alice Smith
        Alice Jones
        Bob Smith
        Bob Jones
        Carol Smith
        Carol Jones
        David Smith
        David Jones

        */
    }
}
```
---
Next is an example that shows using the [`Permute`](https://kaosborn.github.io/help/KaosCombinatorics/html/75c5105d-2c10-ba8d-daf1-e511caf642af.htm) method to rearrange values in a list.

```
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

    static class PtExample03
    {
        static void Main()
        {
            var colors = new List<object> { "aqua", "black", "crimson" };

            var things = new List<object>
            {
                new Fruit ("apple"),
                new Furniture ("bench"),
                new Furniture ("chair"),
                new Fruit ("durian"),
                new Fruit ("eggplant")
            };

            var lists = new List<object>[] { colors, things };
            int[] counts = { colors.Count, things.Count };

            // Use a cartesian product to get rearrangements of other objects:

            foreach (var row in new Product (counts).GetRows())
            {
                foreach (object coloredThing in Product.Permute (row, lists))
                    Console.Write ("{0} ", coloredThing);
                Console.WriteLine();
            }
        }

        /* Output:

        aqua apple
        aqua bench
        aqua chair
        aqua durian
        aqua eggplant
        black apple
        black bench
        black chair
        black durian
        black eggplant
        crimson apple
        crimson bench
        crimson chair
        crimson durian
        crimson eggplant

        */
    }
}
```
