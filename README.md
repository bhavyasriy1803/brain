# Brain MRI Tumor Detection and Segmentation

This project is an end-to-end Brain MRI web application that can:
- check whether an uploaded image is a relevant brain MRI,
- classify tumor vs no-tumor,
- generate a tumor segmentation mask when a tumor is detected,
- support user authentication (register/login/logout) with SQLite.

The solution combines a Flask web app with PyTorch deep learning models.

## Project Structure

- `CODE/BACKEND`
  - training and experimentation assets (notebooks, datasets, model checkpoints)
  - segmentation inference script (`seg.py`)
  - dataset metadata (`README.txt`)
- `CODE/Frontend/front code`
  - production Flask app (`app.py`)
  - templates and static assets
  - model files used at runtime:
    - `mobilenet.pt` (tumor vs no-tumor)
    - `mobilenet_irrelevent.pt` (relevant vs irrelevant image filter)
    - `best_model.pth` (U-Net segmentation)

## Tech Stack

- Python 3.10
- Flask, Flask-SQLAlchemy, Flask-Bcrypt
- PyTorch, TorchVision
- segmentation-models-pytorch (U-Net)
- OpenCV, NumPy, Matplotlib, Pillow
- SQLite

## ML Inference Flow

1. User uploads an image on the prediction page.
2. Relevancy model checks if the image is a valid brain MRI.
3. If relevant, classification model predicts tumor or no-tumor.
4. If tumor is detected, segmentation model produces a binary tumor mask.
5. Output image and mask are shown in the UI.

## Setup and Run

## 1) Create environment

You can use Conda with the backend requirements file, then install missing web dependencies.

```bash
conda create -n brainmri python=3.10 -y
conda activate brainmri
pip install flask flask_sqlalchemy flask_bcrypt torch torchvision pillow matplotlib opencv-python numpy segmentation-models-pytorch
```

Optional: you can also inspect `CODE/BACKEND/requirements.txt` for package versions used during model work.

## 2) Run the Flask app

Run from this directory so relative paths to templates, static files, and model weights work correctly:

```bash
cd CODE/Frontend/front code
python app.py
```

Open:
- http://127.0.0.1:5000/

## 3) Use the application

- Register a new account
- Login
- Go to prediction page
- Upload a brain MRI image (`png`, `jpg`, `jpeg`, `gif`)
- View classification result and segmentation output (if tumor detected)

## Data and Artifacts

- Training and validation dataset folders are under `CODE/BACKEND/data`.
- Generated uploads and masks are stored under:
  - `CODE/Frontend/front code/static/uploads`
  - `CODE/Frontend/front code/static/outputs`

These generated artifacts and large model files are excluded by `.gitignore`.

## Notes

- The app currently uses `app.run(debug=True)` for development.
- `SECRET_KEY` in `app.py` is hardcoded and should be moved to environment variables for production.
- SQLite database is created automatically on first run via `db.create_all()`.
