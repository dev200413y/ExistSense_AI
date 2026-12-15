# ExitSense AI – MVP Roadmap and Validation Strategy

## 1. MVP Objective

Build a functional smartphone prototype that demonstrates the complete ExitSense AI workflow in one prepared demo venue.

The objective is to demonstrate working integration rather than simply presenting multiple independent AI features.

## 2. Development Roadmap

### Phase 1 – Android Application Foundation

- Create the Android project using Kotlin.
- Build the main navigation interface.
- Create CrowdSense, SafeRoute and SOS screens.
- Implement runtime permission handling.

**Expected outcome:** Functional Android application shell.

### Phase 2 – CrowdSense Integration

- Integrate CameraX.
- Select and integrate a lightweight person-detection model.
- Implement on-device inference.
- Count visible person detections.
- Add configurable density labels.

**Expected outcome:** Live camera-based crowd-density estimation.

### Phase 3 – SafeRoute Development

- Create a sample venue map.
- Define zones, entrances, exits and corridors.
- Implement graph-based routing.
- Add manual current-zone selection.
- Add a blocked-path simulation.

**Expected outcome:** Functional alternate exit navigation.

### Phase 4 – VoiceGuard and RescueVoice AI

- Implement tap-based SOS.
- Add voice activation.
- Add Hindi/English spoken feedback where supported.
- Implement SOS state management.
- Add cancel and end controls.
- Create structured incident summaries.
- Implement a simulated or consented trusted-contact workflow.

**Expected outcome:** Complete emergency communication demonstration.

### Phase 5 – iQOO 16 Testing

- Install the application on the actual device.
- Verify camera and microphone functionality.
- Test on-device AI inference.
- Measure application performance.
- Test the complete user journey.
- Record the physical-device demonstration.

**Expected outcome:** A validated competition demonstration on the target phone.

## 3. Functional Validation Plan

| Test | Expected Result |
|---|---|
| Camera permission granted | Camera preview works |
| Camera permission denied | Clear fallback message |
| Person detection | Visible detections are processed |
| Density estimation | Coarse density label is displayed |
| Venue zone selection | Selected zone is reflected in the route |
| Route calculation | Valid path to an available mapped exit |
| Corridor unavailable | Route recalculates where an alternative exists |
| Voice activation | Supported SOS command is recognised |
| Tap SOS | Emergency workflow activates |
| SOS cancellation | Workflow can be cancelled |
| Internet disabled | Local venue routing remains available |
| Contact workflow | AI disclosure and authorised details are shown |

## 4. Competition Scoring Alignment

### Working Solution on iQOO 16 – 30 Marks

Priority:
- Complete Android application.
- Real camera integration.
- On-device AI.
- Working route guidance.
- Functional SOS workflow.
- Physical-device demonstration.

### Use of AI and the Phone – 20 Marks

Priority:
- Computer vision.
- On-device inference.
- Microphone and voice interaction.
- Spoken feedback.
- Touchscreen-based emergency interaction.

### HackTracker Performance and Integrity – 10 Marks

Priority:
- Reproducible testing.
- Actual performance measurements.
- Build and test records.
- Honest implementation status.
- Real device demonstration.

### Innovation and Track Fit – 15 Marks

The core innovation is the integration of crowd awareness, mapped exit navigation and emergency communication into one smartphone-first experience.

### Business Viability – 15 Marks

Potential initial customers:
- College campuses.
- Event organisers.
- Exhibition venues.
- Festival organisers.
- Large public gathering operators.

### Pitch – 10 Marks

The pitch should demonstrate the real mobile workflow, explain the technical architecture and communicate the practical value and limitations.

## 5. Business Model Hypotheses

### B2B Event Licensing

Event organisers could pay for venue-specific configuration and deployment.

### Institutional Subscription

Colleges and campuses could maintain venue maps and provide access to event visitors.

### Event Safety Integration

Organisers could configure exits, help points and approved communication workflows.

These are proposed business models requiring customer interviews and pilot validation.

## 6. Risk and Mitigation

| Risk | Mitigation |
|---|---|
| Incorrect crowd estimation | Communicate uncertainty and limitations |
| Indoor GPS inaccuracy | Manual zone selection |
| AI model latency | Lightweight on-device model |
| Accidental SOS | Confirmation and cancellation controls |
| Network failure | Local map and routing |
| Incorrect AI communication | Structured verified information only |
| Privacy concerns | Minimal data retention and no facial recognition |

## 7. Evidence and Deliverables

The GitHub repository should progressively include:

- System architecture diagram.
- Android application source code.
- Screenshots of working modules.
- Model integration details.
- Sample venue map.
- Physical-device demonstration video.
- Performance benchmark results.
- Testing records.
- Known limitations.

## 8. Long-Term Vision

ExitSense AI aims to become a smartphone-first personal safety platform for crowded public environments.

The long-term vision is to make emergency awareness, navigation and communication more accessible through everyday mobile devices.

**ExitSense AI – Your smartphone, a smarter companion in crowded spaces.**
