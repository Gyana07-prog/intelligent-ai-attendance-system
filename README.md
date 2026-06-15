# 📸 SnapClass — Intelligent AI Attendance System

> Making classroom attendance faster, smarter, and hands-free using AI-powered face and voice recognition.

---

## ✨ Features

### 🎭 Face Recognition Attendance
- Upload one or more classroom photos and let the AI automatically detect and identify enrolled students.
- Uses **dlib** for face detection, **128-dimensional face embeddings**, and an **SVM classifier** for robust identification.
- Supports batch processing of multiple photos per session.

### 🎙️ Voice Recognition Attendance
- Record audio and identify students by their unique voice prints.
- Powered by **Resemblyzer** voice encoder with cosine-similarity speaker verification.
- Supports bulk audio processing — automatically segments audio and identifies multiple speakers.

### 👩‍🏫 Teacher Portal
- **Register & Login** with secure bcrypt-hashed passwords.
- **Create & Manage Subjects** with subject codes and sections.
- **Take Attendance** via face analysis or voice recognition.
- **Review Attendance Records** with aggregated statistics in a data table.
- **Share Subject Codes** so students can self-enroll via QR codes.

### 🧑‍🎓 Student Portal
- **FaceID Login** — students authenticate by simply showing their face to the camera.
- **Self-Registration** — new students can create a profile with a single photo and optional voice enrollment.
- **Enroll in Subjects** using subject codes or shareable QR links.
- **View Attendance Stats** per subject (total sessions vs. attended).

### 🔗 QR Code Self-Enrollment
- Teachers can generate shareable join links with QR codes for each subject.
- Students opening the link are automatically redirected and enrolled.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Frontend & App** | [Streamlit](https://streamlit.io/) |
| **Face Detection** | [dlib](http://dlib.net/) + [face_recognition_models](https://github.com/ageitgey/face_recognition_models) |
| **Face Classification** | [scikit-learn](https://scikit-learn.org/) (SVM) |
| **Voice Recognition** | [Resemblyzer](https://github.com/resemble-ai/Resemblyzer) + [librosa](https://librosa.org/) |
| **Database** | [Supabase](https://supabase.com/) (PostgreSQL) |
| **Password Security** | [bcrypt](https://pypi.org/project/bcrypt/) |
| **QR Code Generation** | [segno](https://pypi.org/project/segno/) |
| **Image Processing** | [Pillow](https://python-pillow.org/) |

---

## 📁 Project Structure

```
snapclass/
├── app.py                        # Application entry point
├── requirements.txt              # Python dependencies
├── .streamlit/
│   └── secrets.toml              # Supabase credentials (not committed)
└── src/
    ├── components/               # Reusable UI components & dialogs
    │   ├── dialog_add_photo.py         # Dialog to upload attendance photos
    │   ├── dialog_attendance_results.py# Shows face-analysis results
    │   ├── dialog_auto_enroll.py       # Auto-enroll via QR join link
    │   ├── dialog_create_subject.py    # Create a new subject
    │   ├── dialog_enroll.py            # Student manual enrollment
    │   ├── dialog_share_subject.py     # Share subject QR code
    │   ├── dialog_voice_attendance.py  # Voice-based attendance dialog
    │   ├── footer.py                   # Footer components
    │   ├── header.py                   # Header components
    │   └── subject_card.py             # Subject card widget
    ├── database/                 # Database layer
    │   ├── config.py                   # Supabase client initialisation
    │   └── db.py                       # All CRUD operations
    ├── pipelines/                # AI / ML pipelines
    │   ├── face_pipeline.py            # Face embedding & SVM prediction
    │   └── voice_pipeline.py           # Voice embedding & speaker ID
    ├── screens/                  # Full-page screen layouts
    │   ├── home_screen.py              # Landing page (role selection)
    │   ├── student_screen.py           # Student login, registration & dashboard
    │   └── teacher_screen.py           # Teacher login, dashboard & attendance
    └── ui/                       # Shared styling & layout
        └── base_layout.py              # Background & base layout styles
```

---

## 🚀 Getting Started

### Prerequisites

- **Python 3.10+**
- A free **[Supabase](https://supabase.com/)** project with the following tables:
  - `teachers` — `teacher_id`, `username`, `password`, `name`
  - `students` — `student_id`, `name`, `face_embedding`, `voice_embedding`
  - `subjects` — `subject_id`, `subject_code`, `name`, `section`, `teacher_id`
  - `subject_students` — `student_id`, `subject_id`
  - `attendance_logs` — `student_id`, `subject_id`, `timestamp`, `is_present`

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/Gyana07/intelligent-ai-attendance-system.git
   cd intelligent-ai-attendance-system
   ```

2. **Create and activate a virtual environment**

   ```bash
   python -m venv venv

   # Windows
   venv\Scripts\activate

   # macOS / Linux
   source venv/bin/activate
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

4. **Configure Supabase credentials**

   Create `.streamlit/secrets.toml` with:

   ```toml
   SUPABASE_URL = "https://your-project.supabase.co"
   SUPABASE_KEY = "your-anon-or-service-key"
   ```

5. **Run the application**

   ```bash
   streamlit run app.py
   ```

   The app will open at **http://localhost:8501**.

---

## 📖 How It Works

### Face Recognition Pipeline

```
Classroom Photo  →  dlib face detector  →  128-D face embeddings
     →  SVM classifier  →  Student IDs  →  Attendance logged
```

1. Faces are detected using dlib's frontal face detector.
2. Each face is converted to a 128-dimensional embedding vector.
3. An SVM classifier (trained on enrolled students) predicts the student identity.
4. A distance threshold of **0.6** filters out low-confidence matches.

### Voice Recognition Pipeline

```
Audio Recording  →  librosa segmentation  →  Resemblyzer voice encoder
     →  Cosine similarity matching  →  Speaker identification
```

1. Audio is loaded and segmented into individual speech segments.
2. Each segment is encoded into a voice embedding using Resemblyzer.
3. Embeddings are compared against enrolled students using cosine similarity.
4. A similarity threshold of **0.65** determines a positive match.

---

## 🔒 Security

- Teacher passwords are hashed with **bcrypt** before storage — plain-text passwords are never persisted.
- Supabase credentials are stored in `.streamlit/secrets.toml`, which is excluded from version control via `.gitignore`.
- Student authentication is biometric (face-based), eliminating the need for passwords.

---

## 🤝 Contributing

Contributions are welcome! Feel free to open issues or submit pull requests.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

<p align="center">
  Built with ❤️ using Streamlit, dlib & Supabase
</p>
