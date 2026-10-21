Description

**Arguments:**
* `datstack` (string, mandatory)
  * the name of the CAVE datastack the segment IDs are from (e.g. "brain_and_nerve_cord")
* `seg_ids` (list of integers, mandatory)
  * a list of segment IDs to
* `detailed_results` (boolean, optional, default=False)
  * optional toggle to get dictionary output with incoming and outgoing numbers
  * default value of False just returns total synapse count
* `timestamp` (datetime object, optional, default=None)
  * the timestamp to use for the query, as a datetime object
  * default value of None results in live query

**Returns:**
* `synapses` (varies, see description)
  * default behavior returns a list of total synapse counts as integers in the same order as the seg IDs submitted
  * if `detailed_counts` is set to `True`, returns a dictionary with seg ID keys and detailed synapse counts as values (see examples)


## Examples

### Default Behavior

INPUT:
```
import tracertools as tt

synapses = tt.count_synapses(
    datastack = "brain_and_nerve_cord", 
    seg_ids = [
        720575940380068115, # nucleus, no synapses #
        720575941609391725, # rough unproofread cell, some synapses #
        720575941354901552, # full cell, many synapses #
    ], 
)

print("Synapse Counts:", synapses)
```

OUTPUT:
```
The following segment IDs weren't present in the queried synapse table and are therefore likely to be outdated or malformed.
Try a passing a different timestamp for any that are legitimate.
[720575940380068115]

Synapse Counts: [0, 336, 8246]
```

The error message that prints first isn't relevant to our current query, since the ID in question is just a nucleus that actually has no synapses associated with it. However, this message will usually print for outdated or malformed IDs.

### Timestamp
While the error message in the default example didn't apply to the nucelus segment we submitted, it will usually be relevant if you find a 0-synapse segment. If we try to get the synapse count for the segment ID `720575941518133464` in the `brain_and_nerve_cord` datastack for instance, the result is an error message and a count of 0 synapses:

INPUT:
```
import tracertools as tt

synapses = tt.count_synapses(
    datastack = "brain_and_nerve_cord", 
    seg_ids = [720575941518133464],
)

print("Synapse Counts:", synapses)
```

OUTPUT:
```
The following segment IDs weren't present in the queried synapse table and are therefore likely to be outdated or malformed.
Try a passing a different timestamp for any that are legitimate.
[720575941518133464]

Synapse Counts: [0]
```

However, [a quick look at this segment](https://spelunker.cave-explorer.org/#!middleauth+https://global.daf-apis.com/nglstate/api/v1/6275902304944128) shows it's clearly an entire neuron that should have many synapses associated with it. This happened because the ID is outdated, and so doesn't appear in the current back-end table of synapses this function normally draws from by default. To get the results for an outdated ID, you need to pass a time point when the ID was current, formatted as a [datetime object](https://www.w3schools.com/python/python_datetime.asp), using the `timestamp` argument like so:

INPUT:
```
import tracertools as tt
import datetime

ts = datetime.datetime(2026,8,1)

synapses = tt.count_synapses(
    datastack = "brain_and_nerve_cord", 
    seg_ids = [720575941518133464],
    timestamp = ts,
)

print(synapses)
```

OUTPUT:
```
[1755]
```

Here, the `ts = datetime.datetime(2026,8,1)` code created a datetime object representing the 1st of August 2026, which was then passed into the function using the `timestamp` argument.

### Detailed Results
If you want more detail than just the total synapse count, you can set the `detailed_results` argument to `True` to get the incoming and outgoing counts separately.

INPUT:
```
import tracertools as tt

synapses = tt.count_synapses(
    datastack = "brain_and_nerve_cord", 
    seg_ids = [
        720575940380068115, # nucleus, no synapses #
        720575941609391725, # rough unproofread cell, some synapses #
        720575941354901552, # full cell, many synapses #
    ],
    detailed_results = True, 
)

print("Synapse Counts:")
print(synapses)
```

OUTPUT:
```
The following segment IDs weren't present in the queried synapse table and are therefore likely to be outdated or malformed.
Try a passing a different timestamp for any that are legitimate.
[720575940380068115]

Synapse Counts: 
{
    720575940380068115: {'in': 0, 'out': 0, 'all': 0},
    720575941609391725: {'in': 45, 'out': 291, 'all': 336},
    720575941354901552: {'in': 2822, 'out': 5424, 'all': 8246}
}
```
Note that we still get the error message for the no-synapse nucleus segment ID like in the default example.
