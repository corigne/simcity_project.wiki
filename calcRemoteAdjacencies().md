#### Remote Adjacency Calculation

Remote adjacency calculation is a bit more complex than local adjacencies. The function is recursive. There are two functions, the recursive BFS populating the adjacency lists, and the main remote adjacency function, which sets up for the recursive call and populates the remote adjacencies accordingly. There are four significant steps to how this function works.

In the remote adjacency function:

1. Set up a discovery queue, a truth map for discovered nodes, and temporary adjacency lists to be passed to the zoneBFS function, which is called.

2. After the zoneBFS function returns from the base case, the adjacency lists are populated. If the current node is industrial, the residential pointer list is set using the zone's industrial mutator for residential adjacencies. If the zone is a commercial zone, residential and industrial adjacencies are passed to the appropriate mutators.

For the zoneBFS recursive function:  

1. Base case: if there are no more zone pointers in the discovery queue. When the function returns, the passed-in adjacency lists have been populated correctly, and the logic is handed back from 

2. Normal case: Not including the origin, if the current zone in the discovery queue is an industrial zone, push a dynamically cast industrial pointer of the current zone to the temporary list of industrial pointers. The same is done for residential zones. Then, for the current zone, all adjacent zones are checked for valid neighbors, and if not already discovered, added to the discovery queue and then set as discovered on the truth map.