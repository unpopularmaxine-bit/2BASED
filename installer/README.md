# STFU Sidechain Installer

This directory contains the installer configuration for the STFU Sidechain VST3 plugin.

## Prerequisites

### Windows (Recommended)

1. **NSIS 3.x** — [Download](https://nsis.sourceforge.io/)
   - Install to default location: `C:\Program Files (x86)\NSIS` or `C:\Program Files\NSIS`
   - During setup, make sure to install the "Modern UI 2" plugin

2. **Built plugin** — Run the CMake build first:
   ```bat
   cmake -B build -G "Visual Studio 17 2022" -A x64
   cmake --build build --config Release
   ```

### macOS / Linux

1. **makensis** — Install NSIS
   - macOS: `brew install makensis`
   - Ubuntu/Debian: `apt-get install nsis`

2. **Built plugin** — Run the CMake build first:
   ```bash
   cmake -B build -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release
   cmake --build build
   ```

## Building the Installer

### Windows

```bat
cd installer
build-installer.bat
```

Or double-click `build-installer.bat` from Windows Explorer.

### macOS / Linux

```bash
cd installer
chmod +x build-installer.sh
./build-installer.sh
```

## Output

The compiled installer will be created as:
```
STFUSidechain-1.0.0-installer.exe
```

Located in the root project directory.

## Installer Contents

The installer performs the following:

1. **VST3 Plugin Installation**
   - Copies plugin to: `C:\Program Files\Common Files\VST3\STFU Sidechain.vst3`
   - Copies program files to: `C:\Program Files\AUDIOFFENZI\STFU Sidechain\`

2. **Documentation**
   - Installs README.md for quick reference

3. **Standalone Build (Optional)**
   - Optionally installs standalone executable

4. **Start Menu Shortcuts**
   - Creates shortcuts for quick access to documentation and uninstaller

5. **Registry Entries**
   - Adds uninstall information to Windows Add/Remove Programs
   - Creates registry entries for plugin discovery

## Files

- `STFUSidechain.nsi` — NSIS installer script (main configuration)
- `build-installer.bat` — Windows build script
- `build-installer.sh` — macOS/Linux build script
- `icons/` — Installer icon files (create as needed)
- `images/` — Installer graphics (header.bmp, welcome.bmp)

## Customizing the Installer

Edit `STFUSidechain.nsi` to modify:

- **Installation path**: Change `InstallDir` variable
- **Company name**: Update `AUDIOFFENZI` references
- **Version number**: Update in `OutFile` and `DisplayVersion`
- **Branding**: Add custom icons and images in `installer/icons/` and `installer/images/`
- **License**: Add license agreement (uncomment `MUI_PAGE_LICENSE` if needed)

## Uninstallation

Users can uninstall via:
- Windows Add/Remove Programs
- Shortcut in Start Menu → AUDIOFFENZI → STFU Sidechain → Uninstall
- Direct execution of `Uninstall.exe` in the installation directory

The uninstaller will:
- Remove VST3 plugin from system directory
- Remove all program files
- Remove Start Menu shortcuts
- Remove registry entries
- Perform clean uninstall without orphaned files

## Distribution

The generated `.exe` installer is ready for distribution:
- Upload to your website or release page
- Include version number in filename (already done: `STFUSidechain-1.0.0-installer.exe`)
- Consider creating a SHA256 checksum file for integrity verification

## Troubleshooting

### "NSIS is not installed" error
- Install NSIS 3.x from https://nsis.sourceforge.io/
- Ensure installation path is `C:\Program Files (x86)\NSIS` or `C:\Program Files\NSIS`

### "Build directory not found" error
- Run CMake build first:
  ```bat
  cmake -B build -G "Visual Studio 17 2022" -A x64
  cmake --build build --config Release
  ```

### Installer build fails with plugin file errors
- Verify that `build/STFUSidechain_artefacts/Release/VST3/STFU Sidechain.vst3` exists
- Check CMake configuration has `COPY_PLUGIN_AFTER_BUILD TRUE`

### Plugin not appearing in DAW after installation
- Verify plugin was copied to: `C:\Program Files\Common Files\VST3\STFU Sidechain.vst3`
- Rescan plugins in DAW settings
- Check that DAW is 64-bit (installer only supports x64)

## License

This installer configuration is part of the STFU Sidechain project.
