# DFD — Digital Film Dossier

**DFD (Digital Film Dossier)** is a full-stack web application for discovering, collecting and reviewing films. It allows users to build a personal film archive, track their viewing history, rate films and record their thoughts in a journal.

Built with React, Node.js, Hapi.js, Prisma and PostgreSQL, DFD integrates with The Movie Database (TMDB) API for film discovery and metadata. The application is deployed with a separate frontend and backend.

## Live Project

- **Frontend:** [https://dfdmovies.netlify.app/](https://dfdmovies.netlify.app/)
- **Backend API:** [https://movie-journal-o7uq.onrender.com](https://movie-journal-o7uq.onrender.com)
- **Source code:** [GitHub repository](https://github.com/KeithWass/movie-journal)

The application is under active development.

---

## Features

### Film Discovery

- Search for films using the TMDB API.
- Browse trending films.
- View film posters, titles, release dates and available descriptions.
- Select films from search results to add to a personal dossier.
- Retrieve film metadata through the backend API.

### Personal Film Dossier

- Create a personal collection of films.
- Organise saved films into **Watched** and **Yet to Watch** sections.
- Record personal ratings and journal entries.
- Edit existing entries, including watched status, ratings and journal content.
- Open an existing film to view and update its saved information.
- Receive a random recommendation from the unwatched collection.
- Browse film posters in a responsive grid layout.

### Authentication and Data Ownership

- User registration and login.
- Password hashing using bcrypt.
- JWT-based authentication for protected API requests.
- User-specific film retrieval.
- Backend ownership checks for protected movie operations.

### User Interface

- Dark, cinematic visual design with restrained neon accents.
- Film poster grids for the personal dossier and trending films.
- Modal forms for adding and editing films.
- Responsive layouts for smaller screens.
- Separate styling for search results, saved films and modal interfaces.

---

## Architecture

```text
React Frontend (Vite)
        |
        | HTTP / JSON
        v
Hapi.js REST API
        |
        +---- JWT Authentication
        |
        +---- TMDB API
        |
        v
     Prisma ORM
        |
        v
 PostgreSQL / Supabase
```

The frontend and backend are maintained separately. React manages the user interface, while the Hapi.js API handles requests, authentication, authorisation and application logic. Prisma provides database access, and PostgreSQL stores user accounts and personal film entries.

TMDB supplies film metadata and poster information. Requests to TMDB are made through the backend, keeping the API key out of the frontend code.

### Example: Updating a Film

1. A user opens a saved film and edits its rating or journal entry.
2. React sends a `PATCH` request to `/movies/{id}` with the user's JWT.
3. The backend authenticates the request and checks ownership of the film entry.
4. Prisma updates the corresponding database record.
5. The frontend refreshes the collection to display the saved changes.

---

## API

### Public Routes

| Method | Endpoint         | Description                       |
| ------ | ---------------- | --------------------------------- |
| POST   | `/register`      | Register a new user               |
| POST   | `/login`         | Authenticate a user               |
| GET    | `/healthcheck`   | Check API health                  |
| GET    | `/tmdb/search`   | Search for films through TMDB     |
| GET    | `/tmdb/trending` | Retrieve trending films from TMDB |

### Protected Routes

| Method | Endpoint       | Description                                     |
| ------ | -------------- | ----------------------------------------------- |
| POST   | `/movies`      | Create a movie entry                            |
| GET    | `/movies`      | Retrieve the authenticated user's movie entries |
| GET    | `/movies/{id}` | Retrieve a movie entry                          |
| PATCH  | `/movies/{id}` | Update a movie entry                            |
| DELETE | `/movies/{id}` | Delete a movie entry                            |

Protected routes require a valid JWT supplied as a Bearer token in the `Authorization` header. Movie operations enforce user ownership at the backend.

---

## Authentication and Security

The application uses JSON Web Tokens (JWT) for stateless authentication. After registration or login, the frontend uses the token when making protected API requests.

Passwords are hashed with bcrypt before being stored in the database.

Authentication and authorisation are separate concerns: authentication identifies the user, while authorisation determines whether that user is allowed to access or modify a particular resource.

The backend includes ownership checks to prevent users from accessing or modifying other users' movie entries through the protected movie routes.

---

## Testing

The backend uses Jest for unit and integration testing.

### Unit Testing

Service-layer functionality is tested using mocked Prisma methods.

### Integration Testing

Hapi's `server.inject()` is used to test API behaviour without requiring a running HTTP server.

Test coverage includes:

- User registration and authentication.
- Protected routes and unauthenticated requests.
- User-specific movie retrieval.
- Movie ownership and authorisation checks.
- Creating, updating and deleting movie entries.
- Service-layer behaviour.

Postman is also used for API testing and manual verification.

---

## Tech Stack

### Frontend

- React
- Vite
- JavaScript
- HTML
- CSS

### Backend

- Node.js
- Hapi.js
- JavaScript
- Prisma ORM
- PostgreSQL
- Supabase
- JSON Web Tokens (JWT)
- bcrypt

### External API

- The Movie Database (TMDB) API

### Testing and Development Tools

- Jest
- Hapi `server.inject()`
- Postman
- Git and GitHub
- VS Code

### Deployment

- **Frontend:** Netlify
- **Backend:** Render
- **Database:** Supabase PostgreSQL

---

## Project Structure

```text
movie-journal/
├── frontend/
│   └── src/
│       ├── components/
│       ├── App.jsx
│       └── App.css
│
├── src/
│   ├── controllers/
│   ├── routes/
│   ├── services/
│   ├── lib/
│   └── start.js
│
├── prisma/
│   ├── schema.prisma
│   └── migrations/
│
├── tests/
├── postman/
└── README.md
```

---

## Development Status

**Status: Deployed MVP under active development**

### Implemented

- RESTful backend API.
- PostgreSQL database and Prisma ORM.
- User registration and login.
- Password hashing and JWT authentication.
- Protected movie operations and ownership checks.
- User-specific film collections.
- Create, retrieve, update and delete API operations.
- Backend unit and integration tests.
- React frontend.
- TMDB film search and trending films.
- Add Movie modal with watched status, personal rating and journal.
- Editing existing saved films.
- Watched and Yet to Watch collection sections.
- Random recommendation from the unwatched collection.
- Responsive poster-grid interface.
- Dark cinematic visual theme.
- Backend deployment on Render.
- Frontend deployment on Netlify.

### Planned Improvements

#### Film Discovery and Recommendations

- More detailed film information and metadata.
- Improved search and collection filtering.
- Recommendations based on viewing history and personal ratings.

#### Social Features

- Public user profiles and profile customisation.
- Published reviews separate from private journal entries.
- Friend requests and the ability to browse friends' collections.
- Sharing reviews and film recommendations.
- An activity feed showing friends' film-related activity.
- Likes and comments on published reviews.

#### User Experience

- Film details pages.
- Further accessibility and mobile improvements.
- More informative loading, success and error states.
- Additional collection-management features.

---

## Project Goals

DFD is an ongoing project focused on developing full-stack engineering skills through a deployed application with a clear product direction.

Future development will focus on improving film discovery, refining the personal archive and introducing social features that allow users to discover cinema through other people's collections and reviews.
