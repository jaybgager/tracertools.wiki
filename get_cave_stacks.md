This function gets a list of all the currently-documented official CAVE-hosted datastack names. These are important for use in a number of functions. For a list of tracertools-config supported datastacks instead, use [get_supported_configs](https://github.com/jaybgager/tracertools/wiki/get_supported_configs).

**Returns:**
* `stack_info` (list of strings)
  * a list of all the current datastack names

## Example

INPUT:
```
import tracertools as tt

stacks = tt.get_cave_stacks()

print(stacks)
```

OUTPUT:
```
[
    'minnie35_public_v0',
    'minnie65_phase3_v0',
    'fanc_sandbox',
    'zheng_ca3',
    'minnie65_phase3_v1',
    'flywire_fafb_sandbox',
    'minnie65_phase2_flat',
    'minnie35_phase3_v0',
    'basil-seg-aug',
    'fanc_production_mar2021',
    'mrgd',
    'pinky_sandbox',
    'fafb_v15_20221128025036',
    'minnie65_sandbox',
    'flywire_fafb_production',
    'brain_and_nerve_cord',
    'flywire_fafb_public',
    'minnie65_public',
    'stroeh_mouse_retina',
    'brain_and_nerve_cord_public',
    'pni_mec'
]

```

>[!NOTE]
>This output was generated on 2026/09/30, so yours may include more datastacks in the future.