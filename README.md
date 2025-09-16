# Multi‑Display Support Architecture for Android Automotive OS

## Overview

This document presents a proposed architecture to enable **multi‑display support** in an Android Automotive OS (AAOS) environment. The solution allows independent operation of a **Central Display (Driver)**, **Co‑Driver Display (CDD)**, and **Rear Passenger Display**, while ensuring safety, performance, and compatibility with existing AAOS principles.

---

## Problem Statement

Current AAOS implementations mainly target the central driver display. However, modern vehicles feature multiple screens for different occupants. The system must:

- Support **independent displays** per occupant zone.
- Handle **independent inputs** (touch, rotary, voice) per display.
- Ensure **driver distraction mitigation**.
- Allow **apps** (system and user) to run across multiple displays.
- Maintain **performance efficiency**.

---

## Architectural Components

### 1. **CarDisplayManager**
- Tracks all available displays across zones.
- Maintains mapping between occupant zones and display IDs.
- Provides APIs to query display type (`Driver`, `Co‑Driver`, `Rear`).

### 2. **AppCoordinator**
- Manages launching apps on the correct display.
- Decides whether to launch a **new instance** of an app or mirror state from another zone.
- Uses **ActivityOptions#setLaunchDisplayId** to bind apps to displays.

### 3. **InputRouter**
- Routes input events (touch, rotary, voice) to the correct display context.
- Maps hardware input devices (e.g., knobs) to zones.
- Supports zone‑aware voice commands.

### 4. **ContentManager**
- Enforces driver distraction rules.
- Restricts Driver Display to **Distraction‑Optimized UIs** when the vehicle is moving.
- Pauses or disables non‑critical apps (e.g., video playback) while driving.

### 5. **DisplayPowerManager**
- Controls brightness, frame rate, and on/off state of secondary displays.
- Optimizes GPU/CPU load across multiple displays.

### 6. **Multi‑Display Communication Layer**
- Enables communication between app instances running on different displays/zones.
- Uses **CarOccupantConnectionManager** for message passing.

---

## Safety Considerations

- **Driver Display** → Critical info only (speed, nav, alerts).
- **Co‑Driver Display** → Entertainment, maps, media controls (enabled only if safe).
- **Rear Passenger Displays** → Entertainment apps, independent sessions.
- Use **voice and glanceable UIs** to minimize distraction.

---

## Pseudocode Examples

### Launch App on a Specific Display
```java
void launchAppOnDisplay(AppIntent intent, int displayId) {
    ActivityOptions opts = new ActivityOptions();
    opts.setLaunchDisplayId(displayId);
    startActivity(intent, opts.toBundle());
}
```

### Zone‑Based App Launcher
```java
List<Zone> zones = CarOccupantZoneManager.getAllOccupantZones();
for (Zone zone : zones) {
    UserHandle user = zone.getUser();
    Display mainDisplay = zone.getDisplay(DisplayType.MAIN);

    Intent home = new Intent(ACTION_CAR_LAUNCHER);
    ActivityOptions opts = new ActivityOptions();
    opts.setLaunchDisplayId(mainDisplay.getDisplayId());
    startActivityAsUser(home, user, opts.toBundle());
}
```

### Input Routing
```java
void onInputEvent(InputEvent e) {
    Display target = identifyDisplayForEvent(e);

    if (e.isTouch()) {
        dispatchTouchToDisplay(target, e);
    } else if (e.isRotary()) {
        dispatchRotaryToDisplay(target, e);
    } else if (e.isVoiceCommand()) {
        handleVoiceCommand(e);
    }
}
```

### Safety Enforcement
```java
void updateUIState(boolean isMoving) {
    if (isMoving) {
        showSafeUIOnDisplay(driverDisplay);
        if (videoPlayer.isPlaying()) videoPlayer.pause();
    } else {
        allowFullUIOnAllDisplays();
    }
}
```

### Multi‑Display Communication
```java
// Sender (Driver zone)
CarOccupantConnectionManager conn = getCarManager(...);
conn.requestConnection(targetZone, executor, callback);
conn.sendPayload(targetZone, routeInfoBundle);

// Receiver (Passenger zone)
class RouteReceiver extends AbstractReceiverService {
    @Override
    public void onReceivePayload(Bundle data) {
        updateRouteUI(data);
    }
}
```

---

## Performance Optimizations

- **Resource sharing** → Render once, reuse across displays.
- **Frame rate control** → Lower refresh rate on secondary screens when idle.
- **Task scheduling** → Suspend background apps on inactive displays.
- **Audio multi‑zone routing** → Independent playback per seat.

---

## Conclusion

This architecture treats each seat in the car as an **independent Android environment**, while maintaining central coordination and safety. Using AAOS multi‑display APIs, multi‑user support, and strict distraction controls, this design achieves:

- Independent display control.
- Seamless app experience across zones.
- Driver safety compliance.
- Optimized performance for multi‑display systems.

---

