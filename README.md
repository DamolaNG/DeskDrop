# DeskDrop

DeskDrop is an office package delivery app that lets employees receive packages at work and helps reception/admin staff manage incoming deliveries.

## Overview

When a package arrives at the office, reception logs it against the recipient. The employee is notified, can see what's waiting for them, confirms collection, and can report any issues (wrong recipient, damaged, or missing item). Admins get an overview of all packages and basic daily reporting.

## Features

### Required

- Account creation and login.
- Admin/reception management of delivery item types (documents, small parcels, food deliveries, electronics, fragile items).
- Admin package registration on arrival — recipient, item type, sender name, pickup code, and delivery status.
- Authenticated users can view packages assigned to them.
- Authenticated users can confirm collection of a package.
- Authenticated users can report an issue with a package (wrong recipient, damaged item, missing item).
- Admin view of all pending, collected, and disputed packages.
- Admin daily totals of packages received and collected.

### Extra

- User package history.
- Notification to the user when a package is registered for them.
- Admin package history filtered by user, date, or status.
- Multi-office / multi-location support.
- Admin daily package report generation.
- User profile photo / department information.

## Suggested Entities

`User` · `Office` · `Package` · `PackageType` · `PickupCode` · `Notification` · `PackageIssue`

## Tech Stack

| Layer       | Technology              |
| ----------- | ----------------------- |
| Backend     | Node.js / TypeScript    |
| Frontend    | React / TypeScript      |
| Database    | PostgreSQL              |
| Deployment  | Hostless Cloud          |

## Status

Early scaffolding — project repository initialized. Implementation to follow.
