## Overview
When the FANC community was formed in early 2019, community members worked to manual build skeleton reconstructions of neurons through the software CATMAID. In March 2021, we provided automated but imperfect reconstructions of every neuron in FANC, at which point the community largely switched over to proofreading these automated reconstructions through the software Neuroglancer. At this point, work in CATMAID began winding down. Work in CATMAID and Neuroglancer have necessitated different codes of conduct, both of which can be found below.

_Some sections of this document were derived and adapted from the FAFB tracing community guidelines written by Davi Bock, Marta Costa, Greg Jefferis, and Michael Reiser._

## General philosophy and standards

Our goal is to synergize a community to collaboratively annotate, trace, and analyze an EM connectomic dataset of the adult female Drosophila VNC. An overarching aim is to maintain a productive and collegial community. In large part, we expect to follow the model spawned by Albert Cardona and Davi Bock and colleagues for the larval and female adult fly brain (FAFB) tracing communities.

Performing work in either CATMAID or Neuroglancer is like working with open lab notebooks. Your work is immediately visible to others, and work done by others is immediately visible to you and should be considered unpublished work of your colleagues that has been shared with you. To avoid misunderstandings, we ask that everyone in the FANC community agree to the following:

> These data are part of a collaborative effort based on trust. In accepting access to these data, I acknowledge that I understand I am being given access to the unpublished work of many other individuals. I confirm I understand that using these data for any purpose without the explicit consent of the data owner is a serious breach of accepted scientific ethics. In particular, I agree I will not share information with any other individual who has not been authorized to have access to these data and who has not agreed to these terms of use.

We use Slack for communication within the community: http://fanc-reconstruction.slack.com/ Everyone actively working with FANC data must sign onto this Slack workspace regularly and check for messages relevant to them. Please ensure you have notifications configured so that you are alerted if you are tagged in a post or receive a direct message.

# Code of conduct for manual tracing through CATMAID

Community members may trace neurons and synapses in FANC using a CATMAID server hosted by the Lee lab. We follow a workflow pioneered by Albert Cardona and collaborators in the first instar larva TEM volume (see [Ohyama, Schneider-Mizell et al. 2015 _Nature_](https://www.nature.com/articles/nature14297) and [Schneider-Mizell, Gerhard et al. 2016 _eLife_](https://elifesciences.org/articles/12059)) and in large part adopted by Davi Bock and the FAFB community ([Zheng, Lauritzen et al. 2018 _Cell_](https://www.cell.com/cell/fulltext/S0092-8674(18)30787-6)). For FANC, we are in large part adopting the FAFB community guidelines.

### Logistics
- Lab heads or project leads should ensure new tracers read and agree to these guidelines.
- Contact Wei-Chung Lee to have new CATMAID accounts created.
- Lab heads or project leads should add the new person to the contact sheet and to Slack.
- The Slack channel #catmaid-edits should be used by anyone who would like to edit (merge to, correct, add/remove synapses), or continue tracing a neuron that has been worked on by another lab. A request to the person that has traced that neuron (most significant contribution), or the lab head or project lead, can be done there.

### Data ownership
We are adopting the following guidelines from the FAFB community for tracing and derived data ownership:
- A neuron traced to identification, with the skeleton and synapses necessary for identification, having been proofread, is ‘owned’ by the tracing lab: other labs need permission to publish or do experiments based on having observed this tracing. We expect individuals will not withhold permission without good reason. We feel that individuals should be able to trace neurons that were identified as being either upstream or downstream of a neuron owned by another lab, but these efforts should be coordinated.
- A neuron that is being actively traced, but has not yet been traced to identification, is not ‘owned’. However, if a good start has been made, a lab that wants to help out needs to consult with the lab that initiated the tracing before joining in.
- If two labs’ tracing efforts collide in the same neuron, they are now de facto collaborators: they co-own the neuron, assuming that both continue to trace/proofread it to (at least) identification, or use the data for analysis.
- If a neuron is started but the lab has not been engaged with the data for 6 months or more, no such request needs to be made; however, as a courtesy, the lab continuing work on the neuron traced by another lab should notify that lab. “Engagement” is a qualitative term, but would include: actively tracing the neuron; analyzing it; or including it as part of a submitted manuscript, or a manuscript in revision.
- Even if a lab has relinquished ownership of a neuron, contributions to the tracing should still be acknowledged in any talk, preprint or publication of the data. For more information on this please see the [Publications](https://docs.google.com/document/d/1oMeTQE2c8yYDTguHwJjuPTMZD6a53EtePX7a0d2ukeM/edit#bookmark=id.7fs13ws5yc5s) section.
- In places where these guidelines are ambiguous, it is up to the individuals involved to work something out. Good will and communication are key. In the case of any dispute, Wei is happy to offer mediation, and a consensus will be sought. In the event a resolution cannot be agreed upon, Wei-Chung Lee will make a final decision. One possible outcome is the assignment of mandatory collaborator status (up to and including publication).

We trust community members to exercise good judgment based on context, and contact the initiating or relevant lab head if in doubt. If groups are not able to abide by the good will expected of a collaborative communal effort, we may terminate a lab’s membership in the FANC reconstruction community.


### Publications / Public data sharing
- If your work was dependent on pre-publication access to the FANC dataset and our CATMAID infrastructure, it is reasonable to make Jasper Phelps and Wei-Chung Lee co-authors on publications describing the work, reflecting the effort required to make the dataset available to you via the hosted CATMAID server. If other members of the Lee lab were involved in teaching you to trace and interpret the neuropil anatomy, they should also be considered for co-authorship. Other members of the community who made significant contributions to your project should also be considered for co-authorship. Acknowledgements for lesser contributions are also appreciated. In the event of uncertainty please get in touch with Wei-Chung Lee.
- Preliminary results from CATMAID tracing may be shown in talks, at conferences, and in preprint servers such as bioRxiv. If the results shown include significant contributions from other labs, you must request permission from that lab’s PI in advance.
- For the purpose of acknowledging the tracing contribution from other labs in publications, we suggest using time invested (creation, edition and review) to identify authorship versus acknowledgement. Time invested can be specific to the relevant neuron sub-arbour, not necessarily the whole neuron.
- Analysis that has benefitted from tools created by others in the community should cite the relevant publications/packages/code, etc.
- We will require that all publications arising from work in this common tracing environment release the relevant skeletons as swc files with the publication. The connectivity information for these skeletons (synapse location only, or including partners) should also be released if it supports the published results. If not, it can be held back if there is ongoing work that depends on it, and a publication that includes this data is planned. 
- Publications must conform to the spirit of the tracing guidelines given above. In case of doubt, please consult possible stakeholders. In particular, permission from data ‘owners’ must be obtained before showing images of their tracing work in any venue.

### Bulk analyses/snapshots of communal tracing
Your tracing efforts may be used to provide ground truth data for training and/or measuring the performance of automated segmentation pipelines. Metrics resulting from these analyses may be published, but your reconstructions will not be, without your permission. Similarly, your work may be visualized and rendered for purposes of making snapshots of the collective community efforts. On a regular basis, snapshots of the collective community efforts (visualizations including movies and metrics of overall reconstruction progress) will be made available to the community for use in talks, grant applications, etc. These images may be used in reviews or overviews of the community tracing effort, but are not intended for use in publications describing or analyzing a given circuit of interest.

To be clear, any use of your work to analyze circuit structure, connectomics, etc. does require your active agreement and collaboration. If you would like to opt out from having the contributions of your lab included in bulk analyses, please contact Wei.


### Exiting the collaborative tracing environment
If a lab has ceased to use the FANC CATMAID server in a substantial way, we request that the lab notify us so that all relevant accounts can be deactivated. We may also reach out proactively to wind down these accounts as well. Skeleton reconstructions of neurons can be exported as swc files and taken prior to account deactivation. The use of such files would be subject to the code of conduct described above (i.e. if others have worked on those neurons, they need to be consulted and treated as collaborators).


# Code of conduct for proofreading through Neuroglancer
