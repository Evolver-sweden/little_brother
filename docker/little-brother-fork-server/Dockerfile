# Master server built from this checkout (not from upstream release archives).
# Build from the repository root, with the submodules checked out:
#   podman build -t little-brother-server -f docker/little-brother-fork-server/Dockerfile .
FROM docker.io/library/python:3.12-slim

WORKDIR /opt/little-brother

COPY requirements.txt requirements.txt
COPY contrib/python_base_app/requirements.txt requirements-base-app.txt
COPY contrib/some_flask_helpers/requirements.txt requirements-flask-helpers.txt
RUN pip install --no-cache-dir -r requirements.txt \
    -r requirements-base-app.txt -r requirements-flask-helpers.txt

COPY run_little_brother.py ./
COPY little_brother little_brother
COPY contrib/python_base_app/python_base_app contrib/python_base_app/python_base_app
COPY contrib/some_flask_helpers/some_flask_helpers contrib/some_flask_helpers/some_flask_helpers

RUN pybabel compile -d little_brother/translations \
    && useradd --system --uid 2001 little-brother \
    && mkdir -p /var/spool/little-brother /run/little-brother \
    && chown little-brother: /var/spool/little-brother /run/little-brother

ENV PYTHONPATH=/opt/little-brother:/opt/little-brother/contrib/python_base_app:/opt/little-brother/contrib/some_flask_helpers
USER little-brother
EXPOSE 5555
VOLUME /var/spool/little-brother

CMD ["python", "run_little_brother.py", \
     "--config", "/etc/little-brother.config", \
     "--pidfile", "/run/little-brother/little-brother.pid", \
     "--create-databases", "--upgrade-databases=head"]
