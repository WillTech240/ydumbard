# Dumbouz Studio — public website

Independent public portfolio project. Run `npm start` with Node 22.13+; default URL http://localhost:3000. Requires the separately running Dumbouz backend. No admin UI, login or admin API routes are exposed here.

Server-side environment: PORT (3000), HOST (127.0.0.1 locally), BACKEND_URL (http://127.0.0.1:3002), GATEWAY_SECRET (same as backend; 32+ characters for remote connection), APP_ORIGIN (exact public HTTPS origin in production). Deploy this Node server, not only the static public folder. Use HTTPS and a trusted private or encrypted backend connection. Do not put the gateway secret in the frontend. Content updates appear on reload.

## V5 deployment

Run `npm run check` before deployment. A Node 24 Dockerfile and example environment file are included. Configure variables in the hosting dashboard (the sample file is not automatically loaded). Use HTTPS and keep secrets server-side. Deploy this Node service as a web service. Set HOST=0.0.0.0, APP_ORIGIN to your actual HTTPS origin, BACKEND_URL to the trusted backend origin and GATEWAY_SECRET to the shared secret.
