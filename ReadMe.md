# Prompt Studio placement guide
Prompt Studio is a prompt-writing workspace with a Create React App [client](client/src) and an [Express API](server/index.js). The client offers authoring, visuals, remix, templates and history. The backend uses configured auth, storage and model providers.
## Run and demonstrate
From `client` and `server`, use the dependencies and start scripts for each package. See [architecture](ARCHITECTURE.md) and [deployment](DEPLOYMENT.md) for setup and service requirements. Keep provider values local.
Use a synthetic prompt to demonstrate composing, saving and reopening a result. Verify the deployed authentication mode and history persistence separately. For production, add focused tests for session ownership and provider outages.
