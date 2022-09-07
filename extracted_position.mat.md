### position = output struct from [process_positions_POST.m](), 14 fields.

consists of [positions.mat](https://github.com/bendor-lab/analysis-pipeline/wiki/position_data.mat) plus 9 new fields:

## **6. t**
1 x n_timestamp array: super regular timestamps created as: _min(positions.timestamps):0.04:max(positions.timestamps)_, the camera being at 25Hz (1/25=0.04). min(positions.timestamps corresponds to start of recording on Neuralynx) in seconds.

## **7. sleepbox**
1 x n_timestamps array: NaNs where animal not in sleepbox, in seconds.

## **8. x**
1 x n_x_positions array: in pixels.]

## **9. y**
1 x n_y_positions array: in pixels.

## **10. v**
1 x n_speed array: in pixels/s.

## **11. v_cm**
1 x n_speed array: in cm/s, calculated by taking the average cm/pixel value of all tracks

## **12. cm_per_pixel**
double: average cm/pixel value across tracks

## **13. v_zscore**
1 x n_speed array: in pixel/s, zscore of position.v

## **14. jumps_removed_idx**
1 x n_track cell array: each cell is a 1 x jump_index array with the indices of removed jumps, indices are relative to position.clean.t(track_indices)
