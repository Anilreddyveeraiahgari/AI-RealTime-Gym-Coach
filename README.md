
# AI Real-Time Gym Coach

An AI-powered fitness coaching application that combines
Computer Vision, Human Pose Estimation, Generative AI,
and real-time video processing to monitor exercise
performance, count repetitions, analyze body posture,
and provide personalized coaching feedback.

## Live Application

[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://ai-realtime-gym-coach-ai.streamlit.app/)

[Launch AI Real-Time Gym Coach](https://ai-realtime-gym-coach-ai.streamlit.app/)

## Project Overview

AI Real-Time Gym Coach is an intelligent virtual fitness
assistant designed to help users perform exercises with
better awareness of their posture and movements.

The application captures live video through a webcam,
detects human body landmarks using MediaPipe, analyzes
exercise movements using computer vision and rule-based
algorithms, and provides real-time performance feedback.

Generative AI is integrated through the Groq API to
generate contextual coaching messages, while text-to-speech
technology supports voice-based feedback.

The application also maintains workout records using
an SQLite database.

## Problem Statement

Many people perform exercises without professional
supervision, which can lead to:

- Incorrect exercise posture
- Improper movement techniques
- Inaccurate repetition counting
- Lack of immediate feedback
- Difficulty tracking workout performance
- Limited access to personal fitness trainers

This project explores how artificial intelligence and
computer vision can provide accessible, automated
exercise monitoring and coaching assistance.

## Project Objectives

- Detect human body movements in real time.
- Analyze exercise-specific body posture.
- Automatically count repetitions and sets.
- Provide visual exercise feedback.
- Generate contextual AI coaching messages.
- Deliver voice-based coaching feedback.
- Store and display workout history.
- Deploy an accessible browser-based AI application.

## Key Features

### 1. Real-Time Human Pose Estimation

Uses MediaPipe Pose Landmarker to identify 33 human
body landmarks, including shoulders, elbows, wrists,
hips, knees, and ankles.

These landmarks are used to analyze body movements
and exercise posture.

### 2. Real-Time Video Processing

Uses OpenCV and Streamlit-WebRTC to capture and
process webcam video.

The application displays body landmarks, skeleton
connections, and exercise-specific feedback on the
live video stream.

### 3. Automatic Repetition Counting

Exercise-specific detectors analyze body movements
and joint positions to identify completed repetitions.

The application tracks workout progress according
to the selected exercise, repetitions, and sets.

### 4. Exercise Form Analysis

The system evaluates exercise-specific movement
patterns using pose landmarks and rule-based logic.

Feedback can include:

- Squat depth
- Push-up body alignment
- Hip positioning
- Biceps curl body swinging
- Shoulder press extension
- Back arch positioning
- Lunge balance

### 5. Generative AI Coaching

The Groq API provides access to a Large Language
Model (LLM) for generating contextual fitness
coaching messages.

This combines traditional computer vision with
generative AI capabilities.

### 6. Voice Feedback

Google Text-to-Speech (gTTS) converts coaching
messages into audio feedback.

This allows users to receive guidance without
continuously looking at the screen.

### 7. Workout Planning

Users can select:

- Exercise type
- Number of sets
- Number of repetitions

The application monitors progress against the
selected workout configuration.

### 8. Workout History

SQLite is used to store user profiles and workout
records, including:

- Username
- Exercise name
- Repetitions
- Sets
- Workout duration
- Record creation date

### 9. User Interface

Streamlit provides an interactive browser-based
interface for workout configuration, live video,
performance metrics, and workout history.

## Supported Exercises

| Exercise | Form Analysis |
|---|---|
| Squats | Squat depth |
| Push-ups | Body alignment and hip position |
| Biceps Curls | Body swinging |
| Shoulder Press | Extension and back arch |
| Lunges | Balance |

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Interactive web application |
| OpenCV | Image and video processing |
| MediaPipe | Human pose estimation |
| NumPy | Numerical operations |
| Pandas | Workout data processing |
| PyArrow | Streamlit data serialization |
| Streamlit-WebRTC | Real-time browser video streaming |
| PyAV | Video frame processing |
| Groq API | LLM inference and AI coaching |
| gTTS | Text-to-speech conversion |
| SQLite | User and workout data storage |
| Threading | Thread-safe video metrics handling |
| Pathlib | Cross-platform file path management |
| Python-dotenv | Environment variable management |
| GitHub | Source code version control |
| Streamlit Community Cloud | Application deployment |

## Artificial Intelligence Concepts Used

### Computer Vision

Computer vision enables machines to interpret
visual information from images and videos.

In this project, it is used to process webcam
frames, draw body landmarks, and display exercise
feedback.

### Human Pose Estimation

Human pose estimation identifies important
body landmarks from visual input.

MediaPipe's pretrained pose estimation model
provides landmark coordinates and visibility
information for exercise analysis.

### Deep Learning

The pretrained MediaPipe pose estimation model
uses learned visual representations to detect
human body landmarks.

The project uses pretrained model inference
rather than training a custom neural network.

### Rule-Based Exercise Analysis

Exercise detectors use body landmarks, geometric
relationships, movement thresholds, and exercise
states to analyze repetitions and posture.

### Generative AI

A Large Language Model generates contextual
coaching messages based on application inputs.

Groq provides the inference infrastructure for
accessing the language model.

### Text-to-Speech

Text-to-speech converts generated coaching text
into spoken audio using gTTS.

## System Architecture

```mermaid
flowchart TD
    A[User] --> B[Streamlit Interface]
    A --> C[Webcam]
    C --> D[Streamlit WebRTC]
    D --> E[OpenCV Video Processing]
    E --> F[MediaPipe Pose Landmarker]
    F --> G[Body Landmark Extraction]
    G --> H[Exercise Detection Engine]
    H --> I[Repetition and Form Analysis]
    I --> J[Performance Metrics]
    J --> B
    I --> K[AI Coaching Pipeline]
    K --> L[Groq LLM API]
    L --> M[Coaching Feedback]
    M --> B
    M --> N[gTTS Voice Feedback]
    J --> O[SQLite Database]
    O --> P[Workout History]
    P --> B
```

## Application Workflow

1. The user opens the Streamlit application.
2. The user enters a username.
3. The user selects an exercise, sets, and repetitions.
4. The webcam captures live video.
5. Streamlit-WebRTC transfers video frames.
6. OpenCV processes the incoming frames.
7. MediaPipe detects human body landmarks.
8. The exercise detector analyzes body movements.
9. Repetitions and exercise metrics are calculated.
10. Visual feedback is displayed on the video.
11. The AI coaching pipeline generates feedback.
12. Text-to-speech supports audio coaching.
13. Workout records are stored in SQLite.
14. Workout history is displayed in the application.

## Project Structure

```text
AI-RealTime-Gym-Coach/
│
├── .devcontainer/
│   └── devcontainer.json
│
├── AI-REALTIME-GYM-COACH/
│   │
│   ├── core/
│   │   ├── __init__.py
│   │   └── base_exercise.py
│   │
│   ├── detectors/
│   │   ├── __init__.py
│   │   ├── biceps_curl.py
│   │   ├── lunges.py
│   │   ├── pushup.py
│   │   ├── shoulder_press.py
│   │   └── squat.py
│   │
│   ├── ml_models/
│   │   ├── __init__.py
│   │   └── pose_landmarker_full.task
│   │
│   ├── services/
│   │   ├── auth/
│   │   │   └── login_wall.py
│   │   ├── coaching/
│   │   │   ├── llm.py
│   │   │   ├── tts.py
│   │   │   └── voice_pipeline.py
│   │   ├── config/
│   │   │   └── workout_config.py
│   │   ├── persistence/
│   │   │   └── exercise_repository.py
│   │   ├── state/
│   │   │   └── session_defaults.py
│   │   ├── tracking/
│   │   │   └── metrics.py
│   │   ├── ui/
│   │   │   └── style_loader.py
│   │   └── vision/
│   │       └── exercise_video_processor.py
│   │
│   ├── static/
│   │   ├── AdobeClean.otf
│   │   └── style.css
│   │
│   ├── main.py
│   └── requirements.txt
│
├── docs/
│   └── AI_RealTime_Gym_Coach_Project_Explanation.pdf
│
├── .gitignore
├── LICENSE
├── README.md
└── packages.txt
```

The SQLite database file, data.db, is generated
automatically at runtime when required.

## Module Explanation

| Module | Responsibility |
|---|---|
| main.py | Main application entry point and workflow coordination |
| core/ | Common exercise analysis functionality |
| detectors/ | Individual exercise detection and analysis |
| ml_models/ | Pretrained MediaPipe pose estimation model |
| services/auth/ | Username-based user identification |
| services/coaching/ | LLM integration and voice feedback |
| services/config/ | Workout configuration and pose connections |
| services/persistence/ | SQLite database operations |
| services/state/ | Streamlit session state initialization |
| services/tracking/ | Workout performance metrics |
| services/ui/ | Application styling |
| services/vision/ | Video processing and pose detection |
| static/ | CSS and font assets |
| docs/ | Detailed project documentation |
| requirements.txt | Python package dependencies |
| packages.txt | Linux system dependencies |
| .gitignore | Exclusion rules for generated and sensitive files |

## Machine Learning Model

- Model: MediaPipe Pose Landmarker Full
- Model file: pose_landmarker_full.task
- Model type: Pretrained human pose estimation model
- Input: RGB video frames
- Output: Human body landmarks
- Running mode: Video
- Minimum pose detection confidence: 0.7
- Minimum pose presence confidence: 0.7
- Minimum tracking confidence: 0.7

The model is used for inference to detect human
body landmarks from live webcam frames.

No custom model training is performed in this
project.

## Database Design

The application uses SQLite for lightweight
relational data storage.

### Users Table

| Column | Data Type |
|---|---|
| id | INTEGER - Primary Key |
| username | TEXT - Unique |
| created_at | TIMESTAMP |

### Exercises Table

| Column | Data Type |
|---|---|
| id | INTEGER - Primary Key |
| user_id | INTEGER - Foreign Key |
| exercise_name | TEXT |
| reps | INTEGER |
| sets | INTEGER |
| time | INTEGER |
| created_at | TIMESTAMP |

### Entity Relationship

```mermaid
erDiagram
    USERS ||--o{ EXERCISES : records
    USERS {
        int id PK
        string username
        timestamp created_at
    }
    EXERCISES {
        int id PK
        int user_id FK
        string exercise_name
        int reps
        int sets
        int time
        timestamp created_at
    }
```

## Installation and Local Setup

### Prerequisites

- Python 3.12 recommended
- Webcam
- Internet connection
- Groq API key

### Step 1: Clone the Repository

```bash
git clone https://github.com/Anilreddyveeraiahgari/AI-RealTime-Gym-Coach.git
```

Alternatively, download the repository as a ZIP
file from GitHub.

### Step 2: Navigate to the Project

```bash
cd AI-RealTime-Gym-Coach/AI-REALTIME-GYM-COACH
```

### Step 3: Create a Virtual Environment

```bash
python -m venv .venv
```

Windows:

```bash
.venv\Scripts\activate
```

macOS or Linux:

```bash
source .venv/bin/activate
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Configure the Groq API Key

Create a .env file inside the application folder.

```env
GROQ_API_KEY=your_groq_api_key_here
```

Obtain an API key from:

https://console.groq.com/keys

Never upload actual API keys to a public repository.

### Step 6: Run the Application

```bash
streamlit run main.py
```

Open the local URL displayed in the terminal,
typically:

http://localhost:8501

Allow webcam permissions when requested.

## Cloud Deployment

The application is deployed using Streamlit
Community Cloud.

Deployment configuration:

- Repository: Anilreddyveeraiahgari/AI-RealTime-Gym-Coach
- Branch: main
- Entry point: AI-REALTIME-GYM-COACH/main.py
- Python dependencies: requirements.txt
- System dependencies: packages.txt
- API credentials: Streamlit Secrets

Live application:

https://ai-realtime-gym-coach-ai.streamlit.app/

## Technical Challenges and Solutions

| Challenge | Solution |
|---|---|
| Real-time browser video processing | Streamlit-WebRTC and OpenCV |
| Human body landmark detection | Pretrained MediaPipe Pose Landmarker |
| Exercise movement analysis | Modular exercise-specific detectors |
| Shared video metrics | Thread-safe access using threading locks |
| OpenCV Linux library errors | System dependencies in packages.txt |
| Dependency compatibility | Configured Python package versions |
| Cloud model file path errors | Absolute paths using pathlib and __file__ |
| API credential management | Environment variables and Streamlit Secrets |
| Generated Python cache files | Repository cleanup and .gitignore |
| Workout data management | SQLite database integration |

## Software Engineering Practices

- Object-Oriented Programming (OOP)
- Modular application architecture
- Separation of concerns
- Reusable exercise detectors
- Thread-safe metrics handling
- Parameterized SQL queries
- Environment variable configuration
- Dependency management
- Version control using GitHub
- Cloud application deployment

## Limitations

- Pose detection accuracy depends on camera quality,
  lighting, visibility, and camera positioning.
- Exercise analysis is based on predefined rules.
- The application supports five exercise categories.
- AI coaching requires internet access and an API key.
- WebRTC connectivity depends on network conditions.
- Username-based identification is not secure
  production-grade authentication.
- SQLite storage on Streamlit Community Cloud may
  not persist across restarts or redeployments.
- The application is not a replacement for a
  qualified fitness or medical professional.

## Future Enhancements

- Additional exercise categories
- Improved exercise form classification
- Personalized workout recommendations
- Secure user authentication
- Persistent cloud database integration
- Advanced workout analytics
- Mobile-friendly interface
- Multilingual voice coaching
- Custom exercise classification models
- Automated testing and CI/CD integration

## Learning Outcomes

This project provides practical experience in:

- Python application development
- Computer vision
- Human pose estimation
- Pretrained machine learning model inference
- Real-time video processing
- Generative AI integration
- Large Language Model APIs
- Text-to-speech systems
- SQL and database management
- Object-oriented programming
- Modular software architecture
- Cloud deployment
- Dependency management
- Application debugging
- GitHub version control

## Project Documentation

Detailed technical project explanation:

[Download Project Explanation PDF](docs/AI_RealTime_Gym_Coach_Project_Explanation.pdf)

## Acknowledgements

This project is based on the AI Gym Coach project
from Apna College.

The repository documents my learning, deployment,
debugging, and implementation work with computer
vision and generative AI technologies.

Original reference:

https://github.com/shradha-khapra/ai-gym-coach

## Author

Anil Reddy Veeraiahgari

GitHub:
https://github.com/Anilreddyveeraiahgari

## License

This repository includes an MIT License.

See the LICENSE file for details and respect the
licenses of the original project, pretrained
models, and third-party dependencies.

---

AI Real-Time Gym Coach

Computer Vision | Machine Learning | Generative AI |
Python | Real-Time AI Application


[Download Project Explanation (PDF)](docs/AI_RealTime_Gym_Coach_Project_Explanation.pdf)
