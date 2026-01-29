# Street Book Library Plan

> Status: Ready
> Last Updated: 2026-01-29
> Purpose: Build a local street book library where neighbors can share and borrow books. Users identified by house number and phone - no accounts needed.

## Vision

A neighborhood book-sharing app built on trust. Users identify themselves by house number and phone. Add books to share, browse what's available, checkout directly. One book at a time keeps it fair.

## Scope

- Replace the starter todos API with a book-sharing API
- In-memory storage (keeps it simple, data resets on restart)
- No authentication - users identified by house number + phone
- Direct checkout model (no request/approval flow)
- One book per user limit prevents hoarding
- Clean, welcoming UI

## Non-Goals

- User accounts or authentication
- Persistent database (in-memory only for MVP)
- Payment or lending fees
- Book recommendations or ML features

## Data Model

### Book
```
{
  id: string
  title: string
  author: string
  description?: string
  condition: "like-new" | "good" | "fair" | "worn"
  ownerHouseNumber: string    // e.g., "42" or "15B"
  ownerPhone: string          // for coordination
  status: "available" | "checked-out"
  borrowerHouseNumber?: string  // who has it (if checked out)
  borrowerPhone?: string
  checkedOutAt?: timestamp
  createdAt: timestamp
}
```

No separate Request model needed - checkout is direct.

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | /health | Health check |
| GET | /books | List all books (filter by ?status=available) |
| POST | /books | Add a book to share |
| GET | /books/:id | Get book details |
| PATCH | /books/:id | Update book details |
| DELETE | /books/:id | Remove a book (owner only via house number) |
| POST | /books/:id/checkout | Checkout a book (house number + phone required) |
| POST | /books/:id/return | Return a book |
| GET | /openapi.json | OpenAPI specification |

### Checkout Rules
- User provides their house number + phone to checkout
- If user already has a book checked out, reject (one at a time)
- Owner cannot checkout their own book
- Return requires matching borrower house number

## Implementation Plan

### Phase 1 — API Foundation

**Tasks:**
1. Replace `apps/api/index.js` with book library API
2. Implement in-memory data store for books
3. Add book CRUD endpoints (GET/POST/PATCH/DELETE /books)
4. Add checkout endpoint with one-book-per-user validation
5. Add return endpoint with borrower verification
6. Generate OpenAPI spec at /openapi.json
7. Input validation (required fields, phone format, valid statuses)

**Deliverable:** Working API that passes curl tests

### Phase 2 — UI

**Tasks:**
1. Replace `apps/api/public/index.html` with book library UI
2. Home page: book grid with availability status
3. "Share a Book" form (title, author, condition, house number, phone)
4. Book detail view with checkout/return buttons
5. Checkout modal (enter your house number + phone)
6. "My Books" filter to see books you're sharing or borrowing
7. Responsive design using Tailwind CSS

**Deliverable:** Functional UI for the complete flow

### Phase 3 — Polish & Testing

**Tasks:**
1. Update integration tests for new API
2. Add friendly empty states and error messages
3. Show contact info clearly for coordination
4. Update README with project description
5. Test full flow: add → browse → checkout → return

**Deliverable:** Tested, polished app ready for the neighborhood

## Acceptance Criteria

- [ ] `POST /books` creates a book with owner house number + phone
- [ ] `GET /books` lists books, filterable by status
- [ ] `POST /books/:id/checkout` checks out book to a user
- [ ] Checkout fails if user already has a book out (one at a time rule)
- [ ] `POST /books/:id/return` returns book, verifies borrower
- [ ] Owner's phone visible so borrower can coordinate pickup
- [ ] Borrower's phone visible to owner for coordination
- [ ] `GET /openapi.json` returns valid spec
- [ ] Integration tests pass
- [ ] `docker compose up --build` runs at localhost:3000

## UI Wireframes (Conceptual)

```
┌─────────────────────────────────────────────────────┐
│  📚 Street Book Library                             │
│  Share books with your neighbors                    │
│  ───────────────────────────────────────────────    │
│  [+ Share a Book]              Your house #: [42 ]  │
│                                                     │
│  Available Books                                    │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐   │
│  │ The Hobbit  │ │ 1984        │ │ Dune        │   │
│  │ Tolkien     │ │ Orwell      │ │ Herbert     │   │
│  │ Good cond.  │ │ Fair cond.  │ │ Like new    │   │
│  │ From #15    │ │ From #8     │ │ From #23    │   │
│  │ [Checkout]  │ │ [Checkout]  │ │ [Checkout]  │   │
│  └─────────────┘ └─────────────┘ └─────────────┘   │
│                                                     │
│  Currently Checked Out                              │
│  ┌─────────────┐                                   │
│  │ Sapiens     │  Borrowed by #42                  │
│  │ Harari      │  Contact: 555-1234                │
│  │ From #7     │  [Return Book]                    │
│  └─────────────┘                                   │
└─────────────────────────────────────────────────────┘
```

## Open Questions

- How long can someone keep a book? (No limit for MVP - trust based)
- Should we show borrower phone to everyone or just owner? (Just owner for privacy)
