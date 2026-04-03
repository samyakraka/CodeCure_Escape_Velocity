<p align="center">
  <img src="https://medecro.ai/assets/logo-rYN2xvPW.png" alt="Medecro AI Logo" width="280"/>
</p>

<h1 align="center">🏥 Medecro AI — Smart Healthcare & Disease Prediction Platform</h1>

<p align="center">
  <b>An end-to-end AI-powered healthcare ecosystem combining Machine Learning disease prediction, Generative AI diagnostics, and intelligent appointment management — built to revolutionize clinical outcomes.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Flask-2.x-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask"/>
  <img src="https://img.shields.io/badge/Gemini_AI-1.5_Flash-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="Gemini"/>
  <img src="https://img.shields.io/badge/SVM_Classifier-scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white" alt="scikit-learn"/>
  <img src="https://img.shields.io/badge/Deployment-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel"/>
  <img src="https://img.shields.io/badge/CODECURE-AI_Hackathon-FF6B6B?style=for-the-badge" alt="CODECURE"/>
</p>

---

## 📸 Platform Preview

<p align="center">
  <img src="Medecro SS.jpeg" alt="Medecro AI Platform Screenshot" width="900"/>
</p>

---

## 🎯 Problem Statement & Motivation

> **CODECURE AI Hackathon — Multi-Track Healthcare AI Solution**

Healthcare systems worldwide face critical challenges: **delayed disease diagnosis**, **overwhelmed clinical workflows**, and **limited access to timely medical expertise**. In developing nations, patients often lack early-stage symptom interpretation tools, leading to late-stage diagnoses and preventable complications.

**Medecro AI** addresses these challenges by building an intelligent, full-stack healthcare platform that:

- 🔬 **Predicts diseases** from patient symptoms using a trained **Support Vector Machine (SVM) classifier** across **41 disease categories** and **132 symptoms**
- 🤖 **Leverages Google Gemini 1.5 Flash** as a generative AI backbone for conversational medical guidance
- 💊 **Recommends** personalized medications, diets, workouts, and precautions for predicted conditions
- 🩺 **Connects patients with specialist doctors** through an intelligent appointment booking pipeline
- 📊 **Provides biologically meaningful insights** by mapping symptoms to diseases with interpretable ML outputs

---

## 🏗️ System Architecture

```mermaid
graph TB
    subgraph Frontend["🖥️ Frontend (Jinja2 + HTML/CSS/JS)"]
        A[Landing Page] --> B[Patient Dashboard]
        A --> C[Doctor Dashboard]
        B --> D[AI Chatbot Interface]
        B --> E[Appointment Booking]
        B --> F[User Profile & History]
        C --> G[Doctor Timetable]
        C --> H[Appointment Management]
    end

    subgraph AI_Engine["🧠 AI & ML Engine"]
        I[Symptom NLP Parser] --> J[Synonym Mapping Layer]
        J --> K[SVM Classifier - 132 Features]
        K --> L[Disease Prediction - 41 Classes]
        L --> M[Recommendation Engine]
        M --> N[Medications + Diets + Workouts + Precautions]
        O[Google Gemini 2.5 Flash] --> P[Generative Medical AI Chatbot]
    end

    subgraph Data_Layer["💾 Data Layer"]
        Q[Training Dataset - 132 Symptoms]
        R[Symptom-Severity Data]
        S[Disease Descriptions]
        T[Medications Database]
        U[Diet Recommendations]
        V[Workout Plans]
        W[Precautions Database]
        X[User Profiles - JSON]
        Y[Doctor Registry - JSON]
    end

    D --> I
    D --> O
    L --> E
    E --> Y
    F --> X

    style Frontend fill:#1a1a2e,stroke:#16a085,color:#fff
    style AI_Engine fill:#16213e,stroke:#e94560,color:#fff
    style Data_Layer fill:#0f3460,stroke:#533483,color:#fff
```

---

## ✨ Key Features & Technical Highlights

### 1. 🧬 ML-Powered Disease Prediction Engine
| Component | Details |
|-----------|---------|
| **Algorithm** | Support Vector Machine (SVM) with RBF kernel |
| **Feature Space** | 132 binary symptom features |
| **Disease Classes** | 41 distinct medical conditions |
| **Training Data** | Curated medical dataset with symptom-disease mappings |
| **Model Format** | Serialized via `pickle` for instant inference |
| **Accuracy** | High-precision multi-class classification |

The core ML pipeline processes user-reported symptoms through a **132-dimensional binary feature vector**, where each dimension represents the presence/absence of a specific symptom. The trained SVM classifier then maps this vector to one of **41 disease categories** including Diabetes, Dengue, Malaria, Pneumonia, Heart Attack, Tuberculosis, Hepatitis (A–E), Hypertension, and more.

### 2. 🗣️ Natural Language Symptom Understanding
Instead of requiring users to select from rigid dropdowns, our system implements a **sophisticated NLP synonym mapping layer** with **400+ medical synonym mappings**:

```
User says: "I have a high fever and shortness of breath"
System maps: high_fever → [high fever, pyrexia, fever]
             breathlessness → [breathlessness, shortness of breath, dyspnea]
→ Detected symptoms: ['high_fever', 'breathlessness']
→ Predicted Disease: Pneumonia
```

This layer bridges the gap between **clinical medical terminology** and **everyday patient language**, supporting medical terms like *dyspnea*, *tachycardia*, *hemoptysis* alongside colloquial descriptions.

### 3. 🤖 Generative AI Medical Chatbot (Google Gemini 2.5 Flash)
When symptoms don't match the ML prediction pipeline, the platform seamlessly **falls back to Google Gemini 2.5 Flash** for:
- General medical knowledge queries
- Health education and wellness advice
- Follow-up conversational guidance
- Medical terminology explanations

This **hybrid AI architecture** (ML prediction + Generative AI) ensures users always receive meaningful medical guidance.

### 4. 💊 Comprehensive Recommendation Engine
Upon disease prediction, the system delivers a **multi-dimensional health action plan**:

| Recommendation Type | Source Dataset | Example |
|---------------------|---------------|---------|
| 📋 **Disease Description** | `description.csv` | Detailed clinical overview |
| ⚠️ **Precautions** | `precautions_df.csv` | 4 targeted precautionary measures |
| 💊 **Medications** | `medications.csv` | Condition-specific drug recommendations |
| 🥗 **Diet Plans** | `diets.csv` | Nutritional guidance for recovery |
| 🏋️ **Workout Routines** | `workout_df.csv` | Physical activity recommendations |

### 5. 🩺 Intelligent Doctor-Patient Appointment System
- **Specialty-based doctor matching** — automatically suggests relevant specialists based on predicted disease
- **Conflict-free scheduling** — prevents double-booking with real-time slot validation
- **Weekday availability** — smart calendar showing next 7 business days
- **Time slot management** — 3 daily slots (9–12, 1–3, 4–6)
- **Dual-role system** — separate dashboards for patients and doctors

### 6. 👨‍⚕️ Doctor Management Portal
- **Doctor registration** with specialty tagging
- **Appointment timetable view** organized by date
- **Patient tracking** per appointment slot
- **Dedicated doctor dashboard** with session-based authentication

---

## 📁 Project Structure

```
Medecro-AI-Smart-Healthcare-Disease-Prediction/
│
├── 🐍 app.py                          # Core Flask application (1000+ lines)
├── 🌐 wsgi.py                         # WSGI entry point for production
├── 📦 vercel.json                     # Vercel deployment configuration
├── 🔑 credentials.json               # API credentials
│
├── 🤖 Medicine-Recommendation-System/
│   ├── 📓 Medicine Recommendation System.ipynb   # Model training notebook
│   ├── 🧠 models/
│   │   └── svc.pkl                    # Trained SVM classifier (389KB)
│   ├── 📊 datasets/
│   │   ├── Training.csv               # Primary training data (1.3MB)
│   │   ├── Symptom-severity.csv       # Symptom severity weights
│   │   ├── symtoms_df.csv             # Symptom-disease mapping (348KB)
│   │   ├── description.csv            # Disease descriptions
│   │   ├── medications.csv            # Medication database
│   │   ├── diets.csv                  # Dietary recommendations
│   │   ├── workout_df.csv             # Exercise recommendations
│   │   └── precautions_df.csv         # Precautionary measures
│   └── main.py                        # Standalone ML prediction script
│
├── 📄 templates/
│   ├── index.html                     # Public landing page
│   ├── patient_index.html             # Patient dashboard (post-login)
│   ├── chat.html                      # AI chatbot interface
│   ├── book_appointment.html          # Appointment booking form
│   ├── profile.html                   # User profile & appointment history
│   ├── doctor_index.html              # Doctor dashboard
│   ├── doctor_index_timetable.html    # Doctor appointment timetable
│   ├── doctor_registration.html       # Doctor registration form
│   ├── login.html                     # Authentication page
│   └── register.html                  # Patient registration
│
├── 🎨 static/
│   ├── css/style.css                  # Global stylesheet
│   ├── images/                        # UI assets
│   └── *.js                           # Client-side scripts
│
├── 👥 users.json                      # Patient data store
├── 🩺 doctors.json                    # Doctor registry
├── 💬 responses.json                  # Chatbot response templates
└── 🔐 user_credentials.json          # Authentication data
```

---

## 🔬 ML Model Training & Evaluation

### Training Pipeline

```python
# Feature Engineering: 132-dimensional binary symptom vectors
input_vector = np.zeros(132)  # One-hot encoded symptoms
for symptom in patient_symptoms:
    input_vector[symptoms_dict[symptom]] = 1

# SVM Classification with RBF Kernel
from sklearn.svm import SVC
svc = SVC(kernel='rbf')
svc.fit(X_train, y_train)

# Prediction → 41 Disease Classes
predicted_disease = diseases_list[svc.predict([input_vector])[0]]
```

### Disease Coverage (41 Classes)

<details>
<summary><b>Click to expand full disease list</b></summary>

| # | Disease | # | Disease |
|---|---------|---|---------|
| 1 | Fungal Infection | 22 | Hepatitis E |
| 2 | Allergy | 23 | Alcoholic Hepatitis |
| 3 | GERD | 24 | Tuberculosis |
| 4 | Chronic Cholestasis | 25 | Common Cold |
| 5 | Drug Reaction | 26 | Pneumonia |
| 6 | Peptic Ulcer Disease | 27 | Hemorrhoids (Piles) |
| 7 | AIDS | 28 | Heart Attack |
| 8 | Diabetes | 29 | Varicose Veins |
| 9 | Gastroenteritis | 30 | Hypothyroidism |
| 10 | Bronchial Asthma | 31 | Hyperthyroidism |
| 11 | Hypertension | 32 | Hypoglycemia |
| 12 | Migraine | 33 | Osteoarthritis |
| 13 | Cervical Spondylosis | 34 | Arthritis |
| 14 | Paralysis (Brain Hemorrhage) | 35 | Vertigo |
| 15 | Jaundice | 36 | Acne |
| 16 | Malaria | 37 | Urinary Tract Infection |
| 17 | Chicken Pox | 38 | Psoriasis |
| 18 | Dengue | 39 | Impetigo |
| 19 | Typhoid | 40 | — |
| 20 | Hepatitis A | 41 | — |
| 21 | Hepatitis B–D | — | — |

</details>

### Symptom Feature Importance

The model leverages **132 clinically validated symptoms** including:
- **Dermatological**: itching, skin_rash, nodal_skin_eruptions, skin_peeling
- **Respiratory**: cough, breathlessness, phlegm, blood_in_sputum
- **Gastrointestinal**: stomach_pain, vomiting, diarrhoea, constipation
- **Neurological**: headache, dizziness, altered_sensorium, loss_of_balance
- **Cardiovascular**: chest_pain, fast_heart_rate, palpitations
- **Metabolic**: weight_loss, weight_gain, irregular_sugar_level, excessive_hunger

---

## 🚀 Getting Started

### Prerequisites
- Python 3.8+
- pip (Python package manager)
- Google Gemini API Key

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/samyakraka/Medecro-AI-Smart-Healthcare-Disease-Prediction.git
cd Medecro-AI-Smart-Healthcare-Disease-Prediction

# 2. Create virtual environment
python -m venv venv
source venv/bin/activate  # On macOS/Linux
# or
venv\Scripts\activate     # On Windows

# 3. Install dependencies
pip install flask pandas numpy scikit-learn google-generativeai requests

# 4. Configure your Gemini API key
# Open app.py and replace 'Your_API_Key' with your actual Google Gemini API key
# genai.configure(api_key='YOUR_ACTUAL_API_KEY')

# 5. Run the application
python app.py
```

### Access the Platform
```
🌐 Open http://localhost:5000 in your browser
📝 Register as Patient → Explore AI Features
🩺 Register as Doctor → Access Doctor Dashboard
```

---

## 🔄 User Journey Flow

```mermaid
sequenceDiagram
    participant P as 👤 Patient
    participant UI as 🖥️ Web Interface
    participant NLP as 🗣️ NLP Symptom Parser
    participant ML as 🧠 SVM Classifier
    participant REC as 💊 Recommendation Engine
    participant GEN as 🤖 Gemini AI
    participant DOC as 🩺 Doctor System

    P->>UI: Describes symptoms in natural language
    UI->>NLP: Parse user input
    NLP->>NLP: Map synonyms (400+ medical terms)
    
    alt Symptoms detected
        NLP->>ML: Binary symptom vector (132-dim)
        ML->>ML: SVM prediction
        ML->>REC: Predicted disease
        REC->>UI: Disease + Description + Medications + Diet + Workout + Precautions
        UI->>DOC: Suggest matching specialists
        DOC->>P: Book appointment with relevant doctor
    else No symptoms detected
        NLP->>GEN: Forward to Gemini AI
        GEN->>UI: Generative AI medical response
        UI->>P: Display AI guidance
    end
```

---

## 🌟 What Makes Medecro AI Stand Out

| Differentiator | Description |
|----------------|-------------|
| 🔀 **Hybrid AI Architecture** | Combines traditional ML (SVM) with Generative AI (Gemini) — best of both worlds |
| 🧠 **Clinically Interpretable** | 132 clinically validated symptom features mapped to 41 disease classes with transparent predictions |
| 🗣️ **Natural Language Input** | 400+ medical synonym mappings bridge patient language to clinical terminology |
| 💊 **Holistic Recommendations** | Not just diagnosis — delivers medications, diet, exercise, and precautions |
| 🩺 **End-to-End Care Pipeline** | From symptom input → disease prediction → doctor matching → appointment booking |
| 👥 **Dual-Role Platform** | Separate portals for patients and doctors with role-based access |
| ☁️ **Production-Ready** | Vercel deployment config + WSGI support for scalable hosting |
| 🎯 **Biologically Meaningful** | Every prediction is grounded in symptom-disease clinical mappings, not black-box outputs |

---

## 🛠️ Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Backend** | Flask (Python) | REST API, routing, session management |
| **ML Engine** | scikit-learn (SVM) | Disease classification from symptoms |
| **Generative AI** | Google Gemini 2.5 Flash | Conversational medical AI chatbot |
| **NLP** | Custom synonym mapper | Natural language symptom parsing |
| **Frontend** | HTML5, CSS3, JavaScript | Responsive UI with glassmorphism design |
| **UI Library** | Font Awesome, Owl Carousel | Icons, animations, carousel components |
| **Data Store** | JSON (users, doctors, credentials) | Lightweight persistent storage |
| **Deployment** | Vercel + WSGI | Cloud deployment pipeline |
| **ML Serialization** | Pickle | Model persistence and loading |

---

## 📊 Datasets Used

| Dataset | Records | Features | Purpose |
|---------|---------|----------|---------|
| `Training.csv` | 4,920+ rows | 132 symptoms + disease label | SVM model training |
| `Symptom-severity.csv` | 132 entries | Symptom + severity weight | Feature importance analysis |
| `symtoms_df.csv` | Full mapping | Symptoms → diseases | Symptom-disease lookup |
| `description.csv` | 41 entries | Disease descriptions | Patient education |
| `medications.csv` | 41 entries | Disease → medications | Drug recommendations |
| `diets.csv` | 41 entries | Disease → diet plans | Nutritional guidance |
| `workout_df.csv` | 41 entries | Disease → exercises | Physical activity plans |
| `precautions_df.csv` | 41 entries | Disease → 4 precautions | Preventive measures |

---

## 🔮 Future Roadmap

- [ ] 🧪 **Drug Toxicity Module** — Integrate Tox21 dataset for toxicity prediction of recommended medications
- [ ] 🦠 **Antibiotic Resistance Insights** — AMR prediction layer for prescribed antibiotics
- [ ] 📈 **Epidemic Dashboard** — Regional disease trend analysis using historical prediction data
- [ ] 🖼️ **Medical Imaging AI** — X-ray and scan-based disease detection (Lung, Skin)
- [ ] 🌐 **Multi-language Support** — Hindi, Tamil, Bengali for wider accessibility
- [ ] 📱 **Mobile App** — React Native cross-platform application
- [ ] 🔗 **EHR Integration** — Connect with hospital Electronic Health Records
- [ ] 🧬 **Genomic Risk Scoring** — Integrate genetic predisposition factors

---

## 👥 Team

| Name | Role | Contributions |
|------|------|---------------|
| **Samyak Raka** | Full-Stack Developer & ML Engineer | End-to-end platform architecture, ML pipeline, AI integration |

---

## 📜 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- **CODECURE AI Hackathon** — For providing the platform to showcase healthcare AI innovation
- **Google Gemini AI** — Powering the generative AI chatbot capabilities
- **scikit-learn** — Robust ML framework for disease classification
- **Medecro AI** — Original healthcare AI platform inspiration

---

<p align="center">
  <b>Built with ❤️ for the CODECURE AI Hackathon 2026</b><br/>
  <i>"Translating data into scientifically relevant interpretations and actionable healthcare insights"</i>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/⭐_Star_this_repo-if_you_found_it_helpful!-yellow?style=for-the-badge" alt="Star"/>
</p>
