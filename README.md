# Resume OCR Extractor

## Overview
Resume OCR Extractor is a Python-based project that extracts and processes text from PDF resumes using Optical Character Recognition (OCR).

The project uses Tesseract OCR, OpenCV and PyMuPDF to convert resume pages into images, extract text, identify email addresses and detect predefined keywords. Detected keywords are visually highlighted using bounding boxes.

## Features
- Extracts pages from PDF resumes.
- Converts PDF pages into high-resolution images.
- Extracts text using Tesseract OCR.
- Identifies email addresses using Regular Expressions.
- Detects predefined keywords in resume content.
- Highlights detected keywords using OpenCV rectangles.
- Displays the processed resume image.

## Technologies Used
- Python
- OpenCV
- Pytesseract
- Tesseract OCR
- PyMuPDF
- NumPy
- Regular Expressions

## Project Workflow
1. Load the PDF resume using PyMuPDF.
2. Convert the PDF page into an image.
3. Read the image using OpenCV.
4. Extract text using Tesseract OCR.
5. Identify email addresses using Regular Expressions.
6. Detect predefined keywords in the extracted text.
7. Draw bounding boxes around detected keywords.
8. Display the highlighted resume image.

## Installation

### 1. Clone the repository
```bash
git clone https://github.com/your-username/resume-ocr-extractor.git
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Install Tesseract OCR
Install Tesseract OCR separately and configure its executable path in the Python code.

## Usage
1. Place your PDF resume in the project directory.
2. Update the PDF file path in the notebook.
3. Configure the Tesseract executable path.
4. Run the notebook cells to extract text, identify email addresses and highlight keywords.

## Project Structure
```text
resume-ocr-extractor/
│
├── Resume_OCR_Extractor.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

## Applications
- Resume text extraction
- Keyword identification
- Basic resume information processing
- OCR-based document analysis

## Author
**Catherine Susan George**

[GitHub](https://github.com/catherinesg03)

---

*This project was developed as part of my Computer Vision and Python learning journey.*
