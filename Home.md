
# Welcome to Ex3 Project – weighted & directed Graph(python).

In this project we have only one package.

**Package src:**

>This package contains 3 Classes(one of them is an inner class) that give us the tools to build the weighted & directed Graph.

**_Class node_data_**

This class represents the vertex on the graph. those vertex called nodes. each node has his information which help us to build algorithms on the graph.
 each node also has his unique key (2 nodes can not have the same key). 

This class has some functions that give us the information of the given node, such as - `get_id()` , `get_weight()` , `get_info()` , `get_tag()` , `get_pos()` .

**_Class DiGraph - implements GraphInterface_**

This class represents the graph which have vertex and edges.
 The graph is using 3 Dictionary Data Structures.
one for the nodes in the graph.
one for all the edges *into* each node.
one for all the edges *from* each node.

This class offers functions to get information about the graph such as:
 `get_node()` , `v_size()` - how many nodes in the graph , `e_size()` - how many edged in the graph,
 `get_all_v()` - return a dictionary representing all the nodes in the graph,
 `all_in_edges_of_node(node id)` - return a dictionary representing all the edges *into* the given node id, 
 `all_out_edges_of_node(node id)` - return a dictionary representing all the edges *from* the given node id, 
`get_mc()` - return the number of changes that we made on the graph.
`add_edge(node id1 , node id2 , weight)` - create an edge from node id1 to node id2 with the given weight.
`add_node(id)` - add a new node to the graph with the given id. 
`remove_node(id)` - remove the node with the given id from the graph.
`remove_edge(node id1 , node id2)` - remove the edge from node id1 to node id2.

**_Class GraphAlgo - implements GraphAlgoInterface._**

This class represents the graph and the algorithms.
 This class offers us functions such as:
 `getGraph()` - return the graph we work on.  
 `save_to_json(file_name)` - Saves this weighted (directed) graph to the given file name - in JSON format.
 `load_from_json(file_name or file_path)` -  load a graph from JSON file to this graph.
`shortest_path(node id1 , node id2)` - return the shortest distance of the path
 and the actual path from node id1 to node id2 using Dijkstra's Algorithm.
 src--> n1-->n2-->...dest.
`connected_component(node id)` - return a list with nodes of the Strongly Connected Component(SCC) 
that node id1 is a part of.
1.we are going over all the *reachable* nodes in the graph and tag them.
2.we swap all the edges source and dest (reverse graph) and then do stage 1 again.
3.the SCC of this node contains all the nodes that we tagged on both directions(stage 1 and 2).

`connected_components()` - return a list of lists of all the Strongly Connected Component(SCC) in the graph.
`plot_graph()` - plots the graph.
1.add all the nodes to a dictionary.
2.pop random node from the dictionary and getting his SCC with `connected_component(this node id)` method.
3.we remove all the nodes that are inside this node SCC from the dictionary(if we found that node1 SCC's contains nodes 1,5,6
so we do not need to check the same method on nodes 5 and 6 because it is the same SCC.)
4.we stop when the dictionary is empty.

for more information about Dijkstra's Algorithm go to: https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm

we took those methods for a runtime check on python , java and networkX library(python).
the findings are: ![](https://github.com/koren508/ex3_oop/blob/master/runtimeFindings.png?raw=true)


😎 Enjoy!