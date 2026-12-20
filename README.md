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
- **Attention monitoring** — OpenCV process webcam frames and facial landmarks. Gaze direction is a limited visual signal and does not establish what a person is thinking or feeling.
- **AI companion** — Separate endpoints generate practice lessons and conversational responses. Review generated content before using it in a learning activity.
- **Progress analytics** — The dashboard includes views for previous activities, recommendations, and session summaries.

## Architecture

AutiScan uses one public port. Express serves the React app and passes API requests to a Python worker running on the same machine.

```mermaid
flowchart TD
    UI["React dashboard · TypeScript"] <-->|Speech input and playback| Speech["Web Speech API"]
    UI <-->|Sign-in| Auth["Firebase Authentication"]
    UI <-->|HTTP · /api/*| Server["Express · server.ts"]
    Server -->|Worker unavailable| Backup["Route-specific fallback or error"]
    Server <-->|JSON over stdin and stdout| Worker["Flask worker · app.py"]
    Worker -->|Questionnaire| Model["Screening classifier"]
    Worker -->|Camera frame| Vision["OpenCV face and gaze analysis"]
    Worker -->|Session data| Rec["Activity recommendations"]
    Worker -->|Lessons, stories and chat| AI["AI companion"]
    AI -->|When configured| Groq["Groq API"]
```

### From camera frame to dashboard

1. The [browser API client](./src/services/api.ts) sends an encoded frame to `POST /api/attention`.
2. [Express](./server.ts) removes the `/api` prefix, assigns a request ID, and writes the request to the Python worker.
3. [Flask](./app.py) decodes the frame and passes it to [OpenCV](./eye_tracking.py). Invalid frames return HTTP 400.
4. Express matches the response to the pending request by ID and returns the result to the dashboard.

The questionnaire follows a separate path through `/api/predict`. Camera frames are not inputs to the questionnaire classifier.

### Components

| Layer | Implementation |
| --- | --- |
| Web client | [React and TypeScript routes](./src/App.tsx), Vite, Tailwind CSS |
| Speech | [Browser speech synthesis and recognition](./src/services/speechService.ts) |
| API and events | [Flask and Flask-SocketIO](./app.py) with a [Socket.IO client](./src/services/socket.ts) |
| Computer vision | [OpenCV frame analysis](./eye_tracking.py) |
| Screening | [Model training](./train_model.py), serialized classifier, and categorical encoders |
| Learning activities | [Recommendation engine](./recommendation_engine.py), [AI companion](./ai_companion_engine.py), and [activity suggestions](./ai_therapy_generator.py) |
| Account services | [Firebase configuration](./src/config/firebase.ts) |

**Fallback behavior** — If the worker is unavailable, Express handles each route separately. For example, the story endpoint can return a predefined story, while the chat endpoint reports that its backend is unavailable.

<details>
<summary><strong>View the project structure diagram</strong></summary>

![AutiScan project structure and model assets](./assets/1.png)

The diagram is a high-level overview. The commands below use the root-level React project in `src/` and the Flask entry point in `app.py`. The repository also contains a separate `frontend/` directory.

</details>

## Run locally

Use Node.js with npm and Python 3.11. Run these commands from a terminal on macOS or Linux.

```bash
git clone https://github.com/tusharbanga/AutiScan.git
cd AutiScan
npm install
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

For AI generation, set `GROQ_API_KEY` in the server environment before starting the app. Keep it out of client code and version control. For an independent deployment, configure [Firebase](./src/config/firebase.ts) for your project.

```bash
npm run dev
```

Open [localhost:3000](http://localhost:3000) and check [API health](http://localhost:3000/api/health). Express starts the Python worker automatically and looks for the interpreter in `.venv`. Set `PYTHON_EXECUTABLE` to override it.

## API reference

| Method | Route | Purpose |
| --- | --- | --- |
| GET | `/api/health` | Check service availability |
| POST | `/api/predict` | Run the questionnaire classifier |
| POST | `/api/attention` | Analyze a browser-supplied camera frame |
| POST | `/api/analyze` | Generate recommendations from session data |
| POST | `/api/generate-lesson` | Create a learning activity |
| POST | `/api/live-chat` | Generate a companion response |
| POST | `/api/generate-story` | Generate a practice story |

## Development notes

- Run `npm run build` from the repository root to produce the web build.
- Review the API URLs and Socket.IO origin before deploying the frontend separately.
- Restrict allowed origins, and review authentication and data retention before handling sensitive information.

---

Built by [Tanishttha Sehgal](https://github.com/Tanishttha)
