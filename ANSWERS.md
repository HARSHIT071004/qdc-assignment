## 1.

To evolve the in-memory array in `OrdersService` into a production QDC system, I would make the following changes:

**Database layer:** Replace `ORDERS[]` with a real database (e.g., PostgreSQL) accessed through an ORM like Prisma or TypeORM. This gives persistence, ACID transactions, and query capabilities (filtering, pagination, joins) that an in-memory array cannot provide.

**Repository pattern:** Introduce a dedicated `OrdersRepository` class that encapsulates all database queries. `OrdersService` would depend on the repository interface rather than directly on the data structure, making the service testable and decoupled from the storage implementation.

**Concurrency handling:** Use database-level row locking (e.g., `SELECT ... FOR UPDATE`) when reading an order before updating its garments, and optimistic locking via a version field on the `Order` entity to prevent lost updates when multiple users process garments simultaneously.

**Caching layer:** Add Redis to cache frequently accessed data (e.g., the garment status summary) and reduce database load.

## 2.

The current endpoint returns `Order` on success or `{ error: string }` on failure, all with a 200 HTTP status. The tradeoffs are:

**Problems:** The client cannot distinguish success from failure by HTTP status alone — it must inspect the response body shape. This breaks REST conventions, makes error handling fragile, and prevents the use of standard HTTP middleware (e.g., error interceptors) from working correctly. A missing order is a client error (404), not a successful response.

**Improvements:** Use NestJS exception filters to throw `NotFoundException` for missing orders, which returns a proper 404. For validation errors, return 400 with a structured error body (`{ statusCode, message, error }`) following NestJS conventions. This lets the frontend use `response.ok` or `catch` blocks uniformly and allows API clients to rely on status codes. Example:

```ts
@Get(':id')
getOrder(@Param('id') id: string): Order {
  const order = this.ordersService.findOne(id);
  if (!order) throw new NotFoundException(`Order ${id} not found`);
  return order;
}
```

## 3.

For a more complex dashboard, I would restructure the frontend as follows:

**Custom hook for data fetching:** Extract API calls into a reusable `useApi` or `useOrders` hook that handles loading, error, and data states centrally. This avoids duplicating `useEffect` + `fetch` logic across components and makes it easy to add request cancellation, retries, or caching.

**State management:** Use React Context or Zustand for shared state (orders list, filters, pagination) instead of prop-drilling through deeply nested components. This keeps the data flow predictable and avoids passing callbacks through multiple levels.

**API service layer:** Create a dedicated `api.ts` module with typed functions for each endpoint (`getOrders`, `getOrderById`, `getSummary`). This centralizes base URL configuration, error handling, and response parsing, making the code resilient to API contract changes.

**Component decomposition:** Split the monolithic `OrdersList` into smaller components (`OrderCard`, `GarmentItem`, `FilterBar`, `Pagination`) each with a single responsibility, improving maintainability and testability.

## 4.

The current `Order` and `Garment` types are minimal and miss several fields needed for real-world laundry operations:

**Missing Order fields:** `phone`, `pickupDate`, `deliveryDate`, `totalPrice`, `paidAmount`, `balance`, `notes`, `status` (order-level lifecycle: `pending`, `in_progress`, `completed`, `cancelled`), `branchId` (for multi-location QDC).

**Missing Garment fields:** `weight`, `fabricType`, `color`, `specialInstructions` (e.g., "dry clean only"), `price`, `defects` (pre-existing damage noted on drop-off), `processedBy` (staff who handled it), `completedAt` timestamp.

**Edge cases:** What happens when a garment skips a status (e.g., goes from `received` directly to `ready` if it doesn't need cleaning)? What if an order has zero garments? What if a customer picks up only some garments (partial delivery)? The domain model needs a `deliveredAt` per garment, support for partial delivery, and an audit log of status transitions with timestamps and user IDs.

## 5.

Specific risks of AI-generated code in this codebase:

**Backend risks:** AI may generate methods that don't handle edge cases (e.g., `findOne` uses `===` on string IDs, but the in-memory array works fine — but if migrated to a DB, the AI might not add proper indexing or error handling). AI might also generate unsafe patterns like swallowing exceptions or returning inconsistent response shapes (as seen in the `/:id` endpoint mixing `Order` and `{ error }`).

**Frontend risks:** AI-generated `useEffect` logic often misses cleanup functions (causing memory leaks), hardcodes URLs, or fails to handle race conditions where a fast subsequent request overwrites a slower previous one.

**Review practices:** Always write tests first (TDD-style) covering edge cases (empty arrays, missing IDs, duplicate data). Run static analysis (ESLint, SonarQube) to catch logic issues. Peer-review every AI-generated method for correctness, type safety, and security. Never ship AI code without a human verifying it against the actual business requirements.

## 6.

To add near real-time garment status updates, I would use **WebSockets** via `@nestjs/platform-socket.io` and a React `socket.io-client` integration:

**Approach:** When a garment's status changes (e.g., via a `PATCH /api/garments/:id/status` endpoint), the service emits a WebSocket event (e.g., `garmentStatusChanged`) with the garment ID, order ID, and new status. The frontend listens for this event and updates only the affected garment in its local state without re-fetching all orders.

**Server-sent events (SSE)** are a lighter alternative if the updates are one-directional (server → client), avoiding the overhead of the WebSocket protocol.

**Tradeoffs:** WebSocket connections consume server memory and require sticky sessions or a pub/sub layer (Redis) for horizontal scaling. SSE is simpler but doesn't support bidirectional communication. Polling (the simplest approach) adds latency and server load but avoids infrastructure complexity. For a small QDC dashboard, SSE would be the best balance of simplicity and real-time feel; for a production system with hundreds of concurrent users, WebSockets with Redis pub/sub would be more appropriate.
