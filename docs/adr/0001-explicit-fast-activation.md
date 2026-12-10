# 0001 · Explicit activation and model gating

Recorded during adoption by agent: gpt-6.1-sol, high, Codex. The rationale is already stated in the product guide; this does not invent a historical decider.

Keep the model allowlist explicit so new models do not silently enter a potentially higher-usage tier (`extensions/openai-fast.ts#SUPPORTED_MODEL_KEYS`). Respect an existing service tier and require payload/active-model identity (`extensions/openai-fast.ts#shouldApplyFastMode`). This sacrifices automatic support for new models in exchange for predictable activation. Local assertions cover these decisions without a paid request (`tests/openai-fast.test.mjs#shouldApplyFastMode`).
