# Real-time Video Streaming Platform

A production-like streaming service built with Go.

## Architecture
Broadcaster → RTMP → livego → FFmpeg → HLS → Browser

## Tech Stack
- **Go** — REST API, stream management
- **RTMP** — video ingestion protocol
- **HLS** — video delivery to browser
- **FFmpeg** — video transcoding
- **PostgreSQL** — stream metadata
- **Redis** — stream state
- **Docker** — containerization

## Run locally
docker compose up --build

## API
POST /streams      — create stream, get RTMP url
GET  /streams      — list live streams
GET  /streams/{id} — get stream info
