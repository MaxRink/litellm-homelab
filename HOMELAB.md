# Homelab fork

`MaxRink/litellm-homelab` carries a small set of fixes on top of
[BerriAI/litellm](https://github.com/BerriAI/litellm) for a private homelab.
This branch is based on upstream **v1.116.0** (released 2026-12-29).

## Carried fixes

- `litellm/llms/chatgpt/common_utils.py`,
  `llms/chatgpt/responses/transformation.py`: `prompt_cache_key` is forwarded
  to the ChatGPT backend and bounded to 64 characters (upstream derives the
  `session_id` header from it but drops it from the body).
- `litellm/mcp_client/tools.py`: malformed MCP tool schemas are reported with
  a bounded, content-free warning.
- `litellm/integrations/opentelemetry.py`: attributes are not set on spans
  that have already ended, including the routing-decision attributes.
- `litellm/integrations/prometheus.py`: router fallback callbacks attribute
  proxy callers when metadata arrives in the `litellm_params` bucket.

## Dropped since v1.112.1

- **Response-cache isolation** (`caching.py`, `caching_handler.py`,
  `batch_redis_get.py`): upstream now stamps an exact-cache partition per
  key, user, team and organization (`EXACT_CACHE_PARTITION_METADATA_KEY`) and
  applies it to caller-supplied `cache_key` values and namespaces too. A
  caller without an identity skips the cache.
- **Licence switch** (`homelab_fork.py`, `litellm_license.py`,
  `user_repository.py`, `dynamic_rate_limiter.py`, `model_capacity_native.py`,
  `aws_secret_manager.py`): not ported. This branch has upstream's licence
  behaviour. Enterprise features need a valid `LITELLM_LICENSE`.

## Building

`docker/homelab-v1103/Dockerfile` copies the files above onto the official
image, pinned by digest. `.github/workflows/publish-homelab-v1103.yml`
publishes it to `ghcr.io/<owner>/litellm-homelab` on manual dispatch.

## Tests

`tests/unit/integrations/test_opentelemetry.py`,
`test_opentelemetry_ended_span_routing.py`,
`tests/unit/mcp_client/test_tool_schema_observability.py` and the
`test_homelab_*` tests in
`tests/unit/llms/chatgpt/responses/test_chatgpt_responses_transformation.py`.
