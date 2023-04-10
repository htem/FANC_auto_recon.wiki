We use CAVE tables to annotate neurons in the segmentation. `neuron_information` is the broadest table, containing many different categories of annotations, but then there are many different tables with more dedicated scopes.

## [neuron_information](https://cave.fanc-fly.com/annotation/views/aligned_volume/fanc_v4/table/neuron_information)
This section describes the hierarchical organization of annotations present in the `neuron_information` CAVE table. *This is a work in progress*.

The section headers are not ever used as a tag on any specific neuron, but they are listed in the tag2 column to group its children under a common term.

### primary class
- sensory neuron
  - chordotonal neuron
  - bristle neuron
  - hair plate neuron
  - campaniform sensillum neuron
  - descending neuron `(rare - most descending neurons are central neurons)`
  - ascending neuron `(rare - most ascending neurons are central neurons)`
- central neuron `(any neuron that stays within the central nervous system, i.e. the brain and/or VNC)`
  - descending neuron
  - ascending neuron
  - VNC interneuron `(any neuron that has no branches that leave the VNC)`
- motor neuron
  - T1 leg motor neuron
  - T2 leg motor neuron
  - T3 leg motor neuron
  - neck motor neuron
  - wing motor neuron
  - haltere motor neuron
- efferent non-motor neuron
  - UM neuron
    - T1 leg UM neuron
    - T2 leg UM neuron
    - T3 leg UM neuron
    - neck UM neuron
    - wing UM neuron
    - haltere UM neuron
    - abdominal UM neuron

### projection pattern
- local `(all branches stay within one neuropil)`
- intersegmental `(has branches in multiple segments of the VNC – T1, T2, T3, and/or abdominal ganglion)`
- unilateral `(no branches cross the midline)`
- bilateral `(some branches cross the midline)`

### neuron identity
Freeform text annotations indicating a neuron's specific cell type / name / identity


## [wing_motor_neuron_table_v0](https://cave.fanc-fly.com/annotation/views/aligned_volume/fanc_v4/table/wing_motor_neuron_table_v0)
Specific identities of the wing motor neurons


## [motor_neuron_table_v7](https://cave.fanc-fly.com/annotation/views/aligned_volume/fanc_v4/table/motor_neuron_table_v7)
Specific identities of the front leg motor neurons


## [neurotransmitter_hemilineage_table](https://cave.fanc-fly.com/annotation/views/aligned_volume/fanc_v4/table/neurotransmitter_hemilineage_table)
Information on the hemilineage identity of neurons, which also reveals their primary fast neurotransmitter.