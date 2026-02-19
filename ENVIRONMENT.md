# RS3Dev - Environment Configuration & Tracking

**Last Updated**: 2025-01-01
**Environment Type**: Development
**Target Platform**: Windows 11 / Windows Server
**Target Build**: OpenNXT 919

---

## System Information

### OS & Hardware
- **Operating System**: Windows (version TBD)
- **Architecture**: x64
- **RAM Available**: (Check System Settings > About)
- **Storage Available**: (Must be >100GB for full cache)
- **CPU Cores**: (Check System Settings > About)

---

## Installed Software Versions

### Java Development Kit (JDK)

**JDK 17 (Primary)**
- **Status**: ? Installed
- **Version**: OpenJDK 17.0.17 (Temurin-17.0.17+10)
- **Location**: `C:\Program Files\Eclipse Adoptium\jdk-17.0.17.9-hotspot\`
- **JAVA_HOME**: (Verify path is set correctly)
- **Installation Date**: January 2025
- **Verified**: 
  ```powershell
  java -version
  ```
  Output: openjdk version "17.0.17" 2025-10-21

**JDK 21 (Recommended)**
- **Status**: ? INSTALLED
- **Location**: `C:\Program Files\Eclipse Adoptium\jdk-21`
- **JAVA_HOME_21**: (Set after verification)
- **Installation Date**: January 2025
- **Verify with**:
  ```powershell
  & 'C:\Program Files\Eclipse Adoptium\jdk-21\bin\java.exe' -version
  ```

### Kotlin Compiler

- **Status**: ? NOT INSTALLED
- **Required Version**: 1.9.x or later
- **Purpose**: OpenNXT uses Kotlin extensively
- **Installation**:
  ```powershell
  # Option 1: Via Chocolatey (if installed)
  choco install kotlin
  
  # Option 2: Manual download
  # Download from https://github.com/JetBrains/kotlin/releases
  # Extract to: C:\kotlin\
  # Add to PATH: C:\kotlin\bin
  ```
- **Verify**: 
  ```powershell
  kotlinc -version
  ```

### Gradle Build Tool

- **Status**: ? BUNDLED (OpenNXT includes gradle wrapper)
- **Version**: (Check in OpenNXT/gradle/wrapper/gradle-wrapper.properties)
- **Gradle Home**: (Will use bundled version)
- **Manual Installation**: (Optional, use gradlew.bat)

### Maven Build Tool

- **Status**: ? NOT INSTALLED
- **Purpose**: Some tools may use Maven
- **Installation**:
  ```powershell
  # Option 1: Via Chocolatey
  choco install maven
  
  # Option 2: Manual download
  # Download from https://maven.apache.org/
  # Extract to: C:\apache-maven\
  # Add to PATH: C:\apache-maven\bin
  ```
- **Verify**:
  ```powershell
  mvn -version
  ```

### Rust Toolchain

- **Status**: ? NOT INSTALLED
- **Required For**: rs3cache asset extraction tool
- **Installation**:
  ```powershell
  # Download installer from https://rustup.rs/
  # Run rustup-init.exe
  # Follow installation prompts (choose defaults)
  ```
- **Post-Installation**:
  ```powershell
  # Verify installation
  rustc --version
  cargo --version
  
  # Install nightly (required for rs3cache)
  rustup toolchain install nightly
  rustup default nightly
  ```
- **Expected Output**:
  ```
  rustc 1.xx.x (hash)
  cargo 1.xx.x (hash)
  ```

### Python

- **Status**: ? NOT INSTALLED (or not in PATH)
- **Recommended Version**: 3.10 or 3.11
- **Purpose**: Script automation, asset processing
- **Installation**:
  ```powershell
  # Download from https://www.python.org/downloads/
  # During installation:
  # ? CHECK "Add Python to PATH"
  # ? CHECK "Install pip"
  # Installation directory: C:\Python311\ (or default)
  ```
- **Verify**:
  ```powershell
  python --version
  pip --version
  ```
- **Additional Packages**:
  ```powershell
  pip install maturin  # For rs3cache Python bindings
  ```

### Git

- **Status**: ? Installed
- **Version**: 2.45.1.windows.1
- **Location**: C:\Program Files\Git\
- **Verified**: ? Confirmed working

**Git Configuration**:
```powershell
# Set user name and email
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# Configure core settings
git config --global core.autocrlf true      # Handle line endings
git config --global core.safecrlf warn      # Warn on unsafe crlf
git config --global pull.ff only            # Fast-forward only pulls
```

### Visual Studio 2022

- **Status**: ? NOT INSTALLED
- **Edition**: Community (Recommended) or Professional
- **Download**: https://visualstudio.microsoft.com/vs/
- **Required Workloads**:
  - ? .NET desktop development
  - ? ASP.NET and web development
  - ? Desktop development with C++
  - ? Python development
  - ? Node.js development
- **Required Components**:
  - ? .NET Framework 4.8 targeting pack
  - ? .NET 6.0 SDK
  - ? .NET 7.0 SDK
  - ? Git for Windows
  - ? GitHub Extension for Visual Studio
  - ? C++ tools for CMake
  - ? Python 3.x development tools

### Ghidra

- **Status**: ? NOT INSTALLED
- **Recommended Version**: 11.1 or later
- **Download**: https://ghidra-sre.org/
- **Installation**:
  ```powershell
  # Extract to: C:\RS3Dev\Ghidra\
  # Create shortcut to: C:\RS3Dev\Ghidra\ghidraRun.bat
  ```
- **Configuration**:
  - Allocate 4-8GB RAM in ghidra.conf
  - Import rs3nxt-ghidra-scripts to scripts folder
  - Test with sample client analysis

### MySQL / MariaDB

- **Status**: ? NOT INSTALLED
- **Recommended Version**: MariaDB 11.0+ or MySQL 8.0+
- **Installation**:
  ```powershell
  # Option 1: MariaDB (Recommended)
  # Download from https://mariadb.org/
  # Run installer, set root password
  # Add to PATH (optional)
  
  # Option 2: MySQL
  # Download from https://www.mysql.com/downloads/
  # Run installer, follow setup wizard
  ```
- **Verify**:
  ```powershell
  mysql --version
  # or
  mariadb --version
  ```
- **Initial Setup**:
  ```sql
  -- Create RS3 database
  CREATE DATABASE rs3_server;
  CREATE USER 'rs3_user'@'localhost' IDENTIFIED BY 'secure_password';
  GRANT ALL PRIVILEGES ON rs3_server.* TO 'rs3_user'@'localhost';
  FLUSH PRIVILEGES;
  ```

---

## Environment Variables

### PATH Variables
```powershell
# Add these to System > Advanced system settings > Environment Variables > PATH

# JDK 17
C:\Program Files\Eclipse Adoptium\jdk-17.0.17.9-hotspot\bin

# JDK 21 (after installation)
# C:\Program Files\Eclipse Adoptium\jdk-21.x.x.x-hotspot\bin

# Kotlin (after installation)
# C:\kotlin\bin

# Maven (after installation)
# C:\apache-maven\bin

# Git (should already be set)
C:\Program Files\Git\cmd

# Python (should already be set from installer)
# C:\Python311\
# C:\Python311\Scripts\

# Rust (set by rustup installer)
# C:\Users\[USERNAME]\.cargo\bin
```

### JAVA_HOME
```powershell
# System Variable
JAVA_HOME = C:\Program Files\Eclipse Adoptium\jdk-17.0.17.9-hotspot

# Or for JDK 21
# JAVA_HOME = C:\Program Files\Eclipse Adoptium\jdk-21.x.x.x-hotspot
```

### Verify All Paths
```powershell
# Run this to verify PATH is set correctly
Write-Host "=== Environment Variables ==="
Write-Host "JAVA_HOME: $env:JAVA_HOME"
Write-Host "PATH (first 5):"
$env:PATH.Split(';') | Select-Object -First 5 | ForEach-Object { Write-Host "  $_" }

# Verify commands work
Write-Host "`n=== Command Verification ==="
java -version
git --version
python --version
rustc --version
```

---

## Visual Studio Configuration

### Extensions Installed
- [ ] GitHub Extension for Visual Studio
- [ ] GitLens for Visual Studio
- [ ] Git Diff Margin
- [ ] SonarLint for Visual Studio
- [ ] CodeMaid
- [ ] Visual Studio IntelliCode
- [ ] Productivity Power Tools
- [ ] Power Commands
- [ ] C# Roslyn Analyzers
- [ ] .NET Core Tools
- [ ] NuGet Package Manager
- [ ] Python for Visual Studio

### Configurations
- [ ] JDK 17 configured in Tools > Options > Java
- [ ] JDK 21 configured (after installation)
- [ ] Gradle integration enabled
- [ ] Maven integration enabled
- [ ] Git default location set to C:\RS3Dev\
- [ ] Symbol loading configured for debugging

---

## Repository Configuration

### OpenNXT Repository
- **Location**: C:\RS3Dev\OpenNXT\
- **Status**: ? NOT CLONED
- **Clone Command**:
  ```bash
  cd C:\RS3Dev
  git clone https://github.com/Techdaan/OpenNXT.git
  ```
- **Branch**: main (default)
- **Build Status**: (After cloning, run: .\gradlew build)

### rs3cache Repository
- **Location**: C:\RS3Dev\rs3cache\
- **Status**: ? NOT CLONED
- **Clone Command**:
  ```bash
  cd C:\RS3Dev
  git clone https://github.com/mejrs/rs3cache.git
  ```
- **Build Status**: (After cloning, run: cargo +nightly build --release)

### rs3nxt-ghidra-scripts Repository
- **Location**: C:\RS3Dev\rs3nxt-ghidra-scripts\
- **Status**: ? NOT CLONED
- **Clone Command**:
  ```bash
  cd C:\RS3Dev
  git clone https://github.com/Techdaan/rs3nxt-ghidra-scripts.git
  ```

### Deobfuscator Repository
- **Location**: C:\RS3Dev\Deobfuscator\
- **Status**: ? NOT CLONED
- **Clone Command**:
  ```bash
  cd C:\RS3Dev
  git clone https://github.com/AlterRS/Deobfuscator.git
  ```

---

## Build & Compilation Status

### Gradle Projects
- [ ] OpenNXT builds successfully
- [ ] No dependency conflicts
- [ ] All tests pass
- [ ] Build artifacts generated

### Rust Projects
- [ ] rs3cache builds with nightly
- [ ] Binary installed to cargo bin
- [ ] rs3 command works in terminal

### Java Projects
- [ ] Deobfuscator builds successfully
- [ ] JAR executable created

---

## Database Configuration

### MySQL/MariaDB Status
- **Service Running**: (Check Services app)
- **Port**: 3306 (default)
- **Connection String Template**:
  ```
  jdbc:mysql://localhost:3306/rs3_server?user=rs3_user&password=PASSWORD
  ```
- **Test Connection**: (Via IDE database tools)

---

## Phase A Completion Checklist

### Software Installation
- [ ] Java 17 JDK (DONE)
- [ ] Java 21 JDK
- [ ] Kotlin Compiler
- [ ] Rust + Nightly Toolchain
- [ ] Python 3.10+
- [ ] Visual Studio 2022
- [ ] Ghidra 11.1+
- [ ] MySQL/MariaDB
- [ ] Git (DONE)

### Environment Configuration
- [ ] All PATH variables set
- [ ] JAVA_HOME configured
- [ ] All tools verified in terminal
- [ ] Visual Studio extensions installed
- [ ] Visual Studio configured for Java/Kotlin

### Repository Setup
- [ ] C:\RS3Dev\ directory created
- [ ] .gitignore configured
- [ ] OpenNXT cloned
- [ ] rs3cache cloned
- [ ] ghidra-scripts cloned
- [ ] Deobfuscator cloned
- [ ] Git user name/email configured

### Database Setup
- [ ] MySQL/MariaDB installed
- [ ] rs3_server database created
- [ ] rs3_user account created
- [ ] Connection verified

---

## Next Steps

1. **Install Missing Software**: Follow installation instructions above
2. **Configure Environment**: Set all PATH and JAVA_HOME variables
3. **Verify Installation**: Run verification commands in PowerShell
4. **Clone Repositories**: Clone all 4 main repositories
5. **Test Builds**: Verify each project builds successfully
6. **Move to Phase 1**: Begin Visual Studio setup from VSDEVCHECKLIST

---

## Troubleshooting

### Java Version Conflicts
```powershell
# Check current Java version
java -version

# Switch Java versions (if multiple installed)
# Manually update JAVA_HOME or add to beginning of PATH
```

### Gradle Build Failures
```powershell
# Clear Gradle cache
cd C:\RS3Dev\OpenNXT
.\gradlew clean

# Try build again with verbose output
.\gradlew build --info
```

### Rust Compilation Issues
```powershell
# Update toolchain
rustup update

# Check toolchain
rustup show

# Use nightly explicitly
cargo +nightly build --release
```

### Git Clone Issues
```powershell
# Configure Git line endings
git config --global core.autocrlf true

# Try clone with verbose output
git clone -v https://github.com/Techdaan/OpenNXT.git
```

---

## Contact & Support

- **OpenNXT Discord**: https://discord.gg/u5p4w3zjjx
- **Rune-Server**: https://rune-server.org/
- **Community**: Check forums for common issues

---

**Generated**: January 1, 2025
**Version**: 1.0
**Status**: PHASE A SETUP IN PROGRESS
