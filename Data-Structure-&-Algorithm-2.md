# DFS(Depth first search)
```
**V: node E: edgefunction DFS((V,E))**
mark each node in V with 0
count <- 0
for each in V do
   if v is marked with 0 then 
       DFSExplore(V)


function DFSExplore(v) <br/>
   count count + 1 <br/>
   mark v with count <br/>
   for each edge (v, w) do<br/>
      if w is marked with 0 then <br/>
         DFSExplore(w)<br/>
```

V: node E: edgefunction DFS((V,E))
mark each node in V with 0
count <- 0
for each in V do
   if v is marked with 0 then 
       DFSExplore(V)


function DFSExplore(v) <br/>
   count count + 1 <br/>
   mark v with count <br/>
   for each edge (v, w) do<br/>
      if w is marked with 0 then <br/>
         DFSExplore(w)<br/>
 

**use a stack to store the node**<br/>
Can be depicted by a DFS tree<br/>
the DFS forest is the DFS tree with back edge(each node link with its ancestors)<br/>
Time complexity <br/>
The time complexity depends on the data structure used to depict graph <br/>
* When using the adjacency matrix <br/>
need to  visit each node except themselves (in the worst case) Which means event place except the diagonal <br/>
the dimension of the matrix is V so the time complexity in this circumstance i$$ x_{ij}^2\quad \sqrt{x}\quad \sqrt[3]{x} 

