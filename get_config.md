This function gets the in-house tracertools-format config dictionary for a given datastack. These configs are similar to the metadata available from a datastack's publisher with the [get_cave_stack_info](https://github.com/jaybgager/tracertools/wiki/get_cave_stack_info) function, but created specifically for this package with standardized structure and terminology designed for proofreading-related tasks. Used by many of the other functions in this package. Not all CAVE-hosted datastacks are currently supported. For a list of currently-supported datastacks, use the [get_supported_configs](https://github.com/jaybgager/tracertools/wiki/get_supported_configs) function. 

**Arguments:**
* `datastack` (string, mandatory)
  * the name of the CAVE datastack you want the config for
  * this name is identical to the one used by the datastack's publisher

**Returns:**
* `config` (dictionary)
  * the config dictionary for the requested datastack

## Config Keys
Each config dictionary will have the following keys:

### dataset_name
The name of the datastack's dataset.

### alignment_name
The back-end name of the datastack's alignment used in programmatic lookups and analysis. Usually all lowercase.

### alignment_display_name
The public-facing name of the datastack's alignment used for written materials. Often similar to alignment_name but with capitalization included.

### alignment_id
The official CAVE id number for the datastack's alignment as an integer.

### alignment_description
The official description of the datastack's alignment as given by its publisher, if one exists.

### datastack description
The official description of the datastack as given by its publisher, if one exists.

### resolution
The dimensions in nanometers used by the datastack's default viewer for a single [voxel](https://github.com/jaybgager/tracertools/wiki/glossary#voxel). For a more detailed description, see the [glossary entry](https://github.com/jaybgager/tracertools/wiki/glossary#resolution).

### volume_size
The overall dimensions in voxels of the volume for the datastack's segmentation.

### min_coord
The minimum coordinate of the datastack's segmentation. Usually [0,0,0], but some datastacks may use an offset minimum for alignment with other data sets.

### max_coord
The maximum coordinate of the datastack's segmentation.

### center_coord
The coordinates of the centerpoint of the datastack's segmentation.

### em_source_url
The address where the electron microscope images used for the 2D layer in neuroglancer are hosted. This address can be pasted into the `source` field of a neuroglancer image layer to view the corresponding EM image stack, provided the user has read access.

### seg_source_url
The address where the chunkedgraph-linked segmentation is hosted. This address can be pasted into the `source` field of a neuroglancer segmentation layer to load the corresponding segmentation in both 2D and 3D, provided the user has read access.

### skeleton_source_url
The address where the precomputed cache of segment skeletons for this datastack is stored, if one exists.

### synapse_table_name
The name of the official synapse table for this datastack, if one exists. Can be used with `get_cave_table` and `get_cave_table_info` functions.

### syn_pre_coord_col
The name of the column in the synapse table that contains the point coordinates associated with the presynaptic side of a given synapse annotation. Useful when automating the process of adding synapses to a programmatically-generated link.

### syn_post_coord_col
The name of the column in the synapse table that contains the point coordinates associated with the postsynaptic side of a given synapse annotation. Useful when automating the process of adding synapses to a programmatically-generated link.

### syn_pre_seg_col
The name of the column in the synapse table that contains the segment ID associated with the presynaptic side of a given synapse annotation. Useful when automating the process of adding segment-linked synapses to a programmatically-generated link.

### syn_post_seg_col
The name of the column in the synapse table that contains the segment ID associated with the postsynaptic side of a given synapse annotation. Useful when automating the process of adding segment-linked synapses to a programmatically-generated link.

### syn_pre_sv_col 
The name of the column in the synapse table that contains the supervoxel ID associated with the presynaptic side of a given synapse annotation.

### syn_post_sv_col
The name of the column in the synapse table that contains the supervoxel ID associated with the postsynaptic side of a given synapse annotation.

### syn_nt_col
The name of the column in the synapse table that contains the most likely neurotransmitter prediction for a given synapse, if one is available. Methods for predicting neurotransmitters may vary from one datastack to another.

### syn_cleft_score_col
The name of the column in the synapse table that contains the cleft score calculation for a given synapse, if one is available. Often used as a rough metric for how reliable the automated detection of a given synapse is.

### cell_info_table_name
The name of the information table for known cells in a datastack, if one exists.

### soma_table_name
The name of the table for detected somas / cell bodies, if one exists.

### proofreading_table_name
The name of the table containing a list of all neurons and their current proofreading status, if one exists. Format may vary.

### proofreading_table_seg_col
The name of the column in the proofreading table corresponding to the ID of a given segment, if one exists. Useful for segment-ID-based lookup.

### proofreading_table_status_col
The name of the column in the proofreading table corresponding to the proofreading status of a given segment, if one exists.

### local_server_url**\
The address of the local server for the backend data of this datastack. Will often be used in the construction of segmentation and skeleton host urls.

### viewer_site_url
The base address of the version of neuroglancer this datastack is built to work with.

### main_stack_mesh_url
The address where the volume containintg the overall mesh encompassing a whole datastack is hosted, if one exists. These are usually formatted as precomputed static meshes.

### neuropil_mesh_url*\
The address where the volume containing any neuropil meshes are hosted, if one exists. These are usually formatted as precomputed static meshes.

### default_view_point
A list of point coordinates for the tracer-chosen default focal point used when generating neuroglancer links programmatically. Often close to the center of the overall 3D mesh.

### default_zoom_2d
A float or int value for setting the tracer-chosen default 2D/EM viewer zoom level when constructing programmatically-generated neuroglancer links.

### default_zoom_3d
A float or int value for setting the tracer-chosen default 3D viewer zoom level when constructing programmatically-generated neuroglancer links.

### default_angle_3d
A list of 4 float or int values for setting the tracer-chosen default 3D viewer angle when constructing programmatically-generated neuroglancer links.

### shortlink_server_url
The address for the link-shortening state service to compress the default full neuroglancer url into shortlinks pointing to saved states that are more usable with common messaging services which impose character limits, if one exists for this datastack.

### swamp_source_url
The address for the tracer-created legacy-format neuroglancer volume containing a single precomputed single-resolution unsharded static mesh with multiple bodies covering all the known ptaches of rough data in a given datastack. Such areas are referred to as "swamps" because they're muddy and difficult to navigate. Useful for triaging lists of segments during proofreading with the `calc_seg_mesh_intersect` function. Used by the `triage_segs` function for this purpose. These maps are living documents that may be updated at any time during the life of a datastack as new swamps are found or meshing techniques are improved.

### Unique Config Entries
Some datastacks may also have their own unique config entries to suit the needs of the project. Common examples are host urls for the segmentations or meshes of other datastacks that have been aligned for comparison purposes, custom mesh hosting urls for specific structures like nerve bundles, or precomputed annotation layers for synapses, nuclei, organelles, or other structures.

## Example
The code below gets the config dictionary for the `brain_and_nerve_cord` datastack.

INPUT:
```
import tracertools as tt

config = tt.get_config(
    datastack = "brain_and_nerve_cord",
)

print(config)
```

OUTPUT:
```
{
    'cell_info_table_name': 'cell_info',
    'default_angle_3d': [0, 1, 0, 0],
    'default_view_point': [125563, 118181, 2850],
    'default_zoom_2d': 4.12,
    'default_zoom_3d': 360849,
    'em_source_url': 'precomputed://gs://seunglab_lee_fly_cns_001_alignment/aligned/v0',
    'local_server_url': 'https://cave.fanc-fly.com',
    'main_stack_mesh_url': 'precomputed://gs://lee-lab_brain-and-nerve-cord-fly-connectome/region_outlines',
    'manc_seg': 'precomputed://gs://lee-lab_brain-and-nerve-cord-fly-connectome/imported_meshes/manc_v1.2.1_meshes_elastix_tpsreg_240721',
    'neuropil_mesh_url': None,
    'proofreading_table_name': 'backbone_proofread',
    'proofreading_table_seg_col': 'pt_root_id',
    'proofreading_table_status_col': 'proofread',
    'resolution': [4, 4, 45],
    'seg_source_url': 'graphene://middleauth+https://cave.fanc-fly.com/segmentation/table/wclee_fly_cns_001',
    'shortlink_server_url': None,
    'skeleton_source_url': 'precomputed://https://cave.fanc-fly.com/skeletoncache/api/v1/brain_and_nerve_cord/precomputed/skeleton',
    'soma_table_name': None,
    'swamp_ids': [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11],
    'swamp_source_url': 'https://c10s.pni.princeton.edu/tracers/swamps/banc/main|neuroglancer-precomputed:',
    'syn_cleft_score_col': None,
    'syn_nt_cols': None,
    'syn_post_coord_col': 'post_pt_position',
    'syn_post_seg_col': 'post_pt_root_id',
    'syn_post_sv_col': 'post_pt_supervoxel_id',
    'syn_pre_coord_col': 'pre_pt_position',
    'syn_pre_seg_col': 'pre_pt_root_id',
    'syn_pre_sv_col': 'pre_pt_supervoxel_id',
    'synapse_table_name': 'synapses_v2',
    'viewer_site_url': 'https://spelunker.cave-explorer.org/',
    'volume_size': [262144, 294912, 7010]
}
```

>[!NOTE]
>This output was generated on 2026/09/30 and may look different when run in the future. As you can see, not all the attributes have values for any given datastack. This will vary from stack to stack and is based on what the publisher has made available.