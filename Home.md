<div align="center">

<img src="images/dual_logo.png" alt="Dual logo" width="180">

# Dual Ocular Disease Screener

</div>

---

# Project Description

The Dual Ocular Disease Screener is a web application that analyzes a fundus image of the eye and gives separate risk results for cataract and glaucoma. It is built for primary care physicians, optometrists, and patients who may be at risk and need a quick way to know if they should see an eye specialist. One shared deep learning model analyzes the image for both conditions and shows a heatmap of the parts of the image that were important for the result. If the image quality is not good or the model is not confident, the system recommends referring the patient to a specialist instead of giving a confident result. The model is also tested on independent external datasets to show how well it works on new data.

[Project Description as PDF](https://github.com/htmw/F2026-EyeQ/blob/main/documents/project_description/Project_Description.pdf) | [Download Project Description as Word Document](https://github.com/htmw/F2026-EyeQ/raw/main/documents/project_description/Project_Description.docx)

---

# Team Members

<p align="center">
  <img src="https://github.com/htmw/F2026-EyeQ/raw/main/documents/team_photo/Team_EyeQ.jpg" alt="Team EyeQ group photo in front of the project title slide" width="800"><br />
  <em>Team EyeQ, CS691 Capstone, Pace University, Fall 2026</em>
</p>

<table style="width:100%" border="0" cellspacing="0" cellpadding="0">
  <tr>
    <td align="center" valign="center"><img src="images/Anel_1000x1000.png" width="250"><br />Anel Bazarbayeva<br />(<a href="mailto:ab21376n@pace.edu">ab21376n@pace.edu</a>)<br />(<a href="mailto:anel.bazarbayeva95@gmail.com">anel.bazarbayeva95@gmail.com</a>)<br />Scrum Master, MLOps/Integration Developer</td>
    <td align="center" valign="center"><img src="images/Negar_1000x1000.png" width="250"><br />Negar Kamvij<br />(<a href="mailto:nk13719n@pace.edu">nk13719n@pace.edu</a>)<br />(<a href="mailto:negarkamvizh@gmail.com">negarkamvizh@gmail.com</a>)<br />ML Developer, External Validation & Calibration</td>
    <td align="center" valign="center"><img src="images/Shridhi_1000x1000.png" width="250"><br />Shridhi Patel<br />(<a href="mailto:sp17432n@pace.edu">sp17432n@pace.edu</a>)<br />(<a href="mailto:patelshridhi15@gmail.com">patelshridhi15@gmail.com</a>)<br />Team Leader, ML Developer, Glaucoma Lead</td>
  </tr>
  <tr>
    <td align="center" valign="center"><img src="images/Bhoami_1000x1000.png" width="250"><br />Bhoami Khona<br />(<a href="mailto:bk10823n@pace.edu">bk10823n@pace.edu</a>)<br />(<a href="mailto:bhoamikhona@gmail.com">bhoamikhona@gmail.com</a>)<br />Full Stack Developer</td>
    <td align="center" valign="center"><img src="images/Krushi_1000x1000.png" width="250"><br />Krushiben Patel<br />(<a href="mailto:kp85462n@pace.edu">kp85462n@pace.edu</a>)<br />(<a href="mailto:krushipatel314@gmail.com">krushipatel314@gmail.com</a>)<br />Data Pipeline, Backend Developer</td>
    <td align="center" valign="center"><img src="images/Ansh_1000x1000.png" width="250"><br />Ansh Kevadiya<br />(<a href="mailto:ak61253n@pace.edu">ak61253n@pace.edu</a>)<br />(<a href="mailto:kevadiyaansh1802@gmail.com">kevadiyaansh1802@gmail.com</a>)<br />ML Developer, Cataract Lead</td>
  </tr>
  <tr>
    <td align="center" valign="center"><img src="images/Smit_1000x1000.png" width="250"><br />Smit Meghapara<br />(<a href="mailto:sm76879n@pace.edu">sm76879n@pace.edu</a>)<br />(<a href="mailto:smeet.meghapara@gmail.com">smeet.meghapara@gmail.com</a>)<br />ML Developer, Interpretability & Safety</td>
    <td align="center" valign="center"><img src="https://github.com/user-attachments/assets/142d22ad-cbd0-402e-b7c1-5c830eae8040" width="250"><br />Prof. Henry Wong<br />Professor, Course Instructor</td>
    <td></td>
  </tr>
</table>

---

# Project Design

Dual uses a shared ResNet-50 backbone, pretrained on ImageNet, with two binary classification heads: one for cataract, one for glaucoma.

**Core Design**

- **Data:** Trained only on ODIR-5K, with labels derived per eye and a patient-level split, so a patient's two eyes never end up in different groups among train, validation and test.
- **Evaluation:** AUROC with confidence intervals, sensitivity, specificity, and F1 per condition, not raw accuracy.
- **External validation:** The headline result. Tested on four datasets it never trains on. Only one of them tests cataract, reported as a limitation.
- **Multi-task ablation:** Single-disease models compared with the shared two-head model to test whether sharing the backbone helps.
- **Calibration and abstention:** Returns a calibrated risk score, or "uncertain, refer" for low-quality images or low confidence. Thresholds and calibration are fitted on internal validation data only.
- **Safety checks:** Blur and media-opacity checks for cataract, and Grad-CAM checks that the glaucoma head looks at the optic disc.

**Architecture** (read left to right)

```mermaid
flowchart LR
  subgraph DATA["Step 1: Data (scripts/)"]
    XLSX["labels/data.xlsx<br/>ODIR-5K diagnoses"] --> LAB["build_eye_labels.py<br/>eye_labels_task6.csv<br/>one row per eye"]
    LAB --> SPL["split_dataset.py<br/>eye_labels_task7.csv<br/>train / validation / test<br/>+ holdout, excluded"]
    CHK["verify_labels.py<br/>check_dataset_overlap.py"] -. checks .-> SPL
  end
  EXT["External test sets<br/>ORIGA, DRISHTI-GS, ACRIMA,<br/>retina_dataset_2016"] --> EXTLAB["build_external_labels.py<br/>labels/external/*.csv<br/>split = test"]
  SPL -- "ODIR-5K: training,<br/>validation, internal test" --> PRE["preprocess_images.py<br/>fundus crop, centered-square<br/>fallback, 512 x 512"]
  EXTLAB -- "evaluation only,<br/>never training or tuning" --> PRE
  subgraph MODEL["Step 2: Models: ablation, 3 seeds each"]
    BB["SharedResNetBackbone<br/>ResNet-50"]
    BB --> SH["Shared: DualNet<br/>cataract + glaucoma heads"]
    BB --> GO["Glaucoma only: GlaucomaNet"]
    BB --> CO["Cataract only: CataractOnlyNet"]
  end
  PRE --> BB
  REL[("GitHub Releases<br/>model checkpoints")]
  SH -. "best checkpoint<br/>per seed" .-> REL
  GO -. "best checkpoint<br/>per seed" .-> REL
  CO -. "best checkpoint<br/>per seed" .-> REL
  SH --> CAL["Step 3: Calibration, uncertainty<br/>cutoff, thresholds<br/>Platt, per model, head and seed<br/>90% sensitivity floor<br/>fit on validation only, frozen"]
  GO --> CAL
  CO --> CAL
  CAL --> EVAL["Step 4: Evaluation, read once after freeze<br/>internal test + external sets<br/>haze check: 63 media-opacity eyes<br/>uncertain check: 21 low-quality eyes<br/>shared vs single-disease models:<br/>paired AUROC differences<br/>ACRIMA investigation: image size and scale"]
  CAL -- "frozen shared model,<br/>seed 42" --> GC["Safety checks<br/>glaucoma Grad-CAM: optic disc hits,<br/>ORIGA + DRISHTI-GS<br/>cataract Grad-CAM: internal test examples<br/>synthetic blur: validation photos"]
  CAL -- "frozen shared model, seed 42<br/>+ frozen calibration" --> ONNX["ONNX export<br/>dual_seed42.onnx, GitHub Release<br/>scores + Grad-CAM maps in one run<br/>validate_onnx.py: 1,024 validation<br/>photos vs frozen scores"]
  subgraph APP["Step 5: Screening app"]
    UI["React web app<br/>Vite, hosted on Vercel"] <--> API["FastAPI + ONNX Runtime<br/>Docker on Google Cloud Run<br/>quality and close-up checks"]
    API <--> DB[("Supabase<br/>PostgreSQL + Storage")]
  end
  ONNX --> API
```

**One screening, step by step** (read top to bottom)

```mermaid
sequenceDiagram
  actor U as Clinician
  participant App as React app (Vercel)
  participant API as FastAPI (Cloud Run)
  participant Q as Quality and close-up checks
  participant P as Preprocess
  participant M as ONNX model (seed 42)
  participant C as Calibrator
  participant DB as Supabase (PostgreSQL + Storage)
  U->>App: sign in
  App->>API: POST /auth/login
  API->>DB: check password, create session
  API-->>App: session cookie
  U->>App: choose patient and eye, upload photo
  App->>API: POST /images
  API->>Q: quality check (unreadable, too dark, not a fundus photo)
  Q->>Q: if passed: close-up check (cropped, no black border)
  Q-->>API: passed or failed, with reason
  API->>P: fundus crop or centered-square fallback, 512 x 512
  API->>DB: save original and 512 photo, image with quality status
  alt quality failed
    API-->>App: failed, with reason (for example too dark, cropped)
    App-->>U: alert: retake or upload another photo
  else quality passed
    API-->>App: passed
    U->>App: Screen this photo
    App->>API: POST /screenings
    API->>DB: load 512 photo
    API->>M: one ONNX Runtime run
    M-->>API: raw cataract and glaucoma scores, Grad-CAM maps
    API->>C: raw scores
    C->>C: Platt calibration, check uncertainty first, then apply disease threshold if confident
    C-->>API: per condition: Refer, No concern or Uncertain, refer
    API->>API: overall for the eye: Refer if any condition is Refer or uncertain
    API->>API: heatmap overlay per condition
    API->>DB: save screening, condition results, heatmaps, model version
    API-->>App: screening result
    App-->>U: Results screen: overall result, one chip per condition, heatmap
  end
```

---

# Languages and Tools

| Category        | Technology              |                                                     Logo                                                     | Use Case                                                                          |
| --------------- | ----------------------- | :----------------------------------------------------------------------------------------------------------: | --------------------------------------------------------------------------------- |
| Model / ML      | Python                  |     <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="30">     | Core language for the model and backend.                                          |
| Model / ML      | PyTorch                 |    <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/pytorch/pytorch-original.svg" width="30">    | Trains the shared CNN backbone and both binary classification heads.              |
| Model / ML      | OpenCV                  |      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/opencv/opencv-plain.svg" width="30">       | Image preprocessing and the blur/media-opacity checks run before scoring a photo. |
| Model / ML      | Weights & Biases        | <img src="https://cdn.jsdelivr.net/npm/simple-icons@16.41.0/icons/weightsandbiases.svg" width="30"> | Tracks training runs and the multi-task ablation experiments.                     |
| Model / ML      | Kaggle (ODIR-5K mirror) |     <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/kaggle/kaggle-original.svg" width="30">     | Source for the ODIR-5K dataset used to train both heads.                          |
| Model / ML      | ONNX Runtime            | <img src="https://cdn.jsdelivr.net/npm/simple-icons@16.41.0/icons/onnx.svg" width="30"> | Runs the exported seed-42 model in the live app: scores and heatmaps in one run.  |
| Backend         | FastAPI                 |     <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/fastapi/fastapi-plain.svg" width="30">      | Serves the trained model as an inference API.                                     |
| Backend         | Supabase (PostgreSQL)   | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" width="30"> | Database for users, sessions, patients, screenings and results.                   |
| Backend         | Supabase Storage        |   <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/supabase/supabase-original.svg" width="30">   | Stores uploaded fundus photos, preprocessed photos and heatmaps.                  |
| Frontend        | HTML                    |      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/html5/html5-original.svg" width="30">      | Markup for the upload and results pages.                                          |
| Frontend        | CSS                     |       <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/css3/css3-original.svg" width="30">       | Styling for the frontend.                                                         |
| Frontend        | JavaScript              | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" width="30"> | Client-side interactivity.                                                        |
| Frontend        | React + Vite            |      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg" width="30">      | Frontend framework for uploading a fundus photo and viewing screening results.    |
| Infra & Tooling | GitHub                  |     <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/github/github-original.svg" width="30">     | Version control, repo hosting, model checkpoints (GitHub Releases) and this wiki. |
| Infra & Tooling | Vercel                  |     <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vercel/vercel-original.svg" width="30">     | Hosts the frontend.                                                               |
| Infra & Tooling | Docker                  |     <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg" width="30">     | Packages the back end and the model for Google Cloud Run.                         |
| Infra & Tooling | Google Cloud Run        | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/googlecloud/googlecloud-original.svg" width="30"> | Hosts the back end API and the model.                                             |

---

# DUAL Final Artifacts

## Live Application

- [Open Live Application (Vercel)](https://dual-eyeq-frontend.vercel.app/) | [Back-End API Docs (Google Cloud Run)](https://eyeq-backend-138339220996.us-west1.run.app/docs)
- Demo accounts (made up, password `demo` for all): emily.geller@example.com, daniel.huntington@example.com, priya.raman@example.com

## Final MVP Demo

- [Watch MVP Demo Video](https://youtu.be/deIN-bok2lk) | [Download MVP Demo Video](https://github.com/htmw/F2026-EyeQ/raw/main/documents/presentations/sprint_3/Sprint_3_Demo.mp4)

## Application Manuals

### User Manual

- [View User Manual as PDF](https://github.com/htmw/F2026-EyeQ/blob/main/documents/manuals/DUAL_User_Manual.pdf) | [Download User Manual as Word Document](https://github.com/htmw/F2026-EyeQ/raw/main/documents/manuals/DUAL_User_Manual.docx)

### Deployment Manual

- [View Deployment Manual as PDF](https://github.com/htmw/F2026-EyeQ/blob/main/documents/manuals/DUAL_Deployment_Manual.pdf) | [Download Deployment Manual as Word Document](https://github.com/htmw/F2026-EyeQ/raw/main/documents/manuals/DUAL_Deployment_Manual.docx)

### API Documentation

- [View API Documentation as PDF](https://github.com/htmw/F2026-EyeQ/blob/main/documents/manuals/DUAL_API_Documentation.pdf) | [Download API Documentation as Word Document](https://github.com/htmw/F2026-EyeQ/raw/main/documents/manuals/DUAL_API_Documentation.docx)

### DUAL Technical Paper

- [View Technical Paper as PDF](https://github.com/htmw/F2026-EyeQ/blob/main/documents/technical_paper/EyeQ_DUAL_Technical_Paper.pdf) | [Download Technical Paper as Word Document](https://github.com/htmw/F2026-EyeQ/raw/main/documents/technical_paper/EyeQ_DUAL_Technical_Paper.docx) | [View LaTeX source](https://github.com/htmw/F2026-EyeQ/blob/main/documents/technical_paper/paper.tex)

---

# CS691 Deliverables

## Presentations (Sprint Reviews)

### Sprint 0

- 0a) [Watch Deliverable 1 Presentation Video](https://youtu.be/MKwnRQnzVYg) | [Click here to download mp4 File](https://github.com/htmw/F2026-EyeQ/raw/main/documents/presentations/sprint_0/Sprint_0_Presentation.mp4)
- 0b) [View Deliverable 1 Presentation Slides as PDF](https://github.com/htmw/F2026-EyeQ/blob/main/documents/presentations/sprint_0/Sprint_0_Presentation.pdf) | [Download Deliverable 1 Presentation Slides as PowerPoint](https://github.com/htmw/F2026-EyeQ/raw/main/documents/presentations/sprint_0/Sprint_0_Presentation.pptx)

### Sprint 1

- 1a) [Watch Deliverable 2 Presentation Video](https://youtu.be/z8uH5ckdVxc) | [Click here to download mp4 File](https://github.com/htmw/F2026-EyeQ/raw/main/documents/presentations/sprint_1/Sprint_1_Presentation.mp4)
- 1b) [View Deliverable 2 Presentation Slides as PDF](https://github.com/htmw/F2026-EyeQ/blob/main/documents/presentations/sprint_1/Sprint_1_Presentation.pdf) | [Download Deliverable 2 Presentation Slides as PowerPoint](https://github.com/htmw/F2026-EyeQ/raw/main/documents/presentations/sprint_1/Sprint_1_Presentation.pptx)
- 1c) [Prototype (live app)](https://dual-eyeq-frontend.vercel.app/) | [Back-End API Docs](https://eyeq-backend-138339220996.us-west1.run.app/docs)
  - This was the Sprint 1 prototype. The current app has its own sign-in page; see Live Application at the top.
- 1d) [Watch Sprint 1 Demo](https://youtu.be/ofQa3knQR_A) | [Click here to download mp4 File](https://github.com/htmw/F2026-EyeQ/raw/main/documents/presentations/sprint_1/Sprint_1_Demo.mp4)
- 1e) [View all Sprint 1 Source Code](https://github.com/htmw/F2026-EyeQ/tree/335db4d26fd52eaa2b68188b1e7b28aee9791879) | [Front-End Source Code](https://github.com/htmw/F2026-EyeQ/tree/335db4d26fd52eaa2b68188b1e7b28aee9791879/frontend) | [Back-End Source Code](https://github.com/htmw/F2026-EyeQ/tree/335db4d26fd52eaa2b68188b1e7b28aee9791879/backend)

### Sprint 2

- 2a) [Watch Deliverable 3 Presentation Video](https://youtu.be/dtxocF-FQRk) | [Click here to download mp4 File](https://github.com/htmw/F2026-EyeQ/raw/main/documents/presentations/sprint_2/Sprint_2_Presentation.mp4)
- 2b) [View Deliverable 3 Presentation Slides as PDF](https://github.com/htmw/F2026-EyeQ/blob/main/documents/presentations/sprint_2/Sprint_2_Presentation.pdf) | [Download Deliverable 3 Presentation Slides as PowerPoint](https://github.com/htmw/F2026-EyeQ/raw/main/documents/presentations/sprint_2/Sprint_2_Presentation.pptx)
- 2c) [Watch Sprint 2 Demo](https://youtu.be/VbGgFNp30Zo) | [Click here to download mp4 File](https://github.com/htmw/F2026-EyeQ/raw/main/documents/presentations/sprint_2/Sprint_2_Demo.mp4)
- 2d) [View all Sprint 2 Source Code](https://github.com/htmw/F2026-EyeQ/tree/0b614eefb4ff336de1eeb2bb6f4aa0cf2acb46f4) | [Front-End Source Code](https://github.com/htmw/F2026-EyeQ/tree/0b614eefb4ff336de1eeb2bb6f4aa0cf2acb46f4/frontend) | [Back-End Source Code](https://github.com/htmw/F2026-EyeQ/tree/0b614eefb4ff336de1eeb2bb6f4aa0cf2acb46f4/backend)

### Sprint 3

- 3a) [Watch Deliverable 4 Presentation Video](https://youtu.be/e_PZzal1lHk) | [Click here to download mp4 File](https://github.com/htmw/F2026-EyeQ/raw/main/documents/presentations/sprint_3/Sprint_3_Presentation.mp4)
- 3b) [View Deliverable 4 Presentation Slides as PDF](https://github.com/htmw/F2026-EyeQ/blob/main/documents/presentations/sprint_3/Sprint_3_Presentation.pdf) | [Download Deliverable 4 Presentation Slides as PowerPoint](https://github.com/htmw/F2026-EyeQ/raw/main/documents/presentations/sprint_3/Sprint_3_Presentation.pptx)
- 3c) [Watch MVP Demo](https://youtu.be/deIN-bok2lk) | [Click here to download mp4 File](https://github.com/htmw/F2026-EyeQ/raw/main/documents/presentations/sprint_3/Sprint_3_Demo.mp4)
- 3d) [View all MVP Source Code](https://github.com/htmw/F2026-EyeQ/tree/13697a405788c07ad3d20068b5bf083c65e14549) | [Front-End Source Code](https://github.com/htmw/F2026-EyeQ/tree/13697a405788c07ad3d20068b5bf083c65e14549/frontend) | [Back-End Source Code](https://github.com/htmw/F2026-EyeQ/tree/13697a405788c07ad3d20068b5bf083c65e14549/backend)

## Sprint Burndown Charts and Completed Tasks

- [Sprint 0 Completed Tasks](https://github.com/htmw/F2026-EyeQ/blob/main/documents/completed_tasks/Sprint_0_Completed_Tasks.png)
- [Sprint 1 Burndown Chart](https://github.com/htmw/F2026-EyeQ/blob/main/documents/burndown_charts/Sprint_1_Burndown.png) | [Sprint 1 Completed Tasks](https://github.com/htmw/F2026-EyeQ/blob/main/documents/completed_tasks/Sprint_1_Completed_Tasks.png)
- [Sprint 2 Burndown Chart](https://github.com/htmw/F2026-EyeQ/blob/main/documents/burndown_charts/Sprint_2_Burndown.png) | [Sprint 2 Completed Tasks](https://github.com/htmw/F2026-EyeQ/blob/main/documents/completed_tasks/Sprint_2_Completed_Tasks.png)
- [Sprint 3 Burndown Chart](https://github.com/htmw/F2026-EyeQ/blob/main/documents/burndown_charts/Sprint_3_Burndown.png) | [Sprint 3 Completed Tasks](https://github.com/htmw/F2026-EyeQ/blob/main/documents/completed_tasks/Sprint_3_Completed_Tasks.png)

## Sprint Planning

- [Sprint 1 Planning (recording)](https://youtu.be/61R214jgo4o) | [Click here to download mp4 File](https://github.com/htmw/F2026-EyeQ/raw/main/documents/sprint_planning/Sprint_1_Planning.mp4)
- [Sprint 2 Planning (recording)](https://youtu.be/oZ745z5M950) | [Click here to download mp4 File](https://github.com/htmw/F2026-EyeQ/raw/main/documents/sprint_planning/Sprint_2_Planning.mp4)
- [Sprint 3 Planning (recording)](https://youtu.be/9C5Jx0JKWLQ) | [Click here to download mp4 File](https://github.com/htmw/F2026-EyeQ/raw/main/documents/sprint_planning/Sprint_3_Planning.mp4)

## Retrospectives

- [Sprint 0 Retrospectives (recording)](https://youtu.be/F4Pk0zLH-Zc) | [Click here to download mp4 File](https://github.com/htmw/F2026-EyeQ/raw/main/documents/retrospectives/Sprint_0_Retrospectives.mp4)
- [Sprint 1 Retrospectives (recording)](https://youtu.be/YQ0QTzQunxQ) | [Click here to download mp4 File](https://github.com/htmw/F2026-EyeQ/raw/main/documents/retrospectives/Sprint_1_Retrospectives.mp4)
- [Sprint 2 Retrospectives (recording)](https://youtu.be/nscvcHHKz-8) | [Click here to download mp4 File](https://github.com/htmw/F2026-EyeQ/raw/main/documents/retrospectives/Sprint_2_Retrospectives.mp4)
- [Sprint 3 Retrospectives (recording)](https://youtu.be/-BiQcvTTIq0) | [Click here to download mp4 File](https://github.com/htmw/F2026-EyeQ/raw/main/documents/retrospectives/Sprint_3_Retrospectives.mp4)

## Team working agreement

- [Team working agreement as PDF](https://github.com/htmw/F2026-EyeQ/blob/main/documents/team_agreement/EyeQ_Working_Agreement.pdf) | [Download Team working agreement as Word Document](https://github.com/htmw/F2026-EyeQ/raw/main/documents/team_agreement/EyeQ_Working_Agreement.docx)

## Architecture Diagram

All four diagrams are drawn in Mermaid on the [Architecture Diagrams](https://github.com/htmw/F2026-EyeQ/wiki/Architecture-Diagrams) page (Sprint 3, final app).

- [Conceptual Diagram](https://github.com/htmw/F2026-EyeQ/wiki/Architecture-Diagrams#conceptual-diagram)
- [Sequence Diagram](https://github.com/htmw/F2026-EyeQ/wiki/Architecture-Diagrams#sequence-diagram)
- [Class Diagram (UML)](https://github.com/htmw/F2026-EyeQ/wiki/Architecture-Diagrams#class-diagram-uml)
- [Use Case Diagram](https://github.com/htmw/F2026-EyeQ/wiki/Architecture-Diagrams#use-case-diagram)

---

# Additional Project Artifacts

---

## Product Personas

<table style="width:100%" border="0" cellspacing="0" cellpadding="0">
  <tr>
    <td align="center" valign="center"><img src="images/Helen%20Whitfield.jpeg" width="250"><br /><b>Helen Whitfield</b><br /><a href="https://github.com/htmw/F2026-EyeQ/blob/main/documents/personas/DUAL_Persona_1_Helen_Whitfield.docx.pdf">Patient Persona PDF</a></td>
    <td align="center" valign="center"><img src="images/Arun%20Desai.jpeg" width="250"><br /><b>Arun Desai</b><br /><a href="https://github.com/htmw/F2026-EyeQ/blob/main/documents/personas/DUAL_Persona_2_Arun_Desai.docx.pdf">Screening Technician Persona PDF</a></td>
    <td align="center" valign="center"><img src="images/Dr.%20Maya%20Rao.jpeg" width="250"><br /><b>Dr. Maya Rao</b><br /><a href="https://github.com/htmw/F2026-EyeQ/blob/main/documents/personas/DUAL_Persona_3_Maya_Rao.docx.pdf">Primary Care Physician Persona PDF</a></td>
  </tr>
</table>

## User Stories w/ Acceptance Criteria

- Product Backlog (all sprints, final version): [View User Stories Spreadsheet as PDF](https://github.com/htmw/F2026-EyeQ/blob/main/documents/user_stories/DUAL_User_Stories.pdf) | [View User Stories Spreadsheet as Excel Workbook](https://github.com/htmw/F2026-EyeQ/raw/main/documents/user_stories/DUAL_User_Stories.xlsx)
- Sprint 1: [View User Stories Spreadsheet as PDF](https://github.com/htmw/F2026-EyeQ/blob/main/documents/user_stories/DUAL_User_Stories_Sprint_1.pdf) | [View User Stories Spreadsheet as Excel Workbook](https://github.com/htmw/F2026-EyeQ/raw/main/documents/user_stories/DUAL_User_Stories_Sprint_1.xlsx)
- Sprint 2: [View User Stories Spreadsheet as PDF](https://github.com/htmw/F2026-EyeQ/blob/main/documents/user_stories/DUAL_User_Stories_Sprint_2.pdf) | [View User Stories Spreadsheet as Excel Workbook](https://github.com/htmw/F2026-EyeQ/raw/main/documents/user_stories/DUAL_User_Stories_Sprint_2.xlsx)
- Sprint 3: [View User Stories Spreadsheet as PDF](https://github.com/htmw/F2026-EyeQ/blob/main/documents/user_stories/DUAL_User_Stories_Sprint_3.pdf) | [View User Stories Spreadsheet as Excel Workbook](https://github.com/htmw/F2026-EyeQ/raw/main/documents/user_stories/DUAL_User_Stories_Sprint_3.xlsx)

## Application Test Cases

- Sprint 1: [View Test Cases Spreadsheet as PDF](https://github.com/htmw/F2026-EyeQ/blob/main/documents/test_cases/DUAL_Test_Cases.pdf) | [View Test Cases Spreadsheet as Excel Workbook](https://github.com/htmw/F2026-EyeQ/raw/main/documents/test_cases/DUAL_Test_Cases.xlsx)
- Sprint 2: [View Test Cases Spreadsheet as PDF](https://github.com/htmw/F2026-EyeQ/blob/main/documents/test_cases/DUAL_Test_Cases_Sprint_2.pdf) | [View Test Cases Spreadsheet as Excel Workbook](https://github.com/htmw/F2026-EyeQ/raw/main/documents/test_cases/DUAL_Test_Cases_Sprint_2.xlsx)
- Sprint 3: [View Test Cases Spreadsheet as PDF](https://github.com/htmw/F2026-EyeQ/blob/main/documents/test_cases/DUAL_Test_Cases_Sprint_3.pdf) | [View Test Cases Spreadsheet as Excel Workbook](https://github.com/htmw/F2026-EyeQ/raw/main/documents/test_cases/DUAL_Test_Cases_Sprint_3.xlsx)
