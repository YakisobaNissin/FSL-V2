# FSL-V2

A local webcam application that converts Filipino Sign Language fingerspelling (A–Z) and 20 conversational signs into editable text. Built with Python, Flask, OpenCV, MediaPipe, and RBF SVM models.

## Run

Install **64-bit Python 3.12** and connect a webcam. Open a terminal in the project folder. Keep the supplied `models/` and `export/` folders with the application.

**Windows PowerShell**

```powershell
powershell -ExecutionPolicy Bypass -File .\Launch-FSL.ps1
```

**macOS / Linux**

```sh
python3.12 launch_fsl.py
```

The first launch installs dependencies and requires internet access. Open [http://127.0.0.1:5000](http://127.0.0.1:5000) if the browser does not open automatically. Press **Ctrl+C** in the terminal to stop the app.

## Use

1. Read the on-screen instructions and select **Open camera**.
2. Use **Start camera** to restart the preview after stopping it.
3. Choose a recognition mode:
   - **Fingerspelling:** select **Start detection** and hold a letter steady. Lower your hand briefly before repeating the same letter.
   - **Signs:** select **Record sign**, wait for the countdown, and perform one sign. Review the prediction, then choose **Add sign** or **Record again**.
4. Edit, clear, or copy the shared text. The draft is saved in your browser.

Keep your hands and shoulders visible with even lighting.

## Quick fixes

- **Camera unavailable:** close other camera apps and retry. For another camera, set `FSL_CAMERA_INDEX=1` before launching.
- **Port already in use:** stop the previous server or append `--port 8000` to the launch command.
- **Missing model:** check `models/fingerspelling/` and `models/conversational/`.

The launcher maintains separate environments for the two models. The optional 105-sign bundle can be selected by setting `FSL_SIGNS_VOCAB=full` before launch.

