every Node consists of these elements:
key (int) - node id
info (String) - for dijstra and dfs algos
pos (array of 2 integers) - for ploting the graph
weight (float) - for dijstra algo
src neighbors (dict) - to know nodes neibors
dest neighbors (dict) - for Tarjans strongly cnnected components because directed weighted graph

main methods are:
getters and setters
has_Ni - checks if has neighbors at all
add & remove node - from & to neighbor lists