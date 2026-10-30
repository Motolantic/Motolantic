<!--
  Motolantic | Public project introduction
  Keep claims aligned with the repository's documented and verifiable status.
-->

<div align="center">

# MOTOLANTIC

### Global Parts. Local Confidence.

**Automotive expertise, connected to a wider world.**

An Indonesia-born automotive spare-parts sourcing initiative built around one simple idea: finding the right part should feel less uncertain.

[Website](https://www.motolantic.site) · [Repository](https://github.com/Motolantic/Motolantic)

<br/>

![Project](https://img.shields.io/badge/project-automotive%20technology-263746?style=flat-square)
![Origin](https://img.shields.io/badge/origin-Indonesia-9B2D30?style=flat-square)
![Repository](https://img.shields.io/badge/repository-documentation%20%26%20project%20records-596579?style=flat-square)

</div>

---

## About Motolantic

**Motolantic** is an Indonesian startup initiative developing a service for discovering and sourcing automotive spare parts for independent workshops and vehicle owners.

A request can begin with a part number, a component photo, or vehicle details. The intended service helps clarify the requirement, investigate potential suppliers, and present sourcing costs and estimated arrival times before a customer decides whether to proceed.

The project brings practical workshop experience together with a global sourcing perspective.

| | |
|---|---|
| **Founder** | Tydi Humaini (Ted / Tedy) |
| **Founder background** | Automotive mechanic |
| **Planned company identity** | PT Motolantic Teknologi Nusantara |
| **Country of origin** | Indonesia |
| **Project website** | [motolantic.site](https://www.motolantic.site) |

> **A note on legal status:** PT Motolantic Teknologi Nusantara is a planned company identity. The materials in this repository do not establish that the legal entity has been incorporated, that the company name has been approved, or that the trademark has been registered.

## The idea

Finding a spare part is not always as simple as searching for a product name. A correct-looking listing may still be the wrong variant, an unclear source may create procurement risk, and an attractive price may not reflect the full landed cost.

Motolantic is being designed to make that process more understandable:

1. **Identify** — start with a part number, photo, or vehicle information.
2. **Verify** — clarify the component and its compatibility requirements.
3. **Source** — investigate potential suppliers and available options.
4. **Estimate** — explain expected costs and estimated arrival time.
5. **Confirm** — let the customer review the offer before an order proceeds.
6. **Follow through** — track procurement, delivery, receipt, and after-order communication.

The initial operating model is human-assisted. Motolantic's role in each transaction—as an intermediary or a direct seller—must be defined according to the applicable transaction model.

## Initial areas of focus

**Parts and systems**
- Suspension and chassis components, including shock absorbers.
- Fuel pumps, spark plugs, and ignition coils.
- Electrical components, including alternators.

**Initial vehicle direction**
- Toyota Avanza
- Toyota Innova Reborn and Innova Zenix
- Modern Toyota Supra
- Mitsubishi Pajero Sport
- Mitsubishi Xpander
- BYD Atto 1

This is a development focus, not a representation of current inventory or a guarantee of fitment for every model year, trim, or vehicle variant. Compatibility must be checked for each request.

## Explore the project

This repository is the public documentation and project-record hub for Motolantic. The documents below explain the business concept, product direction, technical decisions, and development history.

| Document | What it covers |
|---|---|
| [Company Profile](docs/COMPANY_PROFILE.md) | Identity, vision, customers, business model, brand, and founder |
| [Product & Operations](docs/PRODUCT_AND_OPERATIONS.md) | Part requests, compatibility, sourcing offers, orders, and follow-up |
| [Web Platform](docs/WEB_PLATFORM.md) | Role-based workspaces, shared services, and architecture decisions |
| [AI Operations & MotoSol](docs/AI_OPERATIONS.md) | AI workforce, Slack coordination, authorization, and systems of record |
| [Creative Media Studio](docs/CREATIVE_MEDIA_STUDIO.md) | Media-production direction and the studio repository structure |
| [Status & Roadmap](docs/STATUS_AND_ROADMAP.md) | Available evidence, open items, and implementation stages |
| [Archive Index](archives/README.md) | Dated project checkpoints and historical records |
| [Archive Guide](docs/ARCHIVE_GUIDE.md) | Documentation updates, recovery, and source references |
| [Changelog](CHANGELOG.md) | Repository documentation changes |

## Technology direction

The current documented direction separates language-model assistance from business-critical execution:

- **Web Platform:** TypeScript and Node.js.
- **AI Operations:** Python.
- **Planned business data layer:** PostgreSQL.
- **Execution principle:** AI can assist and recommend; deterministic application logic performs calculations; backend authorization enforces permissions.

These are documented architectural directions, not a claim that every component has been deployed or is operating in production.

### Architecture research checkpoint

The project has retained the following technology-evaluation checkpoint:

| Area | Strong-status candidates | Checkpoint status |
|---|---:|---|
| Web Platform | 27 | Research locked |
| AI Operations | 15 | Research locked |
| Cybersecurity | 5 | Not marked locked in the earlier checkpoint |
| Automotive Data | 1 | Further source research deferred |
| **Total** | **48** | **Evaluation candidates** |

The full record is available in the [12 October 2026 architecture checkpoint](archives/checkpoints/Motolantic_Locked_Architecture_Checkpoint_2026-10-12.md).

“Strong-status candidates” describes the outcome of the evaluation process; it does not mean that all listed technologies have been selected, installed, or deployed. The checkpoint does not include the separate creative-media studio repositories.

## Repository scope & project transparency

This repository currently serves as a place for **project documentation, recorded decisions, and recovery archives**. It should not be mistaken for the complete source code of every Motolantic system.

The website and an order-flow simulation have been worked on outside this repository; their source code is not available here for verification. Documentation therefore distinguishes between:

- decisions and proposed designs;
- progress reported by the founder;
- capabilities supported by available source code or system evidence.

A documentation update is not, by itself, evidence of a product launch or production deployment.

## Contributing & responsible handling

Before changing project documentation, please read [CONTRIBUTING.md](CONTRIBUTING.md). Preserve historical checkpoints and record new decisions in dated documents so that the project's reasoning remains traceable.

This is a public repository. Only material suitable for public release should be committed here. Never commit credentials, Slack webhooks, customer information, real transaction records, or database dumps.

**Licensing:** No general reuse license has been established for Motolantic's own materials in this repository. Third-party components remain subject to their respective licenses.

---

<div align="center">

**Motolantic**  
*Global Parts. Local Confidence.*

Built from Indonesia, with a global outlook.

</div>
