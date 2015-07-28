The base class for all clustering methods is Cluster, found in clustering.py.

There is just one param for the Cluster constructor:

shape
* what shape this clustering algorithm is responsible for. If you wan to have two different shapes use the same clustering algorithm, you need to create two different instances of that clustering class.

Below are the shapes we currently handle and what their corresponding default clustering algorithm is.

1. point - agglomerative.Agglomerative

2. circle - agglomerative.Agglomerative

3. ellipse - agglomerative.Agglomerative

4. rectangle - blob_clustering.BlobClustering

5. line - agglomerative.Agglomerative

The main function to call to cluster a bunch of markings is \__aggregate__() which takes one param

raw_markings
* raw markings as given by \__sort_annotations__

\__aggregate__ loops through every task and shape combination and  for every combination calls \__inner_fit__. This is the function that all the different clustering algorithms must actually implement.

