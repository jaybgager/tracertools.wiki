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
  * invalid quaternions will be adjusted, for more info, see the [quaternions](https://github.com/jaybgager/tracertools/wiki/make_ng_link/#quaternions) section below 
* `panel_layout` (str, optional, default = "xy-3d"):
  * used to manually set which neuroglancer panels start visible, options include
    "xy", "yz", "xz", "3d", "xy-3d", "yz-3d", "xz-3d", and "4panel-alt"
* `show_slice` (bool, optional, default = False)
  * whether or not to show the 2d panel slice in the 3d panel
* `viewer_site` (str, optional, default = None):
  * used to override datastack's default viewer site with custom viewer site hosting url
    if default value is passed with custom datastack, https://spelunker.cave-explorer.org will be used
* `viewer_resolution` (list of 3 ints, optional, default = None):
  * used to manually set the voxel dimensions of the viewer in nanometers per voxel
* `bg_color_3d` (str, optional, default = None):
  * used to manually set the background color of the 3d panel by passing a hex value
    e.g. "#FFFFFF" would result in a white background
    default value of None uses whatever viewer default is (usually black)
* `gpu_memory_limit` (int, optional, default = None):
  * used to manually set amount of GPU memory neuroglancer can use, in bytes
    e.g. 1000000000 = 1 gigabyte of GPU memory
    default value of None uses whatever viewer's default is, often 1GB
    higher limits (e.g. 4000000000) may mitigate jumpiness or lag, 
    but going too high may slow down other processes on your computer
* `system_memory_limit` (int, optional, default = None):
  * used to manually set amount of system memory (RAM) neuroglancer can use, in bytes
    e.g. 1000000000 = 1 gigabyte of RAM
    default value of None uses whatever viewer's default is, often 1GB
    higher limits (e.g. 4000000000) may mitigate jumpiness or lag, 
    but going too high may slow down other processes on your computer
* `concurrent_chunk_requests` (int, optional, default = None):
  * unclear, but this seems to control the number of chunks that can be loaded into memory at once
    lowering it may help slow 2D loading, but reduce the range you can move before needing to load new chunks
* `adaptive_downsampling` (bool, optional, default = True):
  * not entirely sure what this does, but you can try setting it to False if you're having loading issues
* `prefetching` (bool, optional, default = True):
  * not entirely sure what this does, but you can try setting it to False if you're having loading issues
* `long_url` (bool, optional, default=False):
  * optional toggle to get the default long-form NG url as output instead of using a shortened link
    automaticaly set to True for custom datastacks, whch have no link shortening service
    long urls may be too long to paste into common message client with character limits, 
    particularly if they have many annotations
* `print_state` (bool, optional, default = False):
  * if set to True, the final state dictionary used to build the url will print
    useful for troubleshooting
* `return_state` (bool, optional, default = False):
  * if set to True, the function will return the final state dictionary instead of a url
    useful for troubleshooting

## Quaternions
When attempting to describe an object's rotation in 3 dimensions using math, [several different approaches](https://www.mattkeeter.com/projects/rotation/) exist, each with benefits and drawbacks. Neuroglancer uses tumbler-style rotation, and represents the angle of rotation using a type of 4-component vector called a [quaternion](https://en.wikipedia.org/wiki/Quaternion). Quaternions have advantages that help them avoid common problems with other representations of 3D rotation like [gimbal locking](https://en.wikipedia.org/wiki/Gimbal_lock) and keep rapid changes in movement smooth.

You don't need to know the [actual math](https://lucidar.me/en/quaternions/quaternions-rotations) that underlies them, but for the purposes of neuroglancer, the main thing to understand is that a quaternion encodes 2 pieces of information: the rotation of an object around an axis, and the rotation of that axis itself in the x, y, and z directions. 

In neuroglancer, the first 3 components of the quaternion represent the rotation of the axis in x, y, and z respectively. Because of how the math works, these don't scale evenly (i.e. a rotation around the X axis of 0.5 isn't half as much rotation as 1.0). For example, rotating the view from the default starting position of [0, 0, 0, 1] where the positive Z axis (blue compass line) points directly away from the camera to a position 180 degrees around the X axis (red compass line) where the positive Z axis points directly towards the camera would be represented by [1, 0, 0, 0] (technically [-1, 0, 0, 0] would work as well, since both represent rotations of 180 degrees around the X axis in opposite directions, which result in the same final position). However, a rotation from [0, 0, 0, 1] of 90 degrees instead - so that the positive Z axis points directly downward - would be represented by [0.7071067811865475, 0, 0, 0.7071067811865475].

The 4th component of the quaternion represents the rotation of the view around the axis created by the first 3 components. As with the other components, trying to get an intuitive feel for how this number affects the actual rotation is difficult because of the way the math works. The important thing to be aware of for the purpose of neuroglancer is that all 4 components must be normalized to one another so that they represent the same amounts of change using the same numbers.

The make_ng_link function handles this automatically, but if you'd like to understand what it's doing, read the Normalizing Quaternions section below.

### Normalizing Quaternions
One of the requirements for a quaternion to be valid is that the square root of the sum of the squares of each of its components (a quality called "Euclidean Length") must be 1.0. If you pass an invalid quaternion, it can still be used, but it must be normalized first. For instance:

If you passed the values `[1, -2, -3, 5]` for `the angle_3d` argument, these would be normalized to `[0.16012815380508713, 0.32025630761017426, -0.48038446141526137, 0.8006407690254357]`, which preserves their relative values in relation to one another in terms of how much rotation they encode. This is achieved by dividing each component by the Euclidean Length.

...

* `datastack` (string, mandatory)
  * the name of the CAVE datastack to build a link for
* `seg_ids` (list of integers, optional, default=[])
  * the IDs of any segments you want included with the link
* `anno_layers` (list of dictionaries, optional, default=[])
  * a list of annotation layer dictionaries to make layers out of
* `region_meshes` (boolean, optional, default=False)
  * if set to `True`, includes a layer with the default region meshes for the volume if any exist
* `region_meshes_on` (boolean, optional, default=True)
  * if set to `False` and `region_meshes` is set to `True`, will hide the region mesh layer
* `seg_colors` (list of strings, optional, default=[])
  * Optional list of hexadecimal value colors for segments starting with #
* `seg_opacity` (float, optional, default=1.0)
  * sets segmentation 3D opacity between 0.0 (invisible) and 1.0 (opaque)
  * this is useful for doing segment proofreading comparisons, where the old seg is set to red (#FF0000) and the proofread seg is set to cyan (#00FFFF); this causes the overlap to turn grey, showing added regions as cyan and removed regions as red (any pair of directly complementary colors can be used)
* `viewer_site` (string, optional, default="default")
  * setting this to anything other than `"default"` will override the datastack's default viewer site with custom viewer site url
* `custom_mesh_source` (string, optional, default=None)
  * If a mesh source url is given, will create a custom mesh layer
  * Attempts to turn on mesh segment with ID of `1`, may break if one isn't present
* `custom_mesh_name` (string, optional, default=None)
  * name for custom mesh layer if passed, default `None` will name the layer `"Custom Mesh"`
* `custom_mesh_seg_ids` (list of integers, optional, default=None)
  * the segment IDs of any segments in the custom mesh volume to be selected
* `custom_mesh_colors` (list of strings, optional, default=None)
  * list of colors of custom mesh in hexadecimal notation starting with # (e.g `"#00ff00"` for green)
  * default `None` will use color list generated by [make_color_list](https://github.com/jaybgager/tracertools/wiki/make_color_list)
* `custom_mesh_opacity` (float, optional, default=1.0)
  * sets custom mesh 3D opacity between `0.0` (invisible) and `1.0` (opaque)
* `view_coords` (optional, list, default=None)
  * if volume-resolution point coordinates are passed, will set the viewer start postiion
  * default value of `None` will use the tracertools config default start position for the chosen datastack
* `long_url` (bool, optional, default=False)
  * setting to `True` returns the url in the long-form neuroglancer format instead of using a shortened link
  * by default, uses a link shortener to make output postable on platforms with character limits (e.g. Slack)

**Returns:**
* `output_link` (string)
  * the final neuroglancer link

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
    region_meshes = True,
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