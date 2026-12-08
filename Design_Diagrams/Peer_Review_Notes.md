# Peer Design Review Notes

Tiny Cloud, CS 5001 Senior Design I, Assignment 7

Team: Pratham Prabhu, Phani Bharadwaj Jarugumilli

## Action items

| ID | Criterion | Issue and team | Action | Owner | Priority | Due |
| --- | --- | --- | --- | --- | --- | --- |
| PR-1 | Risk | An app with unlimited disk growth could fill the server's storage and affect other apps. Raised by HepatoFusion. | Enforce a per-app storage limit of 1 GB (EC-29, updated in D2). | Phani | must-fix | Sprint 1 |

## Summary

- **Criterion with the most feedback:** risk (HepatoFusion's one comment).
- **Our review of others:** We discussed HepatoFusion's design with them. We agreed with their direction and, because their project is research heavy, had no specific suggestions to raise.
