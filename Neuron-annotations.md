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
- central neuron `(any neuron that stays within the central nervous system, i.e. the brain and/or VNC)`
- motor neuron
  - leg motor neuron
    - T1 leg motor neuron `(139 neurons)`
      - A1 bundle `(8 neurons)`
      - A2 bundle `(4 neurons)`
      - A3 bundle `(6 neurons)`
      - A4 bundle `(4 neurons)`
      - A5 bundle `(2 neurons)`
      - D1 bundle `(4 neurons)`
      - D2 bundle `(4 neurons)`
      - L1 bundle `(59 neurons)`
      - L2 bundle `(12 neurons)`
      - L3 bundle `(10 neurons)`
      - L4 bundle `(2 neurons)`
      - L5 bundle `(2 neurons)`
      - V1 bundle `(6 neurons)`
      - V2 bundle `(4 neurons)`
      - V3 bundle `(4 neurons)`
      - V4 bundle `(4 neurons)`
      - V5 bundle `(2 neurons)`
      - V6 bundle `(2 neurons)`
    - T2 leg motor neuron `(123 neurons)`
      - A6 bundle `(6 neurons)`
      - A7 bundle `(1 neurons)`
      - L1 bundle `(56 neurons)`
      - L10 bundle `(2 neurons)`
      - L11 bundle `(2 neurons)`
      - L12 bundle `(2 neurons)`
      - L13 bundle `(2 neurons)`
      - L6 bundle `(16 neurons)`
      - L7 bundle `(16 neurons)`
      - L8 bundle `(8 neurons)`
      - L9 bundle `(6 neurons)`
      - PDMN bundle `(6 neurons)`
    - T3 leg motor neuron `(124 neurons)`
      - A11 bundle `(5 neurons)`
      - A12 bundle `(2 neurons)`
      - L1 bundle `(47 neurons)`
      - L14 bundle `(33 neurons)`
      - L15 bundle `(12 neurons)`
      - L16 bundle `(4 neurons)`
      - L18 bundle `(13 neurons)`
      - tbd bundle `(8 neurons)`
  - neck motor neuron `(24 neurons)`
    - C1 bundle `(4 neurons)`
    - D bundle `(20 neurons)`
  - wing motor neuron
    - A10 bundle `(1 neurons)`
    - A8 bundle `(4 neurons)`
    - A9 bundle `(12 neurons)`
    - ADMN1 bundle `(24 neurons)`
    - ADMN2 bundle `(4 neurons)`
    - ADMN3 bundle `(2 neurons)`
    - PDMN1 bundle `(14 neurons)`
    - PDMN2 bundle `(2 neurons)`
  - haltere motor neuron
    - HN bundle `(6 neurons)`
    - T3 H1 bundle `(22 neurons)`
    - T3 H2 bundle `(4 neurons)`
    - T3 H3 bundle `(2 neurons)`
  - abdominal motor neuron
- efferent non-motor neuron
  - UM neuron
    - T1 leg UM neuron
    - T2 leg UM neuron
    - T3 leg UM neuron
    - neck UM neuron
    - wing UM neuron
    - haltere UM neuron
    - abdominal UM neuron

### soma side
- left soma
- middle soma
- right soma

### soma segment
- T1 soma
- T2 soma
- T3 soma
- abdominal soma

### anterior-posterior projection pattern
- descending `(axon comes from the brain to the VNC)`
- ascending `(axon goes from the VNC to the brain)`
- local `(all synaptic inputs and outputs are within one neuropil)`
- intersegmental `(makes synaptic connections in multiple segments of the VNC. The VNC segments are: T1 leg, T2 leg, T3 leg, neck, wing, haltere, abdomen)`

### left-right projection pattern
- unilateral `(all synaptic connections are on one side of the VNC's midplane)`
- bilateral `(has synaptic connections on both sides of the VNC's midplane)`
- midplane `(all or nearly all branches stay near the VNC's midplane)`

### neuron identity
Freeform text annotations indicating a neuron's specific cell type / name / identity

### publication
See also [[Home#Publications and public data releases]]
- Azevedo Lesser Mark Phelps et al. 2022
- Lesser Azevedo et al. 2023
- Cheong Boone Bennett et al. 2023


## [wing_motor_neuron_table_v0](https://cave.fanc-fly.com/annotation/views/aligned_volume/fanc_v4/table/wing_motor_neuron_table_v0)
Specific identities of the wing motor neurons


## [motor_neuron_table_v7](https://cave.fanc-fly.com/annotation/views/aligned_volume/fanc_v4/table/motor_neuron_table_v7)
Specific identities of the front leg motor neurons


## [nerve_bundle_fibers_v0](https://cave.fanc-fly.com/annotation/views/aligned_volume/fanc_v4/table/nerve_bundle_fibers_v0)
Cell types for many sensory neurons


## [neurotransmitter_hemilineage_table](https://cave.fanc-fly.com/annotation/views/aligned_volume/fanc_v4/table/neurotransmitter_hemilineage_table)
Information on the hemilineage identity of neurons, which also reveals their primary fast neurotransmitter.