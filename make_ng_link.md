>[!WARNING]
>PAGE UNDER CONSTRUCTION

This function generates a neuroglancer link from a datastack name, optionally adding a list of segment IDs, annotation layers, custom meshes, and other options. Only works on tracertools config-supported datastacks. 

**Arguments:**
* `datastack` (string, mandatory)
  * the name of the CAVE datastack to build a link for
* `argument1` (type, mandatory)
  * description
* `argument1` (type, mandatory)
  * description
* `argument1` (type, mandatory)
  * description
* `argument1` (type, mandatory)
  * description
* `argument1` (type, mandatory)
  * description
* `argument1` (type, mandatory)
  * description
* `argument1` (type, mandatory)
  * description
* `argument1` (type, mandatory)
  * description
* `argument1` (type, mandatory)
  * description
* `argument1` (type, mandatory)
  * description




         (str):
            the name of the datastack to build a link for
            e.g. 'brain_and_nerve_cord'
        seg_ids (list of ints, optional, default=[]):
            the IDs of any segments you want included with the link
        anno_layers (list of dicts, optional, default=[]):
            a list of annotation layer dictionaries to make ng layers out of
        region_meshes (bool, optional, default=False):
            if True, includes a layer with the default region meshes for the volume if any exist
        region_meshes_on (bool, optional, default=True):
            if set to False and region_meshes is True, will hide the region mesh layer
        seg_colors (list of str, optional, default=[]):
            Optional list of hex value colors for segments
        seg_opacity (float, optional, default=1.0):
            sets segmentation 3D opacity between 0.0 (invisible) and 1.0 (opaque)
            this is useful for doing segment proofreading comparisons, where the old seg is set to red (#FF0000)
            and the proofread seg is set to cyan (#00FFFF); this causes the overlap to turn grey, showing added
            regions as cyan and removed regions as red (any pair of directly complemetary colors can be used)
        viewer_site (str, optional, default="default"):
            Option to override datastack's default viewer site with custom viewer site url
        custom_mesh_source (str, optional, default=None):
            If a mesh source url is given, will create a custom mesh layer
            Attempts to turn on mesh segment 1, may break if one isn't present
        custom_mesh_name (str, optional, default=None):
            name for custom mesh layer
            default None will name the layer "Custom Mesh"
        custom_mesh_seg_ids (list of ints, optional, default=None):
            the segment IDs of any segments in the custom mesh volume to be selected
        custom_mesh_colors (list of str, optional, default=None):
            list of colors of custom mesh in hexadecimal notation starting with #
            default None will use default color options
        custom_mesh_opacity (float, optional, default=1.0):
            sets custom mesh 3D opacity between 0.0 (invisible) and 1.0 (opaque)
        view_coords (optional, list, default=None):
            If volume-resolution point coords are specified, will set the viewer start postiion
            default value of None will use the default start position for the chosen datastack
        long_url (bool, optional, default=False):
            optional toggle to get the default long-form NG url as output instead of using a shortened link 





**Returns:**
* `return1` (type)
  * description

## Examples

### Example 1 Title

INPUT:
```
import tracertools as tt

variable = tt.function_name(
    argument1 = value1
)

print(variable)
```

OUTPUT:
```
output1
```