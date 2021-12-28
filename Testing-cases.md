### Our testing graphs

* diamond.json: A simple connected graph that has 4 edges with all the same weight, the main use of this graph is to test the center algorithm.
[[https://github.com/zivm20/OOP-Ex3/blob/main/figures/diamond.jpg|alt=diamond]]
* not_connected1.json: A graph containing 2 sub-graphs such that only 1 is connected and both don't share an edge.
[[https://github.com/zivm20/OOP-Ex3/blob/main/figures/not_connected1.jpg|alt=not_connected1]]
* not_connected2.json: Similar to not_connected1 but has an edge from node 6 to node 0.
[[https://github.com/zivm20/OOP-Ex3/blob/main/figures/not_connected2.jpg|alt=not_connected2]]
* 2-5-4faster.json: A connected graph such that the weight of the edge (2,4) is higher than the sum of the weights of edges (2,5) and (5,4), this will mainly help us test the fastest path algorithm and tsp.
[[https://github.com/zivm20/OOP-Ex3/blob/main/figures/2-5-4faster.jpg|alt=2-5-4faster]]
* 2-5-4faster_notConnected.json: This graph is similar to 2-5-4faster but it has another node 7 that is isolated.
[[https://github.com/zivm20/OOP-Ex3/blob/main/figures/2-5-4faster_notConnected.jpg|alt=2-5-4faster_notConnected]]


### Testing methods

Since GraphAlgo uses many methods from DiGraph, I decided that there is no need to create extra testing methods to test DiGraph since the methods used to test GraphAlgo are based on the fact that the methods in DiGraph work.

* test_load(): Tests the load function from GraphAlgo, it also tests v_size() and e_size() methods of DiGraph when using str(DiGraph), and also tests all_in_edges_of_node(int) and all_out_edges_of_node(int) when using str(DiGraph.get_all_v()) since they are both based on each Node parents and children fields in the graph
* test_save(): Mainly to test the save function from GraphAlgo, also tests that we save changes made to the graph. I decided to also test the remove_edge(int,int), add_edge(int,int,float), remove_node(int), add_node(int,tuple) methods of DiGraph here (detailed explanation about each test can be found as comments).
* test_center(): Used to test centerPoint() algorithm of GraphAlgo, also tests isConnected(), dfs(int:bool) and all_pairs_shortest_path()
* test_TSP(): Used to test TSP(List[int]) algorithm of GraphAlgo, also tests TSP_recursive(int,List[int])
* test_ShortestPath(): Used to test shortest_path(int,int) algorithm of GraphAlgo, also tests generate_shortest_path(List[int],int) and add_next_nodes(List[dict],int)