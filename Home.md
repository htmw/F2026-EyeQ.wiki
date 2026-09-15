<p align="center">
  <img src="images/dual_logo.png" alt="Dual logo" width="180">
</p>

<h1 align="center">Dual Ocular Disease Screener</h1>

***

# Project Description

Dual screens a single fundus (retinal) photo for two eye conditions, cataract and glaucoma, at once. It uses one CNN backbone with two binary classification heads, trained on the ODIR-5K dataset, so one upload covers both screenings instead of two separate tests.

_(used for now)_

***

# Team Members

<table style="width:100%" border="0" cellspacing="0" cellpadding="0">
  <tr>
    <td align="center" valign="center"><img src="images/Anel_1000x1000.png" width="250"><br />Anel Bazarbayeva<br />(<a href="mailto:ab21376n@pace.edu">ab21376n@pace.edu</a>)<br />(<a href="mailto:anel.bazarbayeva95@gmail.com">anel.bazarbayeva95@gmail.com</a>)<br />placeholder-title</td>
    <td align="center" valign="center"><img src="images/Negar_1000x1000.png" width="250"><br />Negar Kamvij<br />(<a href="mailto:nk13719n@pace.edu">nk13719n@pace.edu</a>)<br />(<a href="mailto:negarkamvizh@gmail.com">negarkamvizh@gmail.com</a>)<br />placeholder-title</td>
    <td align="center" valign="center"><img src="images/Shridhi_1000x1000.png" width="250"><br />Shridhi Patel<br />(<a href="mailto:sp17432n@pace.edu">sp17432n@pace.edu</a>)<br />(<a href="mailto:patelshridhi15@gmail.com">patelshridhi15@gmail.com</a>)<br />placeholder-title</td>
  </tr>
  <tr>
    <td align="center" valign="center"><img src="images/Bhoami_1000x1000.png" width="250"><br />Bhoami K Khona<br />(<a href="mailto:bk10823n@pace.edu">bk10823n@pace.edu</a>)<br />(<a href="mailto:bhoami.k.khona@gmail.com">bhoami.k.khona@gmail.com</a>)<br />placeholder-title</td>
    <td align="center" valign="center"><img src="images/Krushi_1000x1000.png" width="250"><br />Krushiben Patel<br />(<a href="mailto:kp85462n@pace.edu">kp85462n@pace.edu</a>)<br />(<a href="mailto:krushipatel314@gmail.com">krushipatel314@gmail.com</a>)<br />placeholder-title</td>
    <td align="center" valign="center"><img src="images/Ansh_1000x1000.png" width="250"><br />Ansh Kevadiya<br />(<a href="mailto:ak61253n@pace.edu">ak61253n@pace.edu</a>)<br />(<a href="mailto:kevadiyaansh1802@gmail.com">kevadiyaansh1802@gmail.com</a>)<br />placeholder-title</td>
  </tr>
  <tr>
    <td align="center" valign="center"><img src="images/Smit_1000x1000.png" width="250"><br />Smit Meghapara<br />(<a href="mailto:sm76879n@pace.edu">sm76879n@pace.edu</a>)<br />(<a href="mailto:smeet.meghapara@gmail.com">smeet.meghapara@gmail.com</a>)<br />placeholder-title</td>
    <td></td>
    <td></td>
  </tr>
</table>

***

# Project Design

Dual uses a shared ResNet backbone, pretrained on ImageNet, with two binary classification heads on top: one for cataract, one for glaucoma. Labels are derived per image from the ODIR-5K dataset, split by patient ID so a patient's left and right eye photos stay together across train/val/test. Training combines two binary cross-entropy losses, one per head, weighted to handle the imbalance between normal and disease-positive images. Evaluation tracks precision, recall, F1, and AUROC per condition rather than raw accuracy. Inference is served through a FastAPI backend with a React frontend for photo upload.

_(draft, refine as the design firms up)_

***

# Languages and Tools

| Category | Technology | Logo | Use Case |
|---|---|:---:|---|
| Language | Python | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="30"> | Core language for the model and backend. |
| Machine Learning | PyTorch | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/pytorch/pytorch-original.svg" width="30"> | Trains the shared CNN backbone and both binary classification heads. |
| Backend | FastAPI | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/fastapi/fastapi-original.svg" width="30"> | Serves the trained model as an inference API. |
| Frontend | React | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg" width="30"> | Frontend for uploading a fundus photo and viewing screening results. |
| Dataset | Kaggle (ODIR-5K mirror) | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/kaggle/kaggle-original.svg" width="30"> | Source for the ODIR-5K fundus image dataset used to train both heads. |

_(draft, rows for database, hosting, and dev tools will be added once those decisions are made. Icons via [devicon.dev](https://devicon.dev).)_

***

# CS691 Deliverables

## Presentations (Sprint Reviews)

### Sprint 0

- 1a) [Watch Deliverable 1 Presentation Video]() | [Download Deliverable 1 Presentation Video]()
- 1b) [Deliverable 1 Presentation Slide as PowerPoint]() | [Deliverable 1 Presentation Slide as PDF]()

## Sprint Burndown Charts and Completed Tasks

- [Sprint 0 Completed Tasks]()

## Sprint Planning

- [Sprint 1 Planning (recording)]()

## Retrospectives

- [Sprint 0 Retrospectives (recording)]()

## Team working agreement

- [Team working agreement as Word Document]()
- [Team working agreement as PDF]()
