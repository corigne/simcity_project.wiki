#### z_list population

The list population is fairly straightforward. Though z_list is something of a misnomer as the members of a z_list are vectors. Each vector in the z_list represents an ordered list of populated pointer objects. Using vectors over lsits gives us random access ability and allows us to use more than just iterative sorting techniques.

The z_list passed as an argument is populated from the Map, also passed in, by iterating every zone in the Map's 2D vector. For each residential, industrial, and commercial zone in the Map, a populated pointer is dynamically cast and pushed back to the corresponding vector in the z_list.