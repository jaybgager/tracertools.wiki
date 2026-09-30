This function gets a list of the names of all the currently-available backend CAVE tables of information associated with a specific datastack.

**Arguments:**
* `datastack` (string, mandatory)
  * the name of the CAVE datastack you want the tables list for (e.g. "brain_and_nerve_cord")

**Returns:**
* `stack_tables` (list of strings)
  * the names of all currently-documented tables for the specified datastack

## Example
The code below pulls the list of all current tables of the `brain_and_nerve_cord` datastack.

INPUT:
```
import tracertools as tt

tables = tt.get_cave_stack_tables(
    datastack = "brain_and_nerve_cord"
)

print(tables)
```

OUTPUT:
```
[
    'peripheral_nerves',
    'neck_connective_y121000',
    'cell_ids',
    'neck_connective_y92500',
    'codex_annotations',
    'pm_proofreading_statusonly_test',
    'pm_cell_info_test',
    'pm_proofreading_status_test',
    'haltere_sensory_afferents',
    'proofreading_notes',
    'leg_mn_nerve_reftable_v2',
    'leg_mn_neuropil_reftable_v2',
    'synapses_v2_nt_prediction_5',
    'cell_info',
    'leg_mn_cell_type_table_v0',
    'leg_mechanosensory_axons',
    'banc_fafb_nblast_v2',
    'backbone_proofread',
    'legcs_axons',
    'cell_info2_test',
    'neck_mn_cell_type_table_v0',
    'banc_malecns_nblast',
    'banc_fafb_nblast',
    'neck_mn_neuropil_reftable_v0',
    'neck_mn_nerve_reftable_v0',
    'somas_v1a',
    'somas_v1b',
    'synapses_v1_regions_test',
    'wing_mn_cell_type_table_v0',
    'banc_hemibrain_nblast',
    'banc_fanc_nblast',
    'wing_mn_neuropil_reftable_v0',
    'banc_malecns_nblast_v2',
    'banc_manc_nblast',
    'banc_hemibrain_nblast_v2',
    'banc_fanc_nblast_v2',
    'downstream_cs_axons',
    'synapses_v2',
    'wing_mn_nerve_reftable_v0',
    'synapses_v1',
    'banc_manc_nblast_v2',
    'cell_representative_point',
    'synapses_v3',
    'leg_mn_module_reftable_v0',
    'leg_mn_order_reftable_v0',
    'leg_mn_segment_reftable_v0',
    'downstream_cs_axons_v2',
    'downstream_cs_axons_v3',
    'mitochondria_v1'
]
```

>[!NOTE]
>This output was generated on 2026/09/30 and may include more results by the time you run it.