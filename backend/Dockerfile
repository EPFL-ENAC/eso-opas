# Alpine base: the Debian base carried thousands of HIGH and CRITICAL findings. The digest pins the content of the tag.
FROM python:3.14-alpine@sha256:a5d0bf95b38e0fdbba2cc10f5097c6eb5ba679d9dd2272f8888c3169fe43182d

COPY --from=ghcr.io/astral-sh/uv:0.13.15 /uv /usr/local/bin/uv

WORKDIR /app

COPY uv.lock pyproject.toml /app/
COPY start.sh /app/
COPY api /app/api

# apk upgrade takes the Alpine fixes that came out after the base image was published.
# pip goes away after the install: the app does not need it, and the packages that it bundles carry old CVEs.
RUN apk upgrade --no-cache \
	&& uv pip install --system --no-cache-dir -e /app \
	&& uv pip uninstall --system pip

ENTRYPOINT ["sh", "start.sh"]
