Diagrams for the final DUAL app (Sprint 3), drawn in Mermaid. Back to [Home](https://github.com/htmw/F2026-EyeQ/wiki).

## Conceptual Diagram

From the data to the screening app (read left to right).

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

## Sequence Diagram

One screening, step by step (read top to bottom).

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

## Class Diagram (UML)

Main classes and scripts in the repository and how they connect.

```mermaid
classDiagram
  class preprocess_images {
    <<built script>>
    +crop_fundus(image)
    +preprocess_image(input_path, output_path)
  }
  class SharedResNetBackbone {
    <<built>>
    +forward(x) features
  }
  class DualNet {
    <<built>>
    +backbone SharedResNetBackbone
    +cataract_head Linear
    +glaucoma_head Linear
    +forward(x) scores
  }
  class GlaucomaNet {
    <<built>>
    +backbone SharedResNetBackbone
    +glaucoma_head Linear
    +forward(x) glaucoma score
  }
  class CataractOnlyNet {
    <<built>>
    +backbone SharedResNetBackbone
    +cataract_head Linear
    +forward(x) cataract score
  }
  class FundusDataset {
    <<built ODIR only>>
    +labels_csv eye_labels_task7.csv
    +image_dir
    +split
    +transform
    +len(dataset)
    +dataset[index] image, labels
  }
  class train_dual {
    <<built script, first version>>
    +calculate_positive_weights(labels_csv)
    +train_one_epoch()
    +validate()
    +main()
  }
  class train_dual_task11 {
    <<built script>>
    +train_seed(seed) best checkpoint
    +train_epoch()
    +evaluate() cataract, glaucoma and mean AUROC
    +upsert_csv()
  }
  class train_glaucoma_and_cataract {
    <<built scripts>>
    +train_seed(seed) best checkpoint
    +train_one_epoch()
    +validate() AUROC
    +save_result()
    +save_training_history()
  }
  class quality_check {
    <<built script>>
    +check(photo) status, reason
  }
  class eye_view_check {
    <<built script>>
    +border_corners(img)
    +check(photo) status, cropped
  }
  class Calibrator {
    <<built>>
    +fit_platt_scaling(logits, labels) scale, offset
    +select_threshold(probabilities, labels) cutoff
    +choose_margin(probabilities, threshold) uncertain band
    +decision_metrics() refer, uncertain, no concern
  }
  class evaluate_internal_test {
    <<built script>>
    +run_preflight() frozen settings and paths
    +load_models(kind, seed) shared or single-disease
    +calibrate_and_decide() refer, uncertain, no concern
    +run_internal_test() prediction CSVs
  }
  class compute_internal_auc_ci {
    <<built script>>
    +bootstrap_patient_indices() patient-clustered
    +compute_results() AUROC with 95% CI
  }
  class evaluate_external {
    <<built script>>
    +read_dataset() labels/external/*.csv
    +preflight()
    +infer()
    +evaluate()
    +write_report()
  }
  class external_metrics {
    <<built>>
    +calculate_metrics()
    +bootstrap_indices()
    +add_intervals() 95% CI
  }
  class compute_task17_paired_differences {
    <<built script>>
    +paired_result() shared minus single-disease AUROC
  }
  class investigate_acrima {
    <<built scripts>>
    +size: within_label_spearman() image width vs score
    +scale: half_scale(), paired_auc_interval()
    +scale_seeds: build_model(kind, seed) 3 seeds
  }
  class GlaucomaGradCAM {
    <<built>>
    +generate(image_tensor) heatmap
    +close()
  }
  class CataractGradCAM {
    <<built>>
    +generate(image_tensor) heatmap
    +close()
  }
  class evaluate_glaucoma_optic_disc_hits {
    <<built script>>
    +evaluate_origa() disc mask
    +evaluate_drishti() softmap
  }
  class evaluate_synthetic_blur {
    <<built script>>
    +select_validation_images()
    +run_synthetic_blur_experiment()
  }
  class evaluate_media_opacity_holdout {
    <<built script>>
    +build_media_opacity_predictions() 63 held-out eyes
  }
  class OnnxScreening {
    <<built, live app>>
    +session dual_seed42.onnx
    +screen(image) predictions, heatmaps
  }
  class onnx_calibration {
    <<built>>
    +load_frozen_settings()
    +verify_checkpoint(path, sha256)
    +calibrate_logit(raw_logit, settings)
    +classify_probability(probability, settings)
  }
  class validate_onnx {
    <<built script>>
    +script: ONNX vs frozen validation scores, 1,024 photos
  }
  class mock_model {
    <<mock, local and tests only>>
    +predict(image) raw scores
    +calibrate(condition, raw_score)
    +heatmap(image, condition)
  }
  class ScreeningAPI {
    <<built>>
    +main.py endpoints
    +auth.py sign-in and sessions
    +reports.py PDF exports
    +service.py upload, screen, history, Supabase Storage
    +results.py per condition and overall result
    +db.py PostgreSQL tables on Supabase
  }

  DualNet *-- SharedResNetBackbone
  GlaucomaNet *-- SharedResNetBackbone
  CataractOnlyNet *-- SharedResNetBackbone
  FundusDataset ..> preprocess_images : reads its output
  train_dual --> DualNet
  train_dual --> FundusDataset
  train_dual_task11 --> DualNet
  train_dual_task11 --> FundusDataset
  train_glaucoma_and_cataract --> GlaucomaNet
  train_glaucoma_and_cataract --> CataractOnlyNet
  train_glaucoma_and_cataract --> FundusDataset
  Calibrator ..> DualNet : uses scores
  Calibrator ..> GlaucomaNet : uses scores
  Calibrator ..> CataractOnlyNet : uses scores
  evaluate_internal_test --> DualNet
  evaluate_internal_test --> GlaucomaNet
  evaluate_internal_test --> CataractOnlyNet
  evaluate_internal_test --> FundusDataset
  evaluate_internal_test ..> Calibrator : frozen settings
  compute_internal_auc_ci ..> evaluate_internal_test : reads predictions
  evaluate_external --> DualNet
  evaluate_external --> GlaucomaNet
  evaluate_external --> CataractOnlyNet
  evaluate_external ..> Calibrator : frozen settings
  evaluate_external --> external_metrics
  compute_task17_paired_differences ..> compute_internal_auc_ci : internal predictions
  compute_task17_paired_differences ..> evaluate_external : external predictions
  investigate_acrima ..> evaluate_external : frozen ACRIMA predictions
  investigate_acrima --> DualNet
  investigate_acrima --> GlaucomaNet
  GlaucomaGradCAM ..> DualNet : hooks layers, seed 42
  CataractGradCAM ..> DualNet : hooks layers, seed 42
  evaluate_glaucoma_optic_disc_hits ..> GlaucomaGradCAM : reads heatmaps
  evaluate_synthetic_blur --> DualNet
  evaluate_synthetic_blur ..> Calibrator : frozen settings
  evaluate_media_opacity_holdout --> DualNet
  evaluate_media_opacity_holdout --> FundusDataset
  evaluate_media_opacity_holdout ..> Calibrator : frozen settings
  OnnxScreening ..> DualNet : exported seed 42, with Grad-CAM maps
  OnnxScreening --> onnx_calibration
  onnx_calibration ..> Calibrator : frozen settings
  validate_onnx --> OnnxScreening
  validate_onnx ..> preprocess_images : preprocess_image
  ScreeningAPI --> quality_check
  ScreeningAPI --> eye_view_check
  ScreeningAPI ..> preprocess_images : crop_fundus
  ScreeningAPI --> OnnxScreening : DUAL_MODEL_MODE=onnx
  ScreeningAPI --> mock_model : DUAL_MODEL_MODE=mock
```

## Use Case Diagram

What a clinician can do in the app.

```mermaid
flowchart LR
  U(["Clinician"])
  subgraph SYS["DUAL screening app"]
    direction TB
    UC1(["Sign in / sign out"])
    UC2(["Register a patient"])
    UC3(["Search patients and<br/>view a patient profile"])
    UC4(["Upload a fundus photo<br/>for one eye"])
    UC7(["Discard a photo<br/>before screening"])
    UC8(["Screen the photo"])
    UC10(["View screening history"])
    UC11(["View dashboard summary"])
    UC12(["Download screening PDF"])
    UC13(["Download patient PDF"])
    UC5(["Quality and close-up check"])
    UC6(["See why a photo was refused<br/>and upload another"])
    UC9(["View results: overall result,<br/>one chip per condition, heatmaps"])
  end
  M["ONNX model, seed 42<br/>on Google Cloud Run"]
  U --- UC1
  U --- UC2
  U --- UC3
  U --- UC4
  U --- UC7
  U --- UC8
  U --- UC10
  U --- UC11
  U --- UC12
  U --- UC13
  UC4 -. "include" .-> UC5
  UC6 -. "extend: photo failed" .-> UC4
  UC8 -. "include" .-> UC9
  UC8 --- M
```
