# Chrome Apollo Profile

A complete Chrome browser profile snapshot for Apollo (app.apollo.io) including cached data, application state, and browsing history.

## Contents

This archive contains a full Chrome user profile directory with:
- **Cache Data**: Cached web content, images, and resources
- **Databases**: SQLite databases for cookies, site data, autofill, and bookmarks
- **IndexedDB**: Application-specific IndexedDB storage
- **Local Storage**: Site-specific local storage data
- **Session State**: Saved session information and extension data

## Structure

```
Default/                          # Main profile directory
├── Cache/                        # Web cache
├── Code Cache/                   # Compiled JavaScript cache
├── Session Storage/              # Session storage databases
├── Local Storage/                # Local storage databases
├── IndexedDB/                    # IndexedDB data
├── Sync Data/                    # Sync state
└── [Various .db files]           # SQLite databases
GraphiteDawnCache/                # GPU rendering cache
[Cookie and preference files]      # Profile configuration
```

## Tech Stack

- **Format**: Chrome Profile Directory
- **Databases**: SQLite 3
- **Cache**: LevelDB (for IndexedDB and LocalStorage)
- **Size**: ~2800+ files, approximately 100+ MB total

## Setup

No setup required—this is a read-only archive. To use this profile:

1. **Backup your current profile** (important!)
   ```bash
   mv ~/.config/google-chrome/Default ~/.config/google-chrome/Default.backup
   ```

2. **Extract this profile**
   ```bash
   cp -r chrome-apollo-profile/Default ~/.config/google-chrome/
   ```

3. **Restart Chrome** to load the profile

## Usage

This profile is intended for:
- Reference and archival of Apollo application state
- Development and testing with pre-populated browser data
- Analysis of browser cache and application storage

## Notes

- This profile contains application state snapshots and cached data
- All URLs, cookies, and browsing history are preserved as-is
- Large cache files are tracked but should not be committed; see `.gitignore`
- This is a point-in-time snapshot and not actively maintained

## License

This profile archive is provided as-is for reference purposes.
