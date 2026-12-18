# ISL Connect

`Python` `MediaPipe` `scikit-learn` `Flask` `React` `TypeScript`

Practise Indian Sign Language letters and numbers with a webcam. Keep the reference chart beside the camera to compare your hand shape with the sign you’re learning.

[Open ISL Connect](https://sign-language-learner-de.web.app/) · [Practice screen](src/components/pages/PracticePage.tsx) · [Prediction API](backend/isl_api.py)

Sign in and allow camera access to practise. In Challenge Mode, hold the target sign until the border turns green. Visit [Achievements](src/components/pages/AchievementsPage.tsx) to see your practice milestones.

## How recognition works

1. MediaPipe extracts hand landmarks from webcam frames.
2. The React and TypeScript frontend sends landmark values to the Flask API.
3. The classifier scores possible signs. If the two leading scores are too close, the API can withhold the prediction.
4. Smoothing across frames helps keep the displayed sign steady.

The current model recognises individual signs. Full sentences are a future goal.

The [Python training script](backend/train_model.py) balances the training data and adds small variations to simulate webcam noise. It then scales the features and trains a scikit-learn neural network (`MLPClassifier`). See [how the hand features are calculated](backend/model_utils.py).

## Demo

![ISL Connect screenshot 1](https://github.com/user-attachments/assets/27765e12-9623-4477-ae10-319565437973)
![ISL Connect screenshot 2](https://github.com/user-attachments/assets/a1c96ea8-e67c-4ace-aecd-dfe419800f94)
![ISL Connect screenshot 3](https://github.com/user-attachments/assets/fdde3d67-4fb8-41ca-b847-795fc8209464)

## Run locally

From the repository root in PowerShell, start the API with the included model files. Set the port explicitly to match the frontend configuration below.

```powershell
cd backend
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
$env:PORT = "5000"
.\.venv\Scripts\python.exe isl_api.py
```

Check [API health](http://127.0.0.1:5000/health) for `model_loaded`. To retrain, stop the server and run `.\.venv\Scripts\python.exe train_model.py` from the backend directory. This regenerates `isl_model.pkl` and `label_encoder.pkl`. Restart the API afterwards.

In a second terminal at the repository root, copy `.env.example` to `.env` if needed. Fill in the Firebase web app settings and set `VITE_API_BASE_URL=http://127.0.0.1:5000`.

```powershell
npm.cmd install
npm.cmd run dev
```

Open the local URL printed by Vite.

## Future improvements

- Improve model accuracy
- Recognise full sentences
- Add mobile support
