# CI/CD Testing

A small Flask app with a GitHub Actions pipeline: run tests on pull requests, build and push a Docker image on merge.

## 1. The project and the problem it solves

Manual testing and manual image builds cause "works on my machine" bugs. This repo shows a minimal pipeline that tests every pull request automatically and publishes a Docker image for every change that lands on `main`.

## 2. Technologies and versions

- Python 3.11 in CI (the Dockerfile uses `python:3.9-slim`)
- Flask, pytest
- Docker, Docker Hub
- GitHub Actions

## 3. Requirements and dependencies

- Python 3 and `pip`
- Docker (optional, to build the image locally)
- Python packages are listed in `requirements.txt`

## 4. Install and run

```bash
pip install -r requirements.txt
python server.py
# open http://localhost:5000
```

With Docker:

```bash
docker build -t myapp .
docker run -p 5000:5000 myapp
```

## 5. Environment variables and secrets

The app needs none. The CD workflow needs two GitHub repository secrets (Settings, Secrets and variables, Actions):

- `DOCKERHUB_USERNAME`
- `DOCKERHUB_PASSWORD` (a Docker Hub access token is recommended)

Real values are never stored in the repo.

## 6. How to use it

- `server.py`: one route that returns "DevOps is awesome!".
- `.github/workflows/ci.yml`: on pull requests to `main`, installs dependencies and runs pytest.
- `.github/workflows/cd.yml`: on push to `main`, logs in to Docker Hub, builds the image and pushes it tagged with the commit SHA.

## 7. Screenshots / demo

No screenshots. The Actions tab of this repo shows the pipeline runs.

## 8. Tests

```bash
pytest
```

The tests are in `app_test.py` and configured by `pytest.ini`.
