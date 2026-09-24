>[!WARNING]
>This function is experimental and may break easily. It currently only works with the Princeton nokura bucket and the `"brain_and_nerve_cord"` datastack. Manual alpha value setting and autogrow shutoff will likely be removed in future versions once the autotightener has been more thoroughly vetted.

This function takes a shortened neuroglancer link with one or more point annotation layers and generates a legacy-format, single-resolution, unsharded neuroglancer mesh volume from it, saves that volume to a bucket, and returns a shortened neuroglancer link containing both the original point annotation layer and a segmentation layer with the resultant mesh.

**Arguments:**
* `datastack` (string, mandatory)
  * the name of the CAVE-hosted, tracer-config-supported datastack the mesh will be generated in
* `share_url` (string, mandatory)
  * the shortened neuroglancer link containing the point annotation layer to be meshed
* `bucket_path` (string, mandatory)
  * the address of the bucket location where you want the mesh volume to be stored (currently only supports the Princeton nokura server)
  * the last folder name in the bucket path will be the top-level folder of the volume
  * e.g. if your bucket path is `"my://bucket/path/vol_01"` the `vol_01` folder will be the neuroglancer volume
  * this will create new folders where none yet exist if they're included the path
* `alphas` (list of floats or integers, optional, default=None)
  * the starting alpha shape radius values you want to use for each submesh made from a point annotation layer
  * length of this list must match number of point annotation layers in share url
  * passing an alpha value of None for one of the list items will attempt to generate one automatically
  * the default value of None for the whole list sets all the individual list item values to None
* `auto_grow` (boolean, optional, default=True)
  * default value of True allows for iterative increase of alpha until a watertight mesh is produced
  * if set to False, will only try first alpha value for each submesh, which is prone to failure    
* `save_objs` (boolean, optional, default=False)
  * if True, will save an OBJ file for each of the submeshes and the final mesh
  * saves in the location specified by the `obj_path` argument
* `obj_path` (string, optional, default=None)
  * the absolute path to the folder where you want OBJ files produced by setting `save_objs` to True to be saved
  * the default value of None attempts to find your machine's default `Downloads` folder
* `print_alphas` (boolean, optional, default=False)
  * if set to True, will print the final alpha values for each submesh
  * can be useful for troubleshooting
* `nokura` (boolean, optional, default=True)
  * !!!this option currently doesn't do anything, but is in place for future updates to allow non-nokura bucket use!!!
  * whether or not the bucket being used is the Princeton nokura server
  * by default, modifies passed bucket address to public-facing host format for nokura
  * if using non-nokura bucket, must be set to False
* `smooth_mesh` (integer, optional, default=0)
  * how many iterations of smoothing to apply to the final mesh
  * uses `trimesh.smoothing.filter_taubin()` [laplacian smoothing operation with taubin filtering](https://trimesh.org/trimesh.smoothing.html)
  * occurs before decimation
  * passing a float instead of an integer will round down
* `smooth_submesh` (integer, optional, default=0)
  * how many iterations of smoothing to apply to the submeshes
  * uses `trimesh.smoothing.filter_taubin()` [laplacian smoothing operation with taubin filtering](https://trimesh.org/trimesh.smoothing.html)
  * occurs before decimation
  * passing a float instead of an integer will round down
* `decimate_mesh` (float, optional, default=0.0)
  * if set to value between 0.0 and 1.0, will attempt to reduce the number of final mesh faces by this proportion
  * e.g. a value of 0.3 would try to reduce a 100-face mesh to 30 faces
  * occurs after smoothing
* `decimate_submesh` (float, optional, default=0.0)
  * if set to value between 0.0 and 1.0, will attempt to reduce the number of faces by this proportion for each submesh
  * e.g. a value of 0.3 would try to reduce a 100-face mesh to 30 faces
  * occurs after smoothing
* `autotighten` (boolean, optional, default=True)
  * whether or not to automatically tighten each submesh as much as possible
  * works by iteratively trying an alpha value of the average of the last failed and last successful alphas
  * stops when difference between last failed and last successful is less than 1

**Returns:**
* `link` (string)
  * the shortened link to the neuroglancer state containing the final mesh
  * this includes all the annotation layers that created it for inspecting accuracy
  * mesh layer name includes final alpha values used for each submesh
* In addition to returning the link, this function also saves a neuroglancer legacy-format volume containing a single-resolution mesh in the specified bucket location. This is required to generate the link, since it serves as the host site for the mesh layer. It also optionally saves OBJ files for each submesh and the final mesh if the `save_objs` argument is set to `True`.

## Explanation of How This Works

Before diving into the examples for this function, it's a good idea to understand how it works. If all we wanted was a [convex hull](https://en.wikipedia.org/wiki/Convex_hull), this would be simple to generate. Convex hulls are created by connecting the outermost points in a cloud and ignoring everything inside. This is fine for many purposes, but often you'll need to be able to make more detailed shapes that include concave regions. Doing this automatically, however, becomes complicated very quickly. Take the diagram below for example:

<p align="center">
<img src="https://raw.githubusercontent.com/jaybgager/tracertools/refs/heads/main/readme_images/concave_hull_example.png" alt="concave_hull_example" style="width:500; height:auto;">
</p>

## Examples

### Example 1 Title

INPUT:
`` `
import tracertools as tt

variable = tt.function_name(
    argument1 = value1
)

print(variable)
`` `

OUTPUT:
`` `
output1
`` `