output structure from [getWaveformsFromSamples.m](), 9 fields

## **1. clust_ID**
n_cluster x 1 array of cluster ID under the format _1000* tet number + kwik cluster ID_

## **2. converted_ID**
n_cluster  x 1 array: cluster ID under the format 1 to N

## **3. samples**
n_cluster x [n_samples x 1] array: samples (doubles, and not seconds!)

## **4. meanWaveform**
n_cluster x [4 (channels) x 48 samples] array: average waveform (mean substracted?). This assumes you have run klustakwik with the settings of extract_s_before=24 samples, and extract_s_after=24 samples

## **5. stdWaveform**
n_cluster x [4 (channels) x 48 samples] array: standard deviation of mean waveform. This assumes you have run klustakwik with the settings of extract_s_before=24 samples, and extract_s_after=24 samples

## **6. nWaveform**
n_cluster  x 1 array: number of waveforms extracted per cluster

## **7. half_width**
n_cluster  x 1 array: half-width in seconds for **negative ** waveforms

## **8. max_peak**
n_cluster  x 1 array: location of peak of spike in samples, usually negative because mid-point of 48 samples is 0?

## **9. max_peak_CS**
n_cluster  x 1 array: CSC file where max peak was detected