### Most user-friendly method: [braincircuits.io](http://braincircuits.io/)
- Developed by Stephan Gerhard ([@unidesigner](https://github.com/unidesigner))
- Log in and select the FANC app to get a variety of widgets that allow you to query the FANC connectome.
- Other list of connectomics-related software packages: [braincircuits.io/tools](http://braincircuits.io/tools)
### Most flexible method: Programmatic access
- Most data access is done through [CAVEclient](https://github.com/seung-lab/CAVEclient). They provide a few tutorials:
  - [CAVEclientExamples.ipynb](https://github.com/seung-lab/CAVEclient/blob/master/CAVEclientExamples.ipynb)
  - [FlyWireAnnotationTutorial.ipynb](https://github.com/seung-lab/CAVEclient/blob/master/FlyWireAnnotationTutorial.ipynb)
  - [FlyWireSynapseTutorial.ipynb](https://github.com/seung-lab/CAVEclient/blob/master/FlyWireSynapseTutorial.ipynb)
- We have a set of FANC-specific python tools in [this repo](https://github.com/htem/FANC_auto_recon). Get started by checking out the [example notebooks](https://github.com/htem/FANC_auto_recon/tree/main/example_notebooks).
- [nglui](https://github.com/seung-lab/NeuroglancerAnnotationUI) is a nice library for programmatically generating neuroglancer states that show specific things (neurons, synapses, etc) that you’re interested in. See [statebuilder_examples](https://github.com/seung-lab/NeuroglancerAnnotationUI/blob/master/examples/statebuilder_examples.ipynb) to get started.
- Brandon Mark made these to help out the winter 2021 rotation students: https://github.com/bjm5164/rotation_projects
- Tutorials from the Allen Institute that will work with most FANC data: [MicronsBinder notebooks](https://github.com/AllenInstitute/MicronsBinder/tree/master/notebooks/intro)