## Task 
As input file I am given a weighed directed graph (with no 1-cycle and 2-cycle). Task is to remove edges with minimal weight from input graph so the new graph has no 3-cycle and 4-cycle.

## Linear program solution

Let ![f1] be a flag indicating if edge ![f2] is removed or not and let ![f3] be weigth of the edge ![f2]

Then the **linear objective function**: ![f4]

**s.t.:**

For every 3-cycle ![f5] in graph: ![f6]

For every 4-cycle ![f7] in graph: ![f8]

## Generator output
#### Output file
```
var x{i}, integer, >= 0, <= 1;                     // variable for every edge
minimize obj: ({w_i} * x{i}) + ...;                // sum per every edge times weigth
s.t. c{cond_index}: x{a} + x{b} + x{c} >= 1;       // condition for every 3-cycle
s.t. c{cond_index}: x{a} + x{b} + x{c} + x{d}>= 1; // condition for every 4-cycle
solve;
print "#OUTPUT:\n";
printf (if x{i} > 0 then "{f} --> {t} ({w})\n" else ""), 3;  //write edges if are removed
printf "#OUTPUT END\n";
end;
```
#### Standard output
Application notifies user about current progress and total time.
```
Variables created.
Objective function created.
3-cycle constrains created.
4-cycle constrains created.
output code created.

Total time: 1.019235 sec
```

#### Solver output
Solver produces it's own output and is programed to generate solution output as folows:
```
#OUTPUT:
from --> to (weigth)         //for every removed edge
#OUTPUT END
```

## Code highlights
#### Obtaining cycles
> I tried many approaches. But any external library ended up with much higher time consumption the my simply and obviously ugly algorithm. This scary code may be replaced in future.

Target is to abtain all of ![f9] combinations of edges and test every one if it is not a cycle.

``` cs
var edges = g.Edges;
for (int i = 0; i < edges.Count; i++)
{
  for (int j = 0; j < edges.Count; j++)
  {
    //i,j
    if (i != j && edges[i].B == edges[j].A) // Optimization for cycling i = j edges
    {
      for (int k = 0; k < edges.Count; k++)
      {
        //i,j,k
        if ( i != k && j != k && edges[j].B == edges[k].A) // Optimization for cycling i = k and j = k  edges
        {
          for (int l = 0; l < edges.Count; l++)
          {
            //i,j,k,l
            if (i != l && l != i &&( // Optimization for testing i == l and l == i  edges
               // Test edges[i] --> edges[j] --> edges[k] --> edges[l] --> edges[i]
               (edges[i].B == edges[j].A && edges[j].B == edges[k].A && edges[k].B == edges[l].A && edges[l].B == edges[i].A)))
            {
              res.Add(new[] { edges[i], edges[j], edges[k], edges[l] }.OrderBy(x => x.Id).ToArray());
            }
          }
        }
      }
    }
  }
}
```
There is optimization for cycling unnecessary indexes. When `i = j` there is no need to test any `k` and `l` indexes. 


#### Filter duplicit constraints
In algorithm for generating Cycles can be created multyple cycles with same edges (reindexing edges).
Every cycle is ordered by `Edge.Id` where `Id` is integer value and is obtained as number of line in input file for particular edge. 
Then I filtered cycles using `HashSet<Edge[]>` to obtain only unique cycles. I implemented custom comparer

```cs
public class EdgeCycleComparer : IEqualityComparer<Edge[]>
{
    //x is equal to y if and only if contains exact same edges in exact same order
    public bool Equals([AllowNull] Edge[] x, [AllowNull] Edge[] y)
    {
        if(x is object && y is object && x.Length == y.Length)
        {
            for (int i = 0; i < x.Length; i++)
            {
                if (!Equals(x[i], y[i]))
                    return false;
            }
            return true;
        }
        return false;
    }

    public int GetHashCode([DisallowNull] Edge[] obj) {...}
}
```

#### Format collection into output
> I want write something like `0, 1, 2;`:
> in C#:
> ```cs
> int[] testData = Enumerable.Range(0, 3).ToArray();
> for (int i = 0; i < testData.Length; i++)
> {
>     Console.Write("{0}", testData[i]);
>     if(i != testData.Length - 1)
>         Console.Write(", ");
>     else
>         Console.Write(";\n");
> }
> ```

There is much text formating in my project. I decided to code simple to use collection formating. You have to determine formating function for (will be aplied onto every item in collection) inner delimiter and last delimiter (if is different).
```cs
int[] testData = Enumerable.Range(0, 3).ToArray();
string text = testData.FormateLine(val => $"{val}", ", ", ";");
Console.WriteLine(text);
```
I coded an extension method for `IEnumerable<T>` collections:
```cs
public static string FormateLine<T>(
    this IEnumerable<T> collection, 
    Func<T, string> formater, 
    string innerDelim, 
    string lastDelim)
{
    StringBuilder bld = new StringBuilder();

    int size = collection.Count();
    int i = 0;
    foreach (var item in collection)
    {
        bld.Append(formater(item));
        if(i != size - 1)
            bld.Append(innerDelim);
        else
            bld.Append(lastDelim);
        i++;
    }
    return bld.ToString();
}

```

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=x_i\in{0,1}
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=i\in[|E|]
[f3]: http://chart.apis.google.com/chart?cht=tx&chl=w_i
[f4]: http://chart.apis.google.com/chart?cht=tx&chl=MIN(w^Tx)
[f5]: http://chart.apis.google.com/chart?cht=tx&chl=\(a,b,c\)
[f6]: http://chart.apis.google.com/chart?cht=tx&chl=\bigsum_{a,b,c}x_k\geq1
[f7]: http://chart.apis.google.com/chart?cht=tx&chl=\(a,b,c,d\)
[f8]: http://chart.apis.google.com/chart?cht=tx&chl=\bigsum_{a,b,c,d}x_k\geq1
[f9]: http://chart.apis.google.com/chart?cht=tx&chl={O(n^4)}