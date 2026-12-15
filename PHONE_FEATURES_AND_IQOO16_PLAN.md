# ExitSense AI – Phone-Centric Innovation and iQOO 16 Integration

## 1. Why Smartphone Integration Matters

According to the iQOO Builders Cup scoring information shared in the competition portal screenshot, 60 out of 100 final-round points are allocated to the working solution and its phone capabilities.

| Evaluation Criterion | Marks |
|---|---:|
| Working solution on the iQOO 16 | 30 |
| Use of AI and the phone | 20 |
| HackTracker performance and integrity | 10 |
| Innovation and track fit | 15 |
| Business viability | 15 |
| Pitch | 10 |
| **Total** | **100** |

This makes real device integration a core engineering priority.

## 2. Smartphone Hardware Utilisation

ExitSense AI is designed to use multiple smartphone capabilities.

| Smartphone Capability | Application |
|---|---|
| Rear Camera | Real-time visual input for CrowdSense |
| On-device Processor | AI model inference |
| Microphone | Voice-based SOS activation |
| Speaker | Spoken emergency and navigation feedback |
| Touchscreen | Emergency controls and map interaction |
| GPS / Location | Location context where reliable |
| Accelerometer | Potential future interaction features |
| Internet Connectivity | Optional trusted-contact communication |

## 3. AI on the Device

The computer-vision pipeline is designed to run on the smartphone using a lightweight person-detection model.

### Proposed Workflow

```text
Camera Input
     |
     v
Frame Processing
     |
     v
On-Device AI Model
     |
     v
Person Detection
     |
     v
Visible Person Count
     |
     v
Coarse Density Classification
     |
     v
Mobile UI
```

The model and runtime will be selected based on actual device compatibility and measured performance.

## 4. iQOO 16 Integration Strategy

The final prototype should be installed and tested on the actual iQOO 16 device.

### Device Validation Checklist

- [ ] Install the Android application on iQOO 16.
- [ ] Verify camera permission and live camera preview.
- [ ] Verify on-device model compatibility.
- [ ] Test person detection using live camera input.
- [ ] Test microphone and voice recognition.
- [ ] Test Hindi and English spoken feedback where supported.
- [ ] Test venue map and alternate route calculation.
- [ ] Test SOS activation and cancellation.
- [ ] Test simulated trusted-contact workflow.
- [ ] Record actual device performance.
- [ ] Capture a continuous physical-device demo.

Do not assume hardware specifications or performance. Record them from the actual test device.

## 5. Proposed Live Demonstration

### Demo Scenario: Crowded College Festival

**Step 1 – Launch**

Open ExitSense AI on the iQOO 16.

**Step 2 – CrowdSense**

Open the camera module and demonstrate person detection with a visible-frame density estimate.

**Step 3 – SafeRoute**

Open the venue map and manually select the current zone.

**Step 4 – Route Recalculation**

Mark a sample corridor unavailable and demonstrate an alternate mapped exit route.

**Step 5 – VoiceGuard**

Activate SOS using voice or the touchscreen.

**Step 6 – RescueVoice AI**

Demonstrate an AI-disclosed simulated call containing only authorised incident information.

**Step 7 – Safety Controls**

Demonstrate the ability to cancel or end the SOS workflow.

## 6. Performance Benchmark Plan

Actual results must be measured on the physical device.

| Metric | Measurement Method |
|---|---|
| Application startup | Time from launch to usable screen |
| AI inference latency | Average and p95 inference time |
| Detection consistency | Repeated tests under different conditions |
| Route calculation | Time required to calculate a route |
| Voice recognition | Successful activations divided by attempts |
| SOS reliability | Successful activation and cancellation tests |
| Battery impact | Battery change during a fixed-duration test |
| Thermal behaviour | Observe device temperature warnings and throttling |

**Current status:** All benchmark values are pending physical-device testing.

## 7. Performance and Integrity

To ensure a credible prototype:

- Use real device demonstrations.
- Record actual model and runtime versions.
- Maintain development and test logs.
- Report measured performance without inventing metrics.
- Clearly distinguish simulated workflows from live integrations.
- Document known limitations and failed tests.

## 8. Future Enhancements

Potential future development includes:
- Improved venue-map preparation.
- More robust indoor positioning.
- Accessibility-aware route selection.
- Additional language support.
- Further optimisation of on-device AI.

These enhancements are future possibilities, not current implementation claims.
