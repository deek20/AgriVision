# AgriVision

AgriVision is a lightweight agricultural video super-resolution framework for precision agriculture. It enhances low-resolution field imagery and studies whether super-resolution can improve weed identification performance.

The project uses the DeepWeeds dataset and focuses on agricultural image/video restoration, 4K super-resolution, and weed classification.

## Overview

AgriVision-v2 is designed with two operating modes:

1. **HR-faithful SR mode**  
   Optimized for visual reconstruction and 4K agricultural video generation.

2. **Task-aware SR mode**  
   Optimized for improving downstream weed classification from low-resolution image sequences.

This separation is important because visually faithful super-resolution and recognition-oriented super-resolution do not always optimize the same features.

## Dataset

Current dataset: **DeepWeeds**

The dataset and generated image sequences are not included in this repository because of file size.

Expected local structure:

```text
AgriVision/
├── images/
├── generated_sequences/
├── labels/
│   └── labels.csv
├── models/
├── videos/
└── results/
The labels file contains:

Filename, Label, Species
with 9 classes:

Label	Species
0	Chinee apple
1	Lantana
2	Parkinsonia
3	Parthenium
4	Prickly acacia
5	Rubber vine
6	Siam weed
7	Snake weed
8	Negative
Method
The AgriVision pipeline is:

Low-resolution 5-frame agricultural sequence
        ↓
AgriVision super-resolution model
        ↓
Enhanced center frame
        ↓
Weed classification model
        ↓
Predicted weed species
The x4 SR model is trained using realistic degradation:

HR image sequence
→ downsampling
→ blur
→ noise
→ brightness/contrast variation
→ LR sequence
For 4K output, AgriVision uses tiled inference:

960x540 LR input → x4 SR → 3840x2160 output
Models
Final models used in this project:

Model	Purpose
agrivision_v2_x4_hr_faithful.pth	Visual restoration and 4K SR video generation
agrivision_v2_x4_task_aware.pth	Weed classification improvement
compare_hr_classifier.pth	HR upper-bound classifier
compare_task_sr_classifier.pth	Task-aware SR classifier
Large model files are not stored directly in this repository.

SR Metric Comparison
Method	PSNR	SSIM	MAE
HR-faithful SR	19.99	0.4417	0.0752
Task-aware SR	19.72	0.4577	0.0784
LR Upsampled	18.95	0.3028	0.0849
Reconstruction SR	16.27	0.2707	0.1255
Interpretation
HR-faithful SR gives the best PSNR and lowest MAE, making it the best mode for visual reconstruction.

Task-aware SR gives the best SSIM and the best classification performance, making it better suited for precision agriculture decision tasks.

Weed Classification Results
Method	Validation Accuracy
LR Direct	70.33%
Reconstruction SR	69.67%
Task-aware AgriVision SR	75.17%
HR Upper Bound	81.17%
Task-aware AgriVision improves weed classification by 4.83 percentage points over direct low-resolution classification.

Key Findings
Super-resolution optimized only for reconstruction does not necessarily improve classification.
Task-aware SR improves weed identification from low-resolution agricultural sequences.
HR-faithful SR is better for human visual inspection and 4K video generation.
Task-aware SR is better for recognition and precision agriculture classification workflows.
AgriVision benefits from separating visual restoration and recognition-oriented modes.
Outputs
Generated outputs include:

results/
├── sr_metric_comparison.csv
├── task_aware_confusion_matrix.png
├── five_panel_sr_comparison.png
└── visual comparison examples
Large outputs such as 4K videos and model weights are excluded from GitHub.

Large Files
The following are intentionally excluded from this repository:

images/
generated_sequences/
labels/
models/
videos/
*.pth
*.pt
*.mp4
*.avi
*.mov
deepweeds.zip
Recommended storage for large files:

Google Drive
OneDrive
Kaggle Dataset
Hugging Face Hub
Installation
pip install -r requirements.txt
Requirements
Main dependencies:

torch
torchvision
pandas
numpy
Pillow
tqdm
matplotlib
scikit-learn
torchmetrics
imageio
imageio-ffmpeg
Status
Research prototype.

Author
Developed by deek20.
