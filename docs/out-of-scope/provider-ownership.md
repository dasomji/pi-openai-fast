# Provider registration, authentication and automatic model support

Decision: agent: gpt-6.1-sol, high, Codex, for the adoption scope. Keep provider/authentication ownership in the Pi host and retain explicit model eligibility (`extensions/openai-fast.ts#openaiFastExtension`, `extensions/openai-fast.ts#SUPPORTED_MODEL_KEYS`). Adding provider registration, credential storage or automatic new-model activation expands the extension's responsibility and can change request cost. None belongs in this contract migration. No permanent product prohibition or historical Daniel decision is claimed.
