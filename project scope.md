0. Design doc versioning

| Version | Date       | Description     | Author   |
| ------- | ---------- | --------------- | -------- |
| v0.1    | 17-12-2026 | Initial version | Dirk Vis |
| v0.2    | 17-12-2026 | Revision 1      | Dirk Vis |

Initial design

1. Outline

Project proposal for a new project on rubik's cube timing

2. Project goal

Deliver a simple timer application that does the following
Stated goals are for an MVP, explicitly not the final product

- CLI first
- Accurately times rubiks cube solves at 10ms precision
  - Centisecond display
  - Store raw timing
  - Keyboard input only
- WCA inspection
  - Initial implementation just a 15second countdown and automatic timer start if inspection runs out
- Stores solves in a local database
  - PostgreSQL or similar DB
  - User, timestamp, cube type, solve time, scramble, any faults/DNFs/+2s, timer version, device,
- Platform independent, Linux first

To be determined

- Web based or desktop app
- Roadmap

Requirements

- Expandability.
  - Work with interfaces. Adding a new timer protocol should mean just dropping in a new protocol no rewrites

Revision

- Research/improve timer stability, latency, precision
- Proper WCA countdown implementation, including 8s, 12s countout, automatic +2 and DNF

Upcoming features beyond v1

- GUI, either web based or desktop app
- Users
- Compatibility with other cube shapes, 2x2, 4x4 etc
- Backup and database export functionality
- Scramble generation
- External timer/toggle support
- Stats
- Android app

3.
