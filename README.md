# 🚀 AI Resume Analyzer

**AI Resume Analyzer** is a powerful tool built with Python and Streamlit that helps job seekers evaluate their resumes and get smart recommendations. It uses Natural Language Processing (NLP) to parse resumes, extract skills, and suggest improvements.

## 🌟 Features

### For Users:
- **📄 Resume Parsing**: Automatically extracts Name, Email, Mobile Number, and Skills from PDF resumes.
- **🧠 Smart Analysis**: Determines the candidate's experience level (Fresher, Intermediate, Experienced).
- **💡 Recommendations**:
  - Suggests **missing skills** based on the target job profile (Data Science, Web Dev, Android, iOS, UI/UX).
  - Recommends **relevant courses** and certificates to bridge skill gaps.
  - Provides **YouTube video links** for resume writing and interview preparation.
- **SCORES 📊 Resume Scoring**: Calculates a resume score (0-100) based on the presence of key sections like Objective, Experience, Projects, and Achievements.

### For Admins:
- **🔐 Admin Dashboard**: Secure login to view overall app usage statistics.
- **📈 Analytics**: Visualizes user data using Pie Charts (User Ratings, Predicted Fields, Experience Levels).
- **mb Data Export**: Download user data and feedback reports as CSV files.

## 🛠️ Tech Stack

- **Frontend**: [Streamlit](https://streamlit.io/)
- **Backend**: Python
- **NLP & Parsing**: `spacy`, `pdfminer.six`, `pyresparser`, `nltk`
- **Data Visualization**: `plotly`, `matplotlib`
- **Database**: SQLite

## ⚙️ Installation & Usage

1. **Clone the repository**:
   ```bash
   git clone https://github.com/your-username/AI-Resume-Analyzer.git
   cd AI-Resume-Analyzer/App
   ```

2. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```
   *Note: You may need to download the Spacy English model manually if it doesn't install automatically:*
   ```bash
   python -m spacy download en_core_web_sm
   ```

3. **Run the App**:
   You can use the included batch file (Windows):
   ```bash
   run_app.bat
   ```
   Or run via terminal:
   ```bash
   streamlit run App.py
   ```

## 📂 Project Structure

```
├── App.py             # Main application file
├── Courses.py         # Contains course data and video links
├── requirements.txt   # List of dependencies
├── run_app.bat        # One-click runner for Windows
└── Logo/              # Assets folder
```

---
Made with ❤️ using Streamlit and Python.