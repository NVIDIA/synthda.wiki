
# 🧠 AutoSynthDA Automation Guide for Interns

This document provides a step-by-step guide to setting up the automated pipeline. It explains how to install dependencies, place pretrained models, test components, and resolve common issues. This version aligns with the AutoSynthDA functions and workflow. Main details for the set up of the individual repos are in the other wiki page.

---

## 📦 Step 1: Install Required Packages

Install the required packages using pip:

```bash
pip install -r requirements.txt
```

---

## 📁 Step 2: Clone Required Repositories

AutoSynthDA depends on the following repositories:

- StridedTransformer-Pose3D
- text-to-motion
- joints2smpl
- Blender (v3.0+)
- SlowFast

Ensure each repo is cloned and paths are set in `.env`.

---

## ⚙️ Step 3: Configuration Setup

Create a `.env` file with:

- OpenAI GPT API key
- Absolute paths to each cloned repository

---

## 💾 Step 4: Download Pretrained Models

Download pretrained checkpoints:  
👉 [Pretrained Files Drive Link](https://drive.google.com/drive/folders/1E-ZslWCYv07YeGJbQxSFM3GiVt6tKrNk?usp=sharing)

Refer to each repository's documentation for correct placement.

---

## 🎯 Step 5: Run and Verify Individual Repositories

### StridedTransformer-Pose3D

```bash
# Place .pth files under:
#   ./checkpoint/pretrained/
#   ./demo/lib/checkpoint/

python demo/vis.py --video demo/video/sample_video.mp4
# Output: demo/output/sample_video/
```

### text-to-motion

```bash
# Place models in:
#   ./checkpoints/kit/
#   ./checkpoints/t2m/

python gen_motion_script.py --name Comp_v6_KLD01 --text_file input.txt --repeat_time 1
# Output: .npy in eval_results/...
```

### joints2smpl

```bash
# SMPL models go under:
#   smpl_models/smpl/

python fit_seq.py --files demo/demo_data/test_motion2.npy
# Output: demo/demo_results/test_motion2/
```

### Blender

```bash
# Download Blender v3.0.0, place animation_pose.py and angleInput.txt
# Run the following:

./blender -b -P animation_pose.py -- --name <folder_with_ply_files>
```

---

## ⚡ AutoSynthDA Workflow Overview

### 1. Train Baseline

```python
train_model(weight=None)
baseline_accuracy = evaluate_model()
```

### 2. Sample Videos

```python
sample_real_videos('class_1', num_samples=5)
```

### 3. Evaluate with Synthetic Augmentation

```python
def evaluate_accuracy(weight, mode='syn_real'):
    if not video_exists_for_weight(weight):
        generate_synthetic_videos(weight, mode)
    add_to_training_set(weight)
    train_model(weight)
    return evaluate_model()
```

> 🔁 The `generate_synthetic_videos` function performs interpolation using the current weight setting.  
> It does **not** regenerate poses from StridedTransformer or text-to-motion in each iteration.  
> Pose data is generated once at the start and reused; only interpolation is updated.

---

## 🔁 Iterative Training Loop

The iterative training loop refines synthetic video augmentation to improve model performance for a minority action class:

- It begins with a pair of pose sequences — either real + synthetic (from text-to-motion) or real + real.
- These pairs are interpolated using a starting weight (e.g., 0.5).
- The interpolated pose sequences are rendered into synthetic videos using `joints2smpl` and Blender.
- These synthetic videos are added into the minority class folder of the training set.
- An action recognition model (e.g., TAO Action Recognition or SlowFast) is trained.
- The model is evaluated against the prepared test set and compared to the baseline.
- If the performance is **worse than baseline**, interpolation quality must be improved:
  - The interpolation weight is adjusted based on loss (finite approximation).
  - The process repeats: interpolate → render → augment → train → evaluate.
- Once the new performance is **> 0.5% higher than baseline**, the loop stops.

**✅ Final Output:**  
A training dataset where the minority class is augmented with interpolated synthetic videos.

---

### 🔢 Pseudocode

```python
# Assume functions for:
# generate_pose_pairs(), interpolate_poses(weight), render_to_video(), 
# add_to_training_set(), train_model(), evaluate_model(), calculate_new_weight()

def iterative_training_loop(initial_weight=0.5, threshold=0.5):
    baseline_acc = evaluate_model(use_augmented=False)
    current_weight = initial_weight

    # Step 1: Generate pose pairs once (real+real or real+synthetic)
    pose_pairs = generate_pose_pairs()

    while True:
        # Step 2: Interpolate poses with current weight
        interpolated_poses = interpolate_poses(pose_pairs, current_weight)

        # Step 3: Render interpolated poses to video
        render_to_video(interpolated_poses, weight=current_weight)

        # Step 4: Add synthetic videos to train set
        add_to_training_set(weight=current_weight)

        # Step 5: Train and evaluate model
        train_model(weight=current_weight)
        acc = evaluate_model()

        # Step 6: Compare with baseline
        if acc >= baseline_acc + threshold:
            break  # Improvement achieved

        # Step 7: Adjust weight
        current_weight = calculate_new_weight(
            previous_weight=current_weight,
            previous_accuracy=acc
        )
```

---

## 🔧 Troubleshooting

### Common Issues

- **Model path errors:**  
  Double-check pretrained model placement

- **NumPy or chumpy import errors:**  
  Replace deprecated `np.float` / `np.bool` with `float` / `np.bool_`

- **Python not linked to Python 3:**  
  ```bash
  sudo ln -s $(which python3) /usr/local/bin/python
  ```

- **SpaCy not installed:**  
  ```bash
  python -m spacy download en_core_web_sm
  ```

- **FFmpeg missing:**  
  ```bash
  conda install -c conda-forge ffmpeg
  ```

---

## 📖 Reference Files & Scripts

- `.env`: Configuration variables  
- `running.py`: Synthetic video generation logic  
- `test.ipynb`: Main iterative loop and evaluation examples  

---

This guide ensures all AutoSynthDA components are installed and tested before full-pipeline use. For debugging code or scripts, refer to your respective `run_*.py` or `main.py` modules.
