# Python Flask Pipenv Template

Production-oriented Flask starter for Adios using Pipenv.

## Deploy

```sh
adios up
```

## Configuration

* **Runtime:** `python@3.13`
* **Build:** Installs dependencies with Pipenv into the system runtime
* **Start:** Runs Gunicorn and binds to `${PORT:-8080}`

## Notes

* Dependencies are defined in `Pipfile`
* The WSGI app entrypoint is `app:app`
* Worker count and worker class can be adjusted with `GUNICORN_WORKERS` and `GUNICORN_WORKER_CLASS`
