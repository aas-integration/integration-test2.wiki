## Clustering: Kmeans algorithm

**Problem:** You are given *N* documents (e.g., fully qualified class names), *M* terms that occur in those documents, and the distance *d(u, v)* between two documents. *d(u,v)* is the Euclidean distance and determines how similar two things are. Each document is a d-dimensional real vector consisting of _tf_idf_ scores, which are scores that rank the importance of terms in a document.      

Our goal is to partition those *N* documents into _k_ (_<= N_) sets so as to minimize the total sum of the squared Euclidean distance of every point to its corresponding cluster centroid (within-cluster "nearest" mean). The _k_ is calculated using this formula: _k = floor(sqrt(N))_ 

**Idea**:

1. Randomly choose _k_ documents as seeds, one per cluster.
2. Create initial clusters based on these seeds
3. Iterate, repeatedly reassign documents to different clusters to improve the overall clustering. This reassignment of documents to clusters is based on the distance to the current cluster centroids. 
4. Stop when clustering converges or after a fixed number of iterations. 
 
The final result is a list _KC_ of _k_ document clusters. 

## label recommendation

Two approaches:

1. Same as [Kruskal + Text Processing approach](MSTApproach).
2. Based on Latent Semantic Indexing (LSI)

### Application of Latent Semantic Indexing (LSI)

Let _C_ (e.g., "FooBar", "FooOk", "FooPen") be a given cluster produced by the Kmeans algorithm,  and _W_ the set of words considered to be the most typical words in our project corpus. The following set of steps describes how labels are recommended for the cluster _C_.

**Problem**: Use LSI to rank words for the cluster _C_. 

1. Set document weights (based of tf_idf) and then construct the document-term matrix _A_ (based on _KC, and W_) and query matrix _Q_.
2. (Using SVD) Decompose matrix _A_ and then find matrices _U_ (unitary matrix), _S_ (diagonal matrix), and _V_ (complex unitary matrix), where _A = U * S * V^T_  
3. Implement a rank _k_ approximation by keeping the first _k_ columns of _U_ and _V_ and the first _k_ columns and rows of _S_. This will result in _U_k, S_k, and V{_k}^T_ matrices. _k_ is calculated using: _k = floor(sqrt(RowsCount(A)))_
4. Find the new term vector coordinates in this reduced _k_-dimensional space. Rows of _V_ hold eigenvector values. These are the coordinates of individual term vectors.
5. Find the new query vector coordinates in the reduced _k_-dimensional space:_q = Q^T * U_k * (S_k)^-1_ 
6. Rank terms in decreasing order of query-term cosine similarities. 

The final step will result in a list of terms or labels our graph-relabeling algorithm can use.
