# Real-Time Chat (Laravel + Vue + Docker)

Proof of concept of a real-time chat: Laravel receives messages through a REST endpoint and broadcasts them over WebSockets (Soketi, Pusher protocol) to a Vue 3 front-end. The whole stack runs with Docker Compose.

![Laravel](https://img.shields.io/badge/Laravel_12-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue.js_3-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Soketi](https://img.shields.io/badge/Soketi-WebSockets-000000?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![NGINX](https://img.shields.io/badge/NGINX-009639?style=flat-square&logo=nginx&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL_8-4479A1?style=flat-square&logo=mysql&logoColor=white)

**Live demo:** [pancosta.noprumo.workers.dev/realtime-chat](https://pancosta.noprumo.workers.dev/realtime-chat/) (open it in two tabs to see messages arrive in real time)

## How it works

```
Vue 3 (Laravel Echo + pusher-js) ──POST /api/messages──► Laravel ──broadcast MessageSent──► Soketi
        ▲                                                                                      │
        └─────────────────────── WebSocket, channel "chat" ◄────────────────────────────────────┘
```

1. The front-end sends the message to `POST /api/messages`.
2. `MessageController` validates the input, stores the message and broadcasts `MessageSent` on the public `chat` channel to the other clients (`toOthers()`).
3. Soketi (an open-source, Pusher-compatible server) pushes the event to every connected client.

## Tech stack

| Area | Tools |
|---|---|
| Backend | Laravel 12, broadcasting (Pusher driver) |
| Frontend | Vue 3, Vite, Laravel Echo, pusher-js |
| Real time | Soketi |
| Infrastructure | Docker Compose, NGINX (reverse proxy) |
| Database | MySQL 8 |

## Services (Docker Compose)

| Service | Role |
|---|---|
| `nginx` | Reverse proxy, entry point on port 8080 |
| `backend` | Laravel API |
| `frontend` | Vue app |
| `db` | MySQL database |
| `soketi` | WebSocket server |

## Getting started

Requirements: Git, Docker and Docker Compose. PHP, Composer and Node.js are not needed on the host.

```bash
git clone https://github.com/Pancosta/laravel-vue-realtime-chat.git
cd laravel-vue-realtime-chat
cp backend/.env.example backend/.env
docker compose up --build -d
docker compose exec backend php artisan key:generate
docker compose exec backend php artisan migrate
```

Open `http://localhost:8080`. If port 8080 is busy, change the mapping in `docker-compose.yml`.

## Project goal

Study and demonstrate WebSocket communication, Laravel + Vue integration, container-based environments with Docker Compose and Soketi as an open-source alternative to Pusher.

## Status

Proof of concept, finished. No automated tests.

## Authors

Gustavo Dantas and Thomaz Rodrigues.
