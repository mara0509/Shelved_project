# Shelved

Shelved is a web application for keeping track of your reading life. Readers build a personal library, track their reading status and progress, rate books, organise them into reading lists and follow a yearly reading goal. Administrators curate a shared book catalog (fed by the Google Books API) and manage user accounts.

> *"A quieter way to keep track of every book."*

## Table of contents

- [Architecture](#architecture)
- [Technologies used](#technologies-used)
- [Functionalities](#functionalities)
- [Pages](#pages)
- [The 3 dynamic operations](#the-3-dynamic-operations)
- [REST API reference](#rest-api-reference)
- [Data model](#data-model)
- [Project structure](#project-structure)
- [Running the project locally](#running-the-project-locally)

---

## Architecture

Shelved is a client–server application built in three tiers:

1. **Presentation tier – Frontend (React + Vite SPA)**
   The user interface runs in the browser. All pages and client-side state live in `App.tsx`. The frontend never talks to the database directly; it only communicates with the backend by sending `fetch()` requests in JSON over HTTP. Every request (except register and login) carries the user's token in the header `Authorization: Bearer <JWT>`. During development, the Vite dev server forwards (proxies) these API calls to the backend at `http://localhost:5085`.

2. **Application tier – Backend (ASP.NET Core Web API)**
   The backend receives the HTTP requests, applies the business rules and security checks, and sends back JSON responses with the appropriate HTTP status codes. Inside the backend, a request travels through these layers:
   - **Controllers** receive the request, validate the input, check that the user is authenticated, has the right role and owns the data they are touching.
   - **Repositories** are called by the controllers to read and write data. The controllers only know the repository *interfaces*, so the storage implementation can be swapped without changing the controllers.
   - **Services** handle communication with external systems. `GoogleBooksService` calls the Google Books API when an admin searches for books or a reader imports missing book details.

3. **Data tier – Google Cloud Firestore and external API**
   - **Google Cloud Firestore** (a NoSQL document database) stores all persistent data: users, personal books, the shared catalog and reading lists. Only the repositories access it.
   - **Google Books API** (an external REST API) is the source of book information. Only `GoogleBooksService` calls it.

### How a request flows through the system

1. The user performs an action in the React app (for example, marks a book as *Finished*).
2. The frontend sends a `fetch()` request with the JWT to the matching API endpoint (e.g. `PUT /Books/{id}`).
3. ASP.NET Core validates the JWT and identifies the user and their role.
4. The controller validates the input and checks ownership / role rules.
5. The controller calls the repository, which reads or writes the document in Firestore (and, when needed, a service calls the Google Books API).
6. The API returns a JSON response and status code.
7. The frontend updates the page in place, without reloading.

### Backend layers

| Layer | Folder | Responsibility |
|---|---|---|
| Controllers | `backend/Controllers` | Expose the REST endpoints, validate input, enforce ownership and role rules, return HTTP status codes. |
| DTOs | `backend/Dtos` | Shape of the data the frontend sends (`RegisterDto`, `LoginDto`, `UpdateAccountDto`, `CatalogBookRequest`). |
| Models | `backend/Models` | Domain entities mapped to Firestore documents with `[FirestoreData]` / `[FirestoreProperty]` (`User`, `Book`, `CatalogBook`, `ReadingList`). |
| Repositories | `backend/Repositories` | Repository pattern: an interface per entity (`IBookRepository`, …) and a Firestore implementation (`FirestoreBookRepository`, …). Controllers depend only on the interfaces. |
| Services | `backend/Services` | `GoogleBooksService`: a typed `HttpClient` that calls the Google Books API for search and book details. |
| Authentication | `backend/Authentication` | `GoogleTokenHandler`: an extra authentication scheme that validates Google OAuth access tokens (used by Swagger UI). |

All dependencies are wired through ASP.NET Core dependency injection in `Program.cs` (Firestore client, repositories, password hasher, HTTP clients, authentication and authorization policies).

### Security

- **JWT authentication:** on login the API issues a signed JWT (HMAC-SHA256, valid for 1 hour) containing the user's id, username, email and role. The frontend sends it as `Authorization: Bearer <token>` on every request.
- **Role-based authorization:** two roles, `Reader` and `Admin`. Admin-only endpoints use `[Authorize(Roles = "Admin")]`, and the admin controller re-checks the role against the database on every request.
- **Ownership checks:** a reader can only read or change their own books and lists (`OwnerId` must match the id in the token).
- **Password hashing** with ASP.NET Core Identity's `PasswordHasher<User>`; old plain-text passwords are re-hashed automatically on the next successful login.
- **Admin safety rules:** Firestore transactions guarantee there is always at least one Admin (the last Admin cannot be demoted or deleted), an admin cannot delete their own account, and a configured admin email (`Admin:Email`) is always promoted to Admin and cannot be demoted.
- **Secrets** are read from configuration/environment variables (`Jwt__Key`, `GOOGLE_BOOKS_API_KEY`, `Admin__Email`), not hard-coded.

### Frontend

The frontend is a single-page application built with React and TypeScript. Navigation between pages is handled with component state (`activePage` for readers, `adminSection` for admins) rather than a router, and the UI switches automatically between the Reader app and the Admin dashboard based on the role returned at login. All data is loaded and saved through `fetch()` calls to the API; in development, Vite proxies `/Auth`, `/Books`, `/BookCatalog`, `/ReadingLists` and `/AdminUsers` to the backend at `http://localhost:5085`.

---

## Technologies used

### Backend
- C# / .NET 10 and ASP.NET Core Web API (controllers)
- Google Cloud Firestore (`Google.Cloud.Firestore`) as the NoSQL database
- JWT Bearer authentication (`Microsoft.AspNetCore.Authentication.JwtBearer`, `System.IdentityModel.Tokens.Jwt`)
- Google OAuth 2.0 (`Google.Apis.Auth`) for the Swagger sign-in flow
- ASP.NET Core Identity password hasher for secure password storage
- Google Books API (REST, via `HttpClient`)
- Swagger / OpenAPI (`Swashbuckle.AspNetCore`, `Microsoft.AspNetCore.OpenApi`) for interactive API documentation
- Also referenced in the project file: Entity Framework Core (SQLite) and Microsoft Agents AI / OpenAI packages (not used by the current controllers)

### Frontend
- React 19 with TypeScript
- Vite (dev server, proxy and production build)
- ESLint (with typescript-eslint and React Hooks rules)
- Plain CSS (`App.css`, `index.css`)

### Tools
- Visual Studio solution (`Shelved.sln`), `Shelved.http` for quick API requests, Swagger UI for testing endpoints.

---

## Functionalities

### For all visitors
- Register with username, email and password (duplicate username/email are rejected).
- Log in with either username or email; receive a JWT and be routed to the Reader app or Admin dashboard depending on role.

### Reader features
- **Personal library ("Your Books"):** add books, view details, edit, and remove them.
- **Reading status:** mark each book as *To read*, *Currently reading* or *Finished*, and filter the library by status.
- **Reading progress:** record total pages and current page; a progress bar shows how far you are.
- **Ratings:** rate a book from 0 to 5 stars (a rating dialog appears when you finish a book).
- **Import details:** automatically fill in a missing description and cover image from Google Books.
- **Discover:** browse the shared catalog curated by admins and add any book to your library in one click (duplicates are prevented).
- **Reading lists:** create, rename, describe, share/unshare and delete lists, and add or remove books from them.
- **Home dashboard:** statistics (currently reading, finished, …), recent activity, recently added books and a yearly reading goal with progress.
- **Profile & settings:** update username, email, password and reading goal (1 to 365 books), and delete your account (all your books and lists are deleted with it).

### Admin features
- **Google Books search:** search Google Books by title or author and add results to the shared catalog.
- **Book catalog management:** view, edit and delete books in the shared catalog (the same Google Books title cannot be added twice).
- **User management:** list all users with search and role filters, see registration date and counts of books and lists, open a user's detail view (personal books and reading lists), promote/demote between Reader and Admin, and delete users (with their data).

---

## Pages

### Public pages

| Page | Description |
|---|---|
| Landing page | Hero section ("A quieter way to keep track of every book.") with entry points to sign up or log in. |
| Create your account | Registration form (username, email, password). |
| Log in to Shelved | Login form (username or email + password). |

### Reader app (sidebar navigation)

| Page | Description |
|---|---|
| Home | Personal dashboard: reading statistics, recent activity, reading goal progress bar, recently added books. |
| Your Books | The personal library with status filters; selecting a book opens its detail view ("About this book", reading progress, status, rating, import details, edit, delete). |
| Discover | The shared Book Catalog; readers add books from here to their library. |
| Lists | "Your lists" overview; opening a list shows its books and lets you add/remove books, edit or delete the list. |
| Profile & settings | Account details, reading goal, password change, and "Privacy & account" (delete account). |

### Admin dashboard

| Page / section | Description |
|---|---|
| Admin Dashboard | Welcome screen with cards for each admin area and the Google Books Search panel. |
| Book Catalog | Manage the shared catalog: list, edit and delete catalog books. |
| User Management | All users with search and role filters, user detail view (personal books and reading lists), change role, delete user. |

---

## The 3 dynamic operations

Shelved's three dynamic operations are full CRUD operations (Create, Read, Update, Delete) on the three main entities: **Books** (the personal library), **Reading Lists** and the **Book Catalog**. Each one runs asynchronously: the React frontend sends a `fetch` request with the JWT, the API validates it and writes to Firestore, and the page updates in place without a reload.

### 1. Books: the personal library (Reader)

Collection `books` · `BooksController` · pages *Your Books*, *Discover*, *Home*

| Operation | What the user does | Endpoint |
|---|---|---|
| Create | Adds a book from the shared catalog on the Discover page, or adds one manually. | `POST /Books/from-catalog/{catalogBookId}`, `POST /Books` |
| Read | Sees their library on Your Books (with status filters), opens a book's detail view, and sees statistics on Home. | `GET /Books` |
| Update | Changes the reading status (To read, Currently reading, Finished), current page, page count, rating (0 to 5) or details. "Import details" fills in a missing description and cover from Google Books. | `PUT /Books/{id}`, `POST /Books/{id}/import-details` |
| Delete | Removes a book from their library. | `DELETE /Books/{id}` |

**Rules:** a reader can only see and change their own books (`OwnerId` must match the token). Adding from the catalog uses a Firestore transaction with a fixed document id, so the same book can't be added twice.

### 2. Reading lists (Reader)

Collection `readingLists` · `ReadingListsController` · page *Lists*

| Operation | What the user does | Endpoint |
|---|---|---|
| Create | Creates a list with a name, description and shared flag. | `POST /ReadingLists` |
| Read | Sees all their lists under "Your lists", and opens a list to see its books. | `GET /ReadingLists`, `GET /ReadingLists/{id}` |
| Update | Renames the list, changes its description or shared flag, and adds or removes books. | `PUT /ReadingLists/{id}`, `POST /ReadingLists/{id}/books/{bookId}`, `DELETE /ReadingLists/{id}/books/{bookId}` |
| Delete | Deletes the list. The books stay in the library. | `DELETE /ReadingLists/{id}` |

**Rules:** the name is required and limited to 100 characters, and both the list and any book added to it must belong to the current user.

### 3. Book catalog: the shared catalog (Admin)

Collection `bookCatalog` · `BookCatalogController` · pages *Admin Dashboard* (Google Books Search) and *Book Catalog*

| Operation | What the user does | Endpoint |
|---|---|---|
| Create | Searches Google Books by title or author (`GET /Books/search?q=`) and adds a result to the shared catalog. | `POST /BookCatalog` |
| Read | Admins browse the catalog on the Book Catalog page, and readers browse it on Discover. | `GET /BookCatalog`, `GET /BookCatalog/{id}` |
| Update | Edits a catalog book's title, authors, description, cover, published date or categories. | `PUT /BookCatalog/{id}` |
| Delete | Removes a book from the catalog. | `DELETE /BookCatalog/{id}` |

**Rules:** create, update and delete are Admin only, the title is required, and the same Google Books title can't be added to the catalog twice.

> Admins also have partial CRUD on users (User Management: read, change role, delete), and readers can update and delete their own account on Profile & settings. These are extra features, not part of the three operations above.

---

## REST API reference

All endpoints except Register and Login require a valid JWT.

### Auth

| Method | Endpoint | Description |
|---|---|---|
| POST | `/Auth/Register` | Create an account. |
| POST | `/Auth/Login` | Log in with username or email; returns `{ token, user }`. |
| PUT | `/Auth/UpdateAccount` | Update username, email, password and reading goal. |
| DELETE | `/Auth/DeleteAccount` | Delete own account and all owned books and lists (not allowed for Admins). |

### Books (personal library)

| Method | Endpoint | Description |
|---|---|---|
| GET | `/Books` | Books owned by the current user. |
| POST | `/Books` | Add a book manually. |
| POST | `/Books/from-catalog/{catalogBookId}` | Copy a catalog book into the user's library (idempotent). |
| POST | `/Books/{id}/import-details` | Fill missing description/cover from Google Books. |
| PUT | `/Books/{id}` | Update details, status, rating and progress. |
| DELETE | `/Books/{id}` | Remove a book. |
| GET | `/Books/search?q=` | Search Google Books (Admin only). |

### BookCatalog (shared catalog)

| Method | Endpoint | Description |
|---|---|---|
| GET | `/BookCatalog` | All catalog books. |
| GET | `/BookCatalog/{id}` | One catalog book. |
| POST | `/BookCatalog` | Add a catalog book (Admin only). |
| PUT | `/BookCatalog/{id}` | Edit a catalog book (Admin only). |
| DELETE | `/BookCatalog/{id}` | Delete a catalog book (Admin only). |

### ReadingLists

| Method | Endpoint | Description |
|---|---|---|
| GET | `/ReadingLists` | Lists owned by the current user. |
| GET | `/ReadingLists/{id}` | A list with its books. |
| POST | `/ReadingLists` | Create a list. |
| PUT | `/ReadingLists/{id}` | Edit name, description, shared flag. |
| POST | `/ReadingLists/{id}/books/{bookId}` | Add a book to a list. |
| DELETE | `/ReadingLists/{id}/books/{bookId}` | Remove a book from a list. |
| DELETE | `/ReadingLists/{id}` | Delete a list. |

### AdminUsers (Admin only)

| Method | Endpoint | Description |
|---|---|---|
| GET | `/AdminUsers` | All users with registration date and book/list counts. |
| GET | `/AdminUsers/{accountId}` | One user's books and reading lists. |
| PUT | `/AdminUsers/{accountId}/role` | Change role to Reader or Admin. |
| DELETE | `/AdminUsers/{accountId}` | Delete a user and their data. |

`GET /AuthTest` is a small helper endpoint that returns *"You are authenticated!"* for a valid token.

---

## Data model

Firestore collections:

| Collection | Model | Main fields |
|---|---|---|
| `users` | `User` | Username, Email, Password (hash), PasswordFormat, Role (Reader/Admin), ReadingGoal |
| `books` | `Book` | Title, Author, OwnerId, CatalogBookId, ExternalGoogleBooksId, CoverUrl, Status, Rating, Description, PageCount, CurrentPage |
| `bookCatalog` | `CatalogBook` | ExternalGoogleBooksId, Title, Authors, Description, CoverImageUrl, PublishedDate, Categories, DateAdded |
| `readingLists` | `ReadingList` | OwnerId, Name, Description, IsShared, BookIds, CreatedAt |

**Relationships:** a `User` owns many `Books` and many `ReadingLists` (via `OwnerId`); a `ReadingList` contains many `Books` (via `BookIds`); a `Book` can be a copy of a `CatalogBook` (via `CatalogBookId`).



## Project structure

Shelved_project/
├── Solution/
│   ├── Shelved.sln
│   ├── backend/                     ASP.NET Core Web API
│   │   ├── Authentication/          GoogleTokenHandler
│   │   ├── Controllers/             Auth, Books, BookCatalog, ReadingLists, AdminUsers, AuthTest
│   │   ├── Dtos/                    Request shapes
│   │   ├── Models/                  User, Book, CatalogBook, ReadingList
│   │   ├── Repositories/            Interfaces + Firestore implementations
│   │   ├── Services/                GoogleBooksService
│   │   ├── Properties/launchSettings.json
│   │   └── Program.cs               DI, auth, Swagger, pipeline
│   └── frontend/                    React + TypeScript + Vite SPA
│       ├── src/App.tsx              All pages and client logic
│       ├── src/App.css, index.css   Styles
│       └── vite.config.ts           Dev proxy to the API
└── Code/                            ShelvedAgent: separate experimental .NET console project (AI agent packages)


## Running the project locally

### Prerequisites
- .NET 10 SDK
- Node.js and npm
- A Firebase/Firestore project and Google Cloud credentials available to the backend (for example via `GOOGLE_APPLICATION_CREDENTIALS`)
- A Google Books API key

### Backend


cd Solution/backend

# required
export Jwt__Key="<a long random secret, at least 32 characters>"
export GOOGLE_BOOKS_API_KEY="<your Google Books API key>"

# optional: this email is always given the Admin role
export Admin__Email="<admin email>"

dotnet run --launch-profile http     # API on http://localhost:5085


Swagger UI is available at `http://localhost:5085/swagger` in Development.

### Frontend

cd Solution/frontend
npm install
npm run dev                          


