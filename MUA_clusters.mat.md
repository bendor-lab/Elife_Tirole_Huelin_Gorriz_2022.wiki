output from [process_clusters.m]()
## **1. spike_times**
n x 1 array of spike timestamps
## **2. spike_id**
n x 1 array of spike ids corresponding to _1000 * tet number + cluster id_
## **3. time_bins_edges**
1 x n array of timestamps corresponding to edges of time bins used to calculate MUA activity (1ms steps)
## **4. zscored**
1 x n array of zscored MUA activity calculated as the zscore of the smoothed (gaussian kernel 10ms/41samples & 2 std width/alpha) histcount of MUA spike_times
## **5. time_bins**
center of time bins (1ms time step)