<div align="center">

# LocalLens

**Own your photos. Own your storage. Own your cloud.**

A privacy-focused, self-hosted photo and video library with
local AI-powered organization.

</div>

> **Development Status:** LocalLens is under active development.
> Features and installation requirements may change between releases.

## Why LocalLens?

LocalLens provides the convenience of a cloud photo library
while keeping your original media on hardware that you own.

- Full-quality photo and video storage.
- Private, multi-user libraries.
- Desktop and mobile browser access.
- Local AI-powered facial recognition and image tagging.
- No required cloud-storage subscription.
- Administrative control over users, storage, and resources.

## Features

| Area | Capabilities |
|---|---|
| Photos & Videos | Upload, previews, thumbnails, playback, favorites, and original downloads |
| Organization | Albums, search, duplicate detection, recycle bin, and recovery |
| Apple Media | HEIC/HEIF support and supported Live Photo playback and downloads |
| Accounts | Private libraries, authentication, account settings, and storage quotas |
| Sharing | Permission-controlled shared albums |
| Smart Library | Facial recognition, automatic naming, manual identity review, and image tagging |
| Media Export | Individual and bulk original-quality downloads |
| Location Search | Private location tags using offline geographical data |
| Administration | User management, disk utilization, interactive ER diagrams |

## AI & Facial Recognition

LocalLens performs facial recognition and image analysis
locally without requiring external AI processing services.

### AI Models

| Model | Purpose | Framework |
|---|---|---|
| YuNet | Face detection | OpenCV / ONNX |
| SFace | Facial feature recognition | OpenCV / ONNX |
| OpenCLIP ViT-B-32 | Other image tagging | PyTorch / OpenCLIP |

### Model Files and Weights

- YuNet: `face_detection_yunet_2023mar.onnx`
- SFace: `face_recognition_sface_2021dec.onnx`
- OpenCLIP architecture: `ViT-B-32`
- OpenCLIP weights: `laion2b_s34b_b79k`

Models are downloaded when required and cached locally.

### Facial Recognition Pipeline

```mermaid
flowchart TD
    A[Media Ingestion — Photo Upload]
    B[AI Scheduler — Background Processing Begins]
    C[YuNet — For Facial Detection]
    D[SFace — Facial Feature Recognition]
    E[Calculate Identity Matching]
    F{Known Match?}
    G[Automatic Identity Assignment]
    H[User-Assisted Identity Review]
    I[(MySQL — Biometric Metadata)]
    J[Smart Library — Searchable Identities]

    A --> B --> C --> D --> E --> F
    F -->|Strong Match| G
    F -->|Uncertain Match| H
    G --> I
    H --> I
    I --> J
```

### Identity Matching
LocalLens expands its recognition database through manually
confirmed facial embeddings rather than retraining the
underlying neural networks.

- Automatically names confidently matched faces.
- Reconsiders previously unidentified faces.
- Preserves manual identity corrections.
- Keeps recognition data isolated between user accounts.
- Processes images locally using CPU-based inference.

Facial recognition may produce incorrect matches.
Individual pet recognition across photographs remains
unverified.

### Background Processing

AI indexing runs in a dedicated Docker container configured
to use one CPU core and 4 GiB of memory by default.

The scheduler yields to uploads and foreground activity,
preserves completed indexing progress, and resumes
unfinished work automatically.

A dedicated GPU is not required.

## Administration

### Storage Dashboard

Administrators can explore host disk utilization, media
storage, MySQL storage, Docker images, volumes, and build cache
through interactive storage reports.

### Database Architecture

LocalLens features a dynamically generated Entity
Relationship (ER) diagram built using MySQL's
`INFORMATION_SCHEMA`, React, and SVG.

The diagram retrieves live database metadata to automatically
generate table layouts, identify key constraints, and map
relationships without relying on hardcoded schema definitions.

- Hierarchical table organization based on database dependencies.
- Automatic primary, composite, and foreign key identification.
- Solid lines representing enforced foreign key constraints.
- Dashed lines representing inferred logical relationships.
- Color-coded relationship labels.
- Interactive table selection and highlighting relationships.

The diagram is read-only and automatically adapts to changes
in the underlying database structure.

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | React, Vite, JavaScript / JSX |
| Backend | Python, FastAPI, Uvicorn, Pydantic |
| Database | MySQL 8.4 |
| Authentication | JWT-based sessions and password hashing |
| Image Processing | Pillow, Pillow-HEIF |
| Video Processing | FFmpeg, FFprobe |
| Artificial Intelligence | PyTorch, OpenCLIP, OpenCV, NumPy |
| Containers | Docker Engine, Docker Compose |
| Reverse Proxy | Caddy |
| Operating System | Ubuntu Linux |

## System Architecture

```mermaid
flowchart TD
    U[Desktop or Mobile Browser] --> C[Caddy Reverse Proxy]
    C --> F[React Frontend]
    F --> B[FastAPI Backend]
    B --> D[(MySQL Database)]
    B --> S[(Local Media Storage)]
    AI[AI Background Scheduler] --> D
    AI --> S
    HS[Host Storage Scanner] --> D
```

Original photos and videos are stored on the host filesystem.
MySQL stores metadata, accounts, albums, facial embeddings,
tags, relationships, and processing status.

## Installation

### 1. Requirements

- Ubuntu Server or Ubuntu Desktop, preferably 24.04 LTS.
- Docker Engine and Docker Compose.
- Git.
- Sufficient storage for your media library.

Install Docker using the official Ubuntu installation guide:

https://docs.docker.com/engine/install/ubuntu/

Install Git if it is not already available.

```bash
sudo apt update
sudo apt install -y git
```

### 2. Download LocalLens

```bash
cd ~
git clone https://github.com/Jmc-sys/LocalLens.git local-lens
cd ~/local-lens
```

For the development version, if available:

```bash
git checkout develop
```

### 3. Configure LocalLens

If included with your release, copy the environment template.

```bash
cp .env.example .env
chmod 600 .env
nano .env
```

Configure database credentials, authentication secrets,
and media storage locations.

Never publish your `.env` file or credentials.

Apply any database initialization or migration steps
required by your selected release before starting
the application and AI scheduler.

### 4. Start LocalLens

```bash
docker compose up -d --build && \
bash ai/start-auto.sh
```

The application and AI processing services will start
using their configured Docker environments.

The initial AI startup may require internet access
to download pretrained models.

### 5. Access LocalLens

Find the Ubuntu server's IP address.

```bash
hostname -I
```

Open the server's IP address and configured application
port in a web browser.

For example:

http://192.168.1.100

Complete the administrator account initialization
required by your installed release.

### 6. Enable Smart Library

Log in to LocalLens and navigate to:

**Settings > Smart Library**

Enable automatic indexing and facial recognition as desired.

> A fully automated clean installation is still under
> development. Additional configuration, database migrations,
> or administrator initialization may be required.

## Operation

### Start

```bash
cd ~/local-lens
docker compose up -d && \
bash ai/start-auto.sh
```

### Stop

```bash
cd ~/local-lens
docker compose \
  -f docker-compose.yml \
  -f ai/compose.ai.yml \
  -f ai/compose.auto.yml \
  stop
```

### Update

Back up the database and media before updating.
Review release notes for required database migrations.

```bash
cd ~/local-lens
git pull --ff-only
```

After applying any required migrations, rebuild the application
and always restart the AI scheduler.

```bash
docker compose up -d --build && \
bash ai/start-auto.sh
```

Do not remove persistent Docker volumes during updates.

## Backups

Create a MySQL database backup before upgrades or migrations.

```bash
cd ~/local-lens
mkdir -p backups

BACKUP="backups/locallens-$(date +%Y%m%d-%H%M%S).sql"

docker compose exec -T db sh -lc \
  'exec mysqldump --single-transaction --no-tablespaces -u"$MYSQL_USER" -p"$MYSQL_PASSWORD" "$MYSQL_DATABASE"' \
  > "$BACKUP"

test -s "$BACKUP" && echo "MySQL backup created: $BACKUP"
```

Database backups do not contain original photos or videos.
Back up your media, configuration, and environment files
separately.

## Privacy & Security

LocalLens is designed for private, self-hosted deployment.

- Local media storage and AI processing.
- Account-isolated photo libraries and recognition data.
- Authenticated access to private and shared media.
- No required external facial recognition API.
- Offline geographic tagging.

For remote access, use a secured VPN. Do not expose MySQL directly to
the internet.

## Development Roadmap

### Implemented or Developed

- [x] Multi-user authentication and private libraries
- [x] Photo and video management
- [x] Albums and shared libraries
- [x] Favorites, recycle bin, and restoration
- [x] HEIC/HEIF support
- [x] Supported Live Photo handling
- [x] Local facial recognition
- [x] Automatic image tagging
- [x] Background AI indexing
- [x] Bulk original-quality downloads
- [x] Private geographic tagging
- [x] Interactive database ER diagrams
- [x] Administrative storage reporting

### Planned

- [ ] Full RAW camera format support
- [ ] Simplified HTTPS and remote access
- [ ] Dedicated iOS and Android applications
- [ ] Automatic mobile backups
- [ ] Automated clean installation
- [ ] Automated database migrations
- [ ] Production release

## Contributing

LocalLens is under active development. Feedback, feature
suggestions, and bug reports are welcome through the
repository's issue tracker.

---

<div align="center">

**LocalLens — Now you can have The Cloud at home.**

</div>
