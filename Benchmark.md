## Java Vs Python

Since in Ex2 I used the most simple solution of just searching each possible route that originates at node src, my other algorithms got affected by it, as such it is almost worthless to even try and compare ex2 an ex3, that said, I will add the results I have gotten from running multiple graphs of various sizes in ex3

These results can be found under benchmark/python_out.csv


### Running the benchmark

The benchmark can be run using benchmark.py

The parameters for the benchmarks are in benchmark/params.txt, the format is as follows 

json / (node1,node2) (node1,node2) (node1 node2)... / (node1,node2,....) (node1,node2,...)

The first segment is the JSON file that is being targeted in benchmark/graphs, the second segment is node pairs to run shortest_path on and the third segment is node lists to run TSP on 
 

### pc specs:

intel i5-7600k CPU

16 GB DDR 4 RAM running at 2133MHz

