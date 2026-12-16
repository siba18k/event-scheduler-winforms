# Event Scheduling Desktop App (Group 6: Decepticonz)

A C# Windows Forms (.NET Framework 4.7.2) desktop event scheduling application with user signup/login, a custom monthly calendar control, event creation, and reminder notifications.

![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white)
![.NET Framework](https://img.shields.io/badge/.NET%20Framework-4.7.2-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Windows Forms](https://img.shields.io/badge/UI-Windows%20Forms-0078D6?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

## Overview

**Group project — Group 6: Decepticonz**, built for a University of Johannesburg **Development Software (DSW)** group assignment. The application provides a desktop interface for registering user accounts, browsing months on a custom calendar grid, scheduling dated events, and viewing upcoming reminders persisted to local text files.

## Features

- **Account signup, login, and deletion (`SignupPage`, `LoginPage`)** — Registers new usernames and passwords (blocking duplicate usernames), authenticates returning users, and supports deleting an existing account from `UserAccount.txt`.
- **Main dashboard & custom monthly calendar (`MainForm`, `Calender`)** — Features an animated collapsible navigation sidebar, a `ScheduleOptionsForm` prompt on load ("Add to Schedule" / "View Schedule"), and a custom monthly calendar (`Calender` UserControl composed of `UserControlDays` and `UserControlBlank`) with previous/next month navigation.
- **Create & inspect events (`EventForm`)** — Pick a date with `DateTimePicker`, enter an event description, and save to `%APPDATA%\events.txt`, or click any date on the `MonthCalendar` control to view events scheduled for that day.
- **Event list & reminder popups (`EventDisplayForm`)** — Displays saved events in a `ListView` (`Date` and `Event` columns) and triggers 3-second toast-style reminder popup forms in the top-right corner of the screen.

## Tech Stack

| Layer | Technology |
|-------|------------|
| Language & Runtime | C#, .NET Framework 4.7.2 |
| UI Framework | Windows Forms (Forms + Custom UserControls) |
| Storage | Local text files (`UserAccount.txt`, `events.txt`) via `System.IO` |

## Form Flow

```mermaid
flowchart LR
    Signup["SignupPage"] --> Login["LoginPage"]
    Login --> Main["MainForm<br/>(Sidebar + Calender UserControl)"]
    Main --> Options["ScheduleOptionsForm"]
    Options -->|Add to Schedule| Add["EventForm<br/>(Events Form.cs)"]
    Options -->|View Schedule| View["EventDisplayForm<br/>(ListView + Reminders)"]
    Main -->|Day Click| Add
```

## Getting Started

### Prerequisites

- Windows with Visual Studio 2019 or 2022
- **.NET Framework 4.7.2 Developer Pack**

### Build and Run

1. Clone the repository:
   ```bash
   git clone https://github.com/siba18k/DSW-GROUP-ASSIGNMENT-1.git
   ```
2. Open `NewInterface/NewInterface.sln` in Visual Studio.
3. Restore NuGet packages if prompted (`packages.config` references `System.Runtime.WindowsRuntime` / `UI.Xaml`).
4. Build and press **F5** to launch (`SignupPage` is the startup form).

### Notes on File Paths

- **User accounts** are read from and written to `%USERPROFILE%\Desktop\DSW-GROUP-ASSIGNMENT-1-main\UserAccount.txt` (created automatically on signup).
- **Scheduled events** are saved to `%APPDATA%\events.txt` in `date - description` format.

## Group Project Context

This repository is a collaborative University of Johannesburg coursework submission by **Group 6: Decepticonz** (including Sibahle Dube).

## Author

**Sibahle Dube** · [GitHub](https://github.com/siba18k) · [LinkedIn](https://www.linkedin.com/in/sibahle-dube-6553a8338/)
