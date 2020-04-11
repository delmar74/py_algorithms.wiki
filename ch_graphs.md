## Create graphs

```python
n = 10     # number of nodes
edges = [(0,1), (0,2), (1,3),(3,4)]     # edges
m = len(edges)    # number of edges

g = [set() for _ in range(n)]        # graph
for i in range(m):
  v1, v2 = edges[i][0], edges[i][1]
  g[v1-1].add(v2-1)
  g[v2-1].add(v1-1)
```