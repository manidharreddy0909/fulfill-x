# FULFILL-X Render Demo Deployment

This Blueprint deploys the frontend as a Render Static Site and the FastAPI
backend as a Render Web Service. Both services use the free plan, the mock AI
provider, and in-memory persistence; no database, Redis, or cloud credentials
are required for this demo.

## Deploy

1. Sign in to Render and choose **New → Blueprint**.
2. Connect `manidharreddy0909/fulfill-x` and select the `main` branch.
3. Review the two services from `render.yaml` and apply the Blueprint.
4. Wait for `fulfill-x-api` and `fulfill-x-ui` to finish deploying.
5. Open `https://fulfill-x-ui.onrender.com/`. The backend health endpoint is
   `https://fulfill-x-api.onrender.com/health`.

The frontend build is configured with the API and WebSocket URLs from this
Blueprint. If Render assigns different `onrender.com` hostnames, update
`VITE_API_BASE_URL`, `VITE_WS_URL`, and backend `CORS_ORIGINS` in the Blueprint
to match, then redeploy.

## Free-plan limitations

- The backend can spin down after inactivity, so the first request after idle
  may be delayed.
- State uses the backend process's memory and is lost when the service restarts
  or redeploys. This is suitable for a demo, not durable production data.
- The mock AI provider is enabled by design; no external AI credentials are
  configured.
- The static frontend stays available independently, but API and WebSocket
  features require the backend service to be awake.
