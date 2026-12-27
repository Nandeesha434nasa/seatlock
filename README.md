# SeatLock

A real-time seat booking engine built to handle concurrent seat selections safely without double-booking.

## Planned Tech Stack

- **Frontend:** React.js
- **Backend:** Node.js, Express.js
- **Database:** PostgreSQL
- **Real-Time Sync:** Socket.io
- **Authentication:** JWT (`httpOnly` cookies)

## Goal

Prevent race conditions when multiple users try to book the same seat at the exact same time using database transactions and temporary expiring seat holds.
