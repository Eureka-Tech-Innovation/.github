# Eureka Tech Innovation

Game development and applied engineering experiments, built and shipped in the open.

## 📦 Repositories

| Repository | What it is | Stack |
|---|---|---|
| **[Tactical-RPG-Godot-Experimental](https://github.com/Eureka-Tech-Innovation/Tactical-RPG-Godot-Experimental)** | Turn-based tactical RPG — 5 factions, a 30×20 river-split battlefield, grid movement on `AStarGrid2D`, a combat-advantage triangle, captured-territory economy, fog of war, morale, and an enemy AI that scores its options instead of chasing the nearest target. Currently `v0.1.0`. | Godot 4.7 · GDScript |
| **[your_persona_controller](https://github.com/Eureka-Tech-Innovation/your_persona_controller)** | Backend for **Your Persona's**, an AI-driven psychological assessment platform (MBTI-style + GRIT). Clean Architecture + DDD, orchestrating essay analysis via the Gemini API, async PDF generation, and a privacy-first data lifecycle. | Go · Echo · PostgreSQL · Redis · Asynq |
| **[your_persona_ui](https://github.com/Eureka-Tech-Innovation/your_persona_ui)** | Front end for **Your Persona's** — a mobile-first, dual-locale (EN/ID) assessment experience built for Gen Z/Alpha shareability, with a 9:16 share-card pipeline. | Next.js · TypeScript · Tailwind |

> New repositories are added here as soon as they're published.

## 🧭 How we build

Every project here follows the same four rules:

- **ROBUST** — fail gracefully, static typing throughout, zero runtime script errors in headless runs.
- **DRY** — generate rather than duplicate; one source of truth per rule.
- **KISS** — use the engine's built-in features before writing your own.
- **YAGNI** — no abstraction before the current milestone actually needs it.

Work ships milestone by milestone, and a milestone is only closed when an integration
suite proves it.
