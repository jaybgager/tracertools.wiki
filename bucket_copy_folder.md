Deletes a file on a cloudfiles-managed bucket you have write access for.

**Arguments:**
* `file_path` (string, mandatory)
  * the absolute path to the file you want to delete on the bucket

## Example

INPUT:
```
import tracertools as tt

tt.bucket_delete_file(
    file_path = "bucket://path/to/file",
)
```