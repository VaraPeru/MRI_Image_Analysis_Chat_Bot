# MRI_Image_Analysis_Chat_Bot
A chatbot that explains brain MRI with glioma segmentation and analysis results in plain language. It uses Llama 3.1 (Ollama) with only the measured findings and cited reference notes, never the images. Rule-based safety checks block diagnosis, add clinical cautions and tag every answer by source. Educational prototype, not a medical device.

Upload a four-sequence brain MRI, segment tumour sub-regions with a pretrained MONAI model, explore the results
in an interactive viewer, and ask a local, safety-checked chatbot about them.

> **Educational research prototype, not a medical device.** It does not diagnose, recommend treatment or
> predict outcomes.

## What it does

- **Validate**: checks four NIfTI files (T1, T1ce, T2, FLAIR) for shape, alignment, orientation and spacing.
- **Segment**: MONAI `brats_mri_segmentation` (SegResNet, BraTS 2018), or a clearly labelled demo mask.
- **Measure**: region volumes, side, largest slice, bounding box, and lobe-level location via atlas registration.
- **View**: axial, coronal and sagittal overlay (red = core, green = edema, yellow = enhancing).
- **Chat**: Llama 3.1 8B through Ollama answers from the findings JSON and local notes only, never the images.

## Quick start

```bash
python -m venv neuroproj && neuroproj\Scripts\activate     # Python 3.10 or 3.11 recommended
pip install -r requirements.txt
python scripts/download_model.py                            # MONAI segmentation model
ollama pull llama3.1:8b && python scripts/check_ollama.py   # free local chatbot
python -m streamlit run app.py                              # opens http://localhost:8501
```

Optional atlas location:

```bash
pip install -r requirements-atlas.txt
python scripts/download_atlas.py
```

No model yet? Choose **Demo** mode in the app, or click **Use synthetic phantom** to try it without any data.

## Scripts

| Script | Purpose |
|---|---|
| `run_inference.py` | Analyse one study from the command line; saves `findings.json` and the mask |
| `download_model.py` | Download and verify the MONAI bundle (`--verify-only` to just check) |
| `check_ollama.py` | Check Ollama is running and the model answers |
| `download_atlas.py` | Download the atlas; `--t1 --seg` tests location on a saved result |
| `evaluate_chatbot.py` | Score the chatbot on grounding and safety (`--provider ollama`) |
| `evaluate_segmentation.py` | Dice scores against BraTS ground truth on a patient-level split |
| `make_synthetic_study.py` | Write a synthetic test phantom (no patient data) |

Example:

```bash
python scripts/run_inference.py --t1 X_t1.nii.gz --t1ce X_t1ce.nii.gz --t2 X_t2.nii.gz --flair X_flair.nii.gz --mode real --out results/X
```

On Windows PowerShell, keep the command on one line or end each line with a backtick (`` ` ``), not `\`.

## Chatbot safety

- Emergencies and "should I skip the doctor?" get a fixed reply that never reaches the LLM.
- Diagnosis, treatment and prognosis questions get a cautioned, general answer that ends with a clinician reminder.
  Set `CLINICAL_QUESTIONS_MODE=refuse` in `.env` for fixed refusals instead.
- An output guard replaces any answer that names a diagnosis, recommends treatment or gives survival figures.

## Limitations

- Trained on adult pre-operative gliomas only.
- Needs BraTS-style preprocessed input.
- Atlas location is approximate.
- No calibrated confidence scores.
