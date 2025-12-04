# DJI Cloud API — Indexed Document Navigation Map

**Created:** December 4, 2024
**Scope:** Complete documentation index and reference guide
**Purpose:** Quick access to specific documentation topics

---

## 📂 Documentation Structure (Complete)

```
docs/en/
├── Root Level Documentation
│   ├── 00.index.md ........................... Release notes & version history
│   ├── 01.tutorial-map.md .................... Navigation guide
│   ├── 02.flight-safety-notification.md ..... Safety requirements
│   ├── 71.error-code.md ..................... Complete error code reference
│   └── 80.faq.md ............................ Frequently asked questions
│
├── 10.overview/ (Foundation)
│   ├── 10.product-introduction.md ........... Architecture introduction & vision
│   ├── 20.product-architecture.md .......... System design & component hierarchy
│   ├── 30.product-support.md ............... Supported devices & firmware versions
│   └── 40.basic-concept/ ................... Core protocol concepts
│       ├── 10.proper-noun.md ............... Terminology glossary
│       ├── 20.mqtt.md ...................... MQTT 5.0 protocol specification
│       ├── 30.thing-model.md ............... Thing model (TSL) definition
│       ├── 40.https.md ..................... HTTPS/REST API patterns
│       ├── 50.websocket.md ................. WebSocket real-time communication
│       └── 60.jsbridge.md .................. JavaScript bridge for Webview
│
├── 20.quick-start/ (Getting Started)
│   ├── 10.environment-prepare-list.md ...... Development environment checklist
│   ├── 20.source-code-deployment-steps.md . On-premise deployment guide
│   ├── 30.docker-deployment-steps.md ...... Docker-based deployment
│   └── 40.function-display-video.md ....... Demo videos & tutorials
│
├── 30.feature-set/ (Feature Implementations)
│   ├── 10.pilot-feature-set/ (Pilot 2 / Remote Control)
│   │   ├── 10.pilot-access-to-cloud.md .... License & platform configuration
│   │   ├── 20.pilot-situation-awareness.md  Device topology & status
│   │   ├── 30.pilot-livestream.md ......... Video stream protocols
│   │   ├── 40.pilot-map-elements.md ....... Create/manage map markers & shapes
│   │   ├── 50.pilot-media-management.md ... Photo/video upload & sync
│   │   ├── 60.pilot-wayline-management.md . WPML route planning
│   │   ├── 70.pull-pilot-log.md ........... Collect device logs
│   │   ├── 80.pilot-third-party-app.md ... Third-party app integration
│   │   └── 90.drc.md ....................... Live flight controls (gimbal/camera)
│   │
│   └── 20.dock-feature-set/ (DJI Dock / Ground Station)
│       ├── 10.dock-access-to-cloud.md .... Organization binding setup
│       ├── 20.dock-device-management.md .. Aircraft & dock properties
│       ├── 30.dock-livestream.md ......... Dock camera streaming
│       ├── 40.dock-media-management.md .. Auto-upload, RTCM data
│       ├── 50.dock-wayline-management.md  Mission planning & execution
│       ├── 60.hms.md ..................... Health monitoring system
│       ├── 70.remote-debug.md ........... Remote device control
│       ├── 80.firmware-upgrade.md ....... Remote firmware updates
│       ├── 90.remote-log.md ............. Log collection & analysis
│       ├── 100.drc.md ................... Live flight controls v2.0
│       ├── 110.custom-flight-area.md ... Geofence management
│       └── 120.multi-dock.md ........... Multi-dock coordination
│
├── 50.debug/ (Development Tools)
│   ├── 10.dji-pilot2-webview-debug.md ... WebView debugging techniques
│   ├── 20.log-export.md ................. Device log export
│   └── 30.mqttx.md ..................... MQTTX client tutorial
│
└── 60.api-reference/ (Detailed API Specifications)
    ├── 00.dji-wpml/ (Waypoint Mission Markup Language)
    │   ├── 10.overview.md ............... WPML format introduction
    │   ├── 20.template-kml.md ........... Template.kml file specification
    │   ├── 30.waylines-wpml.md .......... Waylines.wpml execution format
    │   └── 40.common-element.md ........ Shared elements & parameters
    │
    ├── 10.pilot-to-cloud/ (Pilot 2 Protocol)
    │   ├── 00.mqtt/
    │   │   ├── 00.topic-definition.md .. Topic naming & structure
    │   │   ├── 10.m3-series/ ........... M30/M30T/M3E/M3T device specs
    │   │   │   └── 00.properties.md ... Property list & descriptions
    │   │   ├── 20.rc-pro/ ............. RC Pro Enterprise specs
    │   │   │   ├── 00.properties.md .. Remote controller properties
    │   │   │   ├── 10.device.md ...... Device management
    │   │   │   ├── 20.live.md ........ Livestream config
    │   │   │   ├── 30.drc.md ......... DRC services
    │   │   │   └── 40.remote-control.md . Remote control services
    │   │   └── 30.others/ ............. Additional device types
    │   │       ├── 10.aircraft/ ...... Aircraft property specs
    │   │       └── 20.rc/ ............ Remote controller specs
    │   │
    │   ├── 10.https/
    │   │   ├── 10.map-elements/ ....... Create/update/get/delete markers
    │   │   ├── 20.waypoint-management/  Waypoint file operations
    │   │   ├── 30.media-management/ .. Media file operations
    │   │   └── 40.situation-awareness/ Device status queries
    │   │
    │   ├── 20.websocket/ ........... WebSocket messaging format
    │   │   ├── 10.map-elements/ .... Map element updates
    │   │   └── 20.situation-awareness/ Real-time status
    │   │
    │   └── 30.jsbridge.md .......... JavaScript-native bridge
    │
    └── 20.dock-to-cloud/ (Dock Protocol)
        └── 00.mqtt/
            ├── 00.topic-definition.md .. Topic naming for dock
            ├── 10.aircraft/ ........... Aircraft MQTT specs
            │   ├── 00.m30-properties.md (M30/M30T)
            │   └── 10.m3d-properties.md (M3D/M3TD)
            │
            └── 20.dock/ .............. Dock device specs
                ├── 00.dock1/ ........ DJI Dock (Gen 1) specs
                │   ├── 00.properties.md .... Device properties
                │   ├── 10.device.md ........ Device management
                │   ├── 20.organization.md .. Org binding
                │   ├── 30.live.md ......... Livestream
                │   ├── 40.file.md ......... File management
                │   ├── 50.wayline.md ...... Wayline missions
                │   ├── 60.hms.md ......... Health monitoring
                │   ├── 70.cmd.md ......... Command interface
                │   ├── 80.firmware.md .... Firmware management
                │   ├── 90.log.md ......... Log collection
                │   ├── 100.config.md .... Device config
                │   ├── 110.drc.md ....... Flight controls
                │   ├── 120.airsense.md .. Obstacle detection
                │   ├── 130.custom-flight-area.md
                │   ├── 140.psdk.md ...... PSDK integration
                │   ├── 150.psdk-transmit-custom-data.md
                │   ├── 160.esdk-transmit-custom-data.md
                │   ├── 170.flysafe.md .. FlySafe integration
                │   └── 180.remote-control.md
                │
                └── 10.dock2/ ........ DJI Dock 2 (Gen 2) specs
                    ├── 00.properties.md .. [Same structure as Dock1]
                    ├── 10.device.md
                    ├── 20.organization.md
                    ├── 30.live.md
                    ├── 40.file.md
                    ├── 50.wayline.md
                    ├── 60.hms.md
                    ├── 70.cmd.md
                    ├── 80.firmware.md
                    ├── 90.log.md
                    ├── 100.config.md
                    ├── 110.drc.md ...... DRC v2.0 with advanced payload
                    ├── 120.airsense.md
                    ├── 130.custom-flight-area.md
                    ├── 140.psdk.md
                    ├── 150.psdk-transmit-custom-data.md
                    ├── 160.esdk-transmit-custom-data.md
                    ├── 170.flysafe.md
                    └── 180.remote-control.md
```

---

## 🎯 Quick Topic Lookup

### By Use Case

**"I want to..."**

| Goal | Read These Files | Time |
|------|------------------|------|
| Understand the architecture | 10.overview/10.product-introduction.md, 20.product-architecture.md | 15 min |
| Set up authentication | 30.feature-set/10.pilot-feature-set/10.pilot-access-to-cloud.md | 10 min |
| Display device position | 30.feature-set/10.pilot-feature-set/20.pilot-situation-awareness.md + 40.map-elements.md | 20 min |
| Stream live video | 30.feature-set/10.pilot-feature-set/30.pilot-livestream.md | 10 min |
| Manage uploaded media | 30.feature-set/10.pilot-feature-set/50.pilot-media-management.md + 60.api-reference/10.pilot-to-cloud/10.https/30.media-management/ | 25 min |
| Plan waypoint missions | 30.feature-set/10.pilot-feature-set/60.pilot-wayline-management.md + 60.api-reference/00.dji-wpml/10.overview.md | 30 min |
| Execute autonomous flights | 30.feature-set/20.dock-feature-set/50.dock-wayline-management.md | 20 min |
| Monitor device health | 30.feature-set/20.dock-feature-set/60.hms.md | 15 min |
| Update device firmware | 30.feature-set/20.dock-feature-set/80.firmware-upgrade.md | 10 min |
| Control gimbal in real-time | 30.feature-set/10.pilot-feature-set/90.drc.md or 20.dock-feature-set/100.drc.md | 25 min |
| Debug connection issues | 50.debug/ + 71.error-code.md | 20 min |

### By Protocol

**MQTT Topics**

| Topic Category | File Location | Purpose |
|---|---|---|
| Pilot MQTT Topics | 60.api-reference/10.pilot-to-cloud/00.mqtt/00.topic-definition.md | Understand message structure |
| Dock MQTT Topics | 60.api-reference/20.dock-to-cloud/00.mqtt/00.topic-definition.md | Device-to-cloud messaging |
| M30/M30T Properties | 60.api-reference/10.pilot-to-cloud/00.mqtt/10.m3-series/00.properties.md | Aircraft state data |
| M3D/M3TD Properties | 60.api-reference/20.dock-to-cloud/00.mqtt/10.aircraft/10.m3d-properties.md | Matrice 3D specs |
| RC Pro Properties | 60.api-reference/10.pilot-to-cloud/00.mqtt/20.rc-pro/00.properties.md | Remote controller data |
| Dock 1 Services | 60.api-reference/20.dock-to-cloud/00.mqtt/20.dock/00.dock1/10.device.md | Device management |
| Dock 2 Services | 60.api-reference/20.dock-to-cloud/00.mqtt/20.dock/10.dock2/10.device.md | Enhanced dock features |

**HTTPS APIs**

| API Group | File Location | Purpose |
|---|---|---|
| Map Elements | 60.api-reference/10.pilot-to-cloud/10.https/10.map-elements/ | CRUD for markers/shapes |
| Waypoint Files | 60.api-reference/10.pilot-to-cloud/10.https/20.waypoint-management/ | Wayline file transfer |
| Media Upload | 60.api-reference/10.pilot-to-cloud/10.https/30.media-management/ | File upload & credentials |
| Device Status | 60.api-reference/10.pilot-to-cloud/10.https/40.situation-awareness/ | Query device info |

**WebSocket (Real-time)**

| Updates | File Location | Use |
|---|---|---|
| Map Elements | 60.api-reference/10.pilot-to-cloud/20.websocket/10.map-elements/10.message-push.md | Live map updates |
| Status Changes | 60.api-reference/10.pilot-to-cloud/20.websocket/20.situation-awareness/10.message-push.md | Real-time device status |

### By Device Type

**DJI Pilot 2 (Mobile/Tablet UI)**
- Introduction: 30.feature-set/10.pilot-feature-set/
- Protocol Details: 60.api-reference/10.pilot-to-cloud/
- Webview Integration: 10.overview/40.basic-concept/60.jsbridge.md

**DJI Dock (Gen 1 Ground Station)**
- Setup: 30.feature-set/20.dock-feature-set/10.dock-access-to-cloud.md
- Features: 30.feature-set/20.dock-feature-set/
- API: 60.api-reference/20.dock-to-cloud/00.mqtt/20.dock/00.dock1/

**DJI Dock 2 (Gen 2 Ground Station)**
- Features: 30.feature-set/20.dock-feature-set/
- New in v2: Advanced DRC, multi-dock, WebRTC
- API: 60.api-reference/20.dock-to-cloud/00.mqtt/20.dock/10.dock2/

**Aircraft Models**
- M30/M30T: 60.api-reference/10.pilot-to-cloud/00.mqtt/10.m3-series/
- M3E/M3T/M3M: 60.api-reference/10.pilot-to-cloud/00.mqtt/10.m3-series/
- M300 RTK: 60.api-reference/10.pilot-to-cloud/00.mqtt/20.rc-pro/
- M3D/M3TD: 60.api-reference/20.dock-to-cloud/00.mqtt/10.aircraft/10.m3d-properties.md

---

## 🔍 Index by Feature Code

**Property Monitoring** (State Data)
- Files: `10.pilot-feature-set/20.pilot-situation-awareness.md`
- APIs: `60.api-reference/10.pilot-to-cloud/00.mqtt/10.m3-series/00.properties.md`
- Key Properties: battery_level, position, attitude, speed
- Push Rate: 0.5 Hz (2-second intervals)

**Live Streaming** (Video)
- Files: `10.pilot-feature-set/30.pilot-livestream.md`, `20.dock-feature-set/30.dock-livestream.md`
- Protocols: RTMP, Agora, GB28181, RTSP, WebRTC (Dock2)
- Config: `60.api-reference/20.dock-to-cloud/00.mqtt/20.dock/10.dock2/30.live.md`

**Map Elements** (UI)
- Files: `10.pilot-feature-set/40.pilot-map-elements.md`
- HTTPS CRUD: `60.api-reference/10.pilot-to-cloud/10.https/10.map-elements/`
- Types: Markers, lines, polygons, annotations

**Media Management** (Upload)
- Files: `10.pilot-feature-set/50.pilot-media-management.md`, `20.dock-feature-set/40.dock-media-management.md`
- APIs: `60.api-reference/10.pilot-to-cloud/10.https/30.media-management/`
- Support: Images, videos, RTCM data, PPK files

**Wayline/Mission** (Autonomous Flight)
- Files: `10.pilot-feature-set/60.pilot-wayline-management.md`, `20.dock-feature-set/50.dock-wayline-management.md`
- WPML Spec: `60.api-reference/00.dji-wpml/`
- Management: `60.api-reference/20.dock-to-cloud/00.mqtt/20.dock/10.dock2/50.wayline.md`

**Live Flight Control** (Real-time Manual)
- Pilot: `10.pilot-feature-set/90.drc.md` (limited)
- Dock Gen1: `20.dock-feature-set/100.drc.md`
- Dock Gen2: `60.api-reference/20.dock-to-cloud/00.mqtt/20.dock/10.dock2/110.drc.md`
- Features: Gimbal, photo, video, flight direction

**Health Monitoring** (Diagnostics)
- Files: `20.dock-feature-set/60.hms.md`
- Alarms: `60.api-reference/20.dock-to-cloud/00.mqtt/20.dock/10.dock2/60.hms.md`
- Data Source: hms.json (CDN link provided)

**Firmware** (Device Updates)
- Files: `20.dock-feature-set/80.firmware-upgrade.md`
- MQTT: `60.api-reference/20.dock-to-cloud/00.mqtt/20.dock/10.dock2/80.firmware.md`

**Logging** (Troubleshooting)
- Pilot Logs: `10.pilot-feature-set/70.pull-pilot-log.md`
- Dock Logs: `20.dock-feature-set/90.remote-log.md`, `60.api-reference/20.dock-to-cloud/00.mqtt/20.dock/10.dock2/90.log.md`
- WebView Debug: `50.debug/10.dji-pilot2-webview-debug.md`

---

## 📞 Key Reference Links

**External Resources**
- DJI Developer Portal: https://developer.dji.com/
- Developer Forum: https://sdk-forum.dji.net/
- HMS Alarm Data: https://terra-1-g.djicdn.com/fee90c2e03e04e8da67ea6f56365fc76/SDK文档/CloudAPI/hms.json
- MQTT 5.0 Spec: https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html

**Internal Cross-References**
- Thing Model Concepts → 10.overview/40.basic-concept/30.thing-model.md
- MQTT Protocol → 10.overview/40.basic-concept/20.mqtt.md
- WPML Format → 60.api-reference/00.dji-wpml/10.overview.md
- Error Codes → 71.error-code.md

---

## 🚀 Reading Path by Role

### For Cloud Architects
1. 10.overview/10.product-introduction.md (30 min)
2. 10.overview/20.product-architecture.md (45 min)
3. 10.overview/40.basic-concept/ (2 hours)
4. 30.feature-set/ overview sections (1 hour)
5. 60.api-reference/00.dji-wpml/ (30 min)

### For Backend Developers
1. 20.quick-start/ (1 hour - choose Docker or source)
2. 60.api-reference/10.pilot-to-cloud/00.mqtt/ (1 hour)
3. 60.api-reference/20.dock-to-cloud/00.mqtt/ (1 hour)
4. 10.overview/40.basic-concept/20.mqtt.md (30 min)
5. Specific feature MQTT files as needed

### For Frontend Developers
1. 30.feature-set/10.pilot-feature-set/10.pilot-access-to-cloud.md (20 min)
2. 10.overview/40.basic-concept/60.jsbridge.md (30 min)
3. 30.feature-set/10.pilot-feature-set/ (2 hours)
4. 60.api-reference/10.pilot-to-cloud/10.https/ (1 hour)
5. 50.debug/10.dji-pilot2-webview-debug.md (30 min)

### For DevOps/Infrastructure
1. 20.quick-start/10.environment-prepare-list.md (30 min)
2. 20.quick-start/30.docker-deployment-steps.md (1 hour)
3. 10.overview/40.basic-concept/ (1 hour)
4. 30.feature-set/20.dock-feature-set/60.hms.md (30 min - health/monitoring)
5. 50.debug/ (1 hour - troubleshooting)

---

## 📊 Version Tracking

**Cloud API Version 1.11.3** (Latest)
- Released: November 7, 2024
- This index covers: ALL features in v1.11.3
- All documentation files are current

**Files Updated in v1.11.3:**
- Remote control enhancements: `20.dock-feature-set/100.drc.md`
- RTCM data support: `20.dock-feature-set/40.dock-media-management.md`
- Emergency landing: `60.api-reference/20.dock-to-cloud/00.mqtt/20.dock/10.dock2/180.remote-control.md`

---

**Navigation Map Complete** ✅

*Use the table of contents and quick lookup tables above to rapidly locate specific documentation. Each file is a complete, standalone reference for its topic.*
