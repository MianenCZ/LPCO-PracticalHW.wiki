## Task 
As input file I am given a weighed directed graph (with no 1-cycle and 2-cycle). Task is to remove edges with minimal weight from input graph so the new graph has no 3-cycle and 4-cycle.

## Linear program solution

Let ![f1] be a flag indicating if edge ![f2] is removed or not and let ![f3] be weigth of the edge ![f2]

Then the **linear objective function**: ![f4]

**s.t.:**

For every 3-cycle ![f5] in graph: ![f6]

For every 4-cycle ![f7] in graph: ![f8]

## Application

#### Run application

Start program by executing:
```
./nonTs.exe filename
Usage: nonTS.exe filename
       Reads directed weighed graph from <filename> inputfile and converts it to Linear Program for glpsol(.exe) linear program solver.
       Result is written into <filename>.mod file

Options:
        -h --help         Show this help
        ?                 Show this help
```

#### Output file

Output file `<filename>.mod` is created automaticaly.

**Structure of `<filename>.mod` file:**

```
set Edges := {(A1,B1,W1),(A2,B2,W2),...}; //Logs for every edge
var x{(i,j,w) in Edges}, binary;
minimize obj: sum{(i,j,w) in Edges} x[i,j,w] * w;
s.t. cycle3{(i,j,a) in Edges, (j,k,b) in Edges, (k,l,c) in Edges: l==i }: x[i,j,a] + x[j,k,b] + x[k,l,c] >= 1;
s.t. cycle4{(i,j,a) in Edges, (j,k,b) in Edges, (k,l,c) in Edges, (l,m,d) in Edges: m==i }: x[i,j,a] + x[j,k,b] + x[k,l,c] +x[l,m,d] >= 1;
solve;
printf "#OUTPUT:\n";
printf "OPTIMUM = %d\n", sum{(i,j,w) in Edges: x[i,j,w]>0} w;
printf{(i,j,w) in Edges : x[i,j,w]>0} "Edge %d --> %d (%d)\n", i, j, w;
printf "#OUTPUT END\n";
end;
```

#### Solver output
Solver produces it's own output alongside the solution output defined as follows:
```
#OUTPUT:
OPTIMUM = x                  //x is optimum value
from --> to (weigth)         //for every removed edge
#OUTPUT END
```



#### Formating object collections
> I want to write something like `0, 1, 2;`:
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

> Because there is ton of text formating necessary in my project I use my own collection formating library. 

To use the library you have to determine formating function (will be aplied onto every item in collection), inner delimiter and last delimiter (if is different).
```cs
int[] testData = Enumerable.Range(0, 3).ToArray();
string text = testData.FormateLine(val => $"{val}", ", ", ";");
Console.WriteLine(text);
```
I created an extension method for `IEnumerable<T>` collections:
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
[f9]: http://chart.apis.google.com/chart?cht=tx&chl={n^4}