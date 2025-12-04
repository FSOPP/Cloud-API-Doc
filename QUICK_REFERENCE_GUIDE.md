# 🚁 DJI Cloud API v1.11.3 — Feature Design Quick Reference

**Language**: English  
**Documentation Version**: v1.11.3 (November 2024)  
**Files Cached**: 150+ markdown documents  
**Last Updated**: 2024-12-04

---

## 📋 QUICK NAVIGATION

### I Need To... → GO TO...

| Goal | Primary File | Location |
|------|--------------|----------|
| **Understand the system** | Product Architecture | `10.overview/20.product-architecture.md` |
| **Check device support** | Product Support | `10.overview/30.product-support.md` |
| **Learn API protocols** | Basic Concepts | `10.overview/40.basic-concept/` |
| **Build Pilot 2 integration** | Pilot Feature Set | `30.feature-set/10.pilot-feature-set/` |
| **Build Dock integration** | Dock Feature Set | `30.feature-set/20.dock-feature-set/` |
| **See MQTT API details** | Dock-to-Cloud MQTT | `60.api-reference/20.dock-to-cloud/00.mqtt/` |
| **See HTTPS API details** | Pilot-to-Cloud HTTPS | `60.api-reference/10.pilot-to-cloud/10.https/` |
| **Debug issues** | Debugging Guide | `50.debug/` |
| **Fix errors** | Error Code Reference | `71.error-code.md` |
| **Get answers** | FAQ | `80.faq.md` |
| **Plan waypoints** | WPML Format | `60.api-reference/00.dji-wpml/` |
| **Implement livestream** | Livestream Features | `30.feature-set/10.pilot-feature-set/30.pilot-livestream.md` |

---

## 🎯 SUPPORTED HARDWARE MATRIX

### Aircraft Models
```
Pilot 2 Compatible:          Dock Compatible:
├─ Matrice 350 RTK          ├─ Matrice 3D/3TD (M3D)
├─ Matrice 300 RTK          ├─ Matrice 30/30T (M30)
├─ Matrice 30/30T (M30)      └─ Aircraft (via dock)
├─ Matrice 3E/3T (M3E)
├─ Matrice 3M
└─ Matrice 3 Enterprise Series

Remote Controllers:          Dock Models:
├─ DJI RC Plus              ├─ DJI Dock 1
├─ DJI RC Pro Enterprise    └─ DJI Dock 2 ⭐ (Latest)
└─ Smart Controller Ent.
```

### Minimum Firmware Requirements (v1.11.3)
- **DJI Pilot 2**: 10.1.0.30+
- **DJI Dock 2**: 10.01.32.05+
- **Matrice 3D/3TD**: 10.01.32.05+
- **Matrice 350 RTK**: 10.01.00.09+
- **Matrice 30/30T**: 10.01.00.14+
- **DJI RC Pro Enterprise**: 02.01.05.07+

---

## 🔌 PROTOCOL COMPARISON

### MQTT (Real-Time, Lightweight)
**Use For**: Status updates, commands, events  
**Best For**: Frequent operations, real-time requirements  
**Overhead**: Low (~100 bytes per message)  
**Latency**: <100ms typical

```json
PUBLISH dji/pilot/aircraft/properties/battery
{
  "timestamp": 1701638400,
  "id": "msg_001",
  "params": {
    "battery_capacity_value": 2400,
    "battery_voltage": 11.5
  }
}
```

### HTTPS (Reliable, Large Data)
**Use For**: File upload/download, waypoints, media  
**Best For**: One-time operations, large payloads  
**Overhead**: Higher (~500 bytes headers)  
**Latency**: 200-500ms typical

```
POST /api/v1/upload/media
Authorization: Bearer token
Content-Type: application/octet-stream

[binary file data]
```

### WebSocket (Real-Time Events)
**Use For**: Event streaming, notifications  
**Best For**: Live updates, continuous monitoring  
**Overhead**: Medium (~200 bytes per message)  
**Latency**: <50ms typical

```json
{
  "type": "event",
  "channel": "device_status",
  "data": {
    "event": "battery_low",
    "level": 10
  }
}
```

---

## 📦 10 PILOT 2 FEATURES

### 1️⃣ Cloud Access
- Device registration via DJI Pilot 2
- Cloud credential management
- Multi-device support
- Status: ✅ Core foundation

### 2️⃣ Situation Awareness
- Real-time GPS position
- Aircraft orientation (pitch/roll/yaw)
- Altitude, speed, signal strength
- Battery status
- Status: ✅ Fully implemented

### 3️⃣ Live Streaming
- RTMP (traditional)
- WebRTC (low-latency) ⭐ NEW
- Agora (cloud-native)
- GB28181 (Chinese standard)
- RTSP (generic)
- Multi-camera switching support
- Status: ✅ Fully implemented

### 4️⃣ Map Elements
- Create/update/delete waypoints
- Cluster markers
- GIS integration
- Spatial data sync
- Status: ✅ Fully implemented

### 5️⃣ Media Management
- Photo upload to cloud
- Video upload with metadata
- Multiple storage backends (S3, MinIO, OSS)
- Fingerprint verification
- Priority upload queue
- Status: ✅ Fully implemented

### 6️⃣ Wayline Management
- WPML 2.0 format
- Route planning
- Conditional task execution
- Resume from breakpoint
- Pause/resume mission
- Status: ✅ Fully implemented

### 7️⃣ Log Retrieval
- System diagnostics
- Flight data export
- Performance metrics
- Troubleshooting data
- Status: ✅ Fully implemented

### 8️⃣ Third-Party Apps
- Plugin architecture
- Custom app launcher
- Embedded capabilities
- Status: ✅ Partial implementation

### 9️⃣ Direct Remote Control (DRC)
- Real-time flight control
- Gimbal rotation control
- Camera parameter adjustment (exposure, shutter, ISO)
- One-key takeoff/landing
- Fly-to-point navigation
- Subject zoom (M3E/M3T)
- Status: ✅ Fully implemented

### 🔟 Flight Safety Notifications
- Geofence alerts
- Low battery warnings
- Signal loss
- Emergency procedures
- Status: ✅ Fully implemented

---

## 📦 12 DOCK FEATURES

| # | Feature | Key Capability | Status |
|---|---------|----------------|--------|
| 1 | **Cloud Access** | Dock-to-cloud registration | ✅ |
| 2 | **Device Management** | Settings, status, config | ✅ |
| 3 | **Live Streaming** | Multi-camera, WebRTC | ✅ |
| 4 | **Media Management** | Upload, RTCM data, sync | ✅ |
| 5 | **Wayline Management** | Batch scheduling, recovery | ✅ |
| 6 | **HMS (Health Management)** | 200+ alarm codes | ✅ |
| 7 | **Remote Debugging** | 4G dongle, diagnostics | ✅ |
| 8 | **Firmware Upgrade** | OTA, rollback | ✅ |
| 9 | **Remote Log** | Log collection & export | ✅ |
| 10 | **DRC (Live Flight Control)** | Cloud-based operation | ✅ |
| 11 | **Custom Flight Area** | Geo-fencing, templates | ✅ |
| 12 | **Multi-Dock Coordination** | ⭐ NEW v1.11.1 | ✅ |

---

## 🚀 LATEST FEATURES (v1.11.3 — Nov 2024)

### New in v1.11.3
- ✨ **RTCM Data Support** - Synchronize terrain data to cloud
- ✨ **Enhanced Payload Control** - Timed shots, link zoom
- ✨ **Force Close Dock Cover** - Message confirmation API
- ✨ **PSDK Interconnection** - Expanded payload ecosystem
- ✨ **Flight Safety Advance Check** - Pre-flight terrain verification

### New in v1.11.0-v1.11.2
- **Gimbal Remote Control** - M3E/M3T gimbal from cloud
- **WebRTC Livestream** - Low-latency video transmission
- **Multi-Dock Hardware Support** - Coordinated drone fleet
- **Camera Switching** - Mid-stream lens selection
- **Infrared Features** - Temperature measurement display

### Coming Soon
- Direct file playback from cloud
- Advanced analytics dashboard
- Machine learning model integration

---

## 🔄 TYPICAL WORKFLOW

### Scenario: Autonomous Perimeter Inspection

```
1. PLAN
   └─ Create WPML waypoint file (.kml)
      └─ Specify: Route, altitude, speed, gimbal angles

2. UPLOAD
   └─ HTTPS POST /api/v1/upload/waypoint
      └─ Upload KML file to cloud storage

3. REGISTER
   └─ Associate with dock via MQTT
      └─ Topic: dji/dock/wayline/issue_waypoint_task

4. EXECUTE
   └─ MQTT publish: flighttask_execute
      └─ Dock launches drone, follows waypoint

5. MONITOR
   └─ WebSocket subscribe to events
      └─ Real-time: Position, altitude, gimbal status
      └─ Alerts: Geofence, obstacle, RTK status

6. RETRIEVE
   └─ On mission complete:
      └─ HTTPS GET /api/v1/media/list
      └─ Download inspection photos/video

7. ANALYZE
   └─ Process media with custom algorithms
      └─ Generate report with findings
```

**Protocols Used**: HTTPS (upload/download), MQTT (control), WebSocket (monitoring)  
**Time Required**: 15-45 minutes (depending on coverage area)

---

## 📊 ARCHITECTURE DECISION TREE

```
Which Gateway?
├─ Manual operations
│  └─> Use DJI Pilot 2 (mobile-first)
│      └─ Protocols: MQTT + HTTPS + WebSocket
│      └─ Features: Live streaming, map elements
│
├─ Automated missions
│  └─> Use DJI Dock (headless)
│      └─ Protocols: Primarily MQTT
│      └─ Features: Wayline scheduling, HMS monitoring
│
└─ Specialized workflow
   └─> Use Custom App (embedded WebView)
       └─ Protocol: JSBridge + background MQTT
       └─ Features: Custom UI + drone control

Which Protocol?
├─ Status updates (battery, position, signal)
│  └─> MQTT (lightweight, real-time)
│
├─ File transfer (photos, waypoints, firmware)
│  └─> HTTPS (reliable, chunked upload)
│
└─ Event notifications (alerts, state changes)
   └─> WebSocket (streaming, low-latency)
```

---

## 🛠️ IMPLEMENTATION ROADMAP

### Week 1: Foundation
- [ ] Deploy MQTT broker (test environment)
- [ ] Setup HTTPS endpoints (file upload)
- [ ] Create WebSocket listener
- [ ] Map device thing model to code objects

### Week 2: Core Integration
- [ ] Implement device registration (Pilot 2 or Dock)
- [ ] Build MQTT pub/sub infrastructure
- [ ] Handle authentication & credentials
- [ ] Implement error handling (see error-code.md)

### Week 3: Features
- [ ] **Feature 1**: Live streaming (protocol selection)
- [ ] **Feature 2**: Waypoint management (WPML format)
- [ ] **Feature 3**: Media upload/download

### Week 4: Testing & Optimization
- [ ] Multi-device testing (M30, M300, M3D)
- [ ] Error scenario testing (network failures)
- [ ] Performance testing (throughput, latency)
- [ ] Security audit

---

## 🔐 SECURITY ESSENTIALS

1. **Authentication**
   - OAuth 2.0 token-based
   - Token refresh before expiry
   - Secure storage of credentials

2. **Data Encryption**
   - TLS 1.2+ for HTTPS
   - Use MQTT with SSL/TLS
   - Encrypt sensitive payloads

3. **Access Control**
   - Role-based permissions
   - Device ownership validation
   - Geo-location restrictions (custom)

4. **Compliance**
   - Airspace regulations (visual line of sight)
   - Local drone laws (flight permits)
   - Data residency requirements

---

## 📈 PERFORMANCE TARGETS

| Metric | Target | Protocol |
|--------|--------|----------|
| Device Status Latency | <1 second | MQTT |
| Command Execution | <500ms | MQTT |
| File Upload (1GB) | <10 minutes | HTTPS |
| Event Notification | <100ms | WebSocket |
| Waypoint Download | <2 seconds | HTTPS |
| Live Stream Latency | <3 seconds (RTMP), <1s (WebRTC) | Stream |

---

## 🐛 COMMON ISSUES & SOLUTIONS

| Problem | Cause | Solution |
|---------|-------|----------|
| Device offline | Network connectivity | Check firewall, VPN, ISP |
| Slow file upload | Bandwidth limited | Use chunked upload, retry logic |
| MQTT connection fails | Broker unreachable | Verify broker address, port 1883 |
| WebSocket timeout | Long inactivity | Implement heartbeat/ping |
| Waypoint not executing | Firmware mismatch | Verify min firmware version |
| Media files missing | Upload incomplete | Check fingerprint, retry |

---

## 📚 ESSENTIAL READING ORDER

For **First-Time Integration**:
1. Section 10.overview/20.product-architecture.md (15 min)
2. Section 10.overview/40.basic-concept/ (20 min)
3. Section 20.quick-start/10.environment-prepare-list.md (10 min)
4. Your chosen feature set (Section 30) (30 min)
5. Corresponding API reference (Section 60) (45 min)

For **Advanced Features**:
1. Section 30.feature-set/ (all features) (2 hours)
2. Section 60.api-reference/ (deep dive) (3 hours)
3. Section 50.debug/ (troubleshooting) (1 hour)
4. Section 71.error-code.md (1 hour)

---

## 🔗 EXTERNAL RESOURCES

- **DJI Official SDK**: https://developer.dji.com/
- **MQTT Broker**: Mosquitto, HiveMQ, EMQX
- **WebSocket Libs**: socket.io, ws (Node.js), Tyrus (Java)
- **Testing Tools**: Postman (HTTPS), MQTTX (MQTT), Wireshark (network)

---

## 📞 SUPPORT & ESCALATION

| Issue Level | Contact | Response Time |
|------------|---------|----------------|
| SDK/API questions | DJI Developer Forum | 24-48 hours |
| Product bugs | GitHub Issues (DJI repos) | 24-48 hours |
| Integration problems | DJI Slack Community | 4-24 hours |
| Emergency (production down) | DJI Support Hotline | 1-2 hours |

---

## ✅ PRE-LAUNCH CHECKLIST

- [ ] All devices tested with target firmware version
- [ ] MQTT broker configured with appropriate QoS
- [ ] HTTPS certificates valid and updated
- [ ] Error handling covers 200+ error codes
- [ ] Monitoring & alerting configured
- [ ] Rollback plan documented
- [ ] Load testing completed (throughput verified)
- [ ] Security audit passed
- [ ] Documentation (API, configuration, runbooks) complete
- [ ] Team training completed

---

**🎉 YOU'RE READY TO BUILD!**

For detailed technical reference, see the companion file:  
📄 `EN_DOCUMENTATION_ANALYSIS_SUMMARY.md`

All 150+ English documentation files are now cached and indexed.  
Start designing your DJI Cloud API integration today! 🚀
