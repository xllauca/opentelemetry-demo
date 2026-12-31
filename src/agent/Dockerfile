# Copyright The OpenTelemetry Authors
# SPDX-License-Identifier: Apache-2.0

FROM python:3.14-slim@sha256:6d1ef73b35eb9aa9e2e268517bc82e2e8ec7a74dbac397b46c70b020331084d0 AS base

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1
WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

COPY src/agent/requirements.txt .

RUN pip install --no-cache-dir --require-hashes -r requirements.txt

FROM base AS test

COPY src/shared/tools.py src/shared/tools.py
COPY src/agent/tests src/agent/tests

RUN python -m unittest discover -s src/agent/tests -v \
    && touch /tmp/agent-tests-passed

FROM base

# BuildKit skips unused stages, so depend on the test marker to require tests before building the release.
COPY --from=test /tmp/agent-tests-passed /tmp/agent-tests-passed

COPY src/agent/src src
COPY src/shared/tools.py src/agents
COPY src/agent/run.py .

ARG AGENT_PORT=8010
EXPOSE ${AGENT_PORT}

RUN groupadd -g 65532 nonroot && useradd -l -u 65532 -g 65532 -m -s /usr/sbin/nologin nonroot
USER 65532:65532
CMD ["python", "run.py"]
