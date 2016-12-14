# glib

## Алгоритмы на графах: обход в ширину, обход в глубину и алгоритм Дейкстры.

### BFS
`void bfs(const vector> & graph, const int start, vector & used, vector & distance, vector & parent)`

_**example:**_<br /> 
* `include "bfs.hpp"`
* `//...`
* `vector<vector<int>> graph(3);`
* `graph[0].push_back(1);`
* `int start = 0;`
* `vector<bool> used(3);`
* `vector<int> distance(3);`
* `vector<int> parent(3);`

* `bfs(graph, start, used, distance, parent);`

### DFS
`int dfs(const vector> & graph, const int start, vector & color, vector & time_in, vector & time_out, int start_time = 0)`

_**example:**_
* `include "dfs.hpp"`
* `//...`
* `vector<vector<int>> graph(3);`
* `graph[0].push_back(1);`
* `int start = 0;`
* `vector<int> color(3);`
* `vector<int> time_in(3);`
* `vector<int> time_out(3);`

* `dfs(graph, start, color, time_in, time_out);`

### Dijkstra
`void dijkstra(const vector>> & graph, const int start, vector & used, vector & distance, vector & parent)`

_**example:**_
* `include "dijkstra.hpp"`
* `//...`
* `vector<vector<pair<int, int>>> graph(3);`
* `graph[0].push_back({1, 5});`
* `int start = 0;`
* `vector<bool> used;`
* `vector<int> distance;`
* `vector<int> parent;`

* `dijkstra(graph, start, used, distance, parent);`