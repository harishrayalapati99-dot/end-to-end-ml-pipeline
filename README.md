# End-to-End ML Pipeline

## Features
- Full ML pipeline
- Model training + saving
- Prediction API
- Docker support

## Run

pip install -r requirements.txt
python src/pipeline.py
uvicorn api.app:app --reload

## Docker

docker build -t ml-pipeline .
docker run -p 8000:8000 ml-pipeline
