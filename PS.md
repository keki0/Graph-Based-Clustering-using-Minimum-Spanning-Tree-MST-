Problem Statement : Graph-Based Clustering using Minimum Spanning Tree (MST) 

Syllabus mapping: Graph-based clustering, clustering with Minimum Spanning Tree
Objective: Implement MST-based clustering and compare it with a standard partitioning method. 

Dataset (link): 

Iris Dataset (UCI): 

https://archive.ics.uci.edu/dataset/53/iris  

Problem Statement 

You are building a clustering module for a data analytics toolkit. For a given dataset, you must perform graph-based clustering using an MST: 

Build a complete weighted graph using pairwise distances 
Construct the Minimum Spanning Tree 
Form clusters by removing the (k−1) most expensive edges 
Then compare this result with K-Means clustering. 

Expected Input 

iris.csv (features only; ignore labels for clustering) 
Example: 
python task2_mst_clustering.py --data iris.csv --k 3 --distance euclidean 

Expected Output 

Cluster labels for MST method: 
mst_clusters.csv (SampleId, ClusterLabel) 
Cluster labels for K-Means method: 
kmeans_clusters.csv 
Comparison report: 
silhouette score for both methods 
brief note: where MST clustering performs better/worse than K-Means 
Mandatory Tasks / Deliverables 

Implement MST via Kruskal/Prim (library allowed but document it) 
Support at least one distance metric 
Provide a short explanation (8–10 lines) of why MST can capture non-spherical clusters 