0. Design doc versioning

| Version | Date       | Description                               | Author   |
| ------- | ---------- | ----------------------------------------- | -------- |
| v0.1    | 17-12-2026 | Initial version                           | Dirk Vis |
| v0.2    | 17-12-2026 | Revision 1                                | Dirk Vis |
| v0.3    | 17-12-2026 | Revision 2: reword features and protocols | Dirk Vis |

Initial design

1. Outline

Project proposal for a new project on rubik's cube timing

2. Project goal

Deliver a cross-platform, mobile friendly, WCA-compliant Rubik's cube timer application

3. Features

- Interface
  - MVP: cli
  - Final product: web-based gui
- Timer backend
  - MVP: keyboard only, hold - release - start
  - Final product: touch, keyboard, external timer. Specific products compatibility to be determined. At least one common timer.
- Database
  - MVP: SQLite
  - Final product: whatever is needed, tbd. Backup and export functionality, including into .csv format
- Platform independence
  - MVP: Linux first
  - Final product: Windows 10/11, Linux, NOT mac, Android
- Scramble generation
  - MVP: none
  - Final product: WCA compliant scramble generator
- Statistics
  - MVP: only last solve is shown by default. Bare minimum
  - Final product: ao5, ao12, ao100 implementation. Records list. Filter + sort tool.
-

4. Protocols

- Timer precision
  - MVP: working prototype, raw system time output, nothing advanced. Display centisecond, store raw timer values.
  - Final product: fully tested/researched, usb debounce, whatever
- WCA compliant
  - MVP: 3x3 compatibility only. Non-wca compliant timer, just press, hold, release, start timer.
  - Final product. All WCA official puzzles supported. Full wca complicant timer procedure, including 8s, 12s callouts, +2, DNFs etc.
