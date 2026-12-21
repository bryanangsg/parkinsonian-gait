# Parkinson's Disease Classification & Disease Prediction

## Project Overview
This project analyses vertical ground reaction force (VGRF) gait recordings to (1) classify Parkinson's disease patients versus healthy controls and (2) predict disease severity using UPDRS, UPDRSM and Hoehn–Yahr scores. The analysis, feature engineering, model training and evaluation are contained in the Jupyter notebook `main-code.ipynb`.

## How to Run the Project (Google Colab)

### 1. Prepare the required files
You will need:
- `main-code.ipynb` — the main project notebook.
- The original Parkinsonian gait dataset `.txt` recording files, whose names begin with Ga, Ju or Si, stored in `data/txt_files/`.
- `subject_metadata.xls` — the participant metadata workbook, containing a worksheet named Sheet1.

**Dataset download**: The required dataset files are included in this GitHub repository. Click **Code → Download ZIP** and extract the files.

**Important**: The notebook does not download the dataset automatically. Ensure you have the raw dataset files before running it.

### 2. Set up Google Drive folders
In My Drive, there should be a main folder labelled `ParkinsonGait`, containing a folder labelled `data` that holds all the `.txt` files, and an Excel file titled `subject_metadata.xls`.

Copy the `.txt` files from the downloaded repository's `data/txt_files/` folder directly into `ParkinsonGait/data/`, and place `subject_metadata.xls` in `ParkinsonGait/`.

All raw `.txt` recordings should be directly inside `data/`, not in additional subfolders. Keep the original recording filenames because the notebook extracts participant identifiers and walk numbers from them.

### 3. Open the notebook in Google Colab
1. Go to https://colab.research.google.com/.
2. Select File → Upload notebook.
3. Upload `main-code.ipynb`.
4. Select a Python runtime using Runtime → Change runtime type. A CPU runtime is sufficient.

### 4. Install dependencies (if needed)
The notebook uses NumPy, pandas, Matplotlib, scikit-learn and statsmodels. In a new code cell at the top of the notebook, run:

```python
%pip install numpy pandas matplotlib scikit-learn statsmodels xlrd
```

Google Colab may already have some of these packages installed. The `xlrd` package is needed to read the `.xls` metadata file using pandas.

### 5. Mount Google Drive
The first code cell imports libraries and runs:

```python
from google.colab import drive
drive.mount('/content/drive')
```

Run this cell and follow the prompts to authorize access to the Google Drive account containing `ParkinsonGait`.

### 6. Verify dataset paths
The notebook expects these exact paths:

```python
data = '/content/drive/MyDrive/ParkinsonGait/data'
metadata = pd.read_excel('/content/drive/MyDrive/ParkinsonGait/subject_metadata.xls', sheet_name='Sheet1')
```

If you used a different folder location or metadata filename, update the paths in the Data Loading and Initial Inspection section before executing the full notebook.

### 7. Run all notebook cells
1. From the Colab menu, select Runtime → Run all (or run cells sequentially from top to bottom).
2. Wait for all code cells to complete.
3. Review the printed tables, model evaluation metrics and plots within the notebook.

Do not skip earlier cells: later sections depend on variables, datasets and fitted models created in previous cells. The notebook is intended to run in order from a fresh session.

## What the Notebook Does
1. Loads raw gait recordings and participant metadata.
2. Compares foot-contact force thresholds and extracts gait timing features.
3. Merges gait features with participant metadata.
4. Builds and compares alternative datasets, including averaged repeated walks.
5. Engineers gait features and evaluates Parkinson's disease classification models.
6. Evaluates disease-severity regression (UPDRS and UPDRSM) and Hoehn–Yahr classification models.
7. Displays evaluation metrics, model comparisons, figures and final findings.

## Expected Results
The notebook displays its results directly in Colab, including dataset summaries, feature analysis, classification performance (such as balanced accuracy and ROC-AUC), regression performance (such as MAE and R²), and Hoehn–Yahr classification performance (accuracy and macro F1). No separate command-line application or output file is required by the supplied notebook.

## Troubleshooting
- FileNotFoundError: Check that the `ParkinsonGait/data` directory and `subject_metadata.xls` are present in the mounted Drive at the exact paths above.
- ModuleNotFoundError: Run the dependency installation cell in Step 4, then rerun the notebook.
- Google Drive access error: Remount Drive and confirm that the authorized account contains the required dataset.
- Missing recordings or unexpected results: Check that the `.txt` files retain their original names and are placed directly inside `data/`.
