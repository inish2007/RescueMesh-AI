# RescueMesh AI

Offline-first collaborative intelligence Android application designed for disaster-response teams operating in network-denied environments without cloud or internet infrastructure.

## Key Features
- **Mesh Synchronization (NearbyMeshTransport, SyncCoordinator)**: Peer-to-peer state sync using Google Nearby Connections (P2P_CLUSTER) over Bluetooth Low Energy and Wi-Fi Aware, with digest-based sync, outbox retries, and hop-limited relaying.
- **Conflict-Preserving Map Fusion (MapFusionEngine)**: Graph state machine tracking UNKNOWN, REPORTED_OPEN, REPORTED_BLOCKED, VERIFIED_CLEAR, VERIFIED_BLOCKED, and CONFLICTED road/node statuses.
- **Safety-First Routing (RoutePlanner)**: Dijkstra pathfinder with uncertainty/risk penalties that strictly excludes blocked edges.
- **Value-of-Information Prioritization (PriorityScheduler)**: Schedules critical observations with a safety floor ( \ge 0.80$).
- **Offline Persistence**: Room database (RescueMeshDatabase) storing observations, map nodes/edges, peers, outbox, metrics, and missions.

## Tech Stack
- **Language:** Kotlin
- **UI:** Jetpack Compose + Material 3 (HomeScreen, ObservationScreen, MapScreen, PeersScreen, MetricsScreen)
- **Database:** Room
- **Networking:** Google Nearby Connections P2P Mesh
- **Build:** Gradle (Kotlin DSL)

## Getting Started
1. Clone the repository and open in Android Studio.
2. Sync Gradle and build the project:
   ```bash
   ./gradlew assembleDebug
   ```
3. Install on two or more Android devices to test offline P2P mesh synchronization.

## License
MIT License — see [LICENSE](LICENSE).