# Challenge: API Clients

## Setup
1. Bruno öffnen (bereits installiert)
2. Terminal: `npx bookmonkey-api` → Server auf `http://localhost:4730`
3. Browser: `http://localhost:4730` → API Dokumentation lesen

## Parts

### Part 1: GET all books
- GET `http://localhost:4730/books`
- Status: 200 OK
- Save als "Get all books"

### Part 2: GET single book
- ISBN aus Part 1 Response nehmen
- GET `http://localhost:4730/books/{isbn}`
- Save als "Get book by ISBN"

### Part 3: POST create book
- POST `http://localhost:4730/books`
- Body tab → raw → JSON
- Felder aus Doku checken
- Status: 201 Created
- Danach "Get all books" nochmal → neuer Book erscheint
- Save als "Create a book"

### Part 4: Update + Delete
- PUT oder PATCH auf `http://localhost:4730/books/{isbn}` (Doku checken!)
- DELETE `http://localhost:4730/books/{isbn}`
- GET danach → Book weg
- Save beide

## Endresultat
Collection "BookMonkey" mit 5+ saved requests: GET all, GET by ISBN, POST, PUT/PATCH, DELETE
