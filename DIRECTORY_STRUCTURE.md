# RS3Dev Repository Structure

This file documents the directory structure for RS3 Private Server development.

## Main Directory: C:\RS3Dev\

```
C:\RS3Dev\
??? .gitignore                    # Global gitignore for all repos
??? README.md                     # Master readme
??? ENVIRONMENT.md                # Environment configuration tracking
??? PROGRESS.md                   # Master progress tracker
?
??? OpenNXT/                      # Main server framework
?   ??? .git/
?   ??? build.gradle
?   ??? gradlew
?   ??? src/
?   ??? data/
?   ?   ??? config/
?   ?   ?   ??? server.toml      # Server configuration
?   ?   ??? launchers/
?   ?   ?   ??? win/
?   ?   ?       ??? original.exe # Original client (backup)
?   ?   ?       ??? patched.exe  # Patched client
?   ?   ??? cache/               # Game cache files
?   ?   ??? extracted/           # Extracted assets
?   ?   ??? xteas/               # XTEA decryption keys
?   ?   ??? prot/                # Protocol definitions
?   ?   ?   ??? 919/             # Build 919 specific
?   ?   ?       ??? packets.toml
?   ?   ?       ??? xteas.toml
?   ?   ??? rsa/                 # RSA keys (SECURE)
?   ?       ??? private.key      # Private key (DO NOT COMMIT)
?   ?       ??? public.key
?   ??? gradle/
?
??? rs3cache/                     # Asset extraction tool (Rust)
?   ??? .git/
?   ??? Cargo.toml
?   ??? src/
?   ??? target/
?
??? rs3nxt-ghidra-scripts/        # Ghidra analysis scripts
?   ??? .git/
?   ??? scripts/
?
??? Deobfuscator/                 # Client deobfuscator
?   ??? .git/
?   ??? src/
?   ??? build/
?
??? Ghidra/                       # Ghidra installation
?   ??? bin/
?   ??? ghidra_scripts/
?   ?   ??? rs3nxt/              # RS3 NXT scripts
?   ??? projects/
?       ??? RS3_Client/
?
??? tools/                        # Utility scripts and tools
?   ??? setup/
?   ?   ??? 01-setup-environment.ps1
?   ?   ??? 02-setup-repositories.ps1
?   ?   ??? 03-setup-dependencies.ps1
?   ?   ??? 04-setup-visual-studio.ps1
?   ??? build/
?   ?   ??? build-opennxt.ps1
?   ?   ??? build-rs3cache.ps1
?   ?   ??? build-all.ps1
?   ??? cache-management/
?   ?   ??? download-cache.ps1
?   ?   ??? verify-cache.ps1
?   ?   ??? extract-assets.ps1
?   ??? client-tools/
?   ?   ??? patch-client.ps1
?   ?   ??? download-client.ps1
?   ?   ??? test-client.ps1
?   ??? automation/
?       ??? pre-build-checks.ps1
?       ??? post-build-cleanup.ps1
?       ??? automated-testing.ps1
?
??? databases/                    # Database scripts
?   ??? migrations/
?   ?   ??? 001-initial-schema.sql
?   ??? schemas/
?   ?   ??? players.sql
?   ?   ??? character_data.sql
?   ?   ??? npcs.sql
?   ?   ??? items.sql
?   ?   ??? quests.sql
?   ??? backups/
?   ??? test-data/
?
??? documentation/                # Project documentation
?   ??? ARCHITECTURE.md
?   ??? SETUP_GUIDE.md
?   ??? DEVELOPER_GUIDE.md
?   ??? API_DOCUMENTATION.md
?   ??? COMBAT_SYSTEM.md
?   ??? MAP_SYSTEM.md
?   ??? NETWORK_PROTOCOL.md
?   ??? TROUBLESHOOTING.md
?   ??? diagrams/
?       ??? system-architecture.md
?       ??? network-flow.md
?       ??? combat-flow.md
?
??? tests/                        # Test files and test data
?   ??? unit/
?   ??? integration/
?   ??? performance/
?   ??? test-data/
?
??? configs/                      # Configuration templates
?   ??? server.toml.template
?   ??? database.config.template
?   ??? client-launcher.config
?
??? backups/                      # Backup directory
?   ??? rsa-keys/
?   ??? databases/
?   ??? clients/
?
??? logs/                         # Log files
    ??? build/
    ??? server/
    ??? extraction/
    ??? errors/
```

## File Purposes

### Core Repositories
- **OpenNXT/**: Main Kotlin-based server framework
- **rs3cache/**: Rust tool for cache reading and asset extraction
- **rs3nxt-ghidra-scripts/**: Ghidra plugin for protocol analysis
- **Deobfuscator/**: Java deobfuscation tool

### Data Directories
- **data/cache/**: Downloaded RS3 game cache (large)
- **data/extracted/**: Extracted game assets
- **data/xteas/**: XTEA decryption keys by region
- **data/prot/**: Protocol definitions by build version
- **data/rsa/**: RSA encryption keys (KEEP SECURE!)

### Tools
- **tools/setup/**: Initial setup scripts
- **tools/build/**: Build automation
- **tools/cache-management/**: Cache operations
- **tools/client-tools/**: Client patching and testing
- **tools/automation/**: Pre/post build hooks

### Documentation
Generated and manual documentation for setup, API, and troubleshooting

## Important Notes

1. **Never commit**:
   - Original or patched client executables
   - Private RSA keys
   - Database credentials
   - Personal configuration files

2. **Cache Management**:
   - Cache files are large (1-10GB)
   - Use .gitignore to exclude
   - Document download locations
   - Maintain checksums for verification

3. **Repository Init**:
   ```bash
   cd C:\RS3Dev
   git init
   git add .gitignore README.md ENVIRONMENT.md
   git commit -m "Initial RS3Dev structure"
   ```

4. **Cloning Dependencies**:
   ```bash
   cd C:\RS3Dev
   git clone https://github.com/Techdaan/OpenNXT.git
   git clone https://github.com/mejrs/rs3cache.git
   git clone https://github.com/Techdaan/rs3nxt-ghidra-scripts.git
   git clone https://github.com/AlterRS/Deobfuscator.git
   ```
