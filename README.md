<div align="center">

<img src="pwa/public/icon-512.png" width="120" alt="VaultTabs logo" />

# VaultTabs

### Your tabs. Every browser. Encrypted.

Synchronize, search, restore, and send browser tabs across devices
with end-to-end encryption and self-hosted infrastructure.

[![CI](https://github.com/Ujjwaljain16/VaultTabs/actions/workflows/ci.yml/badge.svg)](https://github.com/Ujjwaljain16/VaultTabs/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Ujjwaljain16/VaultTabs)](https://github.com/Ujjwaljain16/VaultTabs/releases)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![Security Model](https://img.shields.io/badge/Security-Model-00aa66)](docs/security-model.md)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[Download](https://github.com/Ujjwaljain16/VaultTabs/releases/latest) ·
[Features](#features) ·
[Quickstart](#quickstart) ·
[Architecture](#architecture) ·
[Security](#security-and-privacy) ·
[Self-Hosting](docs/self-hosting.md)

</div>

---

## Overview

Start researching on Chrome at work, continue on Firefox at home,
and find that missing tab from your phone.

VaultTabs brings your open browser tabs into a single encrypted
workspace. Browse tabs across devices, restore previous sessions,
search your browsing snapshots, and send tabs directly between browsers.

Your tab content is encrypted on your device before synchronization.
The backend stores encrypted snapshots and coordinates delivery
between devices.

VaultTabs consists of three applications:

- **Browser extension** — Captures, encrypts, and synchronizes tabs.
- **Web dashboard** — A Progressive Web App for searching, restoring,
  and managing encrypted sessions.
- **Backend** — A self-hostable API for authentication, encrypted
  storage, and real-time device communication.

## Features

### Cross-browser synchronization

- Synchronize open tabs across multiple browsers and devices.
- View each connected device's current tabs.
- Preserve browser window organization.
- Search across synchronized devices.
- Exclude selected domains from synchronization.
- Automatically exclude incognito browsing sessions.

### Send tabs between devices

Send a single tab, an entire window, or a complete snapshot to
another connected browser.

Online devices receive requests through Server-Sent Events.
Offline devices retrieve pending requests when they reconnect.

| Capability | Behavior |
|---|---|
| Online delivery | Real-time SSE notification |
| Offline delivery | Encrypted request queue |
| Pending request retention | Up to 24 hours |
| Maximum pending requests | 50 per device |
| Delivery order | Oldest pending request first |

An extension cannot launch a closed browser. Queued tabs are
processed when the destination browser starts again.

### Snapshot history

Travel back through previous browser sessions.

- Browse historical snapshots.
- Compare snapshots to identify added and removed tabs.
- Restore previously open tabs.
- Configure snapshot retention.
- Save named sessions independently of automatic pruning.

Saved session names are encrypted alongside the browsing content.

### Privacy controls

- Client-side encryption using the Web Crypto API.
- Configurable automatic dashboard locking.
- Optional non-persistent device sessions.
- Per-domain synchronization exclusions.
- Password changes and recovery code regeneration.
- Account-wide sign-out.

### Export and portability

Export saved browsing data in common formats:

- JSON
- Browser-compatible bookmarks HTML

## Browser support

| Browser | Integration |
|---|---|
| Google Chrome | Manifest V3 extension |
| Microsoft Edge | Chromium-compatible extension |
| Brave | Chromium-compatible extension |
| Firefox | Firefox extension build |
| Mobile browsers | Progressive Web App dashboard |

The dashboard provides access to synchronized content.
Automatic tab capture requires the browser extension.

[Extension releases](https://github.com/Ujjwaljain16/VaultTabs/releases) ·
[Installation guide](docs/self-hosting.md)

## Quickstart

### Requirements

- Docker with Docker Compose v2
- Node.js 22
- npm 11

Node.js and npm are required when building the browser extension
from source.

### 1. Clone the repository

```bash
git clone https://github.com/Ujjwaljain16/VaultTabs.git
cd VaultTabs
```

### 2. Configure the environment

```bash
cp .env.example .env
```

Generate a secure random value:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

Run the command twice and use separate generated values for the
following variables in `.env`:

```dotenv
POSTGRES_PASSWORD=replace-with-generated-password
JWT_SECRET=replace-with-generated-secret
```

Keep the environment file private.

### 3. Start the infrastructure

```bash
docker compose up -d --build
```

Database migrations run automatically during startup.

| Service | Address |
|---|---|
| Web dashboard | http://localhost:3001 |
| Backend API | http://localhost:3000/api/v1 |
| Health endpoint | http://localhost:3000/health |

Verify the backend:

```bash
curl http://localhost:3000/health
```

### 4. Build the browser extension

Install workspace dependencies and build the shared package:

```bash
npx -y npm@11 install
npm run build:shared
```

Build the Chromium extension against your local deployment:

```bash
VITE_API_URL=http://localhost:3000/api/v1 \
VITE_DASHBOARD_URL=http://localhost:3001 \
npm run build --workspace=extension
```

For Firefox:

```bash
VITE_API_URL=http://localhost:3000/api/v1 \
VITE_DASHBOARD_URL=http://localhost:3001 \
npm run build:firefox --workspace=extension
```

These examples use a POSIX-compatible shell.

### 5. Install the extension

<details>
<summary><strong>Chrome, Edge, and Brave</strong></summary>

1. Open your browser's extension management page.
2. Enable Developer mode.
3. Select **Load unpacked**.
4. Choose `extension/.output/chrome-mv3/`.

| Browser | Extension management |
|---|---|
| Chrome | `chrome://extensions` |
| Edge | `edge://extensions` |
| Brave | `brave://extensions` |

</details>

<details>
<summary><strong>Firefox</strong></summary>

1. Open `about:debugging#/runtime/this-firefox`.
2. Select **Load Temporary Add-on**.
3. Choose the `manifest.json` file inside the Firefox build directory
   under `extension/.output/`.

Temporary add-ons are removed when Firefox restarts. Permanent
installation requires the appropriate Firefox signing process.

</details>

### 6. Create your account

Open the extension or visit [localhost:3001](http://localhost:3001).

Create an account, securely store your recovery code, and sign in
from another browser to begin synchronization.

> [!IMPORTANT]
> Store your recovery code somewhere safe. If you lose both your
> password and recovery code, the server cannot recover your
> encrypted browsing data for you.

For deployments beyond localhost, configure HTTPS, public application
URLs, and the permitted browser origins.

[Complete self-hosting guide](docs/self-hosting.md)

## Architecture

VaultTabs uses a TypeScript monorepo with a shared cryptographic
implementation and a versioned API contract.

```mermaid
flowchart TB
    subgraph Clients
        A[Chromium Extension]
        B[Firefox Extension]
        C[Next.js Dashboard]
    end

    subgraph ClientSide[Client-Side Processing]
        D[Shared Crypto Library]
        E[Web Crypto API]
    end

    subgraph Backend
        F[Fastify API]
        G[Authentication]
        H[Snapshot Service]
        I[Device Management]
        J[SSE Delivery]
        K[Retention and Cleanup]
    end

    subgraph Storage
        L[(PostgreSQL)]
    end

    A --> D
    B --> D
    C --> D
    D --> E

    A -->|Encrypted payloads| F
    B -->|Encrypted payloads| F
    C -->|Encrypted payloads| F

    F --> G
    F --> H
    F --> I
    F --> J
    F --> K

    G --> L
    H --> L
    I --> L
    J --> L
    K --> L

    J -.->|Real-time delivery| A
    J -.->|Real-time delivery| B
```

Encryption and decryption take place on the client. The backend
coordinates authentication, storage, device management, and delivery.

| Component | Responsibility |
|---|---|
| `extension/` | Browser integration, tab capture, encryption, and restore |
| `pwa/` | Dashboard, search, snapshot history, and session management |
| `backend/` | Authentication, encrypted storage, API, and SSE |
| `shared/` | Cryptography, domain types, URL validation, and API contracts |
| PostgreSQL | Persistent encrypted content and account metadata |

[Architecture documentation](docs/architecture.md)

## How synchronization works

### Capturing a snapshot

The browser extension listens for tab changes and debounces updates
before creating a snapshot.

```mermaid
sequenceDiagram
    participant B as Browser
    participant E as Extension
    participant C as Web Crypto
    participant A as API
    participant D as PostgreSQL

    B->>E: Tabs changed
    E->>E: Debounce and apply exclusions
    E->>C: Encrypt snapshot
    C-->>E: Ciphertext and IV
    E->>A: Upload encrypted snapshot
    A->>D: Persist encrypted content
    D-->>A: Snapshot stored
    A-->>E: Acknowledge
```

The extension captures supported HTTP and HTTPS tabs from normal
browser windows.

Incognito tabs and domains on the user's exclusion list are omitted
before synchronization.

### Retrieving tabs

```mermaid
sequenceDiagram
    participant U as User
    participant P as Dashboard
    participant A as API
    participant C as Web Crypto

    U->>P: Open dashboard
    P->>A: Request encrypted snapshots
    A-->>P: Encrypted content and metadata
    P->>C: Decrypt locally
    C-->>P: Tab information
    P-->>U: Search and browse tabs
```

The dashboard searches decrypted content locally, allowing the
server to store snapshots without a plaintext search index.

### Sending tabs to another device

```mermaid
flowchart TD
    A[Select Tab or Window] --> B[Choose Destination]
    B --> C[Encrypt Delivery Payload]
    C --> D[Create Restore Request]

    D --> E{Destination Online?}

    E -->|Yes| F[SSE Notification]
    E -->|No| G[Pending Request Queue]

    G --> H{Reconnect Before Expiry?}
    H -->|Yes| I[Retrieve Pending Requests]
    H -->|No| J[Expire Request]

    F --> K[Decrypt on Target Device]
    I --> K
    K --> L[Open Tabs]
```

Delivery payloads are cryptographically bound to the target device.

Pending requests survive temporary disconnections and can be
retrieved when the destination browser reconnects.

## Encryption design

VaultTabs uses a randomly generated master key to encrypt browsing
content.

The account password unlocks the master key through a separate
key-derivation and wrapping process.

### Key hierarchy

```mermaid
flowchart TD
    A[Account Password] --> B[Unicode Normalization]
    B --> C[PBKDF2-HMAC-SHA256]
    C --> D[Root Key]

    D --> E[HKDF]
    E --> F[Authentication Key]
    E --> G[Wrapping Key]

    H[Recovery Code] --> I[Recovery Key]

    G --> J[Unlock Master Key]
    I --> J

    J --> K[AES-256-GCM]

    K --> L[Tab Snapshots]
    K --> M[Saved Session Names]
    K --> N[Device Delivery Payloads]

    F --> O[Server Authentication]
```

Authentication and content encryption use independently derived
key material.

The server receives the authentication material required for login
and encrypted copies of the master key. The plaintext master key
remains on the client.

### Cryptographic components

| Component | Implementation |
|---|---|
| Cryptographic API | Web Crypto API |
| Content encryption | AES-256-GCM |
| Password derivation | PBKDF2-HMAC-SHA256 |
| Minimum PBKDF2 iterations | 600,000 |
| Key separation | HKDF |
| Root key size | 256 bits |
| Recovery code entropy | 100 bits |
| Password normalization | Unicode NFKC |
| Context binding | Additional authenticated data |

### Snapshot integrity

Encrypted snapshots are bound to contextual information through
AES-GCM additional authenticated data (AAD).

```text
snapshot/v2 | user | device | captured_at
```

The client uses the corresponding context when decrypting a snapshot.
Changing authenticated context or modifying the ciphertext causes
authentication to fail.

### Password recovery

The master key is independently wrapped using recovery-code-derived
key material.

This allows an account owner with the recovery code to regain access
to encrypted content after forgetting their password.

The recovery code should be treated as a sensitive account secret.

[Complete cryptographic design and threat model](docs/security-model.md)

## Security and privacy

### What is encrypted?

| Information | Protection |
|---|---|
| Tab URLs | End-to-end encrypted |
| Tab titles | End-to-end encrypted |
| Favicons | End-to-end encrypted |
| Browser window layout | End-to-end encrypted |
| Saved session names | End-to-end encrypted |
| URLs sent to another device | End-to-end encrypted |
| Account password | Remains on the client |
| Plaintext master key | Remains on the client |
| Recovery code | Remains on the client |

### What can the server observe?

The server requires some metadata to authenticate accounts,
coordinate synchronization, and deliver requests.

| Metadata | Server visibility |
|---|---|
| Account email | Visible |
| Device names | Visible |
| Snapshot timestamps | Visible |
| Encrypted snapshot sizes | Visible |
| IP addresses | Visible to the server operator |
| Source and destination devices | Visible |
| Synchronization activity | Visible |

VaultTabs provides content confidentiality while retaining the
metadata required for synchronization.

### Client trust model

The browser extension and web dashboard have different trust
properties.

| Client | Trust consideration |
|---|---|
| Browser extension | Executes installed application code, subject to extension updates |
| Web dashboard | Executes JavaScript delivered by the hosting server |
| Self-hosted deployment | Gives the operator control over application delivery and infrastructure |

A malicious or compromised dashboard host could serve modified
JavaScript that accesses sensitive information after the user
unlocks their account.

The browser extension provides a stronger boundary against an
actively malicious web host, provided its installed code and update
source remain trustworthy.

### Additional limitations

- A compromised endpoint can expose decrypted browsing content.
- Encrypted account material may be subject to offline password
  guessing following a database breach.
- Strong, unique account passwords remain important.
- Registration can reveal whether an email address is already registered.
- End-to-end encryption does not conceal synchronization metadata.

[Security model](docs/security-model.md) ·
[Responsible disclosure](SECURITY.md)

## Engineering decisions

### Shared cryptography across clients

The extension and dashboard use the same shared cryptographic package.

This keeps key derivation, encryption formats, URL validation, and
API models consistent across browser environments.

### Server-Sent Events for device delivery

The backend uses Server-Sent Events to notify connected extensions
of incoming restore requests.

| Mechanism | Responsibility |
|---|---|
| HTTP API | Upload snapshots and create restore requests |
| SSE | Notify connected destination devices |
| Pending request queue | Recover delivery after disconnection |
| Cleanup job | Expire old pending requests and prune snapshots |

The server revalidates authorization before delivering restore events
over existing connections, allowing session revocation to affect
long-lived streams.

### Encrypted snapshots

Snapshots preserve a point-in-time representation of browser state.

This enables historical browsing, snapshot comparisons, and session
restoration while keeping tab content encrypted on the server.

### Retention management

Automatic snapshots follow the user's configured retention policy.

Explicitly saved sessions are preserved independently of automatic
snapshot pruning, and pending delivery requests expire after their
delivery window.

## API overview

The backend exposes a versioned HTTP API shared across the extension
and dashboard.

```text
http://localhost:3000/api/v1
```

Selected API endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/snapshots` | Store an encrypted snapshot |
| GET | `/snapshots/latest` | Retrieve the latest encrypted snapshots |
| GET | `/restore/stream` | Subscribe to incoming restore requests |
| GET | `/restore/pending` | Retrieve pending delivery requests |

Operational health is available separately through `GET /health`.

The shared package contains the API contract and domain models used
by the application components.

[Complete API reference](docs/api.md)

## Technology stack

| Layer | Technologies |
|---|---|
| Language | TypeScript |
| Browser extension | WXT, WebExtensions, Manifest V3 |
| Dashboard | Next.js 16, Progressive Web App |
| Backend | Node.js, Fastify 5 |
| Database | PostgreSQL |
| Encryption | Web Crypto API, AES-256-GCM |
| Key derivation | PBKDF2, HKDF |
| Real-time delivery | Server-Sent Events |
| Containerization | Docker, Docker Compose |
| Workspace management | npm workspaces |
| Testing | Vitest, Playwright |
| Code quality | ESLint, Prettier, TypeScript |
| CI/CD | GitHub Actions |

## Self-hosting

VaultTabs supports running the complete server infrastructure on
hardware you control.

```mermaid
flowchart LR
    A[Browser Extension] -->|HTTPS| B[Reverse Proxy]
    C[Web Dashboard] -->|HTTPS| B

    B --> D[Fastify API]
    B --> E[Dashboard Container]

    D --> F[(PostgreSQL)]
```

For deployments beyond localhost:

- Configure a TLS-enabled reverse proxy.
- Set the public API and dashboard URLs.
- Configure permitted dashboard and extension origins.
- Generate independent database and JWT secrets.
- Build the extension against the intended deployment.
- Maintain database backups.
- Review the upgrade and migration procedures.

Browser Web Crypto functionality requires a secure context outside
localhost.

The self-hosting guide covers Docker Compose, Caddy, extension
packaging, database backups, upgrades, and scaling considerations.

[Self-hosting documentation](docs/self-hosting.md)

## Development

### Install dependencies

```bash
git clone https://github.com/Ujjwaljain16/VaultTabs.git
cd VaultTabs

npx -y npm@11 install
npm run build:shared
```

Use npm 11 for this workspace. The project documents compatibility
issues with npm 10.9.

### Start development services

Run the following commands in separate terminals from the repository
root.

**Backend**

Requires PostgreSQL and a configured `backend/.env`.

```bash
npm run dev --workspace=backend
```

**Dashboard**

```bash
npm run dev --workspace=pwa
```

**Chromium extension**

```bash
npm run dev --workspace=extension
```

**Firefox extension**

```bash
npm run dev:firefox --workspace=extension
```

### Production builds

```bash
npm run build
```

Package browser extensions:

```bash
npm run zip --workspace=extension
npm run zip:firefox --workspace=extension
```

## Testing

VaultTabs includes automated application tests and end-to-end
browser tests covering synchronization across multiple clients.

### Quality checks

```bash
npm run lint
npm run format:check
npm run typecheck
npm test
```

> [!WARNING]
> Backend tests require a dedicated PostgreSQL database configured
> through `TEST_DATABASE_URL`. Tests may clear database contents.
> Never use a production database for testing.

### End-to-end tests

The Playwright suite runs against two real Chromium profiles with
the built extension, dashboard, backend, and PostgreSQL.

```bash
npm run test:e2e
```

Complete the environment and browser prerequisites described in
the [contributing guide](CONTRIBUTING.md) before running integration
and end-to-end tests.

| Test area | Behavior covered |
|---|---|
| Account lifecycle | Registration and authentication |
| Device identity | Independent browser profile identity |
| Tab synchronization | Snapshot capture and retrieval |
| Cross-device delivery | Sending and receiving tabs |
| Session management | Saving and restoring browser sessions |
| Dashboard | PWA workflows |
| Compatibility | Legacy account and data upgrades |
| Robustness | Failure and recovery behavior |

### Continuous integration

| Workflow | Purpose |
|---|---|
| [CI](.github/workflows/ci.yml) | Automated application checks and tests |
| [CodeQL](.github/workflows/codeql.yml) | Static security analysis |
| [Release](.github/workflows/release.yml) | Browser extension packaging and release artifacts |

The release workflow generates Chromium and Firefox packages with
SHA-256 checksums.

[Latest releases](https://github.com/Ujjwaljain16/VaultTabs/releases)

## Repository structure

```text
VaultTabs/
├── shared/              Shared TypeScript package
│                        Cryptography, API contract and domain models
│
├── backend/             Fastify API
│                        PostgreSQL migrations, SSE and cleanup jobs
│
├── extension/           WXT browser extension
│                        Tab capture, synchronization and delivery
│
├── pwa/                 Next.js progressive web application
│                        Dashboard, session history and search
│
├── e2e/                 Playwright integration tests
├── docker/              PostgreSQL initialization
├── docs/                Architecture and security documentation
├── .github/             CI, security and release workflows
├── CONTRIBUTING.md
├── SECURITY.md
└── LICENSE
```

## Documentation

| Resource | Description |
|---|---|
| [Architecture](docs/architecture.md) | Components, data flow, database schema, and sequence diagrams |
| [Security model](docs/security-model.md) | Cryptographic design, threat model, and privacy boundaries |
| [Self-hosting](docs/self-hosting.md) | Infrastructure setup, TLS, backups, and operations |
| [API reference](docs/api.md) | Versioned backend API |
| [Changelog](CHANGELOG.md) | Releases, improvements, and compatibility changes |
| [Contributing](CONTRIBUTING.md) | Development environment and contribution guidelines |
| [Security policy](SECURITY.md) | Responsible vulnerability disclosure |

## Contributing

Contributions are welcome in browser compatibility, accessibility,
synchronization reliability, documentation, and testing.

Please read the [contributing guide](CONTRIBUTING.md) and
[code of conduct](CODE_OF_CONDUCT.md).

Discuss proposed changes to the cryptographic design in an issue
before implementing them.

Security vulnerabilities should be reported privately through the
[security policy](SECURITY.md).

## License

Distributed under the [MIT License](LICENSE).

© 2026 Ujjwal Jain and VaultTabs contributors.

---

<div align="center">

Built by [Ujjwal Jain](https://github.com/Ujjwaljain16)

[Releases](https://github.com/Ujjwaljain16/VaultTabs/releases) ·
[Documentation](docs/) ·
[Security](docs/security-model.md)

</div>
