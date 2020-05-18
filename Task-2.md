## Task
As input file I am given a graph representing relationship within village. Task is to construct political parties s.t. any member in party "likes" (is in relationship) with others.

## Linear program solution
Problem is similar to minimal clique coverage.

Variables: ![f1] ![f2] ![f3]

Linear objective function: ![f4]

**s.t.:**

![f5a]+![f5b]

![f6]

![f7]

## Aplication

#### Run application

Start program by executing:
```
Usage: election.exe filename
       Reads graph from <filename> inputfile and converts it to Linear Program for glpsol(.exe) linear program solver.
       Result is written into <filename>.mod file

Options:
        -h --help         Show this help
        ?                 Show this help
```

#### Output file
Output file `<filename>.mod` is created automaticaly.

#### Structure of file `<filename>.mod`
```
param N := 5; # Number of vertices
set Ne := {(0,4)}; # List of non edges
set V := (0 .. N-1);
var x{k in (0 .. N-1)}, >= 0, integer;
var y{v in V, k in (0 .. N-1)}, >= 0, integer;
minimize obj: sum{k in (0 .. N-1)}x[k];
s.t. c1{(u,v) in Ne, k in (0 .. N-1)}: y[u,k] + y[v,k] <= 1;
s.t. c2{v in V}: sum{k in (0 .. N-1)}y[v,k]>=1;
s.t. c3{k in (0 .. N-1)}: x[k] >= (1/N) * sum{v in V}y[v,k];
solve;
printf "#OUTPUT: %d\n", sum{k in (0 .. N-1)}x[k];
printf{v in V, k in (0 .. N-1): y[v,k] == 1} "v_%d: %d\n", v, k;
printf "#OUTPUT END\n";
end;
```

#### Glpsol output structure

```
#OUTPUT: 2 //Optimum
v_0: 3     // Party name for each vertex
v_2: 4
v_3: 4
v_4: 4
#OUTPUT END
```


[f1]: http://chart.apis.google.com/chart?cht=tx&chl={x_{v,k}\geq0}
[f2]: http://chart.apis.google.com/chart?cht=tx&chl={x_k\geq0}
[f3]: http://chart.apis.google.com/chart?cht=tx&chl={\forall{v}\in{V},k\in{[n]}}
[f4]: http://chart.apis.google.com/chart?cht=tx&chl={MIN{\bigsum_{k=1}^{n}x_k}}
[f5a]: http://chart.apis.google.com/chart?cht=tx&chl={x_{u,k}}
[f5b]: http://chart.apis.google.com/chart?cht=tx&chl={x_{v,k}\leq1\forall{(u,v)}\notin{E},k\in{[n]}}
[f6]: http://chart.apis.google.com/chart?cht=tx&chl={\bigsum_{k=1}^{n}x_{v,k}\forall{v}\in{V}}
[f7]: http://chart.apis.google.com/chart?cht=tx&chl={x_k\geq1/n\bigsum_{v\in{V}}x_{v,k}\forall{k}\in{[n]}}

