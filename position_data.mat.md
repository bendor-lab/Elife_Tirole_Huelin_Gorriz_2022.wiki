struct output of [process_positions_PRE.m]() with 5 fields

## **1. linear**
7 x n_mazes struct: <br/>
    * **cropped_indices**: 1 x n_timestamps_per_maze array of indices when the animal is on this track as selected during cleaning <br/>
    * **cropped_logical**: 1 x n_timestamps_whole_session logical array, 1 is when animal is on this track as selected during cleaning, 0 otherwise. discarded positions are then interpolated across <br/>
    * **track_mask_x**: 1 x n_pixel of x coordinates from linearisation in 2D (xy plot output will be a line) <br/>
    * **track_mask_y**: 1 x n_pixel of y coordinates from linearisation in 2D  <br/>
    * **branch_type**: 'mono' or 'multi' as input during cleaning <br/>
    * **length**: double, track length in meters <br/>
    * **cm_per_pixel**: double, conversion from pixel to cm based on track length and track mask <br/>

## **2. clean**
4 fields. these are interpolated after cleaning to cover the full range of timestamps <br/>
    * **t**: 1 x n_timestamps_whole_session array, in seconds <br/>
    * **x**: 1 x n_positions array, in pixels <br/>
    * **y**: 1 x n_positions array, in pixels <br/>
    * **index**: 1 x n_selected_indices array (sub-selection of timestamps after cleaning) <br/>

## **3. all_cropped_indices**
1 x n_selected_indices of all tracks across session

## **4. sleep**
4 fields. non interpolated after cleaning <br/>
    * **x**: 1 x n_sleep_x_positions array <br/>
    * **y**: 1 x n_sleep_y_positions array <br/>
    * **t**: 1 x n_sleep_timestamps array, in seconds <br/>
    * **index**: 1 x n_sleep_indices array <br/>

## **5. interpolated_indices**
n_indices x 1 array: those are the indices that were interpolated in position.clean.x/y/t after they were cleaned




