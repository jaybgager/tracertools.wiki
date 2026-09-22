The tracertools package is a collection of Python functions designed to streamline common tasks for connectomics researchers, particularly those related to the proofreading process.

## Terminology
The [Glossary](https://github.com/jaybgager/tracertools/wiki/glossary) page contains explanations of common connectomics, programming, and mathematical terms used in this wiki.

## Installation

### Installing from Github

1. Open a terminal and navigate to the directory where you want the tracertools package to be stored.
2. Run the code 
```
git clone https://github.com/jaybgager/tracertools.git
``` 
to make a local copy of the package at the location you navigated to in step one. This will create a folder named `tracertools` that's linked to the GitHub repository in the location you were in when you ran the `clone` command.
3. In the terminal, navigate one folder down, so that you're in the top-level folder of the `tracertools` package by running the command
```
cd tracertools
```
4. In the terminal, run the command
```
pip install -e .
```
It may take a minute to run. This will tell Python's default installer, pip, to add the folder you're currently in to its list of importable packages. The `-e` modifier causes this installation to be "editable", meaning that if you make changes to the code stored in the `tracertools` folder, they'll take effect when you import the tracertools package into a Python script. This is important for keeping the package up-to-date, so you don't have to reinstall it every time there are changes. This also lets you experiment with modifying the tools to meet your own needs. The `.` at the end just tells pip to install everything at the current directory location.

Now whenever you need to use a tracertools function, you can simply import it like any other package using the
```
import tracertools
```
in any Python script. Then, when you want to use a function, you add `tracertools.` in front of it. For example, if you wanted to use the `get_current_seg_ids` function on a couple segment IDs in the main BANC datastack, you would use the following code:

```
import tracertools
fresh_ids = tracertools.get_current_seg_ids(
    datastack="brain_and_nerve_cord",
    seg_ids=[720575941586154052,720575941429544111]
)
```

You can also use an alias when importing the package; "tt" is a common choice. In that case, the above code would be modified slightly to look like this:

```
import tracertools as tt
fresh_ids = tt.get_current_seg_ids(
    datastack="brain_and_nerve_cord",
    seg_ids=[720575941586154052,720575941429544111]
)
```

### Installing From the Python Package Index (PyPI)
!!! THIS INSTALLATION GUIDE IS A PLACEHOLDER AND DOESN'T CURRENTLY WORK !!!\
!!! THE TRACERTOOLS PACKAGE WILL BE ADDED TO THE PYTHON PACKAGE INDEX (PYPI) SOON !!!

To install the tracertools package, open a terminal window and ensure that the python environment you want to install it in is active. 

For example, if you're using the base virtual environment (venv) for anaconda you would use the following command:
```
conda activate base
```
Then use pip to install the package from the Python Package Index (PyPI), like so:
```
pip install tracertools
```

## Function Summaries
Below are brief descriptions of each function in the tracertools package. For detailed guides on what each function can do and how to use them (with examples), click their links.

* [bucket_convert_colons](https://github.com/jaybgager/tracertools/wiki/bucket_convert_colons) - utility function that converts filenames that include colons to Windows-safe alternative and back
* [bucket_copy_folder](https://github.com/jaybgager/tracertools/wiki/bucket_copy_folder) - copies a folder on a cloudfiles managed bucket from one location to another
* [bucket_delete_file](https://github.com/jaybgager/tracertools/wiki/bucket_delete_file) - deletes a file on a cloudfiles-managed bucket
* [bucket_delete_folder](https://github.com/jaybgager/tracertools/wiki/bucket_delete_folder) - deletes a folder and its contents on a cloudfiles-managed bucket
* [bucket_download_file](https://github.com/jaybgager/tracertools/wiki/bucket_download_file) - downloads a file from a cloudfiles-managed bucket
* [bucket_download_folder](https://github.com/jaybgager/tracertools/wiki/bucket_download_folder) - downloads a folder from a cloudfiles-managed bucket
* [bucket_move_file](https://github.com/jaybgager/tracertools/wiki/bucket_move_file) - moves a file on a cloudfiles-managed bucket from one location to another
* [bucket_rename_file](https://github.com/jaybgager/tracertools/wiki/bucket_rename_file) - renames a file on a cloudfiles-managed bucket
* [bucket_upload_file](https://github.com/jaybgager/tracertools/wiki/bucket_upload_file) - uploads a file to a specified location on a cloudfiles-managed bucket
* [bucket_upload_folder](https://github.com/jaybgager/tracertools/wiki/bucket_upload_folder) - uploads a folder and all its contents to a specified location on a cloudfiles-managed bucket
* [calc_3d_distance](https://github.com/jaybgager/tracertools/wiki/calc_3d_distance) - calculates the distance between two point coordinates in 3D
* [calc_avg_point_coords](https://github.com/jaybgager/tracertools/wiki/calc_avg_point_coords) - calculates the average coordinates of a list of 3D points
* [calc_bbox_corners_from_center](https://github.com/jaybgager/tracertools/wiki/calc_bbox_corners_from_center) - calculates the 3D coordinates for the corners of a bounding box based on a centerpoint and size
* [calc_line_triangle_intersect](https://github.com/jaybgager/tracertools/wiki/calc_line_triangle_intersect) - determines the intersection point, if any, of a line and a triangular plane in 3D space
* [calc_seg_mesh_intersect](https://github.com/jaybgager/tracertools/wiki/calc_seg_mesh_intersect) - calculates the intersection points, if any, between the skeletons of a list of segments and the faces of a neuroglancer mesh
* [calc_skeleton_mesh_intersect](https://github.com/jaybgager/tracertools/wiki/calc_skeleton_mesh_intersect) - calculates the intersection points, if any, of a skeleton and a mesh
* [check_seg_freshness](https://github.com/jaybgager/tracertools/wiki/check_seg_freshness) - checks which segment IDs in a list are outdated
* [check_seg_proofread_status](https://github.com/jaybgager/tracertools/wiki/check_seg_proofread_status) - checks which segment IDs in a list are marked proofread in a datastack's official proofreading table
* [convert_coord_res](https://github.com/jaybgager/tracertools/wiki/convert_coord_res) - converts the coordinates of a point in 3D from one resolution to another
* [count_synapses](https://github.com/jaybgager/tracertools/wiki/count_synapses) - gets the number of synapses for each segment ID in a list, can return total or split into incoming/outgoing
* [count_user_sv_contribution](https://github.com/jaybgager/tracertools/wiki/count_user_sv_contribution) - counts the number of supervoxels each user contributed (added and removed) to a finished segment
* [get_anno_array_from_state_file](https://github.com/jaybgager/tracertools/wiki/get_anno_array_from_state_file) - gets a numpy array of point coordinates from a point annotation layer in a neuroglancer JSON state file
* [get_bones](https://github.com/jaybgager/tracertools/wiki/get_bones) - gets a numpy array of the endpoint coordinate pairs for each edge (bone) in a segment's skeleton
* [get_cable_lengths](https://github.com/jaybgager/tracertools/wiki/get_cable_lengths) - gets the cable lengths (sum of all the bone lengths) for a each segment in a list
* [get_cave_stacks](https://github.com/jaybgager/tracertools/wiki/get_cave_stacks) - gets a list of names for all the datastacks currently hosted through CAVE
* [get_cave_stack_info](https://github.com/jaybgager/tracertools/wiki/get_cave_stack_info) - gets the metadata for a specific CAVE datatack
* [get_cave_stack_tables](https://github.com/jaybgager/tracertools/wiki/get_cave_stack_tables) - gets a list of names for all the CAVE-hosted tables associated with a specific datastack
* [get_cave_table](https://github.com/jaybgager/tracertools/wiki/get_cave_table) - attempts to get an entire CAVE-hosted table as a Pandas DataFrame object but may truncate due to size limitations, mostly used to check header names and formatting
* [get_cave_table_info](https://github.com/jaybgager/tracertools/wiki/get_cave_table_info) - gets metadata for a specific CAVE-hosted table
* [get_config](https://github.com/jaybgager/tracertools/wiki/get_config) - gets the tracer-format config dictionary for a specific datastack
* [get_current_seg_ids](https://github.com/jaybgager/tracertools/wiki/get_current_seg_ids) - gets the best guess for the current IDs descended from a list of stale segment IDs using those with the highest proportion of the original supervoxels
* [get_json_state_from_url](https://github.com/jaybgager/tracertools/wiki/get_json_state_from_url) - gets a JSON state dictionary from a shortened neuroglancer share link for a CAVE-hosted datastack
* [get_mesh_triangles](https://github.com/jaybgager/tracertools/wiki/get_mesh_triangles) - gets an array of all the faces of a segment's mesh as trios of point coordinates of their vertices
* [get_original_seg_ids](https://github.com/jaybgager/tracertools/wiki/get_original_seg_ids) - gets a list of the IDs of all the original segments that have been incorporated into a current segment ID
* [get_roots_from_points](https://github.com/jaybgager/tracertools/wiki/get_roots_from_points) - gets a list of segment or supervoxel IDs at a list of point coordinates
* [get_seg_3d_volume](https://github.com/jaybgager/tracertools/wiki/get_seg_3d_volume) - gets the 3D volume of a segment ID in cubic micrometers, uses cached L2 node data
* [get_seg_changelog](https://github.com/jaybgager/tracertools/wiki/get_seg_changelog) - gets the changelog for a segment ID as a Pandas DataFrame object
* [get_seg_details](https://github.com/jaybgager/tracertools/wiki/get_seg_details) - gets the current seg ID, 3D volume in cubic micrometers, cable length, and synapse count for a list of seg IDs as a list of lists that can easily be fed into gsheet functions
* [get_seg_edits](https://github.com/jaybgager/tracertools/wiki/get_seg_edits) - 
* [get_seg_from_sv](https://github.com/jaybgager/tracertools/wiki/get_seg_from_sv) - 
* [get_seg_skeletons](https://github.com/jaybgager/tracertools/wiki/get_seg_skeletons) - 
* [get_svs_from_seg](https://github.com/jaybgager/tracertools/wiki/get_svs_from_seg) - 
* [get_supported_configs](https://github.com/jaybgager/tracertools/wiki/get_supported_configs) - 
* [gsheet_add_column](https://github.com/jaybgager/tracertools/wiki/gsheet_add_column) - 
* [gsheet_add_row](https://github.com/jaybgager/tracertools/wiki/gsheet_add_row) - 
* [gsheet_add_seg_details](https://github.com/jaybgager/tracertools/wiki/gsheet_add_seg_details) - 
* [gsheet_get_col_as_list](https://github.com/jaybgager/tracertools/wiki/gsheet_get_col_as_list) - 
* [gsheet_get_tab_as_df](https://github.com/jaybgager/tracertools/wiki/gsheet_get_tab_as_df) - 
* [host_ng_volume_locally](https://github.com/jaybgager/tracertools/wiki/host_ng_volume_locally) - 
* [make_anno_layer](https://github.com/jaybgager/tracertools/wiki/make_anno_layer) - 
* [make_bucket_volume_from_obj](https://github.com/jaybgager/tracertools/wiki/make_bucket_volume_from_obj) - 
* [make_color_list](https://github.com/jaybgager/tracertools/wiki/make_color_list) - 
* [make_edits_link](https://github.com/jaybgager/tracertools/wiki/make_edits_link) - 
* [make_local_volume_from_obj](https://github.com/jaybgager/tracertools/wiki/make_local_volume_from_obj) - 
* [make_mesh_from_points](https://github.com/jaybgager/tracertools/wiki/make_mesh_from_points) - 
* [make_mesh_from_points_experimental](https://github.com/jaybgager/tracertools/wiki/make_mesh_from_points_experimental) - 
* [make_ng_link](https://github.com/jaybgager/tracertools/wiki/make_ng_link) - 
* [make_objs_from_state_file](https://github.com/jaybgager/tracertools/wiki/make_objs_from_state_file) - 
* [make_point_cloud_from_state_file](https://github.com/jaybgager/tracertools/wiki/make_point_cloud_from_state_file) - 
* [make_volume_mesh_from_state_file](https://github.com/jaybgager/tracertools/wiki/make_volume_mesh_from_state_file) - 
* [make_volume_packaging](https://github.com/jaybgager/tracertools/wiki/make_volume_packaging) - 
* [triage_segs](https://github.com/jaybgager/tracertools/wiki/triage_segs) - 
* [visualize_skeletons](https://github.com/jaybgager/tracertools/wiki/visualize_skeletons) - 