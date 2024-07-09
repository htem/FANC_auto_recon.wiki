### If you want to ignore the details and just get started, open up [ng.fanc.community](http://ng.fanc.community)

### Important note: Google Chrome is by far the best supported browser for neuroglancer. Firefox works sometimes, safari often doesn't work!
---

Note that only members of the FANC community have access to the proofreadable segmentation. Users without proper permissions will see error messages if they try to use the links on this page.

## States using Spelunker (recommended)
http://spelunker.cave-explorer.org is an up-to-date version of neuroglancer, and we recommend everyone starts using it as of March 2024.
- **[Recommended state][sp recommended state]**
- [Minimal state][sp minimal state]
- [Maximal state][sp maximal state]

If you're new to spelunker, check out FlyWire's nice ["Spelunker 101" blog post](https://blog.flywire.ai/2024/02/15/banc-proofreading-101-climb-into-spelunker/). Here's the most important part, telling you the updated buttons to use to do proofreading:  
<img width=400 src=https://blog.pyr.ai/wp-content/uploads/2023/12/important-keyboard-shortcuts.png>


### States using Neuromancer (older version, not recommended)
http://neuromancer-seung-import.appspot.com is an older version of neuroglancer that the FANC community used from March 2021 to March 2024. The main reason we stopped using this is that it's so easy to accidentally do an unintended merge operation – accidentally pressing the `m` key instead of the `,` key puts you two clicks away from disaster!
- [Minimal state][nm minimal state]
- [Maximal state][nm maximal state]

Read the sections below for more information about these states.

---

## Minimal state
To proofread the FANC segmentation, you need a neuroglancer state that contains at least:
- FANCv4 image data: `precomputed://gs://lee-lab_female-adult-nerve-cord/alignmentV4/em/rechunked`
- Proofreadable segmentation: `graphene://https://cave.fanc-fly.com/segmentation/table/mar2021_prod`

It is also very helpful to have:
- Region outlines: `precomputed://gs://lee-lab_female-adult-nerve-cord/alignmentV4/volume_meshes`

The [minimal state][sp minimal state] contains only these 3 layers.


## Maximal state
There are a few other layers that users may find useful:
- Nuclei (verified): `precomputed://gs://lee-lab_female-adult-nerve-cord/alignmentV4/nuclei/nuclei_seg_Mar2022_verified`
  - All nuclei visible here are present in the CAVE table (`somas_dec2022`). If a neuron/glia's nucleus doesn't have a color from this layer in any part of its nucleus, it was missed by the nucleus detection algorithm and you can request that it be added to the list of nuclei.
- Nuclei (all predictions): `precomputed://gs://lee-lab_female-adult-nerve-cord/alignmentV4/nuclei/nuclei_seg_Mar2022`
  - To create our set of verified nuclei, we curated the complete set of nucleus predictions, removing a large number of them. The vast majority of the predictions we removed were false positives, but we probably inadvertently removed some actual nuclei. You can check this layer to see if a nucleus not present in the `verified` layer does in fact have a nucleus prediction associated with it. If so, it's easy for us to add it to the `verified` list.
- Postsynaptic sites: `precomputed://gs://lee-lab_female-adult-nerve-cord/alignmentV4/synapses/postsynapses_May2021`

The [maximal state][sp maximal state] contains the 3 layers from the minimal state plus these additional 3.


## Recommended state
It is recommended to have the `nuclei (verified)` layer so you can keep an eye out for cells that have accidentally been omitted from the soma table. The `nuclei (all predictions)` and `postsynaptic sites` layers are not often useful during proofreading, and are not included in the [recommended state][sp recommended state].

## Alternative data locations
The default FANCv4 image data (`precomputed://gs://lee-lab_female-adult-nerve-cord/alignmentV4/em/rechunked`) is stored on servers in the US. A lower resolution copy of the image data (a copy that excludes the two highest resolution layers, mip0 and mip1) is stored in Tokyo, at `precomputed://gs://lee-lab_female-adult-nerve-cord_tokyo-storage/alignmentV4/em/rechunked`. Users closer to Japan than the US may find it convenient to use a neuroglancer state that pulls image data from that location instead. Here is the recommended state but with layer 1 pulling image data from Tokyo: [Japan state][sp japan state].

[sp minimal state]: https://spelunker.cave-explorer.org/#!middleauth+https://global.daf-apis.com/nglstate/api/v1/6302184658436096
[sp maximal state]: https://spelunker.cave-explorer.org/#!middleauth+https://global.daf-apis.com/nglstate/api/v1/5650270497275904
[sp recommended state]: https://spelunker.cave-explorer.org/#!middleauth+https://global.daf-apis.com/nglstate/api/v1/5727664734208000
[sp japan state]: https://spelunker.cave-explorer.org/#!middleauth+https://global.daf-apis.com/nglstate/api/v1/4525861162188800
[nm minimal state]: https://neuromancer-seung-import.appspot.com/?json_url=https://global.daf-apis.com/nglstate/api/v1/6666382471069696
[nm maximal state]: https://neuromancer-seung-import.appspot.com/?json_url=https://global.daf-apis.com/nglstate/api/v1/6085684974583808