Physician Notetaker
📄 Overview

The Physician Notetaker is a Python-based NLP pipeline that processes medical transcripts and automatically generates structured outputs, including:

Extracted Entities – Symptoms, Treatments, and Diagnoses mentioned in the transcript.

Medical Summary – A concise summary of patient complaints, treatments, and diagnoses.

SOAP Note – A fully formatted Subjective, Objective, Assessment, and Plan note.

This tool is designed to assist healthcare professionals in quickly documenting patient interactions from conversational transcripts.

🛠 Features

Entity Extraction: Automatically identifies symptoms, treatments, and diagnoses from patient-physician conversations.

Medical Summary Generation: Produces a structured summary of the patient’s medical condition.

SOAP Note Generation: Generates a complete SOAP note in a standardized format.

Human-like Output: Outputs and comments are written in natural language, resembling manual documentation.

💻 Setup Instructions
1. Clone the repository
git clone <your-repo-url>
cd Physician_Notetaker

2. Create a Python environment (recommended)
conda create -n physnote python=3.10 -y
conda activate physnote

3. Install dependencies
pip install -r requirements.txt


Required Libraries:

spacy

transformers

torch (CPU-only if GPU unavailable)

nltk

textblob

json

4. Download spaCy Model
python -m spacy download en_core_web_sm

5. Run the Notebook or Script

Option 1: Jupyter Notebook

jupyter notebook notebooks/01_pipeline_demo.ipynb


Option 2: Python Script

python src/nlp_pipeline.py


Input: A medical transcript (data/sample_transcript.txt).

Output: JSON with Extracted_Entities, Medical_Summary, and SOAP_Note.

📂 Folder Structure
Physician_Notetaker/
├── data/
│   └── sample_transcript.txt       # Example transcript
├── notebooks/
│   └── 01_pipeline_demo.ipynb      # Jupyter Notebook demo
├── src/
│   └── nlp_pipeline.py             # NLP pipeline script
├── requirements.txt                # Python dependencies
└── README.md                       # Setup instructions

📝 Example Output
{
  "Extracted_Entities": {
    "SYMPTOM": ["pain", "discomfort", "stiffness"],
    "TREATMENT": ["sessions", "physiotherapy", "painkillers"],
    "DIAGNOSIS": ["whiplash", "injury"]
  },
  "Medical_Summary": {
    "Patient_Name": "Ms. Jones",
    "Symptoms": ["pain", "discomfort", "stiffness"],
    "Treatment": ["sessions", "physiotherapy", "painkillers"],
    "Diagnosis": ["whiplash", "injury"]
  },
  "SOAP_Note": {
    "Subjective": "Patient reports: pain, discomfort, and stiffness.",
    "Objective": "Physical exam: full mobility, no tenderness observed.",
    "Assessment": "Whiplash injury, improving.",
    "Plan": "Continue physiotherapy as needed; follow-up if symptoms worsen."
  }
}

⚡ Notes

The pipeline works with text-based transcripts only.

Outputs are human-like and readable, not generic AI text.

Supports both rule-based and deep learning entity extraction.

CPU-only environments are fully supported.