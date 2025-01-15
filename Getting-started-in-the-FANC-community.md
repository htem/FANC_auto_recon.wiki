This page contains information for the community of labs that are collaborating to proofread the FANC connectome.

## Onboarding new members
- PI/Project lead: Invite the person to [fanc-reconstruction.slack.com](https://fanc-reconstruction.slack.com/) by clicking on the "FANC Community" title in the top-left of Slack, then clicking "Invite people to FANC Community" (see screenshot below). A community manager will approve the invite.  
  <img width="252" alt="image" src="https://github.com/htem/FANC_auto_recon/assets/23616964/c4b7f185-f6c9-48eb-a4f3-419d43a6b4fd">
- New member: Update your Slack display name to include your lab name, e.g. `Jasper Phelps (Ramdya Lab)`. To do this, click on your own name while in Slack, then press “edit profile” add `([X] Lab)` to the end of your “Display name”. (Make sure you set your "Display name", not your "Full name"!)
- New member: [Join all the Slack channels](https://fanc-reconstruction.slack.com/archives/CLDH21J4U/p1611457564003100) (or at the very least join #neuron-gallery, #proofreading-access, #proofreading-help, and #proofreading-projects).
- PI/Project lead or new member: Add the new member's name and contact email to the [FANC contact sheet](https://fanc-reconstruction.slack.com/archives/CLDH21J4U/p1563207811001500).

## Code of Conduct
- Read the [[Community Code of Conduct]].

## [Old] Using CATMAID to manually trace neurons and synapses
Now that the automated reconstructions are available, most community members will want to work only in Neuroglancer (see section below) and so this section is likely to not be relevant to most users.

<details><summary>Click to expand CATMAID section</summary>

### Training
- [A few slides explaining the basics of tracing](https://docs.google.com/presentation/d/1VH1-ZJxMLrQs_-_zT0bxYKMb2vi74yyFFyauYV_yR6c/)
- [Principles of good tracing](https://docs.google.com/document/d/1pMKv6p2eBBYePyGyc0nyIvEjN9kHvHN-1KM5ukHJL00)
### Data access
- After going through the material above, ask Wei or Jasper to create a CATMAID account for you.
- [CATMAID link for accessing the collaborative tracing project](https://radagast.hms.harvard.edu/catmaidvnc/?pid=13&zp=54000&yp=541313&xp=168658&tool=tracingtool&sid0=10&s0=8)
- [Example CATMAID analysis code on GitHub](https://github.com/htem/GridTape_VNC_paper/tree/main/figures_and_analysis)

</details>

## Using Neuroglancer to proofread the connectome
- Be sure you have read the [[Community Code of Conduct]].
- Put a thumbs up on [this Slack post](https://app.slack.com/client/TL2K4CVFD/C01RZP5JH9C/thread/C01RZP5JH9C-1617404290.005300) (screenshot below) to indicate you have read and agree to follow the Code of Conduct.
<img width=480 src="https://user-images.githubusercontent.com/23616964/212321648-9ecfb145-4922-4bc7-8d8c-14469d99cf1a.png">

### Viewing-only access
If you want to view the latest version of the FANC connectome, but you don't yet need permissions to proofread yourself, you can skip the proofreading training below. Instead, add your email to [this Slack thread](https://fanc-reconstruction.slack.com/archives/C01RZP5JH9C/p1617985931018200) and a community manager will give you viewing access.


### Proofreading training
- Open up the [FANC sandbox](https://spelunker.cave-explorer.org/#!middleauth+https://global.daf-apis.com/nglstate/api/v1/5831669833531392), pressing "Login" on the bottom bar if necessary, so that you see a page that looks like this:  
<img width=720 src="https://github.com/htem/FANC_auto_recon/assets/23616964/4baf144d-c4e6-42fb-8878-24b5ade2d806">

- Read through FlyWire's [Spelunker 101](https://blog.flywire.ai/2024/02/15/banc-proofreading-101-climb-into-spelunker/) blog post to learn how to use this version of neuroglancer.
- Go through some of the [FlyWire training materials](https://docs.google.com/document/d/1ItdRpMybhx1ebjI41TQZDFIymfruk_GiZu4ztP6f3OM). The sections we recommend focusing on are:
  - [Glossary of Fly Ultrastructure and Morphology](https://docs.google.com/document/d/1aX-uOV4fVDI_hxOwqhESEfHVpUdigR4gt7Gbxzih7E8/edit)
  - [Basic Navigation](https://drive.google.com/file/d/1w9ZfU2-skPWa_mCf0CWQeYP_2C7W4cJs/view) (Video - 9:17)
  - [Annotations](https://drive.google.com/file/d/1PdhPzlIFYyr0B5z1vI3BilUGUBwch_qz/view) (Video - 2:16)
  - [Proofreading](https://drive.google.com/open?id=1GF4Nh8UPsECMAicaaTOqxxM5u1taO4fW) (Video - 35:33)
  - [Faster proofreading](https://docs.google.com/document/d/1efIrfVjhLUViDzxu3yskKUZiq8qu_9oTGzN9zNFhV80/edit?usp=sharing)
  - [To trace, or not to trace? How to know when your cell is finished](https://blog.flywire.ai/2022/05/11/to-trace-or-not-to-trace-how-to-know-when-your-cell-is-finished/)
- Practice proofreading for at least an hour using the sandbox, a for-practice-only version of the dataset that will never be used for anything other than practice. You can do merge and split operations on random neurons to get comfortable using the tools, then start looking around for segments that actually need proofreading done on them to look like a proper neuron (e.g. segments that don't have a soma, an axon, or dendrites, or there appear to be multiple neurons or glia falsely assigned to the same segment)
- Read through [[What happens during a proofreading test]]

### Proofreading access
- Once you've completed the steps above – your name and info are on the FANC contact sheet, your Slack display name includes your lab name, you read the community guidelines and put a thumbs up on the Slack post linked above to indicate you agree to follow them, and you practiced proofreading in the FANC sandbox for at least an hour – please send a message to Jasper Phelps on the FANC Community slack workspace to request proofreading access. You will need to take a [proofreading test](https://github.com/htem/FANC_auto_recon/wiki/What-happens-during-a-proofreading-test) with Jasper or another project leader, unless you already took and passed a proofreading test from a member of the Flywire team.
- Once you've completed these steps, a community manager will grant you access. The neuroglancer link for accessing the collaborative proofreading project can be found on the [[Neuroglancer states for proofreading]] page.