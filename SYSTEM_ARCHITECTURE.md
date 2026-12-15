# ExitSense AI – System Architecture

## 1. Architecture Overview

ExitSense AI follows a mobile-first architecture where the smartphone performs the primary sensing, inference, navigation and emergency interaction tasks.

The system is divided into four main modules:

1. CrowdSense – AI-based visual awareness.
2. SafeRoute – Venue-based navigation.
3. VoiceGuard – Emergency voice interaction.
4. RescueVoice AI – Trusted-contact communication.

## 2. High-Level Architecture Diagram

```mermaid
flowchart TD
    A[User] --> B[ExitSense Android Application]

    B --> C[CrowdSense]
    B --> D[SafeRoute]
    B --> E[VoiceGuard]

    subgraph AI["On-Device AI Processing"]
        C --> F[CameraX]
        F --> G[Person Detection Model]
        G --> H[Visible Crowd Density Estimator]
    end

    subgraph NAV["Navigation Engine"]
        D --> I[Venue Map]
        I --> J[Current Zone Selection]
        J --> K[Dijkstra / A* Route Engine]
        K --> L[Mapped Exit Guidance]
    end

    subgraph SOS["Emergency Communication"]
        E --> M[Speech Recognition]
        M --> N[SOS State Manager]
        N --> O[User Consent]
        O --> P[RescueVoice AI]
    end

    P --> Q[Optional FastAPI Backend]
    Q --> R[Consented Test Contact]

    H --> S[Mobile User Interface]
    L --> S
    N --> S
```

## 3. CrowdSense – Computer Vision Pipeline

CrowdSense uses the smartphone camera to observe the visible surroundings.

### Processing Flow

1. CameraX captures frames.
2. Frames are passed to a lightweight person-detection model.
3. The model identifies visible persons.
4. The system counts detections.
5. A configurable threshold maps the count to a coarse density label.
6. The result is displayed on the mobile screen.

### Example Output

| Detection Result | Display |
|---|---|
| Lower visible count | Low |
| Medium visible count | Moderate |
| Higher visible count | High |

These labels are illustrative and require calibration and testing.

**Important limitation:** CrowdSense estimates visible-frame density. It does not measure the entire venue, predict stampedes or guarantee that an area is safe.

## 4. SafeRoute – Intelligent Exit Navigation

SafeRoute uses a preloaded venue map represented as a graph.

### Graph Components

- Nodes: entrances, exits, junctions and venue zones.
- Edges: walkable paths connecting nodes.
- Edge properties: distance, accessibility information and manually assigned availability.

### Routing Algorithm

Dijkstra's algorithm or A* can calculate a route between the user's selected zone and an available exit.

### Example

```text
User Location: Zone A

Available Routes:
Zone A → Corridor 1 → Exit 1
Zone A → Corridor 2 → Exit 2

If Corridor 1 is marked unavailable:

Zone A → Corridor 2 → Exit 2
```

The initial prototype will use manual zone selection because indoor GPS can be unreliable.

## 5. VoiceGuard – Emergency Interaction

VoiceGuard provides voice-based and touch-based SOS activation.

### Proposed Capabilities

- Voice command recognition.
- Hindi and English feedback, depending on device support.
- Large emergency activation button.
- Audible SOS confirmation.
- Cancel and end controls.

### SOS State Management

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> ACTIVATION_PENDING
    ACTIVATION_PENDING --> SOS_ACTIVE
    ACTIVATION_PENDING --> CANCELLED
    SOS_ACTIVE --> CONTACT_WORKFLOW
    SOS_ACTIVE --> CANCELLED
    CONTACT_WORKFLOW --> COMPLETED
    CONTACT_WORKFLOW --> CANCELLED
```

## 6. RescueVoice AI – Communication Workflow

RescueVoice AI prepares a structured incident summary for a user-selected trusted contact.

### Permitted Information

- SOS activation status.
- User-approved location or selected venue zone.
- User-approved identity details, if provided.
- Optional message entered by the user.
- Device-generated timestamp.

The AI must identify itself as an AI assistant. It must not impersonate the user or invent incident details.

For the prototype, the communication flow will be simulated or tested only with a consenting contact.

## 7. Data Privacy Architecture

| Component | Processing Approach |
|---|---|
| Camera frames | On-device inference where practical |
| Person detection | On-device AI |
| Crowd-density result | Session-based |
| Venue map | Local JSON / SQLite |
| Voice commands | Device speech services where available |
| SOS details | Minimal structured event data |
| Trusted contacts | Explicit user permission and secure storage |

## 8. Failure Handling

- Camera permission denied: show an explanation and keep other modules accessible.
- AI model unavailable: display that crowd estimation is unavailable.
- Internet unavailable: keep local routing operational.
- Indoor location uncertain: request manual zone selection.
- Speech recognition unavailable: retain tap-based SOS.
- No route available: clearly communicate that no mapped route is available.

## 9. Proposed Technology Stack

| Layer | Technology |
|---|---|
| Android Application | Kotlin |
| Camera Integration | CameraX |
| Computer Vision | Lightweight YOLO-family model |
| Model Runtime | LiteRT / TensorFlow Lite |
| Navigation | Dijkstra / A* |
| Voice | SpeechRecognizer / TextToSpeech |
| Backend | Python / FastAPI |
| Local Storage | SQLite / JSON |
| Optional Cloud | Firebase / PostgreSQL |

**Architecture principle:** Critical mobile functionality should remain available locally wherever possible.
