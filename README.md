# mindpost-auth

Sign-in bridge for the MindPost app. OpenRouter's OAuth accepts only https callbacks, so it returns here with
`?code=…&state=…`, and this page opens `mindpost://auth?code=…&state=…` in the app. Static page: no server,
nothing stored, nothing loaded from elsewhere. Source: `auth-bridge/` in the MindPost repository.
