# Flask Demo App

This is a simple Python Flask demo application designed for containerized deployment using Docker. It supports local development, container testing, and automated CI/CD to Docker Hub using GitHub Actions.

---

## Run with Docker

Pull and run the published Docker image:

```bash
docker pull mennaazazy/flask-demo:latest

docker run -p 5000:5000 mennaazazy/flask-demo:latest
```

The app will be accessible at: http://localhost:5000

---

## Tech Stack

- Python 3
- Flask (Minimal Web Framework)
- Docker
- GitHub Actions (CI/CD)

---

## CI/CD via GitHub Actions

Every push to the `main` branch or a version tag (e.g., `v1.0.0`) will automatically:

1. Build the Docker image
2. Tag it as:
   - `latest`
   - `vX.X.X` (version tag)
3. Push the image to Docker Hub:
   - [mennaazazy/flask-demo](https://hub.docker.com/r/mennaazazy/flask-demo)

CI workflow file: `.github/workflows/docker-publish.yml`

---

## Local Development

To run the app locally (without Docker):

```bash
# Install dependencies
pip install -r requirements.txt

# Run the Flask app
python app.py
```

Application runs at: http://localhost:5000

---

## License

This project is licensed under the MIT License.
