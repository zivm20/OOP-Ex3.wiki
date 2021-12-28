### Loading the desired graph

make sure that your desired graph is saved as a JSON file and is located inside the data folder
run the command 'python Ex3.py <desired JSON file>'
For example, if I want to load diamond.json I would run the following command
python Ex3.py diamond.json

### controls

**r**-resets selection of nodes

**p**-click and select 2 nodes, the program will highlight the fastest route between them and print the length of the route, click again to reset the selection

**t**-click and select 2 or more nodes, when done click again and the program will highlight the best route received from the TCP algorithm and print the length of the route

**c**-highlight center point on graph and print the min-maximum distance