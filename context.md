# EasyBackup - Complete Platform Context

## Vision Statement
Build a completely hands-free local backup system that automatically backs up files from an Android phone to a Windows PC without requiring an internet connection, similar to Syncthing, Google Photos, and AirDroid but only over local Wi‑Fi.

## Primary Objectives
- Automatically discover the user's PC
- Connect over the same Wi‑Fi network
- Identify new files not previously backed up
- Transfer files locally
- Recover from interruptions
- Maintain logs and statistics
- Run automatically when the PC starts
- Require little to no user interaction after initial setup

## Version 1 Scope

### Supported Features
- Android (Flutter) client
- Windows Desktop server
- Local Wi‑Fi transfers
- Automatic device discovery
- Automatic backup
- Resume interrupted transfers
- Logs
- Statistics
- Background operation
- Device pairing
- Duplicate detection

### Not Included in V1
- USB support
- Cloud backup
- iOS support
- NAS support
- End‑to‑end encryption
- Multiple PC synchronization
- Internet‑based transfer
- Compression
- Remote access

## Architecture Overview

### System Architecture
```
Android Phone (Flutter Client)
    |
    | Same Wi‑Fi Network
    |
Windows PC (Flutter UI + Python Background Service)
    |
SQLite Database
    |
Backup Storage
```

### Component Roles
- **Windows Application**: Acts as the SERVER
  - Starts automatically on Windows startup
  - Runs in the system tray
  - Listens continuously for incoming devices
  - Advertises itself over the LAN using mDNS/Zeroconf
  - Maintains backup history
  - Maintains transfer logs
  - Stores metadata in SQLite

- **Android Application**: Acts as the CLIENT
  - Runs background services
  - Scans for the PC automatically
  - Pairs with the PC
  - Scans local files
  - Compares against previous backups
  - Uploads only new files

## Detailed Specifications

### Device Discovery
- Uses mDNS/Zeroconf
- PC advertises as `Backup-PC.local`
- Android client automatically discovers without manual IP entry

### Device Pairing
- Initial setup: PC displays 4‑digit pairing code
- Phone asks user to "Enter PC Pairing Code"
- After successful pairing: stores device ID, PC ID, and relationship in SQLite
- Authentication settings: ON/OFF
  - If OFF: automatically reconnect forever
  - If ON: require pairing again

### Unique Device Identification
- **PC ID**: Format like `DESKTOP-AB234`
- **Phone ID**: Format like `ANDROID-X927K`
- Stores: Device Name, Device ID, First Connected Date, Last Backup Date

### Supported File Types
- **Images**: JPG, PNG, WEBP, HEIC
- **Videos**: MP4, MKV, MOV
- **Music**: MP3, WAV, FLAC
- **Documents**: PDF, DOCX, XLSX, TXT, PPTX
- **Others**: Everything else

### Backup Structure
```
Backups/
└── Samsung S24/
    ├── Images/
    │   └── 2026/
    │       └── 07/
    ├── Videos/
    ├── Music/
    ├── Documents/
    └── Others/
```
Supports multiple phones.

### File Scanning (Android)
- Scans MediaStore
- Scans Download folder
- Scans Documents
- Detects new and modified files
- Maintains a local SQLite database with: File path, File size, Last modified, SHA256 hash, Backup status, Backup date

### Duplicate Detection
- Never compares filenames
- Always compares: SHA256 Hash, Size, Last Modified
- If hash already exists: SKIP

### File Transfer
- Uses TCP Socket Communication
- Chunked Uploads with 5 MB chunk size
- Benefits: Progress tracking, Resume support, Recovery after interruption

### Interrupted Transfers
- Recovers from: Power loss, Wi‑Fi loss, App crashes, PC shutdown, Phone restart
- Stores transfer state: File ID, Current Chunk, Total Chunks, Progress
- Resume from where it left off unless corruption detected

## Database Schemas

### Windows Database (SQLite)
- **DEVICES**: ID, Name, Last Seen
- **BACKUPS**: ID, Device ID, File Name, Hash, File Type, Size, Backup Date
- **TRANSFER_LOGS**: ID, Status, Duration, Failure Reason
- **TRANSFER_STATE**: File ID, Current Chunk, Progress

### Android Database (SQLite)
- **FILES**: File Path, Hash, Status
- **DEVICES**: PC ID, Pairing Status
- **SYNC_HISTORY**: Date, Files Uploaded

## Windows Application Features
- Dashboard: Connected Devices, Total Files, Storage Used, Last Backup, Transfer Speed, Pending Uploads, Failed Uploads
- Sections: Dashboard, Devices, Logs, Statistics, Settings
- System Tray: Pause Backups, Resume, Exit

## Android Application Features
- Screens: Dashboard, Devices, Backup History, Statistics, Settings
- Dashboard: PC Status, Files Backed Up, Last Backup, Pending Files, Transfer Progress

## Settings
### Phone Settings
- Auto Backup ON/OFF
- Authentication ON/OFF
- Backup Folder Selection
- Enable Notifications

### PC Settings
- Startup With Windows
- Authentication ON/OFF
- Change Backup Directory
- Maximum Concurrent Transfers
- Enable Logging

## Background Operation
- **Android**: Use Foreground Services, WorkManager, detects Wi‑Fi connection, searches for paired PC, begins synchronization automatically
- **Windows**: Start with Windows, continue running in background, listen indefinitely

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

### Communication
- TCP Sockets
- JSON Metadata
- Chunk Transfers

## Development Plan (All Phases)

### Phase 1: Project Setup, Folder Structure, Architecture
- [x] Create overall project folder structure
- [x] Create Flutter client project folder structure (clean architecture)
- [x] Create Windows server project folder structure (Flutter + Python)
- [x] Create README with architecture explanation
- [x] Create context.md

### Phase 2: Windows TCP Server & SQLite Setup
- Create Python service TCP server
- Set up SQLite database with tables (DEVICES, BACKUPS, TRANSFER_LOGS, TRANSFER_STATE)
- Implement basic TCP connection handling
- Test basic connection between client and server

### Phase 3: mDNS Discovery
- Implement Zeroconf/mDNS advertising on Windows
- Implement mDNS discovery on Android
- Test automatic device discovery

### Phase 4: Device Pairing
- Implement 4‑digit pairing code generation on PC
- Implement pairing code input on Android
- Implement pairing verification and authentication
- Store device relationships in SQLite

### Phase 5: Android File Scanner
- Implement MediaStore scanning on Android
- Implement Download folder scanning
- Implement Documents folder scanning
- Store file metadata in Android SQLite database

### Phase 6: Hash Generation
- Implement SHA256 hash generation for files
- Store hash in Android SQLite database
- Test hash generation and verification

### Phase 7: Chunk Transfers
- Implement 5 MB chunked file transfers over TCP
- Implement chunk metadata transfer
- Test full file transfer

### Phase 8: Resume Interrupted Transfers
- Implement transfer state storage
- Implement resume functionality
- Test recovery from interruptions

### Phase 9: Logging
- Implement logging system on both platforms
- Store transfer logs
- Implement log viewing UI

### Phase 10: Dashboard UI
- Build Windows Flutter UI (Dashboard, Devices, Logs, Statistics, Settings)
- Build Android Flutter UI (Dashboard, Devices, Backup History, Statistics, Settings)

### Phase 11: Background Services
- Implement Android foreground service and WorkManager
- Implement Windows auto‑start and system tray
- Test background operation

### Phase 12: Optimization
- Optimize file scanning performance
- Optimize transfer speed
- Optimize database queries

### Phase 13: Testing
- Test all features end‑to‑end
- Test edge cases (interruptions, large files, etc.)
- Test on real devices

### Phase 14: Packaging
- Package Android APK
- Package Windows desktop app
- Create installation documentation
