# EventHive — Event Booking Database

## Submission Links

- **GitHub Repository:** https://github.com/muniralways/B8A3.git
- **ERD:** https://drawsql.app/teams/monir-2/diagrams/b8a3-database-design
- **Viva Video:** https://drive.google.com/drive/folders/1bp7myFrIpx_835qjKvZxZtNGGHuyKiPG?usp=sharing

---

## Project Overview

EventHive is a PostgreSQL database design for an event booking platform. It stores users, events, and bookings, and supports practical reports such as booking history, events with no bookings, available tech events, and ticket sales and revenue.

The project demonstrates relational database design using primary keys, foreign keys, constraints, business rules, and four SQL queries that use joins, existence checks, filtering, grouping, and aggregate functions.

---

## Design Considerations

- The database has three tables: `users`, `events`, and `bookings`.
- `users` stores both organizers and attendees, distinguished by the `role` column.
- Each event belongs to one organizer through `events.organizer_id`.
- A user can make many bookings, including more than one booking for the same event, and an event can receive bookings from many users. The attendance relationship between `users` and `events` is M:N through `bookings`.
- The organizer relationship between `users` and `events` is separate from attendance and does not go through `bookings`.
- `role` and `status` use CHECK constraints instead of ENUM types, so the allowed values are explicit and easy to change later.
- `available_seats` starts equal to `total_seats` when an event is created. This is an insert/application rule, not a column `DEFAULT` referencing another column. It stays between `0` and `total_seats`; a confirmed booking reduces it, and cancellation restores it.
- `total_price` is saved at booking time as `tickets_booked × event price`, so later changes to an event's price do not change existing bookings.
- A booking is rejected when there are not enough seats available.
- An organizer can book tickets only for events run by another organizer.
- Passwords are stored as hashes, never as plain text.
- `created_at` and `updated_at` are filled automatically, and `updated_at` refreshes when a row is updated.
- Every column's `NOT NULL` requirement is specified individually in the table attributes below and in the ERD constraint notes.

---

## Database Tables

### `users`

Attributes:
- `id` — Primary Key, SERIAL, NOT NULL
- `name` — NOT NULL
- `email` — UNIQUE, NOT NULL
- `password` — NOT NULL, stored as a hash
- `role` — NOT NULL, DEFAULT `'attendee'`, CHECK (`role IN ('attendee', 'organizer')`)
- `created_at` — NOT NULL, DEFAULT CURRENT_TIMESTAMP
- `updated_at` — NOT NULL, DEFAULT CURRENT_TIMESTAMP, refreshed on update

### `events`

Attributes:
- `id` — Primary Key, SERIAL, NOT NULL
- `title` — NOT NULL, not UNIQUE because different events can share a title
- `description` — NOT NULL
- `category` — NOT NULL
- `date` — NOT NULL, date and time of the event
- `location` — NOT NULL
- `organizer_id` — NOT NULL, Foreign Key referencing `users.id`
- `total_seats` — NOT NULL, CHECK (`total_seats > 0`)
- `available_seats` — NOT NULL, starts equal to `total_seats` on insert, CHECK (`available_seats >= 0 AND available_seats <= total_seats`), reduced by confirmed bookings and restored on cancellation
- `price` — NOT NULL, NUMERIC(10,2), DEFAULT 0.00, CHECK (`price >= 0`)
- `created_at` — NOT NULL, DEFAULT CURRENT_TIMESTAMP
- `updated_at` — NOT NULL, DEFAULT CURRENT_TIMESTAMP, refreshed on update

### `bookings`

Attributes:
- `id` — Primary Key, SERIAL, NOT NULL
- `event_id` — NOT NULL, Foreign Key referencing `events.id`
- `attendee_id` — NOT NULL, Foreign Key referencing `users.id`
- `tickets_booked` — NOT NULL, CHECK (`tickets_booked >= 1`)
- `total_price` — NOT NULL, NUMERIC(10,2), CHECK (`total_price >= 0`), fixed at booking time
- `status` — NOT NULL, DEFAULT `'confirmed'`, CHECK (`status IN ('confirmed', 'cancelled')`)
- `created_at` — NOT NULL, DEFAULT CURRENT_TIMESTAMP
- `updated_at` — NOT NULL, DEFAULT CURRENT_TIMESTAMP, refreshed on update

Business rule: a confirmed booking reduces `available_seats`; cancelling the booking restores those seats.

---

## Table Relationships

| Relationship | Cardinality | Foreign Key | Meaning |
|---|---|---|---|
| `users` → `events` (organizer) | 1:N / N:1 | `events.organizer_id → users.id` | One user can organize many events, and each event has one organizer. |
| `users` → `bookings` (attendee) | 1:N / N:1 | `bookings.attendee_id → users.id` | One user can make many bookings, and each booking belongs to one user. |
| `events` → `bookings` | 1:N / N:1 | `bookings.event_id → events.id` | One event can receive many bookings, and each booking is for one event. |
| `users` ↔ `events` (attendance) | M:N via `bookings` | Through `bookings` | A user can attend many events, and an event can have many attendees. `bookings` stores the extra data such as tickets, price, and status. The organizer link is separate. |

---

## ERD

[EventHive Event Booking ERD (drawSQL)](https://drawsql.app/teams/monir-2/diagrams/b8a3-database-design)

The ERD shows the PostgreSQL column types, primary keys, foreign keys, constraints, per-column `NOT NULL` notes, and labeled `1:N` / `N:1` relationships.

---

## queries.sql Explanation

All four queries are in `queries.sql` in order, each preceded by a comment label (`-- Query 1` through `-- Query 4`).

### Query 1: Booking history (`INNER JOIN`)

**Requirement:** Show every booking with the attendee's name and event title, including cancelled bookings, sorted by booking ID ascending.

**Explanation:** `bookings` is joined to `users` on `b.attendee_id = u.id` and to `events` on `b.event_id = e.id` using `INNER JOIN`. Every booking has a valid user and event because the foreign keys are `NOT NULL`, so no booking is lost. Both confirmed and cancelled bookings appear. `ORDER BY b.id ASC` gives the required order. The query uses the aliases `booking_id`, `attendee_name`, `event_id`, `event_title`, `tickets_booked`, `total_price`, and `status`.

### Query 2: Events with no booking history (`NOT EXISTS`)

**Requirement:** Find events that have never received a booking, sorted by event ID.

**Explanation:** For each event, the `NOT EXISTS` subquery checks whether any row in `bookings` points to it. The event is kept only when no matching booking exists. Any booking status counts as booking history, so an event whose bookings were all cancelled is not listed (for example, event 106 is excluded). The result is ordered by event ID with `ORDER BY e.id ASC`. The aliases are `event_id`, `title`, and `category`.

### Query 3: Available tech events (`WHERE`)

**Requirement:** List tech events that still have at least one available seat and start on or after 1 February 2027 at 09:00 in Dhaka, sorted by start time and then event ID.

**Explanation:** `WHERE` filters rows using three conditions joined by `AND`: `category = 'tech'`, `available_seats > 0`, and `date >= TIMESTAMPTZ '2027-02-01 09:00:00+06'`. The cutoff is included, so event 103 qualifies; event 104 is excluded because it has no seats left. `ORDER BY e.date ASC, e.id ASC` sorts by start time and then event ID. The aliases are `event_id`, `title`, `available_seats`, and `price`.

### Query 4: Ticket sales and revenue (`GROUP BY` and `HAVING`)

**Requirement:** Find events with more than two confirmed bookings and show confirmed booking count, tickets sold, and revenue, sorted by revenue descending and then event ID ascending.

**Explanation:** `INNER JOIN` connects `events` and `bookings`. `WHERE b.status = 'confirmed'` removes cancelled bookings before grouping begins. `GROUP BY e.id, e.title` creates one group per event and keeps events with the same title separate. `COUNT(b.id)` counts confirmed bookings, `SUM(b.tickets_booked)` totals tickets sold, and `SUM(b.total_price)` calculates revenue. `HAVING COUNT(b.id) > 2` filters groups after aggregation and keeps only events with more than two confirmed bookings. `ORDER BY revenue DESC, e.id ASC` puts the highest revenue first and breaks ties by the smaller event ID; events 101 and 107 both earn 3000.00, so event 101 comes first. The aliases are `event_id`, `title`, `confirmed_bookings`, `tickets_sold`, and `revenue`.

---

## Viva Video

[B8A3 Viva Video — Google Drive folder](https://drive.google.com/drive/folders/1bp7myFrIpx_835qjKvZxZtNGGHuyKiPG?usp=sharing)

The folder contains four videos: Question 1, Question 2, Question 3, and Question 4.

---

## Conclusion

EventHive shows how an event booking platform can be modelled with three related tables, proper keys and constraints, clear 1:N and M:N relationships, and four SQL queries that solve practical reporting problems.
