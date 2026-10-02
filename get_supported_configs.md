This function returns a list of the names of all the CAVE datastacks that are currently supported with a tracer config.

>[!NOTE]
>Not all configs have the same level of support from their publisher. Check the individual config dictionaries before assuming they'll work in all situations. Newer datastacks are less likely to have things like synapse and cell type tables.

**Returns:**
* `config_names` (list of strings)
  * the names of all the currenty-supported datastacks with config dictionaries

## Example

INPUT:
```
import tracertools as tt

configs = tt.get_supported_configs

print(configs)
```

OUTPUT:
```
[
    "brain_and_nerve_cord",
    "flywire_fafb_production",
    "male_adult_nerve_cord",
    "stroeh_mouse_retina",
]
```

>[!NOTE]
>This output was generated on 2026/10/02 and may differ when this code is run in the future.



