# Disaster Mesh (ResQ) — Offline Emergency Peer-to-Peer Communication Network

**Disaster Mesh** is a resilient, 100% offline-first Android application designed for disaster relief scenarios where **cellular towers, mobile data, and Wi-Fi infrastructure are damaged or completely unavailable**.

The system transforms off-the-shelf Android smartphones into ad-hoc communication nodes, forming a **multi-hop store-and-forward mesh network over Bluetooth Low Energy (BLE)** to broadcast life-safety SOS alerts, coordinate essential supplies, transmit push-to-talk voice notes, and navigate to offline relief shelters.

---

## 1. Core Architecture & Technology Stack

* **Platform**: Real Native Android Application (Kotlin)
* **UI Toolkit**: Jetpack Compose + Material 3 (Calm emergency high-contrast palette)
* **Local Persistence**: Room Database (SQLite with durability across app restarts)
* **Concurrency**: Kotlin Coroutines & Reactive `StateFlow` / `SharedFlow`
* **Transport**: Android Bluetooth Low Energy APIs (`BluetoothLeAdvertiser`, `BluetoothLeScanner`, `BluetoothGattServer`, `BluetoothGatt`)
* **Audio Compression**: Push-to-Talk MediaRecorder using AAC-LC mono @ 12.2 kbps
* **Location & Geodesy**: GPS Provider fallback with offline Haversine distance & bearing math
* **Background Operation**: Sticky Android Foreground Service with continuous radio duty cycling
* **Architecture**: Clean Architecture + Repository Pattern (Mesh routing protocol decoupled from transport)

```
┌─────────────────────────────────────────────────────────────┐
│                    Jetpack Compose UI                       │
│  (Home | SOS | Messages/PTT | Help Requests | Shelters)     │
└──────────────────────────────┬──────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────┐
│                    Repositories Layer                       │
│     (SOSRepo | ChatRepo | HelpRepo | ShelterRepo)           │
└──────────────┬──────────────────────────────┬───────────────┘
               │                              │
┌──────────────▼──────────────┐ ┌─────────────▼───────────────┐
│     Room Local Database     │ │      Mesh Routing Engine    │
│ (Entities, DAOs, Deduplic.) │ │  (Store-Forward, Queue, TTL)│
└─────────────────────────────┘ └─────────────┬───────────────┘
                                              │
                                ┌─────────────▼───────────────┐
                                │     BLE Transport Layer     │
                                │(Central GATT + Server Adv.) │
                                └─────────────────────────────┘
```

---

## 2. BLE Mesh Protocol & UUID Specifications

Every device operates simultaneously as a **BLE Peripheral** (broadcasting service advertisements & running a GATT Server) and a **BLE Central** (scanning for peer beacons & establishing GATT client connections).

### Centralized Service & Characteristic UUIDs

| Name | UUID | Permissions | Description |
|---|---|---|---|
| **`DISASTER_MESH_SERVICE`** | `0000d15a-0000-1000-8000-00805f9b34fb` | Primary Service | Main Disaster Mesh BLE Service |
| **`MESSAGE_CHARACTERISTIC`** | `0000d15b-0000-1000-8000-00805f9b34fb` | `WRITE`, `NOTIFY` | Encrypted wire packet payload transmission |
| **`ACK_CHARACTERISTIC`** | `0000d15c-0000-1000-8000-00805f9b34fb` | `WRITE`, `NOTIFY` | Instant packet delivery acknowledgements |
| **`DEVICE_INFO_CHAR`** | `0000d15d-0000-1000-8000-00805f9b34fb` | `READ` | Node Callsign / Alias and Node ID |
| **`VOICE_CHUNK_CHAR`** | `0000d15e-0000-1000-8000-00805f9b34fb` | `WRITE`, `NOTIFY` | Compressed audio stream chunk transfers |
| **`CCCD_DESCRIPTOR`** | `00002902-0000-1000-8000-00805f9b34fb` | `WRITE` | Client Characteristic Configuration |

---

## 3. Wire Packet Format & Protocol Rules

Every message transmitted across the mesh adheres to the compact `MeshPacket` model:

```json
{
  "id": "SOS-48291-A9F2",
  "s": "NODE-8F2A10",
  "r": "BROADCAST",
  "t": 1786812345678,
  "type": "SOS",
  "p": "TRAPPED|Node Survivor 1|Two people trapped on 2nd floor",
  "lat": 26.912400,
  "lon": 75.787300,
  "h": 0,
  "mh": 7,
  "pr": "CRITICAL",
  "sig": "f8a1c92b8d4e5f10"
}
```

### Store-and-Forward & Multi-Hop Relay Logic
1. **Packet Reception**: When Node B receives a packet from Node A via BLE GATT write:
2. **Deduplication Filter**: Node B checks `received_messages` table and in-memory LRU filter. If `messageId` exists, the packet is immediately dropped to prevent infinite loops ($A \to B \to C \to A$).
3. **Database Persistence**: If new, packet is recorded locally and dispatched to the active UI state.
4. **Immediate ACK**: Node B generates an `ACK` packet targeting `messageId` and broadcasts it back to Node A.
5. **Hop Count & TTL Enforcement**:
   - If `hopCount < maxHops`, Node B increments `hopCount = hopCount + 1`.
   - Node B enqueues the packet into its persistent `MessageQueue` for forwarding to all discovered peer nodes except the sender.
   - If `hopCount >= maxHops`, the packet is dropped from further forwarding.

---

## 4. Key Features

1. **High-Priority SOS Mode**:
   - Hold-to-activate protected distress trigger with double confirmation.
   - Categorized by emergency type: *Trapped, Medical, Fire, Flood, Earthquake, Accident, Missing Person, Other*.
   - Attaches GPS coordinates and broadcasts to all mesh nodes within range.
   - Live multi-hop relay and ACK confirmation tracker.
2. **Push-to-Talk (PTT) Voice Notes**:
   - "HOLD TO TALK" audio recording compressed with AAC-LC @ 12.2 kbps mono (~3KB for 3s note).
   - Relayed across the mesh and played back offline on recipient devices.
3. **Offline Amenity Help Requests**:
   - Request essential supplies: *Food, Drinking Water, Medicine, Clothes, Blankets, Power/Charging, Medical Assistance, Rescue*.
   - Set quantity, urgency, and GPS location.
   - Nearby volunteers can respond with *"I CAN HELP"* and coordinate assistance.
4. **I Am Safe Broadcast**:
   - One-touch safety notification broadcast with location tag to reassure family and rescue teams.
5. **Offline Shelter Navigation**:
   - Pre-loaded verified emergency relief shelter database with occupancy and facility tags.
   - Computes real-time Haversine distance and compass heading degree dial pointing directly towards the shelter.
6. **Tactical Radar**:
   - 100% offline Canvas radar widget displaying user at center, 5km range rings, and color-coded blips for active SOS alerts (Red), Help requests (Amber), Shelters (Green), and Mesh peers (Blue).
7. **Developer & Test Suite**:
   - In-app packet injection simulator to test Direct SOS, Multi-Hop Relay, Duplicate Drop, and TTL Expiry.
   - Real-time diagnostic event log stream (TX, RX, ACK, RELAY, DROP_DUP, DROP_TTL).
   - Full database purge & mesh state reset tool.

---

## 5. Physical Multi-Device Testing Protocols

### Prerequisites for Physical Testing
- Turn **OFF** Wi-Fi on all test devices.
- Turn **OFF** Mobile Data on all test devices.
- Turn **ON** Bluetooth and Location on all test devices.
- Grant all requested permissions on first launch.

### Test 1: Direct Two-Phone Communication ($A \to B$)
1. Open Disaster Mesh on **Phone A** and **Phone B**.
2. On **Phone A**, navigate to **Mesh Messages** $\to$ **Emergency Broadcast Channel**.
3. Send text `"Need bandage at sector 4"`.
4. **Phone B** receives the message within 1–3 seconds with status badge `Direct Broadcast`.
5. **Phone A** status updates to `ACK Received (Confirmed)`.

### Test 2: Three-Phone Multi-Hop Relay ($A \to B \to C$)
1. Place **Phone A** out of direct radio range of **Phone C**, with **Phone B** placed in the middle as a relay bridge:
   $$\text{Phone A} \longleftrightarrow \text{Phone B} \longleftrightarrow \text{Phone C}$$
2. On **Phone A**, trigger an **Emergency SOS** (*Trapped*).
3. **Phone B** receives the SOS (`hopCount = 0`), stores it, increments `hopCount = 1`, and automatically relays it.
4. **Phone C** receives the SOS with status `Relayed (1 hop)`.
5. **Phone A** live tracker shows `Relayed through 2 devices` and `ACK Received`.

### Test 3: Duplicate Message Loop Prevention ($A \to B \to C \to A$)
1. When Phone C forwards the packet back into the radio range of Phone A:
2. Phone A inspects `messageId`, detects that it has already processed this packet, and drops it.
3. Check Developer Mode on Phone A $\to$ **Real-Time Mesh Event Log** confirms `DROP_DUP: Duplicate packet dropped`.

### Test 4: TTL / Hop Limit Test
1. In Developer Mode on Phone A, tap **Test TTL Expiry** (packet with `hopCount = 5` and `maxHops = 5`).
2. Receiving nodes log `DROP_TTL: TTL expired at hop 5/5, not relaying further`.

### Test 5: Queue Persistence Across Phone Reboots
1. Create an SOS or Chat message on Phone A when no nearby devices are present.
2. Status will show `QUEUED`.
3. Force close or restart Phone A.
4. Reopen Disaster Mesh. The message remains intact in the Room database and automatically broadcasts once Phone B comes into range.

---

## 6. How to Build & Run in Android Studio

1. Open Android Studio (Hedgehog 2023.1.1 or Ladybug 2024.2+ recommended).
2. Select **Open** and choose the directory:
   `C:\Users\ASUS\.gemini\antigravity\scratch\disaster-mesh`
3. Allow Gradle to sync dependencies.
4. Connect an Android device via USB (with Developer Options & USB Debugging enabled).
5. Click **Run 'app'** (`Shift + F10`) to compile and install the debug APK.
6. Alternatively, build via command line:
   ```bash
   ./gradlew assembleDebug
   ```
   The resulting APK will be generated at:
   `app/build/outputs/apk/debug/app-debug.apk`

---

## 7. Real-World RF & Hardware Considerations

- **BLE Range**: Typical line-of-sight BLE range is 30–70 meters. Heavy reinforced concrete or collapsed rubble may attenuate RF signals.
- **Background Duty Cycling**: To prevent battery drain in long disaster situations, scanning runs in balanced duty cycles (12 seconds scanning, 3 seconds pause) managed by the sticky foreground service.
- **Simultaneous Central/Peripheral**: Most modern Android devices (Android 8.0+) support simultaneous advertising and scanning. On older legacy chipsets, the duty cycle seamlessly alternates between scanning and advertising modes.
