>[!WARNING]
>PAGE UNDER CONSTRUCTION!

This function generates a neuroglancer link from various parameters. It's used by several other functions.


**Arguments:**
* `datastack` (string, mandatory)
  * the name of a tracertools config-supported datastack to use as the base of the link
  * for a list of datastacks with current config support, use the `get_supported_configs` function
  * to use a custom datastack and pass all info manually, set this to `None` (useful for working with unsupported stacks)
  * if using custom datastack, at least one layer must be passed with the `custom_layers` argument
MOVE TO CUSTOM LAYERS  * the [make_ng_layer_img](https://github.com/jaybgager/tracertools/wiki/make_ng_layer_img), [make_ng_layer_seg](https://github.com/jaybgager/tracertools/wiki/make_ng_layer_seg), and [make_ng_layer_anno](https://github.com/jaybgager/tracertools/wiki/make_ng_layer_anno) functions can all be used to create such layers, which must be passed as JSON-formatted dictionaries with keys specific to the viewer site / version of neuroglancer being used
* `seg_ids` (list of integers or strings, optional, default = None)
  * a list of segment IDs to select in the main segmentation layer
  * not compatible with custom datastacks, which should pass this info manually using the `custom_layers` argument
* `seg_opacity` (float, optional, default = 1.0)
  * sets the segmentation 3D opacity between 0.0 (invisible) and 1.0 (opaque)
  * this is useful for doing segment proofreading comparisons, where the old seg is set to red `#FF0000` and the proofread seg is set to cyan `#00FFFF` 
    * this causes the overlap to turn grey, showing added regions as cyan and removed regions as red
    * any pair of directly complementary colors can be used
  * not compatible with custom datastacks, which should pass this info manually using the `custom_layers` argument
* `seg_colors` (list of strings, optional, default = None)
  * a list of colors as string-format hexadecimal values to set the colors of the segments passed with the `seg_ids` argument
    * e.g. `seg_ids = [123, 456, 789]` and `seg_colors = ["#FF0000", "#00FF00", "#0000FF"]` would result in seg `123` being red, seg `456` being green, and seg `789` being blue
  * the length should match that of `seg_ids` list
    * if the list is shorter than seg_ids it will only recolor some of the segments, if longer the excess colors will be ignored
  * not compatible with custom datastacks, which should pass this info manually using the `custom_layers` argument
  * overrides the `tracer_colors` option
* `tracer_colors` (boolean, optional, default = False)
  * if set to `True`, will recolor the segments in the first segmentation layer using the tracer-curated color palette from the `make_color_list` function
  * overridden by the `seg_colors` argument if it's used
* `stack_mesh` (boolean, optional, default = False)
  * whether or not to include a segmentation layer of the whole stack mesh, if one exists
    * i.e. the mesh showing the 3D outline of the whole brain / tissue structure
  * not compatible with custom datastacks, which should pass this info manually using the `custom_layers` argument
* `stack_mesh_on` (boolean, optional, default = True)
  * whether or not the actual segment for the whole stack mesh is displayed / turned "on"
  * doesn't do anything if `stack_mesh` is set to `False`
  * not compatible with custom datastacks, which should pass this info manually using the custom_layers argument
* `layer_bboxes_on` (boolean, optional, default = True)
  * whether or not to show bounding boxes for all the image and segmentation layers
* `image_bbox_color` (string, optional, default = None)
  * passing a string-format hexadecimal value sets the color of the bounding box surrounding the image layer
  * e.g. "#FF0000" for red
  * not compatible with custom datastacks, which should pass this info manually using the `custom_layers` argument
* `seg_bbox_color` (string, optional, default = None)
  * passing a string-format hexadecimal value sets the color of the bounding box surrounding the segmentation layer
  * e.g. "#FF0000" for red
  * not compatible with custom datastacks, which should pass this info manually using the `custom_layers` argument
* `stack_mesh_bbox_color` (str, optional, default = None)
  * passing a string-format hexadecimal value sets the color of the bounding box surrounding the stack mesh layer if one is present
  * e.g. "#FF0000" for red
  * not compatible with custom datastacks, which should pass this info manually using the `custom_layers` argument
* `custom_layers` (list, optional, default = None)
  * allows you to pass in a list of JSON-format dictionaries for any custom layers you want to add
  * these can be created manually or with the `create_ng_layer_img`, `create_ng_layer_seg`, and `create_ng_layer_anno` functions
  * if using a custom datastack (i.e. `datastack` = None), you must pass at least one layer with this argument
* `turn_off_layers` (list of integers, optional, default = None)
  * any numbers passed in this list will turn the corresponding layers off by default
  * e.g. `[1, 3, 4]` would turn the visibility of the 1st, 3rd, and 4th layers off
  * overrides all other layer on/off toggles
* `view_coords` (list of integers, optional, default = None)
  * allows you to set the starting position of the viewer using volume-resolution xyz coordinates
  * default value of `None` uses the volume's centerpoint
* `zoom_2d` (integer, optional, default = None)
  * the zoom level of the 2D image panel
  * default value of `None` uses the datastack's default 2D zoom
  * default for a custom stack results in a zoom of `5`, which may be awkward for some stacks
* `zoom_3d` (integer, optional, default = None)
  * the zoom level of the 3D segmentation panel
  * default value of `None` uses the datastack's default 3D zoom
  * default for a custom stack results in a zoom of 10,000, which may be awkward for some stacks
* `angle_3d` (list of 4 floats or integers, optional, default = None)
  * the starting view angle of the 3D segmentation panel, expressed as a [quaternion](https://en.wikipedia.org/wiki/Quaternion)
  * each value should be between -1.0 and 1.0
  * default value of None uses stack default angle
  * default None with a custom stack results in [0.0, 0.0, 0.0, 1.0]
  * invalid quaternions will be normalized; for more info on this process, see the [quaternions](https://github.com/jaybgager/tracertools/wiki/quaternions) page of the wiki 
* `panel_layout` (string, optional, default = "xy-3d")
  * used to manually set which neuroglancer panels start visible
  * options include `xy`, `yz`, `xz`, `3d`, `xy-3d`, `yz-3d`, `xz-3d`, and `4panel-alt`
* `show_slice` (boolean, optional, default = False)
  * whether or not to show the 2D panel slice in the 3D panel
* `viewer_site` (string, optional, default = None)
  * used to override a datastack's default viewer (version of neuroglancer) by passing the hosting address of a different viewer
  * if the default value of `None` is passed with a custom datastack `https://spelunker.cave-explorer.org` will be used
* `viewer_resolution` (list of 3 integers, optional, default = None)
  * used to manually set the voxel dimensions of the viewer in nanometers per voxel
  * e.g. the `brain_an_nerve_cord` datastack uses [4, 4, 45] for the viewer resolution
  * default value of `None` will use a datastack's default resolution (this is recommended)
  * you must pass a value for this argument if using a custom datastack
* `bg_color_3d` (string, optional, default = None)
  * used to manually set the background color of the 3d panel by passing a hexadecimal value
  * e.g. "#FFFFFF" would result in a white background
  * the default value of `None` uses whatever viewer default is (usually black)
* `gpu_memory_limit` (int, optional, default = None):
  * used to manually set amount of GPU memory neuroglancer is allowed to use, in bytes
  * e.g. `1000000000` = 1 gigabyte of GPU memory
  * the default value of `None` uses whatever viewer's default is, often 1GB
  * higher limits (e.g. `4000000000`) may mitigate jumpiness or lag, but going too high may slow down other processes on your computer
* `system_memory_limit` (int, optional, default = None):
  * used to manually set amount of system memory (RAM) neuroglancer can use, in bytes
  * e.g. `1000000000` = 1 gigabyte of RAM
  * default value of `None` uses whatever viewer's default is, often 1GB
  * higher limits (e.g. `4000000000`) may mitigate jumpiness or lag, but going too high may slow down other processes on your computer
* `concurrent_chunk_requests` (int, optional, default = None)
  * the number of chunks that can be requested for downloading from a host source at once
  * increasing it may help alleviate 2D loading delays at the cost of increasing the burden on your internet connection and processors
  * default value of `None` uses viewer default, usually 100
* `adaptive_downsampling` (boolean, optional, default = True)
  * unclear exactly how this works
  * seems like it reduces 2D image and/or 3D mesh quality for chunks in areas not currently in the viewer
  * theoretically turning this off may cause lag, but in practice it doesn't appear to affect much
* `prefetching` (boolean, optional, default = True)
  * prefetching allows neuroglancer to preload chunks near the camera focal point in anticipation of movement
  * the cost is higher burden on RAM and internet connection
  * turning this off may help with movement lag when panning in 2D at the cost of more frequent loading during movement
* `long_url` (boolean, optional, default = False)
  * optional toggle to get the default long-form NG url as output instead of using a shortened link
  * automatically set to `True` for custom datastacks, which have no link shortening service
  * long urls may be too long to paste into common message client with character limits, particularly if they have many annotations
* `print_state` (boolean, optional, default = False)
  * if set to `True`, the final state dictionary used to build the url will print out
  * useful for troubleshooting
* `return_state` (bool, optional, default = False):
  * if set to `True`, the function will return the final state dictionary instead of the normal output url
  * useful for troubleshooting

**Returns:**
* `out_url` (string)
  * the final neuroglancer link

OR

* state (string)
  * if return_state is set to True, the function will return the state as a dictionary instead of a url
  * this can be useful when troubleshooting issues with data sources, formatting, etc.
  * also useful if you'd like to manually modify aspects of the state not covered by this function

## Examples

### Default Behavior

INPUT:
```
import tracertools as tt

ng_url = tt.make_ng_link(
    datastack = "brain_and_nerve_cord",
    seg_ids = [
        720575941441350235,
        720575941519923628,
        720575941703820762,
    ],
    stack_mesh = True,
)

print(ng_url)
```

OUTPUT:
```
https://spelunker.cave-explorer.org/#!middleauth+https://global.daf-apis.com/nglstate/api/v1/6639015473184768
```

### Custom Colors and Translucency

INPUT:
```
import tracertools as tt

ng_url = tt.make_ng_link(
    datastack = "brain_and_nerve_cord",
    seg_ids = [
        720575941473274509, # outdated version of 720575941441350235 #
        720575941524660200, # outdated version of 720575941519923628 #
        720575941565377335, # outdated version of 720575941703820762 #
        720575941441350235,
        720575941519923628,
        720575941703820762,
    ],
    seg_colors = [
        "#FF0000",
        "#FF0000",
        "#FF0000",
        "#00FFFF",
        "#00FFFF",
        "#00FFFF",
    ],
    translucent_seg = True,
)

print(ng_url)
```

OUTPUT:
```
https://spelunker.cave-explorer.org/#!middleauth+https://global.daf-apis.com/nglstate/api/v1/5192707382181888
```

### Custom Mesh and Manual Viewpoint Setting

INPUT:
```
import tracertools as tt

ng_url = tt.make_ng_link(
    datastack = "brain_and_nerve_cord",
    custom_mesh_source = "https://c10s.pni.princeton.edu/tracers/examples/mesher/volume_02|neuroglancer-precomputed:",
    custom_mesh_name = "Orange you glad you can customize mesh names?",
    custom_mesh_color = "#FF7800",
    view_coords = [123757, 180557, 4582],
)

print(ng_url)
```

OUTPUT:
```
https://spelunker.cave-explorer.org/#!middleauth+https://global.daf-apis.com/nglstate/api/v1/4819158423306240
```

>[!NOTE]
>This output was generated on 2026/06/16 and may vary if this code is run in the future.