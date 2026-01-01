📌 Overview

A real-time face recognition–based attendance system with liveness detection to prevent spoofing attacks using photos or videos.
The system ensures that only a physically present, live user can mark attendance.

🚀 Key Features

Face Recognition using facial encodings (dlib + face_recognition)
Liveness Detection (Anti-Spoofing) using facial landmark analysis
Single-User Verification – attendance is marked only if the same person remains present throughout the task
Real-time Webcam Processing
CSV-based Attendance Logging

🛡️ Liveness Detection Strategy

The system randomly assigns one liveness task per user:
👁️ Blink Detection (Eye Aspect Ratio – EAR)
🙂 Smile Detection (Mouth Aspect Ratio – MAR)
👤 Head Movement Detection (Nose landmark displacement)

Static images and replayed videos fail because they cannot produce natural landmark variations over time.


📂 Project Structure
Face-Liveness-Attendance/
│
├── dataset/                     # Training images (person-wise folders)
├── encodings.pkl                # Stored face encodings
├── shape_predictor_68_face_landmarks.dat
├── encoding.py                  # Generates face encodings
├── attendance.py                # Recognition + liveness + attendance
├── attendance.csv               # Attendance log
├── requirements.txt
└── README.md

⚙️ Installation
pip install opencv-python dlib face_recognition numpy scipy


Download and place:
shape_predictor_68_face_landmarks.dat


from:
http://dlib.net/files/shape_predictor_68_face_landmarks.dat.bz2

▶️ How It Works

Encode registered users’ faces (encoding.py)
Detect and recognize a face in real time
Assign liveness task
Verify continuous face consistency

Mark attendance only after successful liveness verification

✅ Anti-Spoofing Guarantees
Rejects photos, screenshots, and static videos
Requires temporal facial movement
Ensures same face encoding before & after liveness
Prevents attendance takeover by another person
