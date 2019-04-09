# DFS(Depth first search)
V: node E: edge
 function DFS((V,E))
mark each node in V with 0
count <- 0
for each in V do
   if v is marked with 0 then 
       DFSExplore(V)


function DFSExplore(v) 
   count count + 1 
   mark v with count 
   for each edge (v, w) do
      if w is marked with 0 then 
         DFSExplore(w)

**use a stack to store the node **