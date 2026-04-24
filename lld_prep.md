# LLD Interview Prep

## Most Frequently Asked (High Priority)

### Object-Oriented Systems
1. **Parking Lot** — classic OOP: slots, vehicles, fees, levels
2. **Elevator System** — scheduling algorithms, state machines
3. **Library Management System** — books, members, loans, fines
4. **Hotel Booking System** — rooms, reservations, availability
5. **Movie Ticket Booking (BookMyShow)** — seats, shows, theaters

### Concurrency & Real-Time
6. **Rate Limiter** — token bucket, sliding window, leaky bucket
7. **Cache (LRU/LFU)** — thread-safe, eviction policies
8. **Task Scheduler** — cron-like, priority queues
9. **Pub-Sub System** — topics, subscribers, delivery guarantees
10. **Traffic Light Controller** — state machine, timing

### Social / Messaging
11. **Chat Application (WhatsApp/Slack)** — messages, groups, delivery status
12. **Twitter/Feed System** — tweets, follow, timeline
13. **Notification System** — multiple channels (SMS/email/push), templates
14. **Ride-Sharing (Uber)** — drivers, riders, matching, trips

### E-Commerce
15. **Shopping Cart / Order Management** — items, discounts, checkout
16. **Inventory Management** — stock, warehouses, alerts
17. **Payment System** — methods, transactions, refunds

### Games & Puzzles
18. **Chess / Checkers** — pieces, moves, validation
19. **Snake and Ladder** — board, dice, players
20. **Tic-Tac-Toe / Connect Four** — win detection, n-player variants

---

## Design Patterns You MUST Know

| Pattern | Where It Appears |
|---|---|
| Singleton | Logger, Config, DB connection |
| Factory / Abstract Factory | Vehicle/Room/Piece creation |
| Strategy | Payment methods, sorting, scheduling |
| Observer | Notification, pub-sub, event systems |
| State | Elevator, vending machine, traffic light |
| Builder | Complex object construction |
| Decorator | Discount/pricing layers |
| Command | Undo/redo, task queue |
| Composite | File system, org hierarchy |

---

## SOLID Principles to Articulate

- **SRP** — each class has one reason to change
- **OCP** — open for extension, closed for modification
- **LSP** — subtypes must be substitutable for base types
- **ISP** — no fat interfaces
- **DIP** — depend on abstractions, not concretions

---

## What Interviewers Look For

1. **Clarify requirements** before coding — ask about scale, edge cases
2. **Define entities/classes** with clear attributes and relationships
3. **Use enums** for states instead of strings
4. **Thread safety** — synchronized, locks, concurrent collections
5. **Extensibility** — "what if we add X?" should be easy to answer
6. **Exception handling** — invalid inputs, edge cases
7. **UML sketch** — class diagram before writing code

---

## Practice Order (Ramp-Up Path)

```
Week 1: Parking Lot → LRU Cache → Elevator
Week 2: BookMyShow → Chess → Rate Limiter
Week 3: Uber → Chat App → Notification System
Week 4: Any above with concurrency constraints added
```

> The **Parking Lot + LRU Cache + Rate Limiter** trio covers ~70% of core LLD concepts and appear in nearly every company's rounds.
