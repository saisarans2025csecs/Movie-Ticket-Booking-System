CineBook is a full-stack web-based cinema ticket booking system developed to simplify browsing films, checking screening schedules, selecting seats and managing reservations. Customers can view current and upcoming movies, inspect film information, choose a showtime, select seats from an interactive auditorium layout.
The frontend uses React 18 and TypeScript, Vite and Tailwind CSS. The backend uses Java 17, Spring
Boot 3.2.5, Spring Web and Spring Data JPA with Hibernate. The relational model is designed for
PostgreSQL and can connect to Supabase PostgreSQL in a deployed environment. Local development
uses an H2 in-memory database fallback.
The system models movies, shows, seats, bookings, booking-seat relationships and promotional
coupons. Seat categories are priced by the backend as Regular, Premium and VIP Recliner. Booking
creation is transactional, with pessimistic locking used when retrieving seats for reservation to prevent
simultaneous requests from reserving the same seat. Coupon validation, booking lookup and
cancellation with an 80 percent refund calculation are also supported. Payment choices shown in the
interface are simulated no live payment gateway is implemented. ;
The project demonstrates object-oriented design through entity classes, service classes, repositories,
DTOs, enumerated seat types and dependency injection. It combines a modern web interface with a
Java REST API and relational persistence.
