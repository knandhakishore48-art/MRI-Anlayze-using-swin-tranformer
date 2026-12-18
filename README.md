# NeuroTrust — Brain MRI workspace

Clinic accounts upload BraTS NIfTI volumes and review a measured tumor report.

## Run locally

```bash
cd prototype
npm install
npm run dev
```

Open the URL Vite prints (usually `http://localhost:5173`).

Create an account with your name, hospital, email, and a password of at least 8 characters. Each account only sees its own patients and reports. Account data stays in this browser.

## Workflow

1. Sign in
2. Dashboard
3. Analyzer: patient details, then `.nii` or `.nii.gz` volumes (T1, T1 contrast, T2, FLAIR). Swin Transformer (SwinUNETR) produces the tumor mask.
4. Segmentation tool: upload one mask file to see the labeled problem in that file
5. Patient list and analysis history
6. Download the PDF report

On the Analyzer upload step, an existing SwinUNETR prediction mask can be selected to prepare a report without running inference again. Keep the BraTS-GLI ground-truth file in the separate evaluation field.

## Swin Transformer

Segmentation uses the published BraTS SwinUNETR fold 1 checkpoint (Swin Transformer encoder, feature size 48). Start it before an analysis:

The checkpoint's four input channels follow the official BraTS21 fold order: FLAIR, T1ce, T1, T2. Prediction decoding follows MONAI's official BraTS21 `test.py`: output channel 1 maps to label 2, channel 0 to label 1, and channel 2 to label 4, in that overwrite order. See the [official fold list](https://developer.download.nvidia.com/assets/Clara/monai/tutorials/brats21_folds.json) and [MONAI inference code](https://github.com/Project-MONAI/research-contributions/blob/main/SwinUNETR/BRATS21/test.py).

```powershell
Set-Location 'C:/brain truma/prototype'
py -3 -m venv server/.venv
	.\server\.venv\Scripts\python.exe -m pip install -r server/requirements.txt
npm run model
```

Run the model command in one PowerShell terminal. It uses `server\.venv` and starts Uvicorn on port 8010. CPU threads default to the lesser of logical CPU count and 8; set `$env:SWINUNETR_NUM_THREADS` before startup to override. Verify it with `http://127.0.0.1:8010/api/health`; the response reports the Python executable and inference device. Start the frontend in a second terminal from the same directory with `npm run dev`. The app proxies `/api` requests to the local model service. Inference is queued as a background job so browser polling does not hold a long request open. A single measured CPU ROI forwards in about 41–49 seconds; the complete case is estimated at approximately 18–20 minutes, but end-to-end inference has not been re-run after these changes.

Ground-truth evaluation recognizes BraTS-GLI labels `0/1/2/3/4` (with `3` as ET and `4` as resection cavity) and legacy BraTS labels `0/1/2/4` (with `4` as ET). BraTS-GLI resection-cavity voxels are excluded from WT/TC/ET metrics. Evaluation errors are reported in the results without discarding a completed segmentation. Run the backend metric regression tests from `prototype\server`:

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```

This software is an assistive review tool. It is not a medical device and must not be used as a diagnosis.
