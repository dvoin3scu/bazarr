# Upstream's Bazarr+ image with one patched file (see docs/forks/bazarr.md in asgardr).
ARG BAZARR_VERSION
FROM ghcr.io/lavx/bazarr:${BAZARR_VERSION}
COPY bazarr/subtitles/tools/translate/runtime/request.py /app/bazarr/bazarr/subtitles/tools/translate/runtime/request.py
