# CPAX — Cognitive Pathway Accessibility Xtreme

**A real-time interactive 3D environment for capturing decision-making behavior**

![Unity](https://img.shields.io/badge/Unity-000000?style=flat-square&logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square)
![WebGL](https://img.shields.io/badge/WebGL-990000?style=flat-square&logo=webgl&logoColor=white)
![Research](https://img.shields.io/badge/SIGGRAPH%20Asia-2026-176B87?style=flat-square)

![Overhead view of the CPAX subway maze](docs/images/cpax-overview.png)

*Overhead view of the subway-inspired virtual navigation environment, showing interconnected corridors and branching routes.*

## Table of Contents

- [Overview](#overview)
- [Research Motivation](#research-motivation)
- [Key Features](#key-features)
- [System Flow](#system-flow)
- [Technical Implementation](#technical-implementation)
- [Data Collection Pipeline](#data-collection-pipeline)
- [Development and Technical Challenges](#development-and-technical-challenges)
- [Project Gallery](#project-gallery)
- [Research Outcome](#research-outcome)
- [Future Work](#future-work)

## Overview

CPAX is a Unity-based research environment designed to study how people navigate unfamiliar spaces and make decisions at branching points. Instead of treating a maze solely as a game, CPAX turns navigation into structured behavioral data that researchers can examine.

This repository contains the subway-inspired implementation. Participants select an entrance, navigate through interconnected corridors, and work toward an exit. The application records their route choices, traversal durations, decision durations, timestamps, and playthrough summaries.

## Research Motivation

Traditional laboratory settings can feel unfamiliar or uncomfortable to participants. Being observed in an unfamiliar setting may influence their behavior, introducing bias into the collected data and making it harder to distinguish natural decision-making from responses to the experimental setting itself.

CPAX aims to address this challenge by placing participants in a virtual environment inspired by familiar everyday spaces, such as subway stations. The goal is to help participants feel more comfortable and maintain a more neutral state of mind while navigating and making decisions.

By combining a familiar environmental context with controlled navigation tasks and automated behavioral data collection, CPAX is designed to reduce the potential influence of the laboratory setting while capturing route choices, traversal time, and decision time. Whether this approach reduces bias is a question for further empirical validation.

## Key Features

- Three selectable maze entrances and a repeatable navigation workflow.
- Node-based route tracking using 22 predefined weighted path segments.
- Separate timers for traversal and decision-making.
- Timestamped behavioral records and completion status.
- Configurable scoring system starting at 100 points.
- One-way corridor restrictions and replay/reset functionality.
- Local CSV export for desktop and Unity Editor sessions.
- WebGL JSON serialization and HTTP POST integration (work in progress).

## System Flow

```mermaid
flowchart TD
    A["Start room"] --> B["Choose one of three entrances"]
    B --> C["Teleport to selected entrance"]
    C --> D["Start node: begin score timer"]
    D --> E["Navigate maze"]
    E --> F{"Node type"}
    F -->|"Normal"| G["Record valid path or finish active decision"]
    G --> E
    F -->|"Blue"| H["Begin decision timer"]
    H --> E
    F -->|"Red"| I["Finalize playthrough and score"]
    I --> J{"Build platform"}
    J -->|"Desktop / Editor"| K["Export local CSV"]
    J -->|"WebGL"| L["Serialize playthrough to JSON (WIP)"]
    L --> M{"Test mode?"}
    M -->|"Yes"| N["Log JSON for inspection"]
    M -->|"No"| O["Planned HTTP POST to backend (WIP)"]
    K --> P["Completed run: reset available"]
    N --> P
    O --> P
    P --> Q["Reset blockers and return to start room"]
    Q --> A
```

The reset mechanism is independent of the success of a network request; the diagram summarizes the normal completed-run workflow.

## Technical Implementation

The project uses C# components to separate navigation events, research data collection, scoring, teleportation, and export.

| Component | Responsibility |
| --- | --- |
| [PathManager](Assets/Script/PathManager.cs) | Registers weighted paths, tracks route segments and decisions, and manages playthrough records. |
| [PathNode](Assets/Script/PathNode.cs) | Detects player trigger events and handles normal, Start, Blue, and Red nodes. |
| [PlayerScoreManager](Assets/Script/PlayerScoreManager.cs) | Calculates a time-based score and displays the final result. |
| [PlayerRespawnManager](Assets/Script/PlayerRespawnManager.cs) | Manages teleportation between the start room and maze entrances. |
| [EntranceTeleportNode](Assets/Script/EntranceTeleportNode.cs) | Connects entrance selection triggers to the teleportation system. |
| [ResetNode](Assets/Script/ResetNode.cs) | Enables replay after a completed run. |
| [PlaythroughUploadData](Assets/Script/PlaythroughUploadData.cs) | Defines serializable data models for structured uploads. |
| [PlaythroughUploader](Assets/Script/PlaythroughUploader.cs) | Prepares JSON payloads and implements preliminary HTTP POST logic (work in progress). |

### Node-based navigation

The environment is represented in software as a directed network of predefined paths. A dictionary maps pairs of node identifiers to path definitions and weights.

- **Start nodes:** initiate scoring.
- **Normal nodes:** mark path boundaries and end active decision timers.
- **Blue nodes:** initiate decision timing.
- **Red nodes:** finalize the playthrough and score.

Normal corridor nodes can activate backward-blocking colliders after a participant passes through them. These restrictions are reset for subsequent runs.

## Data Collection Pipeline

The system captures behavioral measurements automatically during navigation.

| Measurement | Description |
| --- | --- |
| Route order | Ordered list of recorded path segments. |
| Travel time | Duration of each recorded traversal segment. |
| Decision time | Duration from entering a Blue node to reaching the next normal node. |
| Timestamps | Real-world node event timestamps with millisecond formatting. |
| Path weight | Predefined numerical weight associated with a route segment. |
| Playthrough summary | Total weight, travel duration, decision duration, and completion status. |

### Local export and browser upload

Desktop and Unity Editor sessions export a timestamped CSV file with 19 columns and separate Path, Decision, and Summary records. The local workflow also includes logic for preserving completed records from unfinished runs when the application quits.

### WebGL and backend integration (Work in Progress)

The goal of the browser-based data pipeline is to serialize completed playthroughs into structured JSON payloads and send them to a backend through an HTTP POST request. These payloads include session identifiers, path and decision records, and summary measurements.

The current implementation includes JSON serialization, preliminary HTTP POST logic using UnityWebRequest, and optional Bearer authentication. Test mode logs the generated JSON without sending a network request. Backend configuration, integration, and end-to-end validation are still in progress.

## Development and Technical Challenges

My work on CPAX focuses on connecting interactive navigation with structured research data collection. The implementation addresses several practical engineering challenges:

- **Separating movement from decisions:** independent timing state distinguishes path traversal from time spent choosing the next route.
- **Supporting repeated experiments:** teleportation, temporary state clearing, and collider resets prepare the environment for subsequent playthroughs.
- **Maintaining structured records:** dedicated data classes and CSV escaping help organize navigation events into usable records.
- **Supporting different platforms:** conditional compilation separates desktop CSV output from WebGL upload preparation.

## Project Gallery

<table>
  <tr>
    <td width="50%"><img src="docs/images/cpax-entrance.png" alt="Entrance selection area"><br><strong>Entrance selection</strong><br>Starting area where participants choose a maze entrance.</td>
    <td width="50%"><img src="docs/images/cpax-open-area.png" alt="Subway interior"><br><strong>Interior navigation area</strong><br>Subway-inspired open space with signage and environmental details.</td>
  </tr>
</table>

![Subway train and platform](docs/images/cpax-subway-platform.png)

*Subway platform scene viewed from the participant's perspective.*

## Research Outcome

The broader CPAX research project resulted in a first-author poster accepted at **SIGGRAPH Asia 2026**.

**Poster title:** *Cognitive Pathway Accessibility Xtreme (CPAX): A Real-Time Interactive 3D Environment for Capturing Decision-Making Behavior*

CPAX is a collaborative research effort. The subway implementation presented here illustrates the software architecture and behavioral data collection components of the project.

## Future Work

- Validate timing and exported records across additional navigation scenarios.
- Complete and test the browser-to-server integration.
- Improve error handling and support for interrupted browser sessions.
- Extend the data analysis workflow and refine participant-facing interactions.

---

**Technologies:** Unity, C#, WebGL, JSON, CSV, UnityWebRequest, TextMesh Pro
