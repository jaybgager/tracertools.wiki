## Overview

We try to squash every bug we can find, but occasionally the tracertools package or the packages it depends on run into odd, undesirable, or simply janky behavior when used under specific circumstances. 

Whenever possible we patch fixes directly into tracertools, but there are times when this either isn't possible due to the nature of the bug, or where the patch would limit the utility of the tools in most normal situations. 

Some of the examples posted here are also issues that we believe to have been solved, but may pop up in the future in situations we failed to predict or if you've modified this package to suit your own needs.

## Segment ID Rounding and Conversion to Scientific Notation
Neuroglancer segment ID numbers are generally 18 digits long. Unfortunately, this can cause problems in a number of different scenarios.

### JavaScript Rounding in URLs
Sometimes when pasting a standard long-format URL for a neuroglancer link (that is, a URL that isn't shortened using a state server) into a browser, the last 3 digits of any selected segment IDs in the segmentation layer(s) will be rounded. 

This happens because JavaScript, which triggers when the page loads, stores all numbers as [IEEE 754 double-precision floats](https://www.geeksforgeeks.org/computer-organization-architecture/ieee-standard-754-floating-point-numbers/), sometimes called `binary64` format. This format has advantages in a lot of situations, but the downside is that numbers longer than ~15-17 digits (the length cap varies a little depending on the context) have to get rounded.

Modern versions of neuroglancer's state builders account for this, but if you're constructing your own long-format URL from scratch you need to make sure you treat any segment IDs as strings instead of numbers by putting them in quotes (`"`) before you JSON-encode them.

For example, the following layer dictionary for a spelunker state using the BANC dataset would round the segment IDs `[720575941574158075, 720575941536580634]` into `720575941574158100` and `720575941536580600`:

```
{
    "type": "segmentation",
    "name": "Segmentation",
    "source": "graphene://middleauth+https://cave.fanc-fly.com/segmentation/table/wclee_fly_cns_001",
    "segments": [720575941574158075,720575941536580634],
}
```

To fix it, just put each ID in quotes like so:

```
{
    "type": "segmentation",
    "name": "Segmentation",
    "source": "graphene://middleauth+https://cave.fanc-fly.com/segmentation/table/wclee_fly_cns_001",
    "segments": ["720575941574158075","720575941536580634"],
}
```

You can do this automatically for a list of IDs using `list(map(str,id_list))`




