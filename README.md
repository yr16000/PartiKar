# PartiKar

Car rental between individuals. School project, Polytech Paris-Saclay, autumn 2025.

Team: Ahmed El Khouly, Yanis Rabia.

Owners publish their car with availability dates and a price. Renters search
by place and date, send a booking request, and leave a review after the rental.

## Screenshots

From search to booking request:

![Search, car page and booking request](docs/demo.gif)

| Search results | Car page | My bookings |
|---|---|---|
| ![Search results](docs/search.png) | ![Car page](docs/car.png) | ![My bookings](docs/reservations.png) |

Recorded on a local instance with demo data. Car photos: Wikimedia Commons
(public domain / CC0).

## Features

- Account creation and login (JWT), confirmation emails
- Publish, edit and remove a car listing
- Search by location and dates, listing details page
- Booking requests: send, accept or refuse, list of my bookings
- Reviews and user profile

## Stack

| Part | Technologies |
|---|---|
| Front end | React 19, React Router, Tailwind CSS, Vite |
| Back end | Java 17, Spring Boot (Web, Security, Data JPA, Mail) |
| Database | PostgreSQL 15 |
| Dev setup | Docker Compose, MailDev for test emails |

## Run

```bash
docker compose up --build
```

| Service | URL |
|---|---|
| Website | http://localhost:5173 |
| API | http://localhost:8080 |
| Test mailbox (MailDev) | http://localhost:1080 |

The passwords in `docker-compose.yml` and `application.properties` are local
development values only.

## Structure

```
frontend/   React app (pages/, components/)
backend/    Spring Boot API (auth, annonces, disponibilite, location, avis...)
docker-compose.yml
```
