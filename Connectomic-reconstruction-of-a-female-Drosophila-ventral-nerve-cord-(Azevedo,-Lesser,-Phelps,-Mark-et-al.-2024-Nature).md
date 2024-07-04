### Connectomic reconstruction of a female _Drosophila_ ventral nerve cord

**Anthony Azevedo\*, Ellen Lesser\*, Jasper S. Phelps\*, Brandon Mark\***, Leila Elabbady, Sumiya Kuroda, Anne Sustar, Anthony Moussa, Avinash Kandelwal, Chris J. Dallmann, Sweta Agrawal, Su-Yee J. Lee, Brandon Pratt, Andrew Cook, Kyobi Skutt-Kakaria, Stephan Gerhard, Ran Lu, Nico Kemnitz, Kisuk Lee, Akhilesh Halageri, Manuel Castro, Dodam Ih, Jay Gager, Marwan Tammam, Sven Dorkenwald, Forrest Collman, Casey Schneider-Mizell, Derrick Brittain, Chris S. Jordan, Michael Dickinson, Alexandra Pacureanu, H. Sebastian Seung, Thomas Macrina, **Wei-Chung Allen Lee☨, John C. Tuthill☨**

- Published in _Nature_, available online as of June 26, 2024: https://www.nature.com/articles/s41586-024-07389-x
- Preprint posted to _bioRxiv_ on December 15, 2022: https://www.biorxiv.org/content/10.1101/2022.12.15.520299


This paper reports the automated reconstruction of FANC's neurons, synapses, and nuclei using convolutional neural network-based pipelines.

The motor neurons controlling the front legs and the wings were proofread. The muscle target of each motor neuron was also determined by comparing neuroanatomy between electron microscopy, X-ray microscopy, and light microscopy datasets.

A separate repository containing analysis code can be found at https://github.com/tuthill-lab/Azevedo_Lesser_Phelps_Mark_2024. The paper's analysis is based on the state of the FANC connectome on January 17th, 2024 – specifically [CAVE](https://annotationframeworkclient.readthedocs.io/en/master/) materialization v840, which has a timestamp of 1705479001.179472 (use `datetime.datetime.fromtimestamp(1705479001.179472, datetime.timezone.utc)` in Python).

## Public data releases
#### [Click here](https://neuroglancer-demo.appspot.com/#!%7B%22dimensions%22:%7B%22x%22:%5B4.3e-9%2C%22m%22%5D%2C%22y%22:%5B4.3e-9%2C%22m%22%5D%2C%22z%22:%5B4.5e-8%2C%22m%22%5D%7D%2C%22position%22:%5B51962.875%2C101240.890625%2C2200.5%5D%2C%22crossSectionScale%22:53.517034227489965%2C%22projectionOrientation%22:%5B0.00024079365539364517%2C0.15058565139770508%2C0.0029396775644272566%2C0.9885925650596619%5D%2C%22projectionScale%22:268780.20695474726%2C%22layers%22:%5B%7B%22type%22:%22image%22%2C%22source%22:%22precomputed://gs://lee-lab_female-adult-nerve-cord/alignmentV4/em/rechunked%22%2C%22tab%22:%22source%22%2C%22name%22:%22FANCv4%22%7D%2C%7B%22type%22:%22segmentation%22%2C%22source%22:%7B%22url%22:%22precomputed://gs://lee-lab_female-adult-nerve-cord/alignmentV4/segmentation/seg_mar2021%22%2C%22subsources%22:%7B%22default%22:true%2C%22mesh%22:true%7D%2C%22enableDefaultSubsources%22:false%7D%2C%22tab%22:%22source%22%2C%22selectedAlpha%22:0.4%2C%22colorSeed%22:2633411641%2C%22name%22:%22segmentation-unproofread%22%7D%2C%7B%22type%22:%22annotation%22%2C%22source%22:%22precomputed://gs://lee-lab_female-adult-nerve-cord/alignmentV4/synapses/synapses_Nov2022_sharded%22%2C%22tab%22:%22source%22%2C%22annotationColor%22:%22#e036ec%22%2C%22name%22:%22synaptic-links%22%7D%2C%7B%22type%22:%22segmentation%22%2C%22source%22:%7B%22url%22:%22precomputed://gs://lee-lab_female-adult-nerve-cord/alignmentV4/nuclei/nuclei_seg_Mar2022_verified%22%2C%22subsources%22:%7B%22default%22:true%2C%22mesh%22:true%7D%2C%22enableDefaultSubsources%22:false%7D%2C%22tab%22:%22source%22%2C%22selectedAlpha%22:0.9%2C%22colorSeed%22:2407131836%2C%22name%22:%22nuclei%20%28verified%29%22%7D%2C%7B%22type%22:%22segmentation%22%2C%22source%22:%7B%22url%22:%22precomputed://gs://lee-lab_female-adult-nerve-cord/alignmentV4/volume_meshes%22%2C%22subsources%22:%7B%22mesh%22:true%7D%2C%22enableDefaultSubsources%22:false%7D%2C%22tab%22:%22source%22%2C%22objectAlpha%22:0.15%2C%22segments%22:%5B%221%22%5D%2C%22colorSeed%22:2542522317%2C%22segmentDefaultColor%22:%22#bfbfbf%22%2C%22name%22:%22region-outlines%22%7D%2C%7B%22type%22:%22segmentation%22%2C%22source%22:%22precomputed://gs://lee-lab_female-adult-nerve-cord/alignmentV4/nuclei/nuclei_seg_Mar2022%22%2C%22tab%22:%22source%22%2C%22name%22:%22nuclei%20%28all%20predictions%29%22%2C%22visible%22:false%7D%5D%2C%22selectedLayer%22:%7B%22layer%22:%22region-outlines%22%7D%2C%22layout%22:%22xy-3d%22%7D) to view the AI-generated reconstructions (without human proofreading) of the entire FANC dataset.

### Proofread motor neuron reconstructions
- Open up one of the published neuron viewers:
  - View the neurons in the original EM dataset: https://ng.fanc.community/published-neurons-viewer
  - View the neurons aligned to the female VNC template: https://ng.fanc.community/published-neurons-aligned-to-template-viewer
- In the viewer, use the top-right panel to search for neurons you're interested in.
  - For this paper's neurons, start by clicking the `+` to the left of `Azevedo-Lesser-Phelps-Mark-et-al.-2024`.
  - Then click the `+` or `-` next to other terms to select or exclude different types of neurons.
- Once you've finished selecting terms, click the crossed eye icon (see screenshot below) to start loading neurons into your viewer:  
<img width="338" alt="image" src="https://github.com/htem/FANC_auto_recon/assets/23616964/f01c1da9-20a2-442d-aa38-91dadcc89b2e">



### For FANC community members
The 199 motor neurons and 11 takeoff-related neurons included in this paper are annotated with "Azevedo Lesser Mark Phelps et al. 2024" in the `neuron_information` CAVE table.

#proofreading-projects posts related to this publication:
  - [Leg motor neuron project described: May 21, 2021](https://fanc-reconstruction.slack.com/archives/C01T711UC3C/p1621629032004700)
  - [Leg motor neuron project announced as completed: Dec 8, 2022](https://fanc-reconstruction.slack.com/archives/C01T711UC3C/p1670517161766699?thread_ts=1621629032.004700&cid=C01T711UC3C)
  - [Wing motor neuron project described: May 24, 2021](https://fanc-reconstruction.slack.com/archives/C01T711UC3C/p1621892340005800)
  - [Wing motor neuron project announced as completed: Dec 2, 2022](https://fanc-reconstruction.slack.com/archives/C01T711UC3C/p1670005148105659?thread_ts=1621892340.005800&cid=C01T711UC3C)