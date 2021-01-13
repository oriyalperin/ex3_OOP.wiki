create a graph -
  for example: we want graph named g:
               g = DiGraph()
add nodes -
  for example: we want to add node with key number 5.
                 g.add_node(5)
               we want to add node with key number 10 and position. pos includes 3 varibales in double type.
`                 pos = [3.5 , 24.7 , 0.0]`
                 `g.add_node(5 , pos)`
               # note: key is unic and tring to add two nodes with the same key, will add just the first node.
add edges -
  for example: we want to add edge from node with key number 5 and node with key number 10. we have to enter a positive weight of the edge.
               in this case the weight = 3
                 g.add_edge(5,10,3)






