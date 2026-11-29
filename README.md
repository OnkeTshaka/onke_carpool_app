# 🚗 Office Carpool & Fuel-Cost Coordinator

> **Colleagues commuting along similar routes** lack a structured way to coordinate shared rides, leading to **unfair driver rotations, awkward fuel-cost splitting, and high daily commuting expenses**.

## 📌 Project Overview

Informal workplace carpools often start with good intentions in group chats, but they quickly break down under manual administration. Tracking whose turn it is to drive, adjusting for weekends and public holidays, and calculating fair fuel contributions rely on ad-hoc spreadsheets or mental math—creating scheduling confusion and financial friction among coworkers.

This application replaces scattered messages with a single source of truth for daily commuters. It automates weekly driver assignments, calculates transparent fuel-cost splits, and keeps ride schedules accurate without manual overhead.

### Core Problems Solved

| **Driver Rotations** | Manual tracking that breaks down around weekends, public holidays, and leave days. | Automated weekly rotation logic that skips non-working days and handles schedule adjustments. |
| **Schedule Visibility** | Buried messages about pickup times, cancellations, or past rides. | Clean, up-to-date schedule view with automatic cleanup of expired rides. |

### Target Audience

- **Daily Office Commuters:** Colleagues traveling to the same office or business district who want a reliable, low-admin carpool arrangement.
- **Small Commute Groups:** Fixed teams of rotating drivers and passengers looking for transparent cost-sharing without spreadsheet maintenance.

### Demo

![Demo](./src/assets/demo.gif)

## Run the app

### Set up python environment

On windows

```bash
python -m venv .venv
```

```bash
.venv/scripts/activate
```

On Linux/Mac

```bash
python3 -m venv .venv
```

```bash
source .venv/bin/activate
```

### Install flet

```bash
pip install "flet[all]"

```

### Run the app

```bash
flet run

```

Might take a while to run on the first try, but everything should run smoothly going forward
