This function copies a folder from one location to another on a [cloudfiles](https://pypi.org/project/cloud-files/)-managed S3-style bucket. Requires permission to write to the bucket. 

**Arguments:**
* `source_path` (string, mandatory)
  * the absolute path to the directory whose contents you want to copy
* `dest_path` (string, mandatory)
  * the absolute path to the directory where you want the information to be copied
  * this will create new directories where none exist

## Example

INPUT:
```
import tracertools as tt

tt.bucket_copy_folder(
    source_path = "bucket://path/to/old/folder",
    dest_path = "bucket://path/to/new/folder",
)
```

This will copy the contents of the `source_path` folder into a new folder created with the `dest_path` argument.

>[!WARNING]
>Passing the name of an existing folder for the final directory in the `dest_path` argument will overwrite that folder, deleting anything currently inside, not simply move the new files into it. 