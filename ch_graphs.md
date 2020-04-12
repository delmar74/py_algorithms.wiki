## Create graphs

```python
n = 10     # number of nodes
edges = [(1,2), (1,3), (3,4),(4,5)] ]     # edges (nodes from 1 to 10)
m = len(edges)    # number of edges

g = [set() for _ in range(n)]        # graph
for i in range(m):
  v1, v2 = edges[i][0], edges[i][1]
  g[v1-1].add(v2-1)                     # change nodes (from 0 to 9)
  g[v2-1].add(v1-1)

print(g)  # index - nodes, value - connected nodes
# [{1, 2}, {0}, {0, 3}, {2, 4}, {3}, set(), set(), set(), set(), set()]
```

![Graph](https://github.com/delmar74/py_algorithms/blob/master/graph.png)
