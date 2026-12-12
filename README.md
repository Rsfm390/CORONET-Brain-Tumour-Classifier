# CORONET-Brain-Tumour-Classifier
CORONET

A deep learning system for classifying brain tumours (glioma, meningioma, pituitary tumour, no tumour) from MRI scans, built to test whether a custom-designed CNN trained from scratch can match or outperform large pretrained architectures (ResNet50, EfficientNetB2) on this task.

Developed as an independent research project, presented at SciFest 2026 (National Final), and submitted to MSF (Médecins Sans Frontières) Scientific Days 2026 under the title "CORONET: An Offline-Capable, CPU-Optimised Custom Residual CNN for Brain Tumour MRI Identification and Classification in Low-Resource Humanitarian Settings."

## Research question
Can a custom residual CNN, trained from scratch on a domain-specific dataset, match or exceed the performance of pretrained transfer-learning models for MRI-based brain tumour classification, while remaining lightweight enough to run offline on a CPU without cloud access?

## Results summary
Model	Validation accuracy	Notes:
- Gen 1 (custom residual CNN)	~95.4%	Baseline custom architecture
- Gen 2 (deeper custom residual CNN)	~95.3%	Outperforms ResNet50 on glioma recall (85.0% vs   76.5%) — the clinically critical class
- ResNet50 (partial fine-tuning)	~95.4%	Transfer learning baseline
- EfficientNetB2 (feature extraction)	~92.0%	Underperforms — domain shift from ImageNet        natural images to MRI data
- Gen 3	— Outperforms Gen 4 by 0.22 percentage points on raw test accuracy                      (McNemar's test, p   = 0.0269)
- Gen 4 (production pipeline)	—	Adds Attention U-Net preprocessing + Grad-CAM++ explainability
- Gen 4 AT	—	Adversarially trained variant of Gen 4
- Gen 5	—	Adversarial training experiments; includes a no-adversarial control run
- Attention U-Net (Oktay et al., 2018)	Dice 0.8662, IoU 0.7858	Trained on BraTS 2023 GLI;      used as a preprocessing stage (mask → bounding box → crop → resize → classification)

Key finding: per-class recall matters more than overall accuracy in a clinical context. EfficientNetB2's underperformance demonstrates that ImageNet pretraining does not transfer reliably to MRI data (domain shift).

A statistically corrected McNemar's test (real per-image predictions) shows the Gen 3 rerun (99.33% test accuracy) significantly outperforms Gen 4 (99.11%) on raw accuracy (p = 0.0269); Gen 4's value lies in its added calibration, robustness, interpretability and safety rather than a straightforward accuracy gain.

## What the notebook covers
- 01_gen1_gen2_dataset_scaling.ipynb	Gen 1 and Gen 2 training, plus the dataset-scaling               experiment
- 02_coronet_gen4.ipynb	Gen 4 production pipeline (U-Net preprocessing + Grad-CAM++)
- 03_gen4_at_run.ipynb	Gen 4 adversarially trained (AT) variant
- 04_gen3_vs_gen4_mcnemars_test.ipynb	Statistical comparison of Gen 3 vs Gen 4                         (McNemar's test)
- 05_gen4_adversarial_robustness_test.ipynb	Adversarial robustness testing of Gen 4
- 06_gen5_adversarial_training.ipynb	Gen 5 adversarial training
- 07_gen5_control_no_adversarial.ipynb	Gen 5 control run, no adversarial training
- 08_unet_coronet.ipynb	Attention U-Net training on BraTS 2023 GLI

## Clinical validation
A consultant Neuroradiologist at Beaumont Hospital independently reviewed and validated core design choices, e.g., batch processing for usability, attention-based explainability, and the roadmap toward 3D volumetric analysis.

## Data
Classification data: nine public Kaggle brain tumour MRI datasets
Segmentation data: BraTS 2023 GLI (1,251 patients, T2-FLAIR axial slices)
No private or identifiable patient data is used in this repository
Running the app locally
The diagnostic app (Gradio) currently only runs locally; it is not hosted publicly.

- git clone https://github.com/Rsfm390/CORONET-Brain-Tumour-Classifier.git
- cd CORONET-Brain-Tumour-Classifier
- set ANTHROPIC_API_KEY=Secret
- python app.py
Then open the local URL Gradio prints in your terminal (typically http://127.0.0.1:7860).

## License
This project is released under the PolyForm Noncommercial License. Noncommercial use is free for anyone, regardless of organisation size. Commercial use requires a separate licence; contact the author.
