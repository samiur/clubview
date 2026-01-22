# ClubView
## Product Requirements Document

**iPhone-Based Golf Swing Analyzer**
*Club Metrics + Ball Data from 240fps Video*

---

| Field | Value |
|-------|-------|
| **Version** | 1.0 |
| **Date** | January 21, 2026 |
| **Author** | Samiur Rahman |
| **Status** | Draft |

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Target User & Use Cases](#2-target-user--use-cases)
3. [Physical Setup Requirements](#3-physical-setup-requirements)
4. [Metrics Overview](#4-metrics-overview)
5. [Feature Specifications](#5-feature-specifications)
6. [Technical Architecture](#6-technical-architecture)
7. [Computer Vision Pipeline](#7-computer-vision-pipeline)
8. [User Interface Specifications](#8-user-interface-specifications)
9. [Risks & Mitigations](#9-risks--mitigations)
10. [Development Phases & Timeline](#10-development-phases--timeline)
11. [Appendix](#11-appendix)

---

## 1. Executive Summary

### 1.1 Product Vision

ClubView is an iOS application that transforms an iPhone 16 Pro into a comprehensive swing analyzer, providing real-time club delivery metrics AND ball launch data using only the device's 240fps slow-motion camera. By leveraging overhead camera positioning and on-device machine learning, ClubView delivers professional-grade metrics without additional hardware investment.

### 1.2 Problem Statement

Current launch monitor options present tradeoffs:

| Solution | Club Data | Ball Data | Cost |
|----------|-----------|-----------|------|
| GC2 (no HMT) | ❌ | ✅ Full | $5,000 |
| GC2 + HMT | ✅ | ✅ Full | $8,000-10,000 |
| Mevo+ | ⚠️ Limited | ⚠️ Limited | $2,000 |
| Garmin R10 | ⚠️ Limited | ⚠️ Limited | $600 |
| **ClubView** | ✅ Full | ⚠️ Partial | $0 (iPhone only) |

Golfers with existing launch monitors (like GC2) lack affordable club data. Golfers without launch monitors lack any objective swing feedback. ClubView addresses both by providing club metrics to supplement existing setups, OR standalone ball data for those without other devices.

### 1.3 Solution

ClubView uses overhead/angled camera positioning and computer vision to track both club head AND ball through impact, delivering:

**Club Metrics (Primary Focus):**
- Club head speed (mph)
- Club path (degrees)
- Face angle at impact (degrees)
- Face-to-path relationship
- Low point location (inches)
- Attack angle (estimated)
- Dynamic loft (estimated)

**Ball Metrics (Secondary - No Spin):**
- Ball speed (mph)
- Smash factor (ball speed / club speed)
- Launch direction (degrees left/right)
- Launch angle (degrees up) — estimated
- Carry distance (calculated from physics model)

**Review Features:**
- Slow-motion replay with overlays
- Session history and trends

### 1.4 Success Metrics

| Metric | Target | Measurement Method |
|--------|--------|-------------------|
| Club detection rate | ≥95% of swings | Automated testing |
| Ball detection rate | ≥90% of swings | Automated testing |
| Club speed accuracy | ±3 mph vs radar | Comparison to GC2/TrackMan |
| Ball speed accuracy | ±2 mph vs radar | Comparison to GC2/TrackMan |
| Path/face accuracy | ±2° vs TrackMan | Validation study |
| Launch direction accuracy | ±1.5° | Validation study |
| Impact-to-display latency | <500ms | Instrumentation |
| False trigger rate | <2% per session | User testing |
| Session reliability | >98% uptime | Crash analytics |

---

## 2. Target User & Use Cases

### 2.1 Primary User Personas

**Persona A: Launch Monitor Owner**
- Has GC2, SkyTrak, or similar ball-tracking device
- Wants club data to understand swing mechanics
- Willing to invest setup time for practice utility
- Use case: Supplement existing ball data with club metrics

**Persona B: Serious Amateur Without Launch Monitor**
- Practices regularly at range or home
- Wants objective feedback beyond feel
- Budget-conscious, can't justify $2,000+ device
- Use case: Standalone swing analyzer with ball speed/carry estimates

### 2.2 Use Cases

#### UC-1: Range Practice with Full Feedback (Persona A)
User sets up ClubView alongside their GC2. After each swing:
- GC2 provides: ball speed, spin, launch angle (accurate)
- ClubView provides: club speed, path, face angle, low point
- User correlates club delivery with ball flight

#### UC-2: Standalone Practice Session (Persona B)
User without launch monitor sets up ClubView at range:
- ClubView provides: club speed, path, face + ball speed, launch direction
- Carry distance estimated via physics model
- User gets actionable feedback without other hardware

#### UC-3: Swing Change Validation
User working on specific change (e.g., reducing out-to-in path):
- ClubView tracks path trends over session
- Objective feedback confirms if change is working
- Before/after comparison across sessions

#### UC-4: Slow-Motion Swing Review
User reviews 240fps footage with metric overlays:
- See exact club and ball positions through impact
- Overlay shows path line, face angle, ball launch
- Share clips with instructor for remote lessons

#### UC-5: Low Point Training
User practicing ball-first contact with irons:
- ClubView shows low point relative to ball
- Immediate feedback on strike quality
- Track improvement over session

#### UC-6: Smash Factor Optimization
User wants to maximize energy transfer:
- ClubView shows club speed AND ball speed
- Smash factor calculated per shot
- Identify swings with best efficiency

### 2.3 Out of Scope (v1)

- Spin rate measurement (requires >1000fps or radar)
- Spin axis / curve prediction from spin
- GSPro or simulator integration
- Multi-camera setups
- Real-time video streaming
- Social/sharing features
- Shot shape prediction (without spin data)
- Putting analysis

---

## 3. Physical Setup Requirements

### 3.1 Camera Positioning

The iPhone is mounted overhead or at a steep angle (45-60° from horizontal) looking down at the impact zone.

```
                    📱 iPhone 16 Pro
                    mounted 3-4ft above
                    angled 45-60° down
                         │
                         ▼
    ┌──────────────────────────────────────┐
    │         CALIBRATION MAT              │
    │   ●                              ●   │  ← Corner markers
    │                                      │
    │      ─ ─ ─ ─ ○ ─ ─ ─ ─ ▶           │  ← Target line + ball
    │                                      │
    │   ●                              ●   │
    └──────────────────────────────────────┘

    Golfer stands here (camera slightly toward target)
```

**Mounting Requirements:**
- Height: 3-4 feet above ground level
- Angle: 45-60° downward, aimed at ball position
- Position: Slightly toward target to minimize golfer shadow
- Stability: Rigid mount essential — no vibration or sway
- Field of view: Must capture ball for 3-4 frames after impact (~6-8 inches of travel)

**Recommended Mount Options:**
- Overhead boom arm with phone clamp
- Heavy-duty tripod with horizontal arm extension
- C-stand with grip head (photography equipment)
- Fixed mounting bracket for permanent installations

### 3.2 Club Face Markers

Two high-contrast markers on the club face enable face angle detection:

```
┌─────────────────┐
│  ●           ●  │  ← White reflective dots (0.5" diameter)
│  (heel)   (toe) │     ~1.5" apart
│                 │
│   [club face]   │
└─────────────────┘
```

**Specifications:**
- Material: White reflective dots or tape (0.5" diameter)
- Placement: Heel and toe positions on club face
- Spacing: Approximately 1.5" apart
- Purpose: Line between dots defines face orientation
- Alternative: Single white tape strip along leading edge (less accurate)

### 3.3 Ball Requirements

For reliable ball tracking:
- **Recommended:** High-visibility ball (yellow, orange) OR white ball with single colored dot
- **Alternative:** Standard white ball (works but lower detection confidence)
- Ball must be stationary at known position before swing
- Ball marker on calibration mat indicates expected position

### 3.4 Calibration Mat

A calibration reference provides coordinate system and scale:

```
●━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━●
┃                                      ┃
┃         TARGET LINE                  ┃  Known dimensions
┃    ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ▶       ┃  (e.g., 12" x 18")
┃              ○ Ball position         ┃
┃                                      ┃
●━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━●

Corner markers (dots or ArUco) for detection
```

**Specifications:**
- Size: Minimum 12" x 18" (larger preferred for ball tracking)
- Markers: Four high-contrast corners
- Features: Target line indicator, ball position marker
- Material: Non-reflective surface to reduce glare
- Optional: Grid lines for visual reference

### 3.5 Lighting Requirements

- **Outdoor:** Direct sunlight acceptable; position to avoid shooting into sun
- **Indoor:** Bright, even lighting on impact zone (minimum 500 lux)
- **Critical:** Minimize shadows across calibration mat and ball position
- **Camera settings:** Auto-exposure should be locked during session
- **Tip:** Reflective markers work well in varied lighting

### 3.6 Setup Checklist

- [ ] iPhone mounted 3-4ft above, angled 45-60° down
- [ ] Mount is stable (no wobble)
- [ ] Calibration mat placed in hitting area
- [ ] All four corner markers visible in frame
- [ ] Ball position marker visible
- [ ] Club face markers applied (heel and toe dots)
- [ ] Ball placed on position marker
- [ ] Lighting adequate, minimal shadows
- [ ] Test swing recorded and markers visible in playback

---

## 4. Metrics Overview

### 4.1 Club Metrics

| Metric | Description | Accuracy Target | Method |
|--------|-------------|-----------------|--------|
| **Club Head Speed** | Velocity of club head at impact | ±3 mph | Distance/time over 3+ frames |
| **Club Path** | Horizontal direction of club movement relative to target line | ±2° | Velocity vector at impact |
| **Face Angle** | Orientation of club face relative to target line | ±2° | Marker orientation at impact |
| **Face to Path** | Difference between face angle and club path (determines curve) | ±2° | Calculated |
| **Low Point** | Position where club reaches lowest point relative to ball | ±0.5" | Minimum height frame |
| **Attack Angle** | Vertical angle of approach (estimated from overhead) | ±3° | Marker size change (lower confidence) |
| **Dynamic Loft** | Face angle in vertical plane (estimated) | ±4° | Derived from attack angle + static loft |

### 4.2 Ball Metrics

| Metric | Description | Accuracy Target | Method |
|--------|-------------|-----------------|--------|
| **Ball Speed** | Velocity of ball immediately after impact | ±2 mph | Distance/time over 3-4 frames |
| **Smash Factor** | Ratio of ball speed to club speed (energy transfer efficiency) | ±0.02 | Calculated |
| **Launch Direction** | Horizontal angle of ball relative to target line | ±1.5° | Ball velocity vector |
| **Launch Angle** | Vertical angle of ball (estimated) | ±3° | Ball size change / position delta (lower confidence) |
| **Carry Distance** | Estimated carry based on ball speed + launch | ±10 yards | Physics model (no spin) |

### 4.3 Metrics NOT Provided (v1)

| Metric | Why Not | Alternative |
|--------|---------|-------------|
| Spin Rate | Requires >1000fps or radar | Use GC2/launch monitor |
| Spin Axis | Same as above | Use GC2/launch monitor |
| Total Distance | Requires spin for roll calculation | Carry only |
| Shot Shape | Requires spin data | Infer from face-to-path |
| Apex Height | Requires full trajectory | N/A |

### 4.4 Metric Relationships

Understanding how metrics relate helps users interpret data:

```
Club Delivery                    Ball Flight
─────────────                    ───────────
Club Speed ──────────────────────▶ Ball Speed (via smash factor)

Club Path ───┐                 ┌─▶ Launch Direction (mostly face angle)
             ├─ Face to Path ──┤
Face Angle ──┘                 └─▶ Curve (face to path determines)

Attack Angle ────────────────────▶ Launch Angle (+ loft)

Low Point ───────────────────────▶ Strike Quality
```

**Key relationships:**
- Ball starts ~75-85% toward face angle, ~15-25% toward path (driver)
- Smash factor: Driver ~1.45-1.50, Irons ~1.30-1.40
- Face to path: Positive = fade/slice spin, Negative = draw/hook spin

---

## 5. Feature Specifications

### 5.1 Core Features (MVP)

#### F-1: Continuous Capture with Audio Trigger

**Description:** App maintains rolling buffer of 240fps video. Impact sound triggers frame extraction and analysis.

**Acceptance Criteria:**
- 240fps capture runs continuously during active session
- Audio spike detection triggers within 10ms of impact
- Extracts frames from t-60ms to t+60ms (~29 frames)
- Captures ball in frame for minimum 3-4 frames post-impact
- Debounces triggers (2-second minimum between swings)
- False positive rate <2% in normal conditions
- Visual indicator when system is "ready"

**Technical Notes:**
- Use AVCaptureSession with 240fps preset
- Rolling buffer holds ~300 frames (1.25 seconds)
- Audio detection via AVAudioEngine with FFT analysis
- Impact signature: 2-5kHz spike above threshold

---

#### F-2: Calibration System

**Description:** One-time setup establishes coordinate system, scale, and ball position from calibration mat markers.

**Acceptance Criteria:**
- Detects four corner markers automatically
- Computes pixels-per-inch scale factor
- Establishes target line direction (0° reference)
- Records expected ball position
- Stores calibration for session duration
- Alerts user if calibration is lost (camera moved, markers obscured)
- Re-calibration takes <10 seconds

**Calibration Data Stored:**
```
CalibrationData {
  cornerPositions: [Point; 4]      // pixel coordinates
  pixelsPerInch: Float             // scale factor
  targetLineAngle: Float           // rotation from horizontal
  ballPosition: Point              // expected ball center
  homographyMatrix: Matrix3x3      // perspective correction
  timestamp: Date
}
```

---

#### F-3: Club Head Tracking

**Description:** Computer vision detects and tracks club face markers through impact zone.

**Acceptance Criteria:**
- Detects club markers in ≥95% of properly-lit swings
- Tracks position across minimum 3 frames through impact
- Extracts center position (x, y) and rotation per frame
- Processing completes within 200ms of frame extraction
- Confidence score indicates detection quality
- Handles partial occlusion gracefully

**Output Per Frame:**
```
ClubFrameData {
  timestamp: Double               // seconds, high precision
  centerX: Float                  // inches from ball (target line axis)
  centerY: Float                  // inches from ball (perpendicular)
  faceAngle: Float               // degrees, 0 = square
  markerConfidence: Float        // 0-1 detection quality
}
```

---

#### F-4: Ball Tracking

**Description:** Computer vision detects and tracks ball position from impact through first 3-4 frames of flight.

**Acceptance Criteria:**
- Detects ball in ≥90% of swings
- Tracks ball position for minimum 3 frames post-impact (12.5ms = ~7" of travel at 150mph)
- Extracts center position per frame
- Estimates ball size for launch angle approximation
- Works with white, yellow, or marked balls
- Distinguishes ball from club markers

**Output Per Frame:**
```
BallFrameData {
  timestamp: Double               // seconds
  centerX: Float                  // inches from origin
  centerY: Float                  // inches from origin
  apparentDiameter: Float        // pixels (for height estimation)
  confidence: Float              // 0-1
}
```

---

#### F-5: Metric Calculation

**Description:** Computes swing metrics from tracked club and ball positions.

**Club Metrics Calculated:**
- Club head speed (mph) — from frame-to-frame displacement
- Club path (degrees) — velocity vector at impact
- Face angle (degrees) — marker orientation at impact
- Face to path (degrees) — derived
- Low point (inches) — minimum position frame
- Attack angle (degrees) — estimated from marker size
- Dynamic loft (degrees) — derived estimate

**Ball Metrics Calculated:**
- Ball speed (mph) — from frame-to-frame displacement
- Smash factor — ball speed / club speed
- Launch direction (degrees) — ball velocity vector
- Launch angle (degrees) — estimated from ball size/position
- Carry distance (yards) — physics model

**Output:**
```
SwingMetrics {
  // Club metrics
  clubHeadSpeedMph: Float
  clubPathDegrees: Float          // - = out-to-in, + = in-to-out
  faceAngleDegrees: Float         // - = closed, + = open
  faceToPathDegrees: Float        // - = draw, + = fade
  lowPointInches: Float           // - = before ball
  attackAngleDegrees: Float       // - = down, + = up
  dynamicLoftDegrees: Float       // estimated

  // Ball metrics
  ballSpeedMph: Float
  smashFactor: Float
  launchDirectionDegrees: Float   // - = left, + = right
  launchAngleDegrees: Float       // estimated
  carryDistanceYards: Float       // calculated

  // Quality indicators
  clubConfidence: Float           // 0-1
  ballConfidence: Float           // 0-1
  overallConfidence: Float        // 0-1
}
```

---

#### F-6: Results Display

**Description:** Large, readable metric display appears immediately after each swing.

**Acceptance Criteria:**
- Metrics appear within 500ms of impact
- Primary metrics prominently displayed (club speed, ball speed, smash)
- Secondary metrics accessible (path, face, launch direction)
- Color coding indicates values:
  - Green: neutral/optimal
  - Blue: draw bias
  - Orange: fade bias
  - Yellow: lower confidence
- Confidence indicator shows detection quality
- Clear distinction between measured vs estimated metrics
- Tap any metric for explanation

**Layout (Primary View):**
```
┌─────────────────────────────────────────┐
│                                         │
│         CLUB: 94.2 mph                  │  ← Large, primary
│         BALL: 138.5 mph                 │
│         SMASH: 1.47                     │
│                                         │
│  ┌─────────────┐  ┌─────────────────┐  │
│  │ Path: +2.3° │  │ Face: +1.1°     │  │  ← Secondary
│  │ (in-to-out) │  │ (slightly open) │  │
│  └─────────────┘  └─────────────────┘  │
│                                         │
│  ┌─────────────┐  ┌─────────────────┐  │
│  │ Launch: 12° │  │ Carry: ~245 yds │  │  ← Ball data
│  │ Dir: -1.5°  │  │ (estimated)     │  │
│  └─────────────┘  └─────────────────┘  │
│                                         │
│  Low Point: 0.8" before ball           │
│                                         │
│     [View Replay]    [Next Shot]       │
│                                         │
│  ████████░░ 85% confidence              │
│                                         │
└─────────────────────────────────────────┘
```

---

#### F-7: Slow-Motion Replay

**Description:** Review captured frames as slow-motion video with metric overlays.

**Acceptance Criteria:**
- Playback at adjustable speeds: 1/8x, 1/4x, 1/2x, frame-by-frame
- Overlay shows:
  - Club path line (direction of travel)
  - Face angle indicator (orientation)
  - Ball launch vector
  - Low point marker
- Timeline scrubber with impact frame marked
- Impact frame clearly indicated (flash or marker)
- Toggle overlays on/off
- Pinch to zoom on impact area
- Export clip option (future)

**Overlay Visualization:**
```
        Club path line (blue)
              │
              │    Ball trajectory (green)
              │   /
              ▼  /
    ──────────●───────────▶ Target line
              │\
              │ \ Face angle indicator (orange)
              │
         Low point marker
```

---

#### F-8: Session History

**Description:** Store and review metrics from current and past sessions.

**Acceptance Criteria:**
- Stores last 100 shots per session
- Displays statistics per session:
  - Shot count
  - Averages for all metrics
  - Min/max for key metrics
  - Standard deviation (consistency indicator)
- Visual trend charts:
  - Club path over session
  - Face angle over session
  - Ball speed over session
- Filter by club type (if tracked)
- Compare sessions side-by-side (future)
- Data persisted locally (SQLite)

**Session Summary View:**
```
Session: Jan 21, 2026 - 47 shots

Club Speed:  avg 93.8 mph  (range: 88-97)
Ball Speed:  avg 137.2 mph (range: 128-142)
Smash:       avg 1.46      (range: 1.41-1.50)
Club Path:   avg +1.2°     (range: -2 to +4)
Face Angle:  avg +0.5°     (range: -3 to +3)

[Path Trend Chart]
[Ball Speed Chart]

Tap shot for details...
```

---

### 5.2 Deferred Features (v2+)

| Feature | Description | Target Version |
|---------|-------------|----------------|
| GSPro Integration | Send club + ball data to GSPro via API | v2.0 |
| Dual Camera | Add DTL angle for improved attack angle | v2.0 |
| Custom ML Model | Train model if Vision framework insufficient | v1.x if needed |
| Impact Location | Detect ball contact point on club face | v2.0 |
| Session Export | Export data as CSV/JSON for analysis | v1.1 |
| Instructor Sharing | Share clips with coach | v2.0 |
| Club Selection | Track which club is being used | v1.1 |
| Shot Tagging | Tag shots (good, bad, practice) | v1.1 |
| Carry Calibration | Adjust physics model based on actual results | v1.2 |
| Apple Watch Trigger | Use watch as remote trigger | v2.0 |

---

## 6. Technical Architecture

### 6.1 Technology Stack

| Layer | Technology | Rationale |
|-------|------------|-----------|
| UI Framework | React Native | Existing expertise, iteration speed |
| State Management | Zustand | Lightweight, minimal boilerplate |
| Video Capture | Native Swift (AVFoundation) | 240fps requires native APIs |
| Audio Detection | Native Swift (AVAudioEngine) | Low-latency audio processing |
| Computer Vision | Apple Vision Framework | On-device, no ML training needed |
| ML (if needed) | Core ML + Create ML | On-device inference |
| Native Bridge | Turbo Modules (New Architecture) | Lower latency than legacy bridge |
| Local Storage | SQLite via WatermelonDB | Performant, offline-first |
| Charts | Victory Native | React Native compatible |

### 6.2 Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                        REACT NATIVE LAYER                           │
│                                                                     │
│  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────────────┐│
│  │   Home    │  │Calibration│  │  Session  │  │     Settings      ││
│  │  Screen   │  │  Screen   │  │  Screen   │  │      Screen       ││
│  └─────┬─────┘  └─────┬─────┘  └─────┬─────┘  └─────────┬─────────┘│
│        │              │              │                  │           │
│  ┌─────▼──────────────▼──────────────▼──────────────────▼─────────┐│
│  │                     State Management (Zustand)                  ││
│  │  - Session state    - Shot history    - Calibration data       ││
│  └─────────────────────────────┬───────────────────────────────────┘│
│                                │                                    │
│  ┌───────────┐  ┌──────────────▼───────────────┐  ┌───────────────┐│
│  │  Results  │  │                              │  │    Replay     ││
│  │  Display  │◀─│     Turbo Module Bridge      │──▶   Player     ││
│  └───────────┘  │                              │  └───────────────┘│
│                 └──────────────┬───────────────┘                    │
└────────────────────────────────┼────────────────────────────────────┘
                                 │
┌────────────────────────────────▼────────────────────────────────────┐
│                         NATIVE SWIFT LAYER                          │
│                                                                     │
│  ┌────────────────────────────────────────────────────────────────┐│
│  │                    SwingCaptureManager                          ││
│  │  • AVCaptureSession configured for 240fps                       ││
│  │  • Rolling CMSampleBuffer ring buffer (300 frames = 1.25s)     ││
│  │  • Locked exposure/focus for consistency                        ││
│  │  • Frame timestamps via CMTime (high precision)                 ││
│  └──────────────────────────┬─────────────────────────────────────┘│
│                             │                                       │
│  ┌──────────────────────────▼─────────────────────────────────────┐│
│  │                      ImpactDetector                             ││
│  │  • AVAudioEngine tap on microphone                              ││
│  │  • FFT analysis: detect 2-5kHz spike (impact signature)        ││
│  │  • Amplitude threshold + frequency profile match                ││
│  │  • Debounce: ignore triggers within 2s                          ││
│  │  • Output: timestamp of impact (CMTime)                         ││
│  └──────────────────────────┬─────────────────────────────────────┘│
│                             │                                       │
│  ┌──────────────────────────▼─────────────────────────────────────┐│
│  │                     FrameExtractor                              ││
│  │  • On trigger: extract frames t-60ms to t+60ms (~29 frames)    ││
│  │  • Extended window captures ball flight                         ││
│  │  • Convert CMSampleBuffer → CVPixelBuffer for Vision           ││
│  │  • Store frames for replay                                      ││
│  └──────────────────────────┬─────────────────────────────────────┘│
│                             │                                       │
│  ┌──────────────────────────▼─────────────────────────────────────┐│
│  │                ClubHeadTracker (Vision Framework)               ││
│  │  • Calibration marker detection (VNDetectContoursRequest)      ││
│  │  • Club face marker tracking (contour + filter)                 ││
│  │  • Position + rotation extraction per frame                     ││
│  │  • Output: [ClubFrameData] array                                ││
│  └──────────────────────────┬─────────────────────────────────────┘│
│                             │                                       │
│  ┌──────────────────────────▼─────────────────────────────────────┐│
│  │                  BallTracker (Vision Framework)                 ││
│  │  • Ball detection via color/contrast analysis                   ││
│  │  • Track position frames 0 to +4 (post-impact)                  ││
│  │  • Measure apparent diameter for height estimation              ││
│  │  • Output: [BallFrameData] array                                ││
│  └──────────────────────────┬─────────────────────────────────────┘│
│                             │                                       │
│  ┌──────────────────────────▼─────────────────────────────────────┐│
│  │                    MetricCalculator                             ││
│  │  • Club metrics from ClubFrameData array                        ││
│  │  • Ball metrics from BallFrameData array                        ││
│  │  • Physics model for carry estimation                           ││
│  │  • Output: SwingMetrics struct                                  ││
│  └────────────────────────────────────────────────────────────────┘│
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 6.3 Data Flow Timeline

```
Time ──────────────────────────────────────────────────────────────────▶

     │ Continuous capture │Impact│ Extract │ CV Process │ Calculate │Display│
     │    (buffering)     │detect│ frames  │ club+ball  │  metrics  │results│
     │                    │      │         │            │           │       │
     ├────────────────────┼──────┼─────────┼────────────┼───────────┼───────┤
     0ms               ~500ms  510ms    530ms       350ms       30ms   ~50ms
                       (swing) (audio) (extract)  (vision)   (calc)  (bridge)

Total latency: ~440ms from impact to display
Target: <500ms ✓
```

**Detailed Timing:**

| Phase | Duration | Operation | Output |
|-------|----------|-----------|--------|
| 1 | Continuous | Video buffering at 240fps | Rolling 300-frame buffer |
| 2 | <10ms | Audio spike detection | Impact timestamp |
| 3 | ~20ms | Frame extraction (29 frames) | CVPixelBuffer array |
| 4 | ~200ms | Club marker detection + tracking | ClubFrameData array |
| 5 | ~100ms | Ball detection + tracking | BallFrameData array |
| 6 | ~30ms | Metric calculation + physics | SwingMetrics struct |
| 7 | ~50ms | Bridge to React Native + render | UI update |

### 6.4 Native Module Interface

```typescript
// ============================================================
// Types
// ============================================================

interface CalibrationMarkers {
  topLeft: { x: number; y: number };
  topRight: { x: number; y: number };
  bottomLeft: { x: number; y: number };
  bottomRight: { x: number; y: number };
  ballPosition: { x: number; y: number };
  matWidthInches: number;
  matHeightInches: number;
  pixelsPerInch: number;
  targetLineAngle: number;
}

interface ClubMetrics {
  clubHeadSpeedMph: number;
  clubPathDegrees: number;        // negative = out-to-in, positive = in-to-out
  faceAngleDegrees: number;       // negative = closed, positive = open
  faceToPathDegrees: number;      // determines curve
  lowPointInches: number;         // negative = before ball
  attackAngleDegrees: number;     // estimated
  dynamicLoftDegrees: number;     // estimated
  confidence: number;             // 0-1
}

interface BallMetrics {
  ballSpeedMph: number;
  smashFactor: number;
  launchDirectionDegrees: number; // negative = left, positive = right
  launchAngleDegrees: number;     // estimated
  carryDistanceYards: number;     // calculated
  confidence: number;             // 0-1
}

interface SwingMetrics {
  club: ClubMetrics;
  ball: BallMetrics;
  overallConfidence: number;
  timestamp: number;
}

interface FrameData {
  timestamp: number;
  imageUri: string;               // local file path for replay
}

interface SwingResult {
  metrics: SwingMetrics;
  frames: FrameData[];
  impactFrameIndex: number;
}

// ============================================================
// Module Interface
// ============================================================

interface SwingAnalyzerModule {
  // Lifecycle
  initialize(): Promise<void>;
  startSession(): Promise<void>;
  stopSession(): Promise<void>;

  // Calibration
  captureCalibrationFrame(): Promise<CalibrationMarkers | null>;
  setCalibration(markers: CalibrationMarkers): Promise<boolean>;
  validateCalibration(): Promise<{ valid: boolean; message?: string }>;

  // Configuration
  setSensitivity(level: 'low' | 'medium' | 'high'): void;
  setClubType(type: 'driver' | 'wood' | 'hybrid' | 'iron' | 'wedge'): void;
  setBallColor(color: 'white' | 'yellow' | 'orange' | 'marked'): void;

  // Events (callbacks)
  onSwingDetected: (result: SwingResult) => void;
  onCalibrationLost: () => void;
  onError: (error: { code: string; message: string }) => void;

  // Replay
  getReplayFrames(swingId: string): Promise<FrameData[]>;
  exportReplayVideo(swingId: string, speed: number): Promise<string>; // returns file path
}
```

### 6.5 Physics Model for Carry Estimation

Since we cannot measure spin, carry distance is estimated using a simplified physics model:

```
Inputs:
- Ball speed (measured)
- Launch angle (estimated)
- Launch direction (measured)

Assumptions (baked into model):
- Driver spin: ~2,700 RPM (average for 95mph swing)
- Iron spin: Varies by club, lookup table
- Standard atmospheric conditions

Model:
1. Compute initial velocity vector from ball speed + launch angle
2. Apply simplified trajectory equation with drag
3. Assume standard spin for club type
4. Output estimated carry

Accuracy expectation: ±10-15 yards without spin data
```

This is explicitly labeled as "estimated" in the UI.

---

## 7. Computer Vision Pipeline

### 7.1 Overview

The CV pipeline processes each frame to extract club and ball positions:

```
┌────────────────────────────────────────────────────────────────────┐
│                    PER-FRAME PROCESSING                            │
│                                                                    │
│  Input: CVPixelBuffer (1920x1080 at 240fps)                       │
│                                                                    │
│  ┌──────────────────────────────────────────────────────────────┐ │
│  │ Step 1: CALIBRATION (first frame only)                       │ │
│  │   • VNDetectContoursRequest for corner markers               │ │
│  │   • Compute homography matrix                                 │ │
│  │   • Establish pixels-per-inch + coordinate system            │ │
│  └──────────────────────────────────────────────────────────────┘ │
│                             │                                      │
│  ┌──────────────────────────▼───────────────────────────────────┐ │
│  │ Step 2: CLUB MARKER DETECTION                                │ │
│  │   • VNDetectContoursRequest with contrast adjustment         │ │
│  │   • Filter by size (0.0001-0.01 normalized area)            │ │
│  │   • Filter by circularity (aspect ratio 0.7-1.4)            │ │
│  │   • Output: heel position, toe position                      │ │
│  └──────────────────────────────────────────────────────────────┘ │
│                             │                                      │
│  ┌──────────────────────────▼───────────────────────────────────┐ │
│  │ Step 3: BALL DETECTION                                       │ │
│  │   • Color-based segmentation (white/yellow threshold)        │ │
│  │   • Circle detection (VNDetectContoursRequest + Hough)       │ │
│  │   • Size filter (expected ball diameter at distance)         │ │
│  │   • Output: ball center position, apparent diameter          │ │
│  └──────────────────────────────────────────────────────────────┘ │
│                             │                                      │
│  ┌──────────────────────────▼───────────────────────────────────┐ │
│  │ Step 4: COORDINATE TRANSFORM                                 │ │
│  │   • Apply homography to detected positions                   │ │
│  │   • Convert to calibrated inches from ball                   │ │
│  │   • Output: ClubFrameData, BallFrameData                     │ │
│  └──────────────────────────────────────────────────────────────┘ │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

### 7.2 Calibration Detection

```swift
func detectCalibration(in pixelBuffer: CVPixelBuffer) -> CalibrationData? {
    let request = VNDetectContoursRequest()
    request.contrastAdjustment = 2.0
    request.detectsDarkOnLight = false  // bright markers on dark mat

    let handler = VNImageRequestHandler(cvPixelBuffer: pixelBuffer)
    try? handler.perform([request])

    guard let contours = request.results?.first else { return nil }

    // Filter for corner markers by size and shape
    let candidates = contours.topLevelContours
        .filter { isValidCornerMarker($0) }
        .map { centerPoint(of: $0) }

    guard candidates.count >= 4 else { return nil }

    // Find four corners (sort by position)
    let corners = findFourCorners(from: candidates)

    // Compute homography matrix
    let homography = computeHomography(
        from: corners,
        to: knownMatCorners  // real-world positions
    )

    // Calculate scale
    let pixelsPerInch = calculateScale(corners: corners, knownSize: matSize)

    return CalibrationData(
        corners: corners,
        homography: homography,
        pixelsPerInch: pixelsPerInch,
        targetLineAngle: calculateTargetLineAngle(corners)
    )
}
```

### 7.3 Club Marker Detection

```swift
func detectClubMarkers(
    in pixelBuffer: CVPixelBuffer,
    calibration: CalibrationData
) -> (heel: CGPoint, toe: CGPoint)? {

    let request = VNDetectContoursRequest()
    request.contrastAdjustment = 2.0
    request.detectsDarkOnLight = false  // white markers on dark club

    let handler = VNImageRequestHandler(cvPixelBuffer: pixelBuffer)
    try? handler.perform([request])

    guard let contours = request.results?.first else { return nil }

    // Filter contours for club markers
    let markerCandidates = contours.topLevelContours
        .filter { contour in
            let bounds = contour.normalizedPath.boundingBox
            let area = bounds.width * bounds.height
            let aspectRatio = bounds.width / bounds.height

            // Expected marker size (tuned for setup)
            let validSize = area > 0.0001 && area < 0.01
            let validShape = aspectRatio > 0.7 && aspectRatio < 1.4

            return validSize && validShape
        }
        .map { contour -> CGPoint in
            let bounds = contour.normalizedPath.boundingBox
            return CGPoint(x: bounds.midX, y: bounds.midY)
        }
        .sorted { $0.x < $1.x }  // sort left to right (heel to toe)

    guard markerCandidates.count >= 2 else { return nil }

    // Transform to calibrated coordinates
    let heel = calibration.transform(markerCandidates.first!)
    let toe = calibration.transform(markerCandidates.last!)

    return (heel: heel, toe: toe)
}
```

### 7.4 Ball Detection

```swift
func detectBall(
    in pixelBuffer: CVPixelBuffer,
    calibration: CalibrationData,
    expectedPosition: CGPoint?  // from previous frame for tracking
) -> BallFrameData? {

    // Convert to grayscale + threshold for white/yellow ball
    let thresholded = applyColorThreshold(pixelBuffer, color: ballColor)

    // Detect circular contours
    let request = VNDetectContoursRequest()
    request.contrastAdjustment = 1.5

    let handler = VNImageRequestHandler(cvPixelBuffer: thresholded)
    try? handler.perform([request])

    guard let contours = request.results?.first else { return nil }

    // Filter for ball-sized circular objects
    let ballCandidates = contours.topLevelContours
        .filter { contour in
            let bounds = contour.normalizedPath.boundingBox
            let aspectRatio = bounds.width / bounds.height
            let area = bounds.width * bounds.height

            // Ball should be roughly circular
            let isCircular = aspectRatio > 0.8 && aspectRatio < 1.2

            // Expected ball size at camera distance
            let validSize = area > 0.0005 && area < 0.02

            return isCircular && validSize
        }

    guard !ballCandidates.isEmpty else { return nil }

    // If we have expected position (tracking), find closest match
    let bestCandidate: VNContour
    if let expected = expectedPosition {
        bestCandidate = ballCandidates.min(by: {
            distance(centerOf($0), expected) < distance(centerOf($1), expected)
        })!
    } else {
        // First detection: use closest to calibrated ball position
        bestCandidate = ballCandidates.min(by: {
            distance(centerOf($0), calibration.ballPosition) <
            distance(centerOf($1), calibration.ballPosition)
        })!
    }

    let bounds = bestCandidate.normalizedPath.boundingBox
    let center = CGPoint(x: bounds.midX, y: bounds.midY)
    let diameter = (bounds.width + bounds.height) / 2  // average for robustness

    // Transform to calibrated coordinates
    let calibratedCenter = calibration.transform(center)

    return BallFrameData(
        timestamp: currentTimestamp,
        centerX: Float(calibratedCenter.x),
        centerY: Float(calibratedCenter.y),
        apparentDiameter: Float(diameter),
        confidence: calculateBallConfidence(bestCandidate)
    )
}
```

### 7.5 Metric Calculation

```swift
struct MetricCalculator {

    func calculateMetrics(
        clubFrames: [ClubFrameData],
        ballFrames: [BallFrameData],
        impactIndex: Int,
        clubType: ClubType
    ) -> SwingMetrics {

        let clubMetrics = calculateClubMetrics(clubFrames, impactIndex)
        let ballMetrics = calculateBallMetrics(ballFrames, clubMetrics.clubHeadSpeedMph, clubType)

        return SwingMetrics(
            club: clubMetrics,
            ball: ballMetrics,
            overallConfidence: (clubMetrics.confidence + ballMetrics.confidence) / 2,
            timestamp: Date().timeIntervalSince1970
        )
    }

    // ================================================================
    // CLUB METRICS
    // ================================================================

    private func calculateClubMetrics(
        _ frames: [ClubFrameData],
        _ impactIndex: Int
    ) -> ClubMetrics {

        // Use frames around impact for velocity calculation
        let preImpact = frames[impactIndex - 2]
        let atImpact = frames[impactIndex]
        let postImpact = frames[impactIndex + 1]

        // ── Club Head Speed ──
        let deltaX = postImpact.centerX - preImpact.centerX  // inches
        let deltaY = postImpact.centerY - preImpact.centerY  // inches
        let deltaT = Float(postImpact.timestamp - preImpact.timestamp)  // seconds

        let distanceInches = sqrt(deltaX * deltaX + deltaY * deltaY)
        let speedInchesPerSec = distanceInches / deltaT
        let speedMph = speedInchesPerSec * 0.0568182

        // ── Club Path ──
        // Direction of travel at impact relative to target line
        let pathRadians = atan2(deltaY, deltaX)
        let pathDegrees = pathRadians * 180 / .pi
        // Adjust so 0° = straight at target (depends on coordinate system)

        // ── Face Angle ──
        // Direct from marker orientation at impact
        let faceAngle = atImpact.faceAngle

        // ── Face to Path ──
        let faceToPath = faceAngle - pathDegrees

        // ── Low Point ──
        // Find frame where club is closest to ball along target line
        let lowPointFrame = frames.min { abs($0.centerX) < abs($1.centerX) }!
        let lowPointInches = lowPointFrame.centerX

        // ── Attack Angle (Estimated) ──
        // From overhead, estimate using marker size change
        let preSize = frames[impactIndex - 2].markerSize
        let postSize = frames[impactIndex + 1].markerSize
        let sizeRatio = postSize / preSize
        let attackAngle = (1.0 - sizeRatio) * 30.0  // rough mapping, needs calibration

        // ── Dynamic Loft (Estimated) ──
        let staticLoft = clubType.staticLoft
        let dynamicLoft = staticLoft - attackAngle + 2  // simplified model

        return ClubMetrics(
            clubHeadSpeedMph: speedMph,
            clubPathDegrees: pathDegrees,
            faceAngleDegrees: faceAngle,
            faceToPathDegrees: faceToPath,
            lowPointInches: lowPointInches,
            attackAngleDegrees: attackAngle,
            dynamicLoftDegrees: dynamicLoft,
            confidence: calculateClubConfidence(frames, impactIndex)
        )
    }

    // ================================================================
    // BALL METRICS
    // ================================================================

    private func calculateBallMetrics(
        _ frames: [BallFrameData],
        _ clubSpeedMph: Float,
        _ clubType: ClubType
    ) -> BallMetrics {

        guard frames.count >= 3 else {
            return BallMetrics.empty
        }

        // Use first 3-4 frames after impact for ball velocity
        let frame0 = frames[0]  // at or just after impact
        let frame2 = frames[min(2, frames.count - 1)]

        // ── Ball Speed ──
        let deltaX = frame2.centerX - frame0.centerX
        let deltaY = frame2.centerY - frame0.centerY
        let deltaT = Float(frame2.timestamp - frame0.timestamp)

        let distanceInches = sqrt(deltaX * deltaX + deltaY * deltaY)
        let speedInchesPerSec = distanceInches / deltaT
        let ballSpeedMph = speedInchesPerSec * 0.0568182

        // ── Smash Factor ──
        let smashFactor = ballSpeedMph / clubSpeedMph

        // ── Launch Direction ──
        let launchDirRadians = atan2(deltaY, deltaX)
        let launchDirDegrees = launchDirRadians * 180 / .pi

        // ── Launch Angle (Estimated) ──
        // Use ball diameter change to estimate vertical movement
        // Smaller diameter = ball moving away from camera = ascending
        let diameterRatio = frame2.apparentDiameter / frame0.apparentDiameter
        let launchAngle = estimateLaunchAngle(diameterRatio, clubType)

        // ── Carry Distance (Physics Model) ──
        let carry = estimateCarry(
            ballSpeed: ballSpeedMph,
            launchAngle: launchAngle,
            clubType: clubType
        )

        return BallMetrics(
            ballSpeedMph: ballSpeedMph,
            smashFactor: smashFactor,
            launchDirectionDegrees: launchDirDegrees,
            launchAngleDegrees: launchAngle,
            carryDistanceYards: carry,
            confidence: calculateBallConfidence(frames)
        )
    }

    // ================================================================
    // PHYSICS MODEL
    // ================================================================

    private func estimateCarry(
        ballSpeed: Float,
        launchAngle: Float,
        clubType: ClubType
    ) -> Float {
        // Simplified carry estimation without spin
        // Uses empirical curves based on club type

        let speedMS = ballSpeed * 0.44704  // mph to m/s
        let angleRad = launchAngle * .pi / 180

        // Initial velocity components
        let vx = speedMS * cos(angleRad)
        let vy = speedMS * sin(angleRad)

        // Simplified trajectory with drag
        // Assumes typical spin for club type
        let dragCoefficient: Float = 0.25
        let spinFactor = clubType.typicalSpinFactor

        // Empirical carry formula (calibrated to real data)
        let carry = (vx * vy / 9.81) * 2.2 * spinFactor * (1 - dragCoefficient)

        // Convert meters to yards
        return carry * 1.09361
    }
}
```

### 7.6 Face Angle Calculation Detail

```
From overhead view, face angle is computed from the line connecting
heel and toe markers:

SQUARE TO TARGET (0°):          OPEN (+5°):
       Target ▲                        Target ▲
              │                               │
      ●───────● ← markers               ●     │
      heel    toe                        \    │
              │                           \   │
                                           ●  │

CLOSED (-5°):
       Target ▲
              │
          ●   │
         /    │
        /     │
       ●      │

Calculation:
faceAngle = atan2(toe.y - heel.y, toe.x - heel.x) - 90°
// Adjusted so 0° = perpendicular to target line (square face)
```

---

## 8. User Interface Specifications

### 8.1 Screen Flow

```
┌─────────┐     ┌─────────────┐     ┌─────────────┐
│  Home   │────▶│ Calibration │────▶│   Session   │
└─────────┘     └─────────────┘     └──────┬──────┘
                                          │
                    ┌─────────────────────┼─────────────────────┐
                    │                     │                     │
                    ▼                     ▼                     ▼
             ┌───────────┐         ┌───────────┐         ┌───────────┐
             │  Results  │────────▶│  Replay   │         │  History  │
             └───────────┘         └───────────┘         └───────────┘
```

### 8.2 Screen Specifications

#### S-1: Home Screen

**Purpose:** Entry point, quick access to sessions

**Elements:**
- App logo and name
- "Start New Session" button (primary CTA)
- Recent sessions list (last 5 sessions with date, shot count, avg club speed)
- Settings icon (top right)
- Help/Tutorial link

**Actions:**
- Tap "Start New Session" → Calibration Screen
- Tap recent session → History detail view
- Tap settings → Settings Screen

---

#### S-2: Calibration Screen

**Purpose:** Set up coordinate system and validate setup

**Elements:**
- Live camera preview (full screen background)
- Semi-transparent overlay showing expected mat position
- Four corner indicators:
  - Gray: not detected
  - Green: detected
- Ball position indicator (detected/not detected)
- "Calibrate" button (enabled when all 5 points detected)
- Instructions text (context-aware)
- Back button

**States:**
1. **Searching:** "Position the calibration mat in frame..."
2. **Partial:** "Detected 3 of 4 corners. Adjust camera angle."
3. **Ready:** "All markers detected. Tap Calibrate to begin."
4. **Calibrated:** Brief success animation → auto-navigate to Session

**Technical:**
- Run marker detection at 10fps during preview (save battery)
- Store calibration data in memory for session
- Offer "Skip calibration" for returning users (use previous)

---

#### S-3: Active Session Screen

**Purpose:** Main practice interface while hitting shots

**Elements:**
- Small camera preview (corner, ~20% of screen)
- Large status indicator:
  - 🟢 "Ready" — waiting for swing
  - 🟡 "Processing..." — analyzing swing
  - 🔴 "Error" — detection failed
- Shot counter ("Shot 12")
- Last shot quick stats (club speed, ball speed)
- "View Last Shot" button
- "End Session" button
- Calibration status indicator (small, shows if valid)

**Behavior:**
- Screen stays awake during session
- Audio feedback on swing detection (optional setting)
- Auto-display results after each swing (configurable: auto or tap)

---

#### S-4: Results Screen

**Purpose:** Display metrics after each swing

**Layout:**
```
┌─────────────────────────────────────────────────────────┐
│  Shot #12                              85% confidence   │
├─────────────────────────────────────────────────────────┤
│                                                         │
│     ┌─────────────────────────────────────────────┐    │
│     │         CLUB         │         BALL         │    │
│     │      94.2 mph        │      138.5 mph       │    │
│     │                      │      Smash: 1.47     │    │
│     └─────────────────────────────────────────────┘    │
│                                                         │
│  ┌────────────────┐  ┌────────────────┐                │
│  │   Club Path    │  │   Face Angle   │                │
│  │    +2.3°       │  │     +1.1°      │                │
│  │  (in-to-out)   │  │ (slightly open)│                │
│  │      🔵        │  │       🟠       │                │
│  └────────────────┘  └────────────────┘                │
│                                                         │
│  Face to Path: +1.2° → slight fade                     │
│                                                         │
│  ┌────────────────┐  ┌────────────────┐                │
│  │  Launch Angle  │  │ Launch Dir     │                │
│  │     12.3°*     │  │    -1.5°       │                │
│  │   (estimated)  │  │    (left)      │                │
│  └────────────────┘  └────────────────┘                │
│                                                         │
│  ┌─────────────────────────────────────────────────┐   │
│  │  Carry: ~245 yards (estimated, no spin data)    │   │
│  └─────────────────────────────────────────────────┘   │
│                                                         │
│  Low Point: 0.8" before ball  │  Attack: -3.2°*        │
│                                                         │
│  ┌──────────────────┐  ┌──────────────────┐            │
│  │   View Replay    │  │    Next Shot     │            │
│  └──────────────────┘  └──────────────────┘            │
│                                                         │
│  * = estimated (lower confidence)                      │
└─────────────────────────────────────────────────────────┘
```

**Color Coding:**
- 🟢 Green: Neutral/optimal range
- 🔵 Blue: Draw bias (path positive, face closed)
- 🟠 Orange: Fade bias (path negative, face open)
- 🟡 Yellow: Lower confidence metric
- ⚪ Gray: Estimated/calculated

**Interactions:**
- Tap any metric for explanation popup
- "View Replay" → Replay Screen
- "Next Shot" → Session Screen
- Swipe down → Session Screen

---

#### S-5: Replay Screen

**Purpose:** Review slow-motion footage with overlays

**Elements:**
- Full-screen video player
- Timeline scrubber with impact frame marked (vertical line)
- Speed controls: 1/8x, 1/4x, 1/2x, 1x, frame-by-frame (< >)
- Play/pause button
- Overlay toggles:
  - Club path line (blue)
  - Face angle arc (orange)
  - Ball trajectory (green)
  - Low point marker (red dot)
  - Metrics text overlay
- Zoom controls (pinch or buttons)
- Share button (exports video)
- Done button → Results Screen

**Overlays Visualization:**
```
                    Club path line (blue)
                          │
                          │    Ball trajectory (green)
                          │   /
                          ▼  /
            ──────────────●───────────▶ Target line
                          │\
                          │ \ Face angle arc (orange)
                          │
                     Low point marker (red)
```

---

#### S-6: History Screen

**Purpose:** Review past shots and session statistics

**Elements:**
- Session summary header:
  - Date/time
  - Total shots
  - Duration
- Statistics cards:
  - Club Speed: avg, min, max, std dev
  - Ball Speed: avg, min, max, std dev
  - Smash Factor: avg
  - Club Path: avg, distribution chart
  - Face Angle: avg, distribution chart
- Trend charts:
  - Club speed over session (line chart)
  - Path consistency (scatter plot)
- Shot list (scrollable):
  - Each shot shows: #, club speed, ball speed, path, face
  - Tap shot → Results detail for that shot
- Export button (CSV)

---

#### S-7: Settings Screen

**Purpose:** Configure app behavior

**Sections:**

**Detection Settings:**
- Trigger sensitivity: Low / Medium / High
- Ball color: White / Yellow / Orange / Marked
- Default club type: Driver / Wood / Hybrid / Iron / Wedge

**Display Settings:**
- Auto-show results after swing: On / Off
- Audio feedback on detection: On / Off
- Units: Imperial / Metric
- Show estimated metrics: On / Off

**Calibration:**
- View current calibration
- Clear calibration (force recalibrate)
- Calibration mat size: 12x18" / 16x24" / Custom

**About:**
- Version number
- Help & tutorials
- Send feedback
- Privacy policy

---

### 8.3 Visual Design Principles

1. **Dark theme primary** — better outdoor visibility
2. **High contrast metrics** — readable in bright light
3. **Minimal chrome during session** — focus on hitting, not UI
4. **Large touch targets** — usable with golf gloves
5. **Color meaning:**
   - Green = neutral/good
   - Blue = draw bias
   - Orange = fade bias
   - Yellow = low confidence
6. **Clear measured vs estimated** — asterisk + "(estimated)" label
7. **Progressive disclosure** — primary metrics first, details on tap

---

## 9. Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| **240fps buffer drops frames** | Medium | High — missing impact data | Use hardware encoding; test in bright sun; alert user if drops detected |
| **Audio trigger false positives** | Low | Medium — wasted processing | Require amplitude + frequency profile; 2s debounce; adjustable sensitivity |
| **Club detection fails in varied lighting** | Medium | High — no metrics | Reflective markers; exposure lock; custom ML model as fallback |
| **Ball detection unreliable** | Medium | Medium — no ball metrics | High-visibility ball; color calibration; tracking from known position |
| **Ball exits frame before 3 frames** | Medium | Medium — inaccurate ball speed | Wider angle lens; larger mat; alert user to adjust height |
| **RN bridge latency exceeds target** | Low | Low — results feel slow | Turbo Modules; batch payload; minimize bridge calls |
| **Calibration lost during session** | Medium | High — inaccurate all metrics | Continuous validation; alert user immediately; quick recalibrate option |
| **Metrics accuracy below target** | Medium | High — product not useful | Validation testing vs TrackMan; iterative tuning; transparent confidence scores |
| **iPhone overheats in extended use** | Medium | Medium — session interrupted | Thermal monitoring; reduce processing if hot; recommend breaks |
| **Physics model carry estimates poor** | High | Low — users know it's estimated | Clear "estimated" labeling; option to hide; calibration feature in v1.2 |
| **Users confused by estimated vs measured** | Medium | Medium — trust issues | Clear visual distinction; explanations on tap; optional hide estimates |

---

## 10. Development Phases & Timeline

### Phase 0: Validation (1 week)

**Objective:** Confirm technical feasibility before full development

**Tasks:**
- [ ] Record 240fps swings with white tape markers on club
- [ ] Record 240fps with high-visibility ball
- [ ] Manual frame-by-frame analysis: markers visible in 4+ frames?
- [ ] Ball visible for 3+ frames post-impact?
- [ ] Prototype audio trigger latency (<20ms?)
- [ ] Prototype Vision framework marker detection
- [ ] Prototype ball detection algorithm

**Exit Criteria:**
- Club markers visible in 4+ frames through impact zone
- Ball visible in 3+ frames post-impact
- Audio trigger latency <20ms
- Vision framework can isolate markers

**Target:** Week of January 27, 2026

---

### Phase 1: Core Native Module (2.5 weeks)

**Objective:** Build and validate the native capture/processing pipeline

**Week 1:**
- [ ] SwingCaptureManager (240fps capture, rolling buffer)
- [ ] ImpactDetector (audio trigger with FFT analysis)
- [ ] FrameExtractor (extract frames on trigger)

**Week 2:**
- [ ] ClubHeadTracker (Vision framework detection + tracking)
- [ ] Calibration system (corner detection, homography)
- [ ] Club metric calculation

**Week 2.5:**
- [ ] BallTracker (ball detection + tracking)
- [ ] Ball metric calculation
- [ ] Physics model for carry estimation

**Deliverable:** Swift module that outputs full SwingMetrics to console

**Exit Criteria:**
- Club metrics computed within 300ms
- Ball metrics computed within 150ms
- Accuracy within 2x of target (will refine in Phase 4)

**Target:** Week of February 14, 2026

---

### Phase 2: React Native Integration (1.5 weeks)

**Objective:** Connect native module to React Native UI

**Tasks:**
- [ ] Turbo Module bridge implementation
- [ ] Calibration screen with live preview
- [ ] Session screen with status indicators
- [ ] Results display with all metrics
- [ ] Event handling: swing → metrics → display

**Deliverable:** Functional app showing metrics after each swing

**Exit Criteria:** End-to-end flow works reliably in controlled conditions

**Target:** Week of February 28, 2026

---

### Phase 3: Replay & Polish (1.5 weeks)

**Objective:** Complete MVP feature set and refine UX

**Tasks:**
- [ ] Slow-motion replay player
- [ ] Metric overlays on replay
- [ ] Session history storage (SQLite)
- [ ] History screen with stats and charts
- [ ] Settings screen
- [ ] Visual design polish
- [ ] Estimated vs measured visual distinction

**Deliverable:** Feature-complete MVP

**Exit Criteria:** All F-1 through F-8 acceptance criteria met

**Target:** Week of March 14, 2026

---

### Phase 4: Testing & Refinement (1.5 weeks)

**Objective:** Validate accuracy and reliability in real conditions

**Tasks:**
- [ ] Accuracy validation vs GC2 (ball speed, launch direction)
- [ ] Accuracy validation vs reference (if available) for club metrics
- [ ] Reliability testing: various lighting, ball colors, swing speeds
- [ ] Algorithm tuning based on test results
- [ ] Performance optimization (battery, thermal)
- [ ] Bug fixes

**Deliverable:** Release candidate

**Exit Criteria:** Success metrics achieved

**Target:** Week of March 28, 2026

---

### Timeline Summary

| Phase | Duration | Target Completion |
|-------|----------|-------------------|
| Phase 0: Validation | 1 week | Jan 27, 2026 |
| Phase 1: Core Native Module | 2.5 weeks | Feb 14, 2026 |
| Phase 2: RN Integration | 1.5 weeks | Feb 28, 2026 |
| Phase 3: Replay & Polish | 1.5 weeks | Mar 14, 2026 |
| Phase 4: Testing | 1.5 weeks | Mar 28, 2026 |
| **Total** | **8 weeks** | **Mar 28, 2026** |

---

## 11. Appendix

### A. Metric Reference Values

Typical ranges for amateur golfers (for UI color coding):

**Club Metrics:**

| Metric | Neutral Range | Draw Bias | Fade Bias |
|--------|---------------|-----------|-----------|
| Club Path | -2° to +2° | > +2° | < -2° |
| Face Angle | -2° to +2° | < -2° (closed) | > +2° (open) |
| Face to Path | -1° to +1° | < -1° | > +1° |
| Low Point (irons) | -2" to -4" | N/A | N/A |
| Attack Angle (driver) | 0° to +5° | N/A | N/A |
| Attack Angle (irons) | -2° to -6° | N/A | N/A |

**Ball Metrics:**

| Metric | Driver | 7-Iron | Wedge |
|--------|--------|--------|-------|
| Smash Factor | 1.44-1.50 | 1.33-1.38 | 1.25-1.30 |
| Launch Angle | 10°-14° | 16°-20° | 28°-35° |
| Ball Speed (95mph swing) | 137-143 mph | 95-105 mph | 75-85 mph |

**Club Head Speed Averages:**

| Player Type | Driver | 7-Iron |
|-------------|--------|--------|
| PGA Tour | 113 mph | 90 mph |
| Scratch amateur | 105 mph | 83 mph |
| 15 handicap | 93 mph | 75 mph |
| 25 handicap | 85 mph | 68 mph |

---

### B. Hardware Specifications

**Required Device:**
- iPhone 16 Pro or iPhone 16 Pro Max
- iOS 18.0 or later

**Key Hardware Capabilities:**
- 240fps slow-motion capture at 1080p
- A18 Pro chip with 16-core Neural Engine (35 TOPS)
- Hardware video encoder/decoder
- AVAudioEngine for low-latency audio
- LiDAR (not used in v1, potential for v2)

**Storage Requirements:**
- App size: ~50MB
- Per session: ~100MB (frames stored temporarily)
- History: ~5MB per 50 shots (metrics only, no video)

**Battery Impact:**
- Active session: ~15% per hour (240fps capture + processing)
- Idle: minimal

---

### C. Glossary

| Term | Definition |
|------|------------|
| **Club Path** | The horizontal direction the club head is traveling at impact, relative to the target line. Positive = in-to-out, negative = out-to-in. |
| **Face Angle** | The horizontal orientation of the club face at impact, relative to the target line. Positive = open (pointing right for RH), negative = closed. |
| **Face to Path** | The difference between face angle and club path. Determines the spin axis and thus the curve of the shot. Positive = fade/slice spin, negative = draw/hook spin. |
| **Smash Factor** | The ratio of ball speed to club head speed. Measures energy transfer efficiency. Higher = better contact. |
| **Low Point** | The lowest point of the swing arc relative to the ball position. For irons, should be after the ball (negative value). |
| **Attack Angle** | The vertical angle of the club's approach to the ball. Negative = descending blow, positive = ascending. |
| **Dynamic Loft** | The actual loft of the club face at impact, accounting for shaft lean and attack angle. |
| **Launch Angle** | The vertical angle at which the ball leaves the club face. |
| **Launch Direction** | The horizontal angle at which the ball starts, relative to target line. |
| **Carry Distance** | How far the ball travels in the air before landing. |
| **HMT** | Head Measurement Technology — systems that track club head data (used by Foresight). |

---

### D. Physics Model Details

**Carry Estimation Without Spin:**

Since spin rate cannot be measured at 240fps, carry distance is estimated using:

1. **Measured inputs:**
   - Ball speed (from tracking)
   - Launch angle (estimated from ball size change)
   - Launch direction

2. **Assumed inputs (by club type):**
   - Spin rate: Lookup table based on club and ball speed
   - Spin axis: Assumed from face-to-path

3. **Model:**
   - 6DOF trajectory simulation with drag
   - Empirically calibrated to match real-world data
   - Outputs carry distance with ±10-15 yard expected error

**Spin Assumptions by Club:**

| Club | Assumed Spin (RPM) | Notes |
|------|-------------------|-------|
| Driver | 2,500 - 3,000 | Based on launch angle |
| 3-Wood | 3,500 - 4,000 | |
| 5-Iron | 5,000 - 5,500 | |
| 7-Iron | 6,500 - 7,500 | |
| PW | 9,000 - 10,000 | |

---

### E. Comparison to Commercial Products

| Feature | ClubView | GC2 | GC2+HMT | TrackMan | Mevo+ |
|---------|----------|-----|---------|----------|-------|
| **Price** | $0 (iPhone) | $5,000 | $8,000+ | $20,000+ | $2,000 |
| **Club Speed** | ✅ | ❌ | ✅ | ✅ | ⚠️ |
| **Club Path** | ✅ | ❌ | ✅ | ✅ | ⚠️ |
| **Face Angle** | ✅ | ❌ | ✅ | ✅ | ⚠️ |
| **Low Point** | ✅ | ❌ | ✅ | ✅ | ❌ |
| **Ball Speed** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Launch Angle** | ⚠️ Est | ✅ | ✅ | ✅ | ✅ |
| **Spin Rate** | ❌ | ✅ | ✅ | ✅ | ⚠️ |
| **Spin Axis** | ❌ | ✅ | ✅ | ✅ | ❌ |
| **Carry** | ⚠️ Est | ✅ | ✅ | ✅ | ✅ |

✅ = Measured accurately
⚠️ = Estimated or limited accuracy
❌ = Not available

---

### F. References

- Apple Vision Framework Documentation
- AVFoundation Capture Programming Guide
- TrackMan University: Ball Flight Laws
- Foresight Sports GC2 User Manual
- "The Physics of Golf" — Theodore Jorgensen
- Trackman Optimizer: Spin Rate Guidelines

---

## Document History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | Jan 21, 2026 | Samiur Rahman | Initial draft |

---

*End of Document*
