# Saphira Liaison UI Integration

The UI is a presentation surface for the canonical Saphira runtime in `chichi-lyman/saphira-ai`.

The UI must consume task/event state rather than implement its own orchestration. Internal agents remain hidden from the user. Approval requests, progress events, verification results, and final responses come from the canonical runtime.
