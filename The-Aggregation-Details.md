\__aggregate__() works as follows:

1. loads the raw markings/classifications with a call to self.\__sort_annotations__(workflow_id,subject_set,expert)

2. if there are any marking tasks, cluster the markings with a call to self.\__cluster__(raw_markings)

3. if there are any classifications tasks, classify with a call to self.\__classify__(raw_classifications,clustering_aggregations,workflow_id,gold_standard_clusters)

4. Merge the clustering and classification results.

5. If desired store the results to postgres, else return the results.

Note that classification includes classifying whether a cluster "exists" (true or false positive) and what tool the shape most likely corresponds to. So even if the workflow has only markings, classification may still happen. 