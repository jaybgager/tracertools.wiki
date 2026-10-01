This function gets the [tabular changelog](https://github.com/jaybgager/tracertools/wiki/glossary#changelog--tabular-changelog) for a given segment as a [dataframe](https://github.com/jaybgager/tracertools/wiki/glossary#dataframe--df).

**Arguments:**
* `datastack` (string, mandatory)
  * the name of the CAVE datastack the seg id is from
* `seg_id` (integer, mandatory)
  * the segment id you want the changelog for

**Returns:**
* `df` (pandas DataFrame object)
  * a dataframe of all the changelog information

## Example
The code below will get the changelog for the segment `720575941703820762` from the `brain_and_nerve_cord` datastack.

INPUT:
```
import tracertools as tt

cl_df = tt.get_seg_changelog(
    datastack = "brain_and_nerve_cord",
    seg_id = 720575941703820762,
)

cl_df.head()
```

OUTPUT:

<img src="https://raw.githubusercontent.com/jaybgager/tracertools/refs/heads/main/readme_images/get_seg_changelog_example.png" alt="get_seg_changelog_example">

(this output has the username and id data redacted for privacy purposes)