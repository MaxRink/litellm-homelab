# Homelab LiteLLM image: the official upstream runtime with this fork's
# Python fixes overlaid. No Rust or native changes. Every file below is a file
# this branch still changes relative to upstream v1.116.0.
#
#   docker build -f docker/homelab-v1103/Dockerfile -t litellm-homelab:v1.116.0-fixes .
#
# The directory keeps its v1103 name so the publish workflow path stays stable.
ARG BASE_IMAGE=ghcr.io/berriai/litellm:v1.116.0@sha256:3da50b8ad7c69c7188b1da1bde3c42f0b60d87abdf4d931a374e916dfc041c31
FROM ${BASE_IMAGE}

ARG SITE=/app/.venv/lib/python3.13/site-packages/litellm

# COPY would create a missing directory: fail when upstream moves the package.
RUN python -c "import importlib.util as u; assert u.find_spec('litellm').origin == '${SITE}/__init__.py', u.find_spec('litellm').origin"

COPY litellm/integrations/opentelemetry.py ${SITE}/integrations/opentelemetry.py
COPY litellm/integrations/prometheus.py ${SITE}/integrations/prometheus.py
COPY litellm/llms/chatgpt/common_utils.py ${SITE}/llms/chatgpt/common_utils.py
COPY litellm/llms/chatgpt/responses/transformation.py ${SITE}/llms/chatgpt/responses/transformation.py
COPY litellm/mcp_client/tools.py ${SITE}/mcp_client/tools.py

RUN python -c "import litellm.integrations.opentelemetry, litellm.integrations.prometheus, litellm.mcp_client.tools; from litellm.llms.chatgpt.common_utils import bounded_chatgpt_prompt_cache_key as f; assert len(f('x' * 100)) == 64"
