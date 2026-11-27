# Matcha

Matcha is a dating app for shared interests and meaningful connections. Build a profile, discover people nearby, and chat when interest is mutual.

## Design

[![Matcha design](https://img.shields.io/badge/Matcha_design-open-883578?style=for-the-badge)](design/Matcha%20Preview.pdf)

The PDF includes the design system and 64 desktop and mobile screens in light and dark themes. [Open the editable FigCraft file](design/Matcha.figcraft).

## Run locally

You need Docker Compose. Copy the example settings, replace the placeholder DB password in both database settings, then start the app:

```sh
cp .env.example .env
# Set DB_PASSWORD and the matching password in DATABASE_URL in .env
make dev
make dev-seed  # Optional: add demo profiles
```

`make dev` starts only PostgreSQL, RustFS, and Mailpit. Run the app processes
in separate terminals with `make backend-dev` and `make frontend-dev`. The
frontend target installs its locked dependencies with pnpm before starting Vite.

Set `VITE_MAPBOX_ACCESS_TOKEN` in the root `.env` to your Mapbox public browser token (`pk.…`) to enable the map and dynamic city search. The backend accepts `MAPBOX_ACCESS_TOKEN` as an override; otherwise it uses the same public token. Vite reads it from that file; Docker Compose passes it into the frontend build. Restart Vite or rebuild the frontend image after changing it.

Open the app at [http://localhost:8080](http://localhost:8080). The development inbox is at [http://localhost:8025](http://localhost:8025).

## Architecture

```mermaid
flowchart LR
    Person[Browser] --> Web[React app served by Nginx]
    Web -->|API and Socket.IO| API[Flask backend]
    subgraph Frontend
        Web --> Features[Feature-based React modules]
    end
    subgraph Backend
        API --> Routes[Flask blueprints]
        Routes --> Services[Shared application services]
    end
    Services --> DB[(PostgreSQL)]
    Services --> Objects[(S3-compatible photo storage)]
    Services --> Mail[SMTP email]
    Local[Development services] -. provides .-> Objects
    Local -. provides .-> Mail
```

In development, RustFS provides photo storage and Mailpit provides the email inbox. `make dev-down` stops the services while preserving their data.

For Render with Neon, Cloudflare R2, and Brevo, see the [deployment guide](deploy/README.md).
