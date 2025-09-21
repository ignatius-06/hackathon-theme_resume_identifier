# Automated Resume Relevance Check System

Overview:
This lightweight tool compares a resume against a job description and outputs:
- Relevance Score (0-100)
- Verdict (High / Medium / Low Suitability)
- Matched Skills
- Missing Skills

Requirements:
pip install pymupdf python-docx

Files:
- resume_checker_fast.py
- sample_resume.pdf
- jd.docx
- README.txt
- pitch_script.txt
- explain_paragraph.txt
- slide_content.txt

How to run:
1. Place your files (resume and jd) in the same folder as resume_checker_fast.py
2. Edit filenames in the script if needed (lines at top of __main__)
3. Run:
   python resume_checker_fast.py

Expected output example:
📊 Resume Evaluation Results:
Relevance Score: 62.5
Verdict: Medium Suitability
Matched Skills: ['python', 'sql']
Missing Skills: ['tableau', 'aws']

Notes:
- Remove personal details from resumes before sharing publicly.
- This is a fast MVP: semantic/LLM matching can be added later.
