# Homelab LiteLLM image: the official upstream runtime with this fork's
# Python modules overlaid.
#
# The fork carries no Rust or native changes, so the official image is used as
# the base and only the patched modules are copied over the installed package.
# This keeps the image small and makes the fork delta auditable: every file
# below is a file this repository still changes relative to upstream.
#
# Build context is the repository root:
#   docker build -f docker/homelab-v1103/Dockerfile -t litellm-homelab:v1.112.1 .
#
# The directory keeps its v1103 name so the publish workflow path stays stable.
#
# Runtime switches (see HOMELAB.md):
#   LITELLM_HOMELAB_UNLIMITED=true   unlimited licence mode (default)
#   LITELLM_HOMELAB_UNLIMITED=false  restore upstream community enforcement
ARG BASE_IMAGE=ghcr.io/berriai/litellm:v1.112.1@sha256:2a7674629d3fe9307c7906a2d72488de6a875e27228fbe0332756753ec4d24b2
FROM ${BASE_IMAGE}

ARG SITE=/app/.venv/lib/python3.13/site-packages/litellm

# Licence unlock: premium features, seat/team caps and the community SSO limit.
COPY litellm/homelab_fork.py ${SITE}/homelab_fork.py
COPY litellm/proxy/auth/litellm_license.py ${SITE}/proxy/auth/litellm_license.py
COPY litellm/repositories/user_repository.py ${SITE}/repositories/user_repository.py
COPY litellm/proxy/hooks/dynamic_rate_limiter.py ${SITE}/proxy/hooks/dynamic_rate_limiter.py
# Since v1.112.0: dynamic_rate_limiter_v3 is a shim; its licence check lives here.
COPY litellm/proxy/hooks/model_capacity_native.py ${SITE}/proxy/hooks/model_capacity_native.py
COPY litellm/secret_managers/aws_secret_manager.py ${SITE}/secret_managers/aws_secret_manager.py

# Cache: authenticated caller isolation for response cache keys.
COPY litellm/caching/caching.py ${SITE}/caching/caching.py
COPY litellm/caching/caching_handler.py ${SITE}/caching/caching_handler.py
COPY litellm/proxy/hooks/batch_redis_get.py ${SITE}/proxy/hooks/batch_redis_get.py

# Observability and provider fixes.
COPY litellm/integrations/opentelemetry.py ${SITE}/integrations/opentelemetry.py
COPY litellm/integrations/prometheus.py ${SITE}/integrations/prometheus.py
COPY litellm/llms/chatgpt/common_utils.py ${SITE}/llms/chatgpt/common_utils.py
COPY litellm/llms/chatgpt/responses/transformation.py ${SITE}/llms/chatgpt/responses/transformation.py
COPY litellm/mcp_client/tools.py ${SITE}/mcp_client/tools.py

RUN python -m py_compile \
      ${SITE}/homelab_fork.py \
      ${SITE}/proxy/auth/litellm_license.py \
      ${SITE}/repositories/user_repository.py \
      ${SITE}/proxy/hooks/dynamic_rate_limiter.py \
      ${SITE}/proxy/hooks/model_capacity_native.py \
      ${SITE}/secret_managers/aws_secret_manager.py \
      ${SITE}/caching/caching.py \
      ${SITE}/caching/caching_handler.py \
      ${SITE}/proxy/hooks/batch_redis_get.py \
      ${SITE}/integrations/opentelemetry.py \
      ${SITE}/integrations/prometheus.py \
      ${SITE}/llms/chatgpt/common_utils.py \
      ${SITE}/llms/chatgpt/responses/transformation.py \
      ${SITE}/mcp_client/tools.py \
    && find ${SITE} -name '__pycache__' -type d -prune -exec rm -rf {} + \
    && python -c "from litellm.homelab_fork import homelab_unlimited; assert homelab_unlimited() is True"
