# ClassCam - Student Attentiveness Monitoring System

A real-time student attentiveness monitoring system using AI-powered computer vision.

## Features
- **Live Video Feed:** View the classroom video stream with real-time AI-based attention annotation.
- **Attentiveness Analytics:** See live statistics and historical trends of student attentiveness.
- **JWT Authentication:** Secure user authentication and session management using JSON Web Tokens.

- **Modular Frontend & Backend:**
  - **Frontend:** React + Vite + Tailwind CSS
  - **Backend:** Node.js (Express) for authentication (with JWT) and user management
  - **ML Backend:** Python Flask with YOLOv5-based action detection

## Project Structure

- **Backend/** - Node.js (Express) server for authentication (JWT) and user management
- **Frontend/** - React Vite + Tailwind CSS application for the web interface
- **ML_Related/** - Flask server for video processing and AI detection (YOLOv5 model)

## Quick Start

### 1. Start the Backend Server (Node.js/Express)

For sign-up and sign-in, start MongoDB at `mongodb://localhost:27017/classcam` or set `MONGO_URI` in `Backend/.env` to a reachable MongoDB instance.

```bash
cd Backend
npm install
npm run dev
```

The backend server will start on `http://localhost:3001`

### 2. Start the local-video demo (Flask + YOLOv5)

Supply both files before starting the demo. A fresh clone contains neither file.

| Path from the repository root | What to supply |
| --- | --- |
| `ML_Related/best.pt` | A compatible YOLOv5 checkpoint you have permission to use. The attentiveness calculation counts `handraising`, `reading`, `writing`, and `focus`. |
| `ML_Related/assets/Video.mov` | A video you have permission to use. Create `ML_Related/assets/` and place the file there as `Video.mov`. |

Run from `ML_Related/` so the demo can find both files. The following commands use Python 3.11 on Windows or Linux and install the pinned builds from the [PyTorch CUDA 12.1 wheel index](https://pytorch.org/get-started/previous-versions/).

```bash
cd ML_Related
python -m pip install torch==2.5.1 torchvision==0.20.1 torchaudio==2.5.1 --index-url https://download.pytorch.org/whl/cu121
python -m pip install -r requirements.txt
python video.py
```

The ML server listens on `http://localhost:5000`. Other PyTorch builds require adjusting the three `+cu121` pins in a local copy of `requirements.txt`.

[The detector](ML_Related/detector.py) loads `ultralytics/yolov5` through Torch Hub with no pinned revision. On first use, Torch Hub needs network access or an existing cached checkout. The `ML_Related/yolov5` gitlink has no `.gitmodules` mapping and is unused by the detector.

For a live feed, [`app.py`](ML_Related/app.py) uses the same checkpoint and a hard-coded camera URL on a private network. Set that URL locally to a reachable camera stream before running `python app.py` from `ML_Related/`.

### 3. Start the Frontend (React + Vite + Tailwind CSS)

```bash
cd Frontend
npm install
npm run dev
```

The frontend will start on `http://localhost:5173`

## API Endpoints

### Backend Server (Port 3001)
- `POST /signup` - User registration
- `POST /login` - User authentication (returns JWT)
- `GET /me` - Get current user info (requires JWT)
- `GET /health` - Health check

### ML Backend (Port 5000)
- `GET /video_feed` - Live video stream
- `GET /attentiveness` - Real-time attentiveness data

## Troubleshooting

### CORS Errors
If you encounter CORS errors, make sure both servers are running:
1. Backend server on port 3001
2. ML server on port 5000

### 404 Errors
- Ensure both servers are running simultaneously
- Check that the ports are not being used by other applications

### Empty demo feed
Verify that `video.py` is running from `ML_Related/` and that OpenCV can open `assets/Video.mov`.

### Database Issues
The backend can start and respond to `/health` while MongoDB is unavailable. Sign-up, sign-in, and user lookup require a working MongoDB connection.

## Development Notes

- The backend uses JWT for secure authentication and session management
- The ML backend uses a YOLOv5 model for action detection and processes video files for demonstration
- Both servers must be running for the full application to work

## Usage
- Open the frontend in your browser.
- The live video feed and attentiveness analytics will update in real time.
- Use the dashboard to monitor class engagement and trends.

## Customization
- **Model:** Supply your own compatible YOLOv5 checkpoint as `ML_Related/best.pt`.
- **Frontend:** Modify or extend React components in `Frontend/src/components/` for custom UI/UX.

## .gitignore Best Practices
- **Frontend:** Ignores `node_modules`, build outputs, local configs, and logs.
- **ML_Related:** Ignores Python cache, virtual environments, model weights, outputs, logs, and IDE files.
- **Recommendation:**
  - Do not commit large video/model files or sensitive data.
  - Keep `.env` and credentials out of version control.

## License and third-party assets

ClassCam’s team-owned source code is licensed under the [GNU Affero General Public License v3.0 only](LICENSE) (`AGPL-3.0-only`). The detector uses [YOLOv5 by Ultralytics](https://github.com/ultralytics/yolov5) under its [upstream AGPL v3 terms](https://github.com/ultralytics/yolov5/blob/master/LICENSE). Redistribution permission for the tracked logo, `Frontend/src/assets/Classcam.png`, is unverified.

The original `best.pt` checkpoint, [SCB-Dataset](https://github.com/Whiffe/SCB-dataset), the custom focus dataset, and classroom footage are outside this source release. The training data and method are described in [Real-Time Student Attentiveness Monitoring System using YOLOv5](https://doi.org/10.65091/icicset.v2i1.29).

---

**ClassCam** — Real-time classroom attentiveness analytics with AI and mordern web technologies
