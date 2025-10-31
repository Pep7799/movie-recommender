# Movie Recommender — Deploy to Render (Docker)

This repository contains a small Streamlit movie recommender app. The repository already includes the needed data in `dumped_obj/` and `app.py` is the Streamlit entry point.

This README shows how to deploy to Render using their Docker service and how to test locally.

## Quick checklist before deploy

- Ensure you committed `dumped_obj/movie_data_for_app.csv`, `dumped_obj/movie_dataframe_for_app.csv`, and model files `*.pkl` inside `dumped_obj/`.
- Ensure `requirements.txt` includes `streamlit`, `pandas`, `numpy`, `scikit-learn`, and `joblib`.

## Build & run locally (Windows cmd)

Build the Docker image:

```cmd
docker build -t movie-recommender .
```

Run the container mapping port 8501:

```cmd
docker run -p 8501:8501 movie-recommender
```

Open http://localhost:8501 in your browser.

## Deploy to Render using Docker

1. Push this repository to GitHub.
2. In the Render dashboard, create a new service and choose "Docker" as the environment (or "Web Service" -> Docker).
3. Connect your GitHub repo and select the branch to deploy.
4. Make sure Render uses the included `Dockerfile`. Render will build the image and run the container.

Optional: Instead of Docker you can deploy directly as a static Python service on some PaaS using the `Procfile` (if supported). For Render, Docker is recommended for full control.

## Notes and next steps

- If the model files are large, consider storing them in object storage (S3/GCP/Azure) and loading at runtime; provide credentials via Render environment variables.
- Add health checks or a lightweight startup check if models are loaded lazily to avoid long deploy timeouts.
- Consider adding CI to build and push Docker images to a registry (GitHub Actions) and a `render.yaml` if you want infra-as-code.
