# PhiHaven

Live voice rooms for socializing, debate and studying.

**Live site:** [phihaven.com](https://phihaven.com)

PhiHaven is a two-person project by Ayush Misra and [Marko](https://github.com/markoCakar). The source code is in a private repository, so this page describes the project and my part in it.

## What I built

I own the backend API, the database and authentication.

- **API:** Python and FastAPI, deployed on Render
- **Database:** PostgreSQL on Neon, with SQLAlchemy models and Alembic migrations
- **Authentication:** JWT-based, supporting both guest sessions and email accounts

## How it fits together

| Part | Technology | Hosting |
| --- | --- | --- |
| Frontend | React, Vite, Tailwind | Vercel |
| **Main API and authentication (my work)** | Python, FastAPI | Render |
| **Database (my work)** | PostgreSQL, SQLAlchemy, Alembic | Neon |
| Real-time service | C#, ASP.NET Core, SignalR | Render |
| Voice | LiveKit (WebRTC) | LiveKit |

## Features

- Browse or create rooms by category: social, debate and academic
- Join as a guest or with an account
- Friends, messages and saved rooms

## Code access

I'm happy to walk through my part of the code in an interview.
