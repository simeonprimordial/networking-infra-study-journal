# Networking & Infrastructure Study Journal

This is Simeon Siaka's single central log for networking, cloud, and infrastructure study. Every YouTube playlist or standalone video studied gets one entry here — link, date, topics covered, depth, and notes — rather than creating a new repo per playlist.

## Study Log

| # | Date | Resource | Link | Topics Covered | Depth | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| 001 | 2026-12-23 | NetworkChuck — FREE CCNA 200-301 Complete Course (24 videos, ~7.5 hrs) | [YouTube Playlist](https://www.youtube.com/playlist?list=PLIhvC56v63IJVXv0GJcl9vO5Z6znCVb1P) | Networking fundamentals, OSI/TCP-IP, network architecture & design, cabling, PoE, fiber, switching & port security, IP addressing, subnetting | Deep dive | [Entry 001](./entries/001-ccna-200-301-networkchuck/README.md) |

## Depth Scale

Use these levels consistently when logging new entries:

| Depth | Meaning |
| --- | --- |
| Overview | High-level summary of the resource: what it covers, who it is for, and the main ideas. Light notes only. |
| Working notes | Structured notes while studying: key concepts, commands, and questions, without a full rewrite of every lesson. |
| Deep dive | Thorough notes across the full resource, with syllabus or topic mapping, detailed module notes, and cheat sheets. |
| Hands-on lab | Study plus completed labs: configs, packet captures, troubleshooting steps, and follow-up exercises recorded in the entry. |

## Repository Structure

```text
.
├── README.md                          # This file: study log, depth scale, and how to add entries
├── LICENSE
├── .gitignore
└── entries/
    ├── TEMPLATE.md                    # Copy this when logging a new playlist or video
    └── 001-ccna-200-301-networkchuck/ # Entry 001
        ├── README.md
        ├── notes/
        └── cheatsheets/
```

Each numbered folder under `entries/` holds one study entry. Keep notes, cheat sheets, and lab artifacts inside that folder so the master table in this README stays the index.

## How to Log a New Entry

1. Copy [`entries/TEMPLATE.md`](entries/TEMPLATE.md) into a new folder: `entries/NNN-short-slug/README.md` (use the next unused number, zero-padded to three digits).
2. Fill in the metadata fields (Entry #, Date Studied, Creator / Channel, Source Link, Format / Duration, Depth, Topics Covered).
3. Write the Summary & Key Takeaways, Detailed Notes, Commands & Configs, and Lab / Follow-up Actions sections. Add `notes/` or `cheatsheets/` files inside the entry folder if the material needs them.
4. Add a new row to the **Study Log** table above, linking **Notes** to the entry `README.md`.
5. Use a **Depth** value from the scale above so entries stay comparable.
