FANC (pronounced "fancy") is the Female Adult Nerve Cord, a GridTape-TEM dataset of an adult Drosophila melanogaster's ventral nerve cord. The EM dataset was first published in [Phelps, Hildebrand, Graham et al. 2021 Cell](https://www.lee.hms.harvard.edu/phelps-hildebrand-graham-et-al-2021), after which we applied automated methods for reconstructing neurons, synapses, and nuclei to accelerate reconstruction of the ventral nerve cord connectome, as described in [[Connectomic reconstruction of a female Drosophila ventral nerve cord (Azevedo, Lesser, Phelps, Mark et al. 2024 Nature)]]. We now oversee a collaborative effort including over 20 labs to finish the FANC connectome by manually correcting the remaining errors in the automated reconstructions. As of April 2024, about half of the neurons in FANC have been proofread.

For more information, view [this repository's README](https://github.com/htem/FANC_auto_recon) and read the sections below.

## Collaborative connectome reconstruction community

### Community managed by
- Jasper Phelps: jasper.s.phelps@gmail.com / [Website](http://jasper.science) / [GitHub](https://github.com/jasper-tms)
- Wei-Chung Allen Lee: wei-chung_lee@hms.harvard.edu / [Website](https://lee.hms.harvard.edu/) / [GitHub](https://github.com/htem)

### Table of contents
- [[Joining the community]]
- [[Community Code of Conduct]]
- [[Getting started in the FANC community]]
- [[Neuroglancer states for proofreading]]
- [[Neuron annotations]]
- [[Connectome analysis tools]]

## Publications and public data releases
Below is a list of publications that include data from FANC. Many of these publications include public data releases, which can be accessed through the links below.

### Manual reconstructions (2021-2022)
Manual skeleton reconstructions of neurons and synapses performed in CATMAID. These are all hosted by Virtual Fly Brain at https://catmaid.virtualflybrain.org/
- [Reconstruction of motor control circuits in adult Drosophila using automated transmission electron microscopy (Phelps, Hildebrand, Graham et al. 2021 Cell)](https://www.lee.hms.harvard.edu/phelps-hildebrand-graham-et-al-2021)
- [Functional architecture of neural circuits for leg proprioception in Drosophila (Chen et al. 2021 Current Biology)](https://www.cell.com/current-biology/fulltext/S0960-9822(21)01275-6)
- [[Descending neuron population dynamics during odor‐evoked and spontaneous limb‐dependent behaviors (Aymanns, Chen, & Ramdya 2022 eLife)]]

### Automated reconstructions (2022-present)
Most of the data accompanying each publication below is being deposited into the Google Cloud Storage bucket `gs://lee-lab_female-adult-nerve-cord`.
- [View the published data bucket in your browser](https://console.cloud.google.com/storage/browser/lee-lab_female-adult-nerve-cord)
- **[View published FANC neurons in neuroglancer](https://ng.fanc.community/published-neurons-viewer)**
- **[View published FANC neurons aligned to the female VNC atlas in neuroglancer](https://ng.fanc.community/published-neurons-aligned-to-template-viewer)**

Click on each paper below for more information about that specific project. Listed in chronological order by preprint date, oldest at the top to newest at the bottom:
- [[Connectomic reconstruction of a female Drosophila ventral nerve cord (Azevedo, Lesser, Phelps, Mark et al. 2024 Nature)]]
- [[Synaptic architecture of leg and wing premotor control networks in Drosophila (Lesser, Azevedo, et al. 2024 Nature)]]
- [[Organization of an ascending circuit that conveys flight motor state (Cheong, Boone, Bennett et al. 2024 Curr Biol)]]
- [Neural circuit mechanisms underlying context‐specific halting in _Drosophila_ (Sapkal et al. 2024 Nature)](https://www.nature.com/articles/s41586-024-07854-7)
- [Fine‐grained descending control of steering in walking _Drosophila_ (Yang et al. 2024 Cell)](https://www.sciencedirect.com/science/article/pii/S0092867424009620)
- [Selective presynaptic inhibition of leg proprioception in behaving _Drosophila_ (Dallmann et al. 2025 Nature)](https://www.nature.com/articles/s41586-025-09554-2)
- [Mechanosensory and command contributions to the _Drosophila_ grooming sequence (Yoshikawa et al. 2024 Current Biology)](https://www.cell.com/current-biology/fulltext/S0960-9822(24)00443-3)
- [Divergent neural circuits for proprioceptive and exteroceptive sensing of the _Drosophila_ leg (Lee et al. 2025 Nat Commun)](https://www.nature.com/articles/s41467-025-59302-3)
- [[Comparative connectomics of Drosophila descending and ascending neurons (Stürner, Brooks et al. 2025 Nature)]]
- [Inhibitory circuits control leg movements during _Drosophila_ grooming (Syed et al. 2025 eLife)](https://elifesciences.org/articles/106446)
- [Proprioceptive limit detectors contribute to sensorimotor control of the Drosophila leg (Pratt et al. 2026 Nat Commun)](https://www.nature.com/articles/s41467-026-69333-z)
- [Neural connectivity of a computational map for fly flight control (Dhawan et al. 2025 bioRxiv)](https://www.biorxiv.org/content/10.1101/2025.05.29.656834)
- [Peripheral anatomy and central connectivity of proprioceptive sensory neurons in the Drosophila wing (Lesser et al. 2025 eLife)](https://elifesciences.org/articles/107867)
- [A Developmental Atlas of the Drosophila Nerve Cord Uncovers a Global Temporal Code for Neuronal Identity (Cachero et al. 2025 bioRxiv)](https://www.biorxiv.org/content/10.1101/2025.07.16.664682)
- [Connectome simulations identify a central pattern generator circuit for fly walking (Pugliese et al. 2025 bioRxiv)](https://www.biorxiv.org/content/10.1101/2025.09.12.675944)
- [Ascending nociceptive pathways drive rapid escape and sustained avoidance in adult Drosophila (Jones et al. 2025 bioRxiv)](https://www.biorxiv.org/content/10.1101/2025.10.28.684868)
- [Segmentally repeated ventral nerve cord circuits drive different leg rubbing behaviors in Drosophila grooming (Guo et al. 2026 iScience)](https://www.cell.com/iscience/fulltext/S2589-0042(26)00277-4)
- [A central somatotopic map of the fly leg supports spatially targeted grooming (Elabbady et al. 2026 bioRxiv)](https://www.biorxiv.org/content/10.64898/2026.02.27.708590)