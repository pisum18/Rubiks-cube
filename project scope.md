0. Design doc versioning

| Version | Date       | Description                               | Author   |
| ------- | ---------- | ----------------------------------------- | -------- |
| v0.1    | 17-12-2026 | Initial version                           | Dirk Vis |
| v0.2    | 17-12-2026 | Revision 1                                | Dirk Vis |
| v0.3    | 17-12-2026 | Revision 2: reword features and protocols | Dirk Vis |
| v0.4    | 17-12-2026 | Rev 3: another revision                   | Dirk Vis |

Initial design

1. Outline

Project proposal for a new project on rubik's cube timing

2. Project goal

Deliver a cross-platform, mobile friendly, WCA-compliant Rubik's cube timer application

WCA compliant

- Implement the timer such that it could be used for recording solves for official WCA events
- Implementating the main WCA puzzles: 2x2, 3x3, 4x4, 5x5, 6x6, 7x7

3. Features

| Feature | MVP | Final product | Acceptance criteria
| Interface | cli | web app |
| Timer | keyboard only, hold - release - start | touch, keyboard and stackmat. Fully WCA compliant with 8s, 12s callout, automatic +2 and dnf |
| Database | SQLite, storage only | SQLite, 2 way traffic, import from other databases (using specified database format), export database |
| Platform | Linux | Linux, Win 10/11, Android 16+ |
| Scramble | None | use third party scamble implementation TNoodle |
| Statistics | None | Add sessions, AO5, AO12, AO100. Viewer for solves with filter function |

4. Definitions list

- Interface

- Timer

- Database

| Field | Datatype | Reason
| timestamp | datetime | for grouping solves by time
| solve id | string | unique hash per solve based on scramble + time
| scramble | string | scramble used
| session id | string | for grouping solves by session
| timer | string | for identifying which timer type/algo was used for recording the data
| software version | string | for identifying the software version, for backreference if any timing bugs occur

- Platform
- Scramble
- Statistics

# Sessions

- default is one session
- ability to create infinite number of sessions

# Averages

- drop best and worst
- needs at least the specified number of solves to be calculated

# Filtering tool

- calculate stats over any specified number of solves
- filters available: date ranges, specific solve time ranges

5. Tech stack

Python
SQLite
TNoodle

Out of scope

- Mac OS support
- Unofficial/uncommon wca events being: clock, (multi)blind, 4x4/5x5 blindfolded, skewb, pyraminx, megaminx
