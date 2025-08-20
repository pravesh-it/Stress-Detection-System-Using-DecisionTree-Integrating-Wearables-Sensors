# Human Stress Detection

A Streamlit application that detects human stress levels using classical machine learning on physiological features such as GSR, respiration rate, body temperature, limb movement, blood oxygen, REM, sleeping hours, and heart rate.

## Features
- Interactive Streamlit UI with sidebar navigation
- Pages: Home, Data Info, Detection
- Decision Tree Classifier for prediction

## Tech Stack
- Python 3.8+
- Streamlit
- scikit-learn
- pandas, numpy

## Project Structure
```
Stress_Detection_System/
├── Src_Code/
│   ├── main.py               # Streamlit app entrypoint
│   ├── web_functions.py      # Data loading and ML helpers
│   ├── Tabs/
│   │   ├── home.py
│   │   ├── data.py
│   │   └── detect.py
│   └── requirements.txt      # Python dependencies
├── Presentation/             # (optional) presentation materials
├── Published_Research_Paper/ # (optional) paper/materials
└── README.md
```

## Getting Started

### 1) Clone your repository
Replace with your own repo URL when publishing on GitHub.
```bash
git clone https://github.com/pravesh-it/Stress-Detection-System-Using-Decision-Tree.git
cd Stress-Detection-System-Using-Decision-Tree
```

### 2) Create and activate a virtual environment (recommended)
Windows (PowerShell):
```powershell
python -m venv .venv
.\.venv\Scripts\activate
```
macOS/Linux (bash):
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3) Install dependencies
If `Src_Code/requirements.txt` is present:
```bash
pip install -r Src_Code/requirements.txt
```
If you need to install manually:
```bash
pip install streamlit scikit-learn pandas numpy
```

### 4) Run the app
From the project root:
```bash
cd Src_Code
streamlit run .\main.py
```
Streamlit will open in your browser (or show a local URL to open).

## How to Use
- Use the sidebar to navigate between pages
  - Home: overview
  - Data Info: preview data, view column info and summary
  - Detection: set feature sliders and click Detect to get a stress level

## Notes
- Dataset: Ensure the dataset path used in `web_functions.load_data()` is correct for your environment.
- Images: The Home page expects `home.jpg` in an accessible path (default in `Src_Code/Tabs/`); update `home.py` if needed.

## Troubleshooting
- streamlit: command not found → Activate the virtual environment and/or `pip install streamlit`.
- ModuleNotFoundError for pandas/numpy/sklearn → `pip install -r Src_Code/requirements.txt`.
- Port already in use → Run with:
```bash
streamlit run .\main.py --server.port 8502
```
