output from [process_clusters.m]()
# **1. clusters**
* spike_id
    n x 1 array of cluster id corresponding to each spike from 1 to N clusters (no more relation to tetrode #)
* spikes_times
    n x 1 array of spike times (corresponding to spike_id)
* id_conversion
N clusters x 2 array: column 1 is from 1 to N, column 2 is corresponding _1000 * tet number + cluster id_
