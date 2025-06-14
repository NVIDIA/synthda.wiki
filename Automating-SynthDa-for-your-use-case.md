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
[Pretrained Files Drive Link](https://drive.google.com/drive/folders/1E-ZslWCYv07YeGJbQxSFM3GiVt6tKrNk?usp=sharing)

Refer to each repository's documentation for correct placement.

---

## 🎯 Step 5: Run and Verify Individual Repositories

### StridedTransformer-Pose3D
- Place `.pth` files under:
  - `./checkpoint/pretrained/`
  - `./demo/lib/checkpoint/`
- Test using:

```bash
python demo/vis.py --video demo/video/sample_video.mp4
```
- Output is stored in `demo/output/sample_video/`

### text-to-motion
- Replace with your own `checkpoints/kit/` and `checkpoints/t2m/`
- Test using:

```bash
python gen_motion_script.py --name Comp_v6_KLD01 --text_file input.txt --repeat_time 1
```
- Output: `.npy` files under `eval_results/...`

### joints2smpl
- Place SMPL models under `smpl_models/smpl/`
- Test using:

```bash
python fit_seq.py --files demo/demo_data/test_motion2.npy
```
- Output: `.obj` files in `demo/demo_results/`

### Blender
- Download Blender v3.0.0
- Place `animation_pose.py` in the same directory
- Create `angleInput.txt` with value like "front"
- Run:

```bash
./blender -b -P animation_pose.py -- --name <folder_with_ply_files>
```

---

## ⚡ AutoSynthDA Workflow Overview

1. **Train Baseline:**
```python
train_model(weight=None)
baseline_accuracy = evaluate_model()
```

2. **Sample Videos:**
```python
sample_real_videos('class_1', num_samples=5)
```

3. **Evaluate with Synthetic Augmentation:**
```python
def evaluate_accuracy(weight, mode='syn_real'):
    if not video_exists_for_weight(weight):
        generate_synthetic_videos(weight, mode)
    add_to_training_set(weight)
    train_model(weight)
    return evaluate_model()
```

> Note: The `generate_synthetic_videos` function performs interpolation using the current weight setting. It does **not** regenerate poses from StridedTransformer or text-to-motion in each iteration. These pose pairs are generated once at the beginning of the process and reused. Only the interpolation between poses is re-computed when adjusting weights.

4. **Iterative Training Loop:**
```python
def run_iterative_training(start_weight=0.5, mode='syn_real'):
    ...
```

---

## 🔧 Troubleshooting

### Common Issues
- **Model path errors:**
  - Double-check pretrained model placement
- **NumPy or chumpy import errors:**
  - Modify deprecated `np.float` / `np.bool` to `float` / `np.bool_` in relevant files
- **Python version mismatch:**
  ```bash
  sudo ln -s $(which python3) /usr/local/bin/python
  ```
- **SpaCy error:**
  ```bash
  python -m spacy download en_core_web_sm
  ```
- **FFmpeg error:**
  ```bash
  conda install -c conda-forge ffmpeg
  ```

---

## 📖 Reference Files & Scripts
- `.env`: Paths and keys
- `running.py`: Synthetic video generation functions
- `test.ipynb`: Use case examples for iterative runs

---

This guide ensures all AutoSynthDA components are installed and tested before full-pipeline use. For debugging code or scripts, refer to your respective `run_*.py` or `main.py` modules.

