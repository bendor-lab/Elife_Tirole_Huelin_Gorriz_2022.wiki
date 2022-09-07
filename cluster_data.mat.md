struct containing 3 fields, output of [extract_spikes_samples.m or extract_spikes_samples_phy.m]()
<br/> [extract_kwik_file_MT.m]() is required
## 1. <b> spikes </b> 
* SUA: n spikes x 2: cluster id, timestamps (in seconds). cluster if is defined as _1000 * tet_number + cluster_number_
* MUA: n spikes x 2: cluster id, timestamps (in seconds). cluster if is defined as _1000 * tet_number + cluster_number_

## 2. <b> extracted_clusters </b>
* TT<sub>**n**</sub>: list of tetrodes with MUA or SUA extracted. 
    * SUA_clusters: n spikes x 1: cluster_ids of classified single units for this tetrode, needed for [getWaveformsFromSamples.m]()
    * MUA_clusters: n spikes x 1: cluster_ids of classified multi-units for this tetrode, needed for [getWaveformsFromSamples.m]()

## 3. <b> session </b>
name of folder where the spikes were extracted from