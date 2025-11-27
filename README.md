<div align="center">

# 📄 Resume Match and Ranker

<p align="center">
  <b>An intelligent web application that automates resume screening by matching and ranking candidate resumes against job descriptions</b>
</p>

<p align="center">
  <a href="#"><img src="https://img.shields.io/badge/Python-3.8+-3670A0?style=flat&logo=python&logoColor=ffdd54" alt="Python"/></a>
  <a href="#"><img src="https://img.shields.io/badge/Flask-2.0+-000000?style=flat&logo=flask&logoColor=white" alt="Flask"/></a>
  <a href="#"><img src="https://img.shields.io/badge/NLTK-3.6+-green?style=flat" alt="NLTK"/></a>
  <a href="#"><img src="https://img.shields.io/badge/scikit--learn-1.0+-F7931E?style=flat&logo=scikit-learn&logoColor=white" alt="scikit-learn"/></a>
</p>

</div>

---

<div align="justify">

### 💫 About The Project

**Resume Ranker** streamlines the recruitment process by automatically matching candidate resumes with job descriptions and ranking them based on relevance. Built with NLP and machine learning, this tool eliminates tedious manual resume screening, saving time and improving hiring accuracy for recruiters and HR teams.

### ✨ Key Features

- **Automated Resume Matching** - Upload job descriptions and multiple resumes to get instant matches
- **Intelligent Ranking** - Resumes ranked by match percentage using cosine similarity
- **Multi-Format Support** - Accepts `.pdf`, `.docx`, and `.txt` resume formats
- **Resume Classification** - Categorizes resumes using KNN algorithm for better filtering
- **Clean Interface** - Simple Flask-based web application for easy use

---

### 🚀 How It Works

**Pipeline Overview:**
```
Resume Upload → Text Extraction → Data Cleaning → Tokenization 
→ Stop Word Removal → Lemmatization → TF-IDF Vectorization 
→ Cosine Similarity Matching → KNN Classification → Ranked Results
```

1. **Upload**: Recruiter uploads a job description and candidate resumes
2. **Process**: System extracts text, cleans data, and preprocesses using NLP techniques
3. **Match**: TF-IDF vectorization and cosine similarity compute match scores
4. **Rank**: Resumes displayed in descending order of relevance
5. **Classify**: KNN algorithm categorizes resumes by domain

---

### 💻 Tech Stack

#### Programming Languages
![Python](https://img.shields.io/badge/python-3670A0?style=flat&logo=python&logoColor=ffdd54)
![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=flat&logo=css3&logoColor=white)

#### Frameworks & Libraries
![Flask](https://img.shields.io/badge/flask-%23000.svg?style=flat&logo=flask&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=flat&logo=scikit-learn&logoColor=white)
![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=flat&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=flat&logo=pandas&logoColor=white)

#### NLP & ML Techniques
- **TF-IDF** (Term Frequency-Inverse Document Frequency)
- **Cosine Similarity** for document matching
- **K-Nearest Neighbors (KNN)** for classification
- **NLTK** for tokenization, lemmatization & stop word removal
- **Gensim** for text summarization

---

### 📦 Installation & Setup

#### Prerequisites
```bash
Python 3.8 or higher
pip package manager
```

#### Steps

**1. Clone the repository**
```bash
git clone https://github.com/Nandita10062001/Resume-Ranker-Project.git
cd Resume-Ranker-Project
```

**2. Install dependencies**
```bash
pip install -r requirements.txt
```

**3. Download NLTK data**
```python
import nltk
nltk.download('stopwords')
nltk.download('punkt')
nltk.download('wordnet')
```

**4. Run the application**
```bash
python app.py
```

**5. Access the app**
```
Open your browser and navigate to http://localhost:5000
```

---

### 💡 Usage Guide

1. Navigate to the home page
2. Upload a job description document (PDF, DOCX, or TXT)
3. Upload one or more candidate resumes
4. Click "Process" to analyze
5. View ranked resumes with match percentages
6. Review classification results for additional insights

---

### 📊 Algorithms Used

#### 1. TF-IDF Vectorization
Converts text documents into numerical vectors based on term importance:
- **TF (Term Frequency)**: Frequency of words in a document
- **IDF (Inverse Document Frequency)**: Importance of words across all documents

#### 2. Cosine Similarity
Measures similarity between job description and resumes by computing the cosine of the angle between their TF-IDF vectors. Scores range from 0 (no match) to 1 (perfect match).

#### 3. K-Nearest Neighbors (KNN)
Classifies resumes into categories (Web Development, Data Science, etc.) based on similarity to known resume types.

---

### 🎓 Project Background

This project was developed as a **Mini Project** for the **Bachelor of Engineering in Computer Engineering** at **SIES Graduate School of Technology**, University of Mumbai (AY 2021-22).

---

### 🔮 Future Enhancements

- Advanced user profile generation from resume data
- Automated job recommendation system
- Data visualization for match accuracy (graphs/charts)
- Integration of additional ML algorithms for improved classification
- Support for more document formats
- Batch processing for large-scale recruitment
- REST API for third-party integrations

---

### 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

### 📧 Contact

**Nandita Nandakumar**

<p align="left">
  <a href="https://linkedin.com/in/nandita-nandakumar-1320a91b0"><img src="https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:nandita@krishiboot.com"><img src="https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://github.com/Nandita10062001"><img src="https://img.shields.io/badge/GitHub-%23121011.svg?logo=github&logoColor=white" alt="GitHub"/></a>
</p>

---

### ⭐ Acknowledgments

Special thanks to:
- Prof. Kranti Bade for project guidance
- Dr. Aparna Bannore (HOD, Computer Department)
- Dr. Atul Kemkar (Principal)
- SIES Graduate School of Technology for support and resources

---

</div>

<div align="center">


**If you find this project helpful, please consider giving it a ⭐!**

![](https://komarev.com/ghpvc/?username=Nandita10062001&color=blue)

</div>
