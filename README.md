# Campus fee tool

A small Bash tool that prints the fee for one campus event booking.

## Public contract (version 1.0.0)

- Run: `bash fee.sh seats`
- Input: one whole number of seats, from 1 to 9
- Output: one whole number, the booking fee in rupees
- Price: 100 rupees for each seat, plus one 20 rupee service fee for each booking
- Any other input prints a message and exits with status 2

## Check the tool

Run `bash tests/check_fee.sh` from this folder.

The starting version does not follow the price rule yet. Read `handoff/ISSUE.md`.

This is a practice project with fictional data. It is not connected to a real payment system.

Examples: 1 seat costs 120, 2 seats cost 220, 3 seats cost 320.
