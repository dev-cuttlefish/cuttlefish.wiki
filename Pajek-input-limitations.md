Displaying Pajek files in cuttlefish has the restrictions defined in JUNG2.0:

If the edge constraints do not permit parallel edges, only the first encountered of a set of parallel edges will be read; subsequent edges in that set will be ignored. More restrictive edge constraints will cause vertices to be generated that are more time- and space-efficient. At the moment, only supports the part of the specification that defines:

-   vertex ids (each must have a value from 1 to n, where n is the number of vertices)
-   vertex labels (must be in quotes if interrupted by whitespace)
-   directed edge connections (single or list)
-   undirected edge connections (single or list)
-   edge weights (not compatible with edges specified in list form)

&gt; vertex locations (x and y; z coordinate is ignored) It does not support multiple edge weights. Here is an example format for a directed graph without edge weights and edges specified in list form:

`*vertices <# of vertices>`
`1 "a"`
`2 "b"`
`3 "c"`
`*arcslist`
`1 2 3`
`2 3`

Here is an example format for an undirected graph with edge weights and edges specified in non-list form:

`*vertices <# of vertices>`
`1 "a"`
`2 "b"`
`3 "c"`
`*edges`
`1 2 0.1`
`1 3 0.9`
`2 3 1.0`
