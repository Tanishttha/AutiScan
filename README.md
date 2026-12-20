<div align="center">

# AutiScan

**Speech practice, questionnaire screening, and session reports in one dashboard**

[![Open AutiScan](https://img.shields.io/badge/Open_live_demo-5145CD?style=for-the-badge&logo=vercel&logoColor=white)](http://autiscan-8aq2.onrender.com/)

[Product tour](#product-tour) · [Architecture](#architecture) · [Run locally](#run-locally) · [API reference](#api-reference)

</div>

AutiScan is a full-stack research prototype for exploring autism-related screening and learning activities. A learner can hear a word, practice saying it, and review feedback. A caregiver can explore a questionnaire or review a session summary from the same dashboard.

![AutiScan dashboard with speech practice, screening, and attention monitoring](./assets/3.png)

> [!IMPORTANT]
> AutiScan is an educational prototype. Its predictions, attention scores, and generated suggestions have not been established here as clinically valid. Do not use them to diagnose autism, assess a child’s abilities, or make treatment decisions. Use fictional data in the public demo.

## Product tour

| Speech practice | Session report |
| :---: | :---: |
| ![Speech exercise showing the word IGLOO, a listening panel, and feedback](./assets/4.png) | ![Example report showing attention estimates, session duration, and analysis options](./assets/5.png) |
| Listen to a word, try saying it, and see feedback on the attempt. | Review estimated gaze direction and focus alongside the session duration. |

### Try a speech exercise

1. Open the [web app](http://autiscan-8aq2.onrender.com/) and navigate to **Speech Pronunciation Checker**.
2. Play the target word. In the example above, the word is *igloo*.
3. Allow microphone access if you choose to practice aloud. Speak the word and review the recognized text and feedback.
4. Try another word and compare the session counters.

Speech recognition depends on browser support. The live site serves the frontend. Camera analysis and real-time recommendations require a reachable backend.

### Other workflows

- **Questionnaire screening** — The API validates categorical answers, encodes them, and arranges the features in the order expected by the trained classifier. Unsupported categories return a validation error.
- **Attention monitoring** — OpenCV and dlib process webcam frames and facial landmarks. Gaze direction is a limited visual signal and does not establish what a person is thinking or feeling.
- **AI companion** — Separate endpoints generate practice lessons and conversational responses. Review generated content before using it in a learning activity.
- **Progress analytics** — The dashboard includes views for previous activities, recommendations, and session summaries.

## Architecture

![AutiScan system architecture showing the React frontend, Flask API, Firebase, AI services, and model files](./assets/2.png)

| Layer | Implementation |
| --- | --- |
| Web client | [React and TypeScript routes](./src/App.tsx), Vite, Tailwind CSS |
| Speech | [Browser speech synthesis and recognition](./src/services/speechService.ts) |
| API and events | [Flask and Flask-SocketIO](./app.py) with a [Socket.IO client](./src/services/socket.ts) |
| Computer vision | [OpenCV and dlib landmark tracking](./eye_tracking.py) |
| Screening | [Model training](./train_model.py), serialized classifier, and categorical encoders |
| Learning activities | [Recommendation engine](./recommendation_engine.py), [AI companion](./ai_companion_engine.py), and [activity suggestions](./ai_therapy_generator.py) |
| Account services | [Firebase configuration](./src/config/firebase.ts) |

### How a request moves through the system

The questionnaire and camera workflows use different inputs. The questionnaire sends structured answers to `POST /predict`. The camera workflow reads frames from the device attached to the Python server. A separate recommendation engine accepts session data through either `POST /analyze` or the `live_analysis` Socket.IO event.

<details>
<summary><strong>View the project structure diagram</strong></summary>

![AutiScan project structure and model assets](./assets/1.png)

The diagram is a high-level overview. The commands below use the root-level React project in `src/` and the Flask entry point in `app.py`. The repository also contains a separate `frontend/` directory.

</details>

## Run locally

Use Node.js with npm, Python 3.11 as a starting point, and a browser with Web Speech API support. Building dlib from source may require CMake and a C++ compiler.

### 1. Clone the repository

```bash
git clone https://github.com/tusharbanga/AutiScan.git
cd AutiScan
```

### 2. Start the web client

```bash
npm install
npm run dev
```

Open [localhost:8080](http://localhost:8080). For an independent deployment, point [the Firebase configuration](./src/config/firebase.ts) at your own project.

### 3. Prepare the Python environment

Open another terminal in the repository root. These commands use macOS or Linux.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-backend.txt
python -m pip install eventlet dlib scipy joblib requests
```

The extra packages cover imports that are not explicitly listed in the backend requirements file. Keep the model files and the `models/` directory in their original locations. Only load trusted pickle and joblib files.

### 4. Configure the AI services

Before running the backend, replace the hardcoded Groq key assignment in both `ai_companion_engine.py` and `ai_therapy_generator.py` with the following Python code.

```python
import os

GROQ_API_KEY = os.environ["GROQ_API_KEY"]
```

Set `GROQ_API_KEY` in the backend environment using your own secret manager. Setting the variable alone will not override a hardcoded assignment. Keep credentials out of the frontend and version control.

### 5. Start the backend

```bash
python app.py
```

Check [localhost:5002/health](http://localhost:5002/health). The Socket.IO client also targets `http://localhost:5002` by default.

> [!NOTE]
> The backend opens camera device `0` at startup. For local camera testing, run it on the computer with the webcam. Hosting Flask on a remote server does not give it access to a visitor’s webcam.

## API reference

| Method | Route | Purpose |
| --- | --- | --- |
| GET | `/health` | Check service availability |
| POST | `/predict` | Run the questionnaire classifier |
| GET | `/attention` | Read and analyze a server-side camera frame |
| POST | `/analyze` | Generate recommendations from session data |
| POST | `/generate-lesson` | Create a learning activity |
| POST | `/live-chat` | Generate a companion response |

For real-time updates, emit `live_analysis` and listen for `live_results`. The server returns either analysis data or an error message through the same event.

## Development notes

- Run `npm run build` from the repository root to produce the web build.
- Review the API URLs and Socket.IO origin before deploying the frontend separately.
- Disable Flask debug mode, restrict allowed origins, and review authentication and data retention before handling sensitive information.

---

Built by [Tushar Banga](https://github.com/tusharbanga)
