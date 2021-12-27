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