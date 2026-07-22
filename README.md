# EasyBackup - Local Android to Windows Backup System

## Project Overview
EasyBackup is a completely hands-free local backup system that automatically backs up files from an Android phone to a Windows PC without requiring an internet connection.

## Architecture
- **Android Client (Flutter)**: Runs on Android devices, scans files, discovers PCs, and uploads files.
- **Windows Server (Flutter + Python)**: Runs on Windows, listens for connections, manages backups, and stores files.

## Phase 1: Project Setup & Folder Structure
This phase establishes the project structure using clean architecture for both components.

### Folder Structure
```
EasyBackup/
├── android_client/                # Flutter Android app
│   └── lib/
│       ├── core/                  # Core utilities (constants, errors, network, utils)
│       ├── data/                  # Data layer (datasources, models, repositories)
│       ├── domain/                # Domain layer (entities, repositories, usecases)
│       └── presentation/          # Presentation layer (viewmodels, views, widgets)
└── windows_server/                # Windows desktop app
    ├── flutter_ui/                # Flutter UI for Windows
    └── python_service/            # Python background service
        ├── src/
        │   ├── core/              # Core utilities
        │   ├── api/               # FastAPI endpoints
        │   ├── database/          # SQLite database logic
        │   ├── network/           # TCP server for file transfers
        │   ├── discovery/         # mDNS/Zeroconf discovery
        │   ├── storage/           # File storage management
        │   └── utils/             # Helpers
        └── logs/                  # Log files
```

## Technology Stack
### Android Client
- Flutter
- SQLite
- WorkManager
- permission_handler
- network_info_plus
- crypto
- path_provider

### Windows Server
- Flutter Desktop UI
- Python Background Service
- FastAPI
- SQLite
- Zeroconf
- asyncio

## Development Phases
1. Project setup, folder structure, architecture
2. Windows TCP server, SQLite setup
3. mDNS discovery
4. Device pairing
5. Android file scanner
6. Hash generation
7. Chunk transfers
8. Resume interrupted transfers
9. Logging
10. Dashboard UI
11. Background services
12. Optimization
13. Testing
14. Packaging
