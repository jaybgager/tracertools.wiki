>[!WARNING]
>PAGE UNDER CONSTRUCTION!

This function generates a neuroglancer link from various parameters. It's used by several other functions.


**Arguments:**
* `datastack` (string, mandatory)
  * the name of a tracertools config-supported datastack to use as the base of the link
  * for a list of datastacks with current config support, use the `get_supported_configs` function
  * to use a custom datastack and pass all info manually, set this to `None` (useful for working with unsupported stacks)
  * if using custom datastack, at least one layer must be passed with the `custom_layers` argument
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
* `custom_layers` (list of dictionaries, optional, default = None)
  * allows you to pass in a list of JSON-format dictionaries for any custom layers you want to add
  * if using a custom datastack (i.e. `datastack` = None), you must pass at least one layer with this argument
  * these can be created manually or made with the [make_ng_layer_img](https://github.com/jaybgager/tracertools/wiki/make_ng_layer_img), [make_ng_layer_seg](https://github.com/jaybgager/tracertools/wiki/make_ng_layer_seg), and [make_ng_layer_anno](https://github.com/jaybgager/tracertools/wiki/make_ng_layer_anno) functions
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
* `show_axes` (boolean, optional, default = True)
  * whether or not to show the xyz axis lines
  * red is positive x direction
  * green is positive y direction
  * blue is positive z direction
* `viewer_site` (string, optional, default = None)
  * used to override a datastack's default viewer (version of neuroglancer) by passing the hosting address of a different viewer
  * if the default value of `None` is passed with a custom datastack `https://spelunker.cave-explorer.org` will be used
* `viewer_resolution` (list of 3 integers, optional, default = None)
  * used to manually set the voxel dimensions of the viewer in nanometers per voxel
  * e.g. the `brain_an_nerve_cord` datastack uses `[4, 4, 45]` for the viewer resolution
  * default value of `None` will use a datastack's default resolution (this is recommended)
  * you must pass a value for this argument if using a custom datastack
* `bg_color_3d` (string, optional, default = None)
  * used to manually set the background color of the 3d panel by passing a hexadecimal value
  * e.g. `#FFFFFF` would result in a white background
  * the default value of `None` uses whatever viewer default is (usually black)
* `gpu_memory_limit` (int, optional, default = None)
  * used to manually set amount of GPU memory neuroglancer is allowed to use, in bytes
  * e.g. `1000000000` = 1 gigabyte of GPU memory
  * the default value of `None` uses whatever viewer's default is, often 1GB
  * higher limits (e.g. `4000000000`) may mitigate jumpiness or lag, but going too high may slow down other processes on your computer
* `system_memory_limit` (int, optional, default = None)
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
* `return_state` (boolean, optional, default = False)
  * if set to `True`, the function will return the final state dictionary instead of the normal output url
  * useful for troubleshooting

**Returns:**
* `out_url` (string)
  * the final neuroglancer link

OR

* `state` (string)
  * if return_state is set to True, the function will return the state as a dictionary instead of a url
  * this can be useful when troubleshooting issues with data sources, formatting, etc.
  * also useful if you'd like to manually modify aspects of the state not covered by this function

## Examples

### Default Behavior

The most common use case for this function allows you to choose a datastack, select some segment IDs to turn on, and add a whole-stack mesh to better see their location in the sample.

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
https://spelunker.cave-explorer.org/#!middleauth+https://global.daf-apis.com/nglstate/api/v1/5872843519164416
```

### Adding Annotations

You can create an annotation layer using the `make_ng_layer_anno` function and add it to the link by passing it with the `custom_layers` argument. The code below does the same thing as the previous example, but adds three red annotation points with descriptions in their own layer.

INPUT:
```
import tracertools as tt

anno_layer = tt.make_ng_layer_anno(
    datastack = "brain_and_nerve_cord",
    layer_type = "point",
    annotations = [
        [124534, 197499, 4329],
        [113400, 121900, 3243],
        [111611, 159900, 3742],
    ],
    layer_name = "Annotations",
    layer_color = "#FF0000",
    descriptions = [
        "major branch point of 720575941441350235",
        "720575941519923628 leaves dataset",
        "soma proximal neurite of 720575941703820762"
    ],
)

ng_url = tt.make_ng_link(
    datastack = "brain_and_nerve_cord",
    seg_ids = [
        720575941441350235,
        720575941519923628,
        720575941703820762,
    ],
    stack_mesh = True,
    custom_layers = [anno_layer]
)

print(ng_url)
```

OUTPUT:
```
https://spelunker.cave-explorer.org/#!middleauth+https://global.daf-apis.com/nglstate/api/v1/5614440569896960
```

### Comparing Two Traces

Another common task is to compare two different versions of a neuron before and after proofreading. Here, the function is used to add both segment IDs, color one red and the other cyan, and set the opacity to 0.99. This causes them to display grey where they overlap, cyan where pieces were added, and red where pieces were removed.

This example also sets the angle, position, and zoom of the 3D camera view and changes the default panel layout to only the 3D, while turning the axis lines off. It includes a segmentation layer with the whole-stack mesh for reference if desired, but sets it off by default.

INPUT:
```
import tracertools as tt

ng_url = tt.make_ng_link(
    datastack = "brain_and_nerve_cord",
    seg_ids = [
        720575941473274509, # outdated version of 720575941486827962
        720575941486827962,
    ],
    seg_colors = [
        "#FF0000", # red
        "#00FFFF", # cyan
    ],
    seg_opacity = 0.99,
    angle_3d = [
        -0.6465960144996643,
        0.6830710172653198,
        -0.12617282569408417,
        0.31529027223587036,
    ],
    zoom_3d = 32735,
    view_coords = [124615, 197761, 4328],
    panel_layout = "3d",
    stack_mesh = True,
    stack_mesh_on = False,
    show_axes = False,
)

print(ng_url)
```

OUTPUT:
```
https://spelunker.cave-explorer.org/#!middleauth+https://global.daf-apis.com/nglstate/api/v1/5365266840551424
```

### Custom Datastacks

Instead of using a config-supported datastack, you can also directly feed your own stack info to the link builder function. While you can construct the dictionaries manually, the `tracertools` package lets you generate them easily with the `make_ng_layer_img`, `make_ng_layer_seg`, and `make_ng_layer_anno` functions.

When using custom datastacks with the link builder function, you have to pass the viewer resolution manually using the `viewer_resolution` argument. While you can manually set the viewer site address, the link builder will default to Spelunker - the Seung Lab's fork of neuroglancer.

The example below replicates the same state as the previous example, but does so by creating the various layers with the functions mentioned above and passing them to the link builder as a custom datastack. 

Not that in order to include the stack mesh layer it has to be created as a separate segmentation layer - in this case made with the `make_ng_layer_seg` function - and passed with the image and segmentation layers using the `custom_layers` argument. To turn it off by default, you can use the `turn_off_layers` argument with a value of `[3]`, since it's the third layer in the list.

INPUT:
```
import tracertools as tt

# generates a dictionary for the image layer
image_layer = tt.make_ng_layer_img(
    source = "precomputed://gs://seunglab_lee_fly_cns_001_alignment/aligned/v0",
    layer_name = "Image",
)

# generates a dictionary for the segmentation layer
segmentation_layer = tt.make_ng_layer_seg(
    source = "graphene://middleauth+https://cave.fanc-fly.com/segmentation/table/wclee_fly_cns_001",
    layer_name = "Segmentation",
    seg_ids = [720575941473274509, 720575941486827962],
    seg_colors = ["#FF0000","#00FFFF"],
    opacity_3d = 0.99,
)

# generates a segmentation layer for the stack mesh
stack_mesh_layer = tt.make_ng_layer_seg(
    source = "precomputed://gs://lee-lab_brain-and-nerve-cord-fly-connectome/region_outlines",
    layer_name = "Stack Mesh",
    seg_ids = [1],
    seg_colors = ["#f0f2f4"],
    opacity_3d = 0.35,
    silhouette_3d = 2.0, # this adjusts a rendering property to make the mesh look more "glassy"
)

# feeds the layers into the link builder
ng_url = tt.make_ng_link(
    datastack = None,    
    custom_layers = [
        image_layer, 
        segmentation_layer, 
        stack_mesh_layer,
    ],
    viewer_resolution = [4,4,45],
    angle_3d = [
        -0.6465960144996643,
        0.6830710172653198,
        -0.12617282569408417,
        0.31529027223587036,
    ],
    zoom_3d = 32735,
    view_coords = [124615, 197761, 4328],
    panel_layout = "3d",
    turn_off_layers = [3],
    show_axes = False,
)

print(ng_url)
```

OUTPUT:
```
https://spelunker.cave-explorer.org/#!%7B%22dimensions%22%3A%7B%22x%22%3A%5B4e-09%2C%22m%22%5D%2C%22y%22%3A%5B4e-09%2C%22m%22%5D%2C%22z%22%3A%5B4.5000000000000006e-08%2C%22m%22%5D%7D%2C%22position%22%3A%5B124615%2C197761%2C4328%5D%2C%22crossSectionScale%22%3A5%2C%22projectionOrientation%22%3A%5B-0.6465960279795985%2C0.683071031505668%2C-0.1261728283244768%2C0.3152902788088959%5D%2C%22projectionScale%22%3A32735%2C%22layers%22%3A%5B%7B%22source%22%3A%22precomputed%3A//gs%3A//seunglab_lee_fly_cns_001_alignment/aligned/v0%22%2C%22name%22%3A%22Image%22%2C%22type%22%3A%22image%22%2C%22tab%22%3A%22source%22%7D%2C%7B%22type%22%3A%22segmentation%22%2C%22name%22%3A%22Segmentation%22%2C%22source%22%3A%22graphene%3A//middleauth%2Bhttps%3A//cave.fanc-fly.com/segmentation/table/wclee_fly_cns_001%22%2C%22tab%22%3A%22segments%22%2C%22selectedAlpha%22%3A0.4%2C%22saturation%22%3A1.0%2C%22objectAlpha%22%3A0.99%2C%22meshSilhouetteRendering%22%3A0.0%2C%22segments%22%3A%5B%22720575941473274509%22%2C%22720575941486827962%22%5D%2C%22segmentColors%22%3A%7B%22720575941473274509%22%3A%22%23FF0000%22%2C%22720575941486827962%22%3A%22%2300FFFF%22%7D%7D%2C%7B%22type%22%3A%22segmentation%22%2C%22name%22%3A%22Stack%20Mesh%22%2C%22source%22%3A%22precomputed%3A//gs%3A//lee-lab_brain-and-nerve-cord-fly-connectome/region_outlines%22%2C%22tab%22%3A%22segments%22%2C%22selectedAlpha%22%3A0.4%2C%22saturation%22%3A1.0%2C%22objectAlpha%22%3A0.35%2C%22meshSilhouetteRendering%22%3A2.0%2C%22segments%22%3A%5B%221%22%5D%2C%22segmentColors%22%3A%7B%221%22%3A%22%23f0f2f4%22%7D%2C%22visible%22%3Afalse%7D%5D%2C%22showSlices%22%3Afalse%2C%22showAxisLines%22%3Afalse%2C%22layout%22%3A%223d%22%7D
```

As you can see, custom datastacks can only produce long-form link, since they're not associated with a datastack-specific link shortener. This can be quite a large piece of text. For this reason they can sometimes be an issue when using common messaging apps that impose character restrictions, particularly if your link includes a lot of annotations.

>[!NOTE]
>The example output was generated on 2026/12/23 and may vary if this code is run in the future.