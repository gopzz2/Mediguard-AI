🏥 MediGuard AI

AI-Powered Medical Misinformation Detection & Health Assistance Platform

MediGuard AI is a full-stack AI-powered healthcare assistance platform designed to help users analyze symptoms, verify medical information, check medicine interactions, analyze medical reports, and access health-related information through a single web application.

The platform combines a React + Vite frontend with a Node.js + Express backend and uses Groq's LLaMA 3.3 70B model for AI-powered analysis.

«⚠️ Medical Disclaimer: MediGuard AI is intended for informational and educational purposes only. It is not a replacement for professional medical diagnosis, treatment, or emergency medical care. Always consult a qualified healthcare professional.»

---

✨ Key Features

🩺 1. AI Symptom Analyser

Users can enter their symptoms and receive an AI-generated analysis.

Features include:

- Symptom-based possible condition analysis
- Likelihood levels: High, Moderate, Low
- AI recommendations
- Urgency classification
- Emergency symptom detection
- Emergency keyword detection
- Response-time display
- Basic disease database matching
- Nearby hospital search
- Voice input support
- Multi-language AI response support

The backend contains predefined disease information for conditions such as:

- Diabetes
- Hypertension
- Dengue
- Tuberculosis
- Malaria

---

🔍 2. Medical Fact Checker

The Fact Checker allows users to enter medical claims or health-related information and analyze whether the information is:

- TRUE
- FALSE
- MISLEADING
- UNVERIFIABLE
- OUTDATED

It also provides:

- Confidence score
- Explanation
- Corrections
- Risk level
- Evidence strength
- Knowledge sources

---

🔗 3. Medical URL & Tablet Checker

Users can enter:

- A medical website URL
- A medicine/tablet name

The system provides an AI-based safety analysis.

It can display:

- URL safety status
- URL analysis
- Medicine information
- Verification status
- Medical uses
- Side effects
- Warnings
- Legitimacy score
- FDA approval information
- Red flags
- Recommendations
- Sources

The backend also contains a local medicine database for commonly used medicines.

---

📱 4. WhatsApp Fake Health Forward Detector

Users can paste health-related WhatsApp or social-media messages and check whether the information is:

- Real
- Fake
- Misleading
- Partially True

The system provides:

- Detection verdict
- AI confidence score
- Danger level
- Explanation
- Corrections
- Sources
- India-specific warning indicator
- Advice on what to tell people who shared the information

The component also provides sample fake-health messages for quick testing.

---

💊 5. Drug Interaction Checker

Users can enter two or more medicines to check potential interactions.

The system provides:

- Overall safety classification
- Interaction risk score
- Individual drug-pair interactions
- Severity level
- Interaction effect
- Interaction mechanism
- Recommendations
- Safer alternatives
- Sources
- Doctor consultation warning

The backend contains predefined interaction rules for combinations such as:

- Aspirin + Warfarin
- Aspirin + Ibuprofen
- Metformin + Alcohol
- Paracetamol + Alcohol
- Ibuprofen + Naproxen
- Cetirizine + Alcohol

---

📷 6. Medicine Scanner

The Medicine Scanner allows users to upload a medicine image or enter a medicine name manually.

The frontend supports:

- Medicine image upload
- Image preview
- Medicine name input
- Additional medicine information
- AI-based medicine analysis
- Safety score
- Generic name
- Category
- Prescription status
- FDA status
- Uses
- Dosage
- Side effects
- Warnings
- Interactions
- Storage information
- Expiry advice

The current implementation uses the uploaded filename as a hint for the medicine name and sends the medicine information to the backend for AI analysis.

---

📰 7. Health News

The Health News section provides a healthcare-news interface with categories such as:

- All News
- WHO Updates
- CDC Alerts
- India Health
- Disease Alerts
- Medicine News

It includes:

- Category filtering
- Keyword search
- Urgent health-news indicators
- News source labels
- AI-generated summary functionality
- Last-updated display

The current frontend implementation uses a predefined mock-news dataset for the news feed.

---

🗺️ 8. Hospital & Healthcare Finder

MediGuard AI provides a nearby healthcare facility finder.

Users can search for:

- Hospitals
- Pharmacies
- Blood Banks
- Clinics
- Emergency facilities

The application uses:

- Browser Geolocation API
- OpenStreetMap
- Overpass API
- Nominatim geocoding
- Google Maps directions

The system:

1. Gets the user's current location.
2. Searches healthcare facilities within a 5 km radius.
3. Calculates distances using the Haversine formula.
4. Sorts facilities by distance.
5. Displays healthcare facility information.
6. Provides directions through Google Maps.

If location permission is denied, the current implementation falls back to Chennai coordinates.

---

👤 9. User Authentication & Health History

MediGuard AI includes a frontend authentication/profile interface.

Users can:

- Create an account
- Login
- View profile information
- View health-search history
- Filter history
- View usage statistics
- Logout
- Clear history

The current authentication implementation stores user information and history using browser "localStorage".

«Note: This is a client-side authentication/history implementation and does not currently provide production-grade server-side authentication.»

---

📄 10. AI Health Report Generator

Users can enter:

- Patient name
- Age
- Gender
- Symptoms
- Medical conditions
- Current medicines
- Allergies

The AI generates a structured health report containing:

- Patient summary
- Key findings
- Risk assessment
- Recommendations
- Lifestyle advice
- Follow-up information
- Medical disclaimer

Risk levels include:

- Low
- Moderate
- High
- Critical

The generated report can be:

- Downloaded as an HTML report
- Sent through email

---

📋 11. Medical Report Analyser

The Medical Report Analyser supports different report types:

- Blood Test
- ECG Report
- X-Ray Report
- Urine Test
- Thyroid Test
- Diabetes Report

Users can:

- Select a report type
- Upload ".txt" / ".csv" report data
- Paste report values manually
- Load example data
- Analyze the report using AI

The result includes:

- Overall health status
- Parameter findings
- Normal ranges
- Normal / Low / High / Critical classification
- Abnormal parameter count
- Critical parameter count
- Possible conditions
- Recommendations
- Urgent action
- Follow-up
- Sources

Critical values trigger an emergency warning in the interface.

---

🤖 12. MediBot AI

MediBot is the conversational AI assistant inside MediGuard AI.

Users can ask questions about:

- Symptoms
- Diseases
- Medicines
- General health information
- Lifestyle-related health questions

Features include:

- Conversational interface
- Conversation history during the session
- Quick questions
- Voice input
- Multi-language responses
- Response-time display
- Emergency keyword detection
- Medical disclaimer

The backend sends the conversation context to the Groq LLaMA model.

---

🎙️ 13. Voice Input

Voice input functionality is integrated into multiple modules, including:

- Symptom Analyser
- WhatsApp Detector
- MediBot

The voice component converts spoken input into text and passes the transcript to the corresponding feature.

---

🏗️ Project Architecture

                    ┌──────────────────────────┐
                    │       User / Browser     │
                    └────────────┬─────────────┘
                                 │
                                 ▼
                    ┌──────────────────────────┐
                    │    React + Vite Frontend │
                    │                          │
                    │  ┌────────────────────┐  │
                    │  │ Symptom Analyser   │  │
                    │  │ Fact Checker       │  │
                    │  │ URL Checker        │  │
                    │  │ WhatsApp Detector  │  │
                    │  │ Drug Interaction   │  │
                    │  │ Medicine Scanner   │  │
                    │  │ Health Reports     │  │
                    │  │ Report Analysis    │  │
                    │  │ MediBot            │  │
                    │  │ Health News        │  │
                    │  │ Hospital Finder    │  │
                    │  └────────────────────┘  │
                    └────────────┬─────────────┘
                                 │
                              REST API
                                 │
                                 ▼
                    ┌──────────────────────────┐
                    │ Node.js + Express Backend│
                    │                          │
                    │  REST API Endpoints      │
                    │  Emergency Detection     │
                    │  Medical Databases       │
                    │  Report Generation       │
                    │  Email Service           │
                    └────────────┬─────────────┘
                                 │
                    ┌────────────┴────────────┐
                    ▼                         ▼
          ┌──────────────────┐      ┌──────────────────┐
          │ Groq API         │      │ External Services│
          │ LLaMA 3.3 70B   │      │                  │
          │                  │      │ OpenStreetMap    │
          │ AI Analysis      │      │ Overpass API     │
          │ Chatbot          │      │ Nominatim        │
          └──────────────────┘      │ Google Maps      │
                                    └──────────────────┘

---

🛠️ Technology Stack

Frontend

- React 18
- Vite
- JavaScript (ES6+)
- HTML5
- CSS3
- React Hooks
- Browser Local Storage
- Browser Geolocation API
- FileReader API

Backend

- Node.js
- Express.js
- REST APIs
- CORS
- dotenv
- node-fetch
- Nodemailer

Artificial Intelligence

- Groq API
- LLaMA 3.3 70B Versatile

Maps & Location

- OpenStreetMap
- Overpass API
- Nominatim
- Google Maps

External Knowledge / Reference Sources

The application references medical knowledge sources such as:

- PubMed
- WHO
- CDC
- FDA
- MedlinePlus

---

📂 Project Structure

Mediguard-AI/
│
├── backend/
│   ├── package.json
│   ├── package-lock.json
│   └── server.js
│
├── frontend/
│   ├── package.json
│   ├── package-lock.json
│   ├── index.html
│   ├── server.js
│   ├── vite.config.js
│   │
│   └── src/
│       ├── App.jsx
│       ├── App.css
│       ├── main.jsx
│       │
│       └── components/
│           ├── DrugInteraction.jsx
│           ├── FactChecker.jsx
│           ├── HealthNews.jsx
│           ├── HealthReport.jsx
│           ├── HospitalMap.jsx
│           ├── MediBot.jsx
│           ├── MedicineScanner.jsx
│           ├── ReportAnalysis.jsx
│           ├── SymptomAnalyser.jsx
│           ├── UrlChecker.jsx
│           ├── UserAuth.jsx
│           ├── VoiceInput.jsx
│           └── WhatsAppDetector.jsx
│
└── .gitignore

---

🔌 Backend API

The backend exposes REST API endpoints for the major healthcare modules.

Method| Endpoint| Purpose
GET| "/"| Backend health/status check
GET| "/health"| Health check
POST| "/api/symptom-analyse"| Analyze symptoms
POST| "/api/fact-check"| Verify medical claims
POST| "/api/url-check"| Check medical URL/medicine
POST| "/api/whatsapp-check"| Detect fake health information
POST| "/api/drug-interaction"| Check drug interactions
POST| "/api/medicine-scan"| Analyze medicine information
POST| "/api/generate-report"| Generate AI health report
POST| "/api/chatbot"| MediBot AI conversation
POST| "/api/report-analysis"| Analyze medical reports
POST| "/api/send-report"| Send report through email
GET| "/api/database/medicine/:name"| Search local medicine database
GET| "/api/database/disease/:name"| Search local disease database

---

🧠 AI Processing

MediGuard AI uses Groq's API with the LLaMA 3.3 70B Versatile model.

The backend centralizes most AI requests through a Groq API helper and sends structured prompts requesting JSON responses.

For example:

User Input
    ↓
React Component
    ↓
Express REST API
    ↓
Emergency / Database Checks
    ↓
Groq LLaMA 3.3 70B
    ↓
Structured JSON Response
    ↓
React UI
    ↓
User-Friendly Result

This architecture allows the frontend to remain focused on user interaction while the backend handles AI orchestration and medical-rule processing.

---

🚨 Emergency Detection

The backend contains an emergency keyword detection system.

Examples of monitored emergency terms include:

- Chest pain
- Heart attack
- Breathing difficulty
- Shortness of breath
- Stroke
- Severe bleeding
- Seizure
- Anaphylaxis
- Overdose
- Poisoning
- Sudden numbness
- Face drooping
- Slurred speech

When emergency-related keywords are detected, the application can display an emergency warning and direct users toward immediate medical assistance.

---

🗄️ Built-in Medical Databases

The backend currently contains lightweight in-memory databases for demonstration and rule-based assistance.

Medicine Database

Includes medicines such as:

- Paracetamol
- Aspirin
- Metformin
- Amoxicillin
- Ibuprofen
- Omeprazole
- Atorvastatin
- Cetirizine

Disease Database

Includes:

- Diabetes
- Hypertension
- Dengue
- Tuberculosis
- Malaria

Drug Interaction Database

Includes predefined interactions for selected medicine combinations.

---

🌐 Supported Languages

The frontend provides a language selector with support for:

- English
- Tamil
- Hindi
- Telugu
- Malayalam
- Kannada
- Bengali
- Marathi
- Gujarati
- Punjabi
- Urdu
- French
- Spanish
- Arabic
- Chinese
- Japanese
- German

The selected language is passed to AI-enabled modules to request responses in the selected language.

---

⚙️ Installation

1. Clone the Repository

git clone https://github.com/gopzz2/Mediguard-AI.git
cd Mediguard-AI

2. Install Backend Dependencies

cd backend
npm install

3. Install Frontend Dependencies

Open another terminal:

cd frontend
npm install

---

🔐 Environment Variables

Create a ".env" file inside the "backend" directory.

GROQ_API_KEY=your_groq_api_key

EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_email_app_password

PORT=5000

«Never commit your real API keys, passwords, or credentials to GitHub.»

---

▶️ Running the Application

Start Backend

cd backend
npm run dev

The backend runs on:

https://mediguard-ai-dp8p.onrender.com

Start Frontend

Open another terminal:

cd frontend
npm run dev

Vite will provide the local development URL, normally:

http://localhost:5173

---

📦 Production Build

To create a production build for the frontend:

cd frontend
npm run build

To preview the production build:

npm run preview

---

☁️ Deployment

The current project architecture supports separate deployment of:

Frontend

The React/Vite frontend can be deployed on platforms such as:

- Vercel
- Netlify
- Other static hosting platforms

Backend

The Node.js/Express backend can be deployed on platforms such as:

- Render
- Railway
- Other Node.js-compatible hosting platforms

The frontend currently communicates with the deployed backend through the configured Render backend URL.

---

🔒 Security Notes

This project is currently intended as a learning/prototype healthcare AI application.

For production deployment, the following should be strengthened:

- Server-side authentication
- Password hashing
- Secure session/token management
- Database-backed user accounts
- Input validation
- Rate limiting
- API authentication
- Secure CORS configuration
- Secret management
- Medical-data privacy controls
- Audit logging
- Stronger medical knowledge validation

---

⚠️ Medical Safety

MediGuard AI does not provide a medical diagnosis.

AI-generated responses may contain errors or incomplete information.

Users should:

- Consult a qualified doctor for medical decisions.
- Not change medication without professional advice.
- Seek emergency medical care when experiencing serious symptoms.
- Treat AI-generated information as educational guidance only.

---

🚀 Future Enhancements

Possible future improvements include:

- Secure backend authentication
- PostgreSQL / MongoDB integration
- Persistent user health history
- Real-time verified health-news APIs
- Advanced medicine image recognition
- OCR-based prescription scanning
- Medical document OCR
- More comprehensive medicine databases
- More disease coverage
- Doctor consultation integration
- Appointment booking
- Mobile application
- Push notifications
- Advanced AI medical RAG pipeline
- Verified medical-source retrieval
- Improved multilingual support
- Role-based access control
- Production-grade security
- Automated testing
- CI/CD pipeline
- Docker support

---

🎯 Project Objective

The primary objective of MediGuard AI is to create a single platform that helps users:

1. Understand health symptoms.
2. Identify potentially dangerous symptoms.
3. Verify medical information.
4. Detect health misinformation.
5. Check medicine interactions.
6. Understand medicine information.
7. Analyze medical reports.
8. Generate structured health reports.
9. Find nearby healthcare facilities.
10. Interact with an AI-powered health assistant.

---

💡 Why MediGuard AI?

Medical misinformation is increasingly common across social media, messaging platforms, and the internet.

MediGuard AI attempts to address this problem by bringing multiple healthcare-assistance tools into one platform.

Instead of using separate applications for symptom analysis, medical fact checking, medicine information, report analysis, and healthcare discovery, users can access these features from a single interface.

---
🧪 Testing

The application can be tested using:

Symptom Analyser

fever + headache + body pain

Emergency Detection

chest pain + sweating + breathing difficulty

Drug Interaction

Aspirin + Warfarin

WhatsApp Detector

Drinking hot water with turmeric permanently cures all types of cancer.

Medical Report

Hemoglobin: 9.2 g/dL
Blood Sugar: 142 mg/dL
HbA1c: 7.8%

---

📁 Main Frontend Components

Component| Responsibility
"SymptomAnalyser.jsx"| AI symptom analysis and emergency alerts
"FactChecker.jsx"| Medical claim verification
"UrlChecker.jsx"| Medical website and medicine verification
"WhatsAppDetector.jsx"| Health misinformation detection
"DrugInteraction.jsx"| Drug interaction analysis
"MedicineScanner.jsx"| Medicine information analysis
"HealthNews.jsx"| Health-news interface and filtering
"HospitalMap.jsx"| Nearby healthcare facility search
"HealthReport.jsx"| AI health report generation
"ReportAnalysis.jsx"| Medical report analysis
"MediBot.jsx"| Conversational AI medical assistant
"UserAuth.jsx"| Login/register and local history
"VoiceInput.jsx"| Voice-to-text input

---

👨‍💻 Author

Gopika

Computer Science & Engineering

GitHub: "@gopzz2" (https://github.com/gopzz2)

---

⭐ Acknowledgements

This project uses and integrates technologies and services including:

- React
- Vite
- Node.js
- Express.js
- Groq
- LLaMA
- OpenStreetMap
- Overpass API
- Nominatim
- Google Maps
- PubMed
- WHO
- CDC
- FDA
- MedlinePlus

---

📄 License

This project does not currently specify a license in the repository.

If you plan to distribute the project as open source, consider adding an appropriate license such as MIT after reviewing the requirements.
