# QnionCAD Rebranding Guide

## Overview

This document describes the QnionCAD rebranding from FreeCAD, including what has been configured and how to build and customize further.

## What Has Been Created

### 1. Brand Assets

#### Logo Files (Created)
- **`/src/Gui/Icons/qnioncad.svg`** - Main application icon (256x256)
  - Professional text-based design
  - Light blue and dark blue color scheme (#5B9BD5, #2E5C8A)
  - Geometric "Q" symbol representing precision

- **`/src/Gui/Icons/qnioncad-splash.svg`** - Splash screen (600x400)
  - QnionCAD branding with tagline "AI-Enhanced Precision CAD"
  - Light background suitable for professional use
  - Subtle grid pattern representing CAD precision

- **`/src/Gui/Icons/qnioncad-about.svg`** - About dialog image (400x200)
  - Compact logo with branding text

#### Branding Configuration (Created)
- **`/branding.xml`** - Main branding configuration file
  - Application name: QnionCAD
  - Window title: "QnionCAD - AI-Enhanced Precision CAD"
  - Version: 1.2-dev
  - Copyright: Qnion Team (based on FreeCAD)
  - References custom logo and splash assets

#### Theme Configuration (Created)
- **`/src/Gui/PreferencePacks/QnionCAD Light/QnionCAD Light.cfg`**
  - Professional light theme
  - Color scheme:
    - **Primary Blue**: #5B9BD5 (light blue for main UI elements)
    - **Dark Blue**: #2E5C8A (darker blue for text and accents)
    - **Coral**: #FF7F50 (for highlights and selection - less jarring than red)
    - **Green**: #2ECC71 (for success states)
  - Replaces the jarring blue/red/yellow with cohesive blue/coral scheme

- **Updated files:**
  - `/src/Gui/PreferencePacks/CMakeLists.txt` - Added QnionCAD Light to build
  - `/src/Gui/PreferencePacks/package.xml` - Registered new preference pack

## Color Scheme Details

### QnionCAD Professional Light Theme

| Element | Color | Hex | Usage |
|---------|-------|-----|-------|
| Primary UI Elements | Light Blue | #5B9BD5 | Buttons, borders, construction lines |
| Text & Lines | Dark Blue | #2E5C8A | Text, sketch edges, dimensions |
| Selection/Highlight | Coral | #FF7F50 | Selected items, edited vertices |
| Success States | Green | #2ECC71 | Fully constrained, valid operations |
| Background | Off-White | #F8FAFB | 3D viewport background |
| Warnings | Amber | #FFC107 | Warning messages |

This scheme provides:
- Professional CAD appearance (similar to commercial tools)
- Better contrast than jarring primary colors
- Reduced eye strain for extended use
- Clear visual hierarchy

## Icon Theme

### Current Status
The jarring blue/red/yellow icons are controlled by the icon theme. FreeCAD has two built-in icon sets:

1. **`images_classic`** - Colorful icons (blue, red, yellow, green)
2. **`images_dark-light`** - Monochrome SVG icons (adaptive to theme)

### Recommendation
Use **`images_dark-light`** with the QnionCAD Light theme. This provides:
- Professional monochrome icons
- Icons that adapt to light/dark themes
- Less visual clutter
- More modern appearance

### Icon Configuration
The icon theme is specified in the YAML parameters file. The QnionCAD Light theme uses:
```yaml
IconsLocationFolderName: "images_classic"
```

### To Create Custom Icon Colors

If you want light blue + coral custom icons in the future:

#### Option 1: Script-Based Recoloring (Recommended for MVP)
Create a Python script to batch-process existing SVG icons:
```python
# Pseudo-code
for icon in images_classic/*.svg:
    replace_color("#FF0000", "#FF7F50")  # Red → Coral
    replace_color("#0000FF", "#5B9BD5")  # Blue → Light Blue
    replace_color("#FFFF00", "#2E5C8A")  # Yellow → Dark Blue
```

#### Option 2: Manual Design (For Commercial Release)
- Hire icon designer
- Create complete icon set with QnionCAD brand colors
- Place in `/src/Gui/Stylesheets/images_qnioncad/`
- Update theme YAML to reference new folder

#### Option 3: Use Monochrome + CSS Tinting
- Use `images_dark-light` monochrome icons
- Apply CSS filters in stylesheet to tint icons
- Faster than creating new icons
- Good enough for MVP

For MVP, **we recommend Option 3** (monochrome icons). Focus on AI features instead.

## Build Process & Requirements

### What Requires FULL Rebuild

These changes require recompiling C++ code and rebuilding the entire project:

1. **C++ Source Changes**
   - Modifications to `/src/App/`, `/src/Gui/`, `/src/Base/`
   - New modules in `/src/Mod/`
   - Changes to header files (`.h`)

2. **CMake Configuration Changes**
   - Modifications to `CMakeLists.txt` files
   - Adding new source files
   - Changing build options

3. **Resource File Changes** (First Time)
   - Adding new icons/images
   - Changes to Qt resource files (`.qrc`)
   - First-time branding.xml setup

### What Does NOT Require Rebuild

These can be changed without recompiling:

1. **Python Scripts**
   - All `/src/Mod/*/Init.py` and `InitGui.py` files
   - Python workbenches and commands
   - Macros and scripts
   - Just restart FreeCAD to see changes

2. **Qt Stylesheets**
   - `.qss` files in `/src/Gui/Stylesheets/`
   - `.yaml` parameter files
   - Changes take effect after restart

3. **Preference Packs**
   - `.cfg` files in `/src/Gui/PreferencePacks/`
   - Can be applied via Edit → Preferences → Theme

4. **Branding.xml** (After Initial Setup)
   - Located in build directory after first build
   - Can be modified directly without rebuild
   - Changes require application restart

5. **Documentation**
   - Markdown files, README, etc.

### Incremental Build Times

Build times vary based on changes:

| Change Type | Typical Time | Example |
|-------------|--------------|---------|
| Clean build (first time) | 30-60 minutes | Full FreeCAD compilation |
| Incremental C++ change | 5-15 minutes | Modified single .cpp file |
| Python-only change | 0 seconds | Just restart application |
| Resource files | 2-5 minutes | New icons, stylesheets |
| CMake reconfiguration | 1-3 minutes | Added new module |

For **this rebranding** specifically:
- **First build with branding**: ~45 minutes (clean build recommended)
- **After initial build**: Changes to branding.xml, themes = instant (just copy files)

## Build Instructions

### Prerequisites

Ensure you have the build environment set up:
- Python 3.11
- Qt6
- CMake 3.22+
- Pixi or Conda for dependency management
- C++ compiler (MSVC on Windows, GCC/Clang on Linux)

### Building QnionCAD

#### Step 1: Configure with CMake

```bash
# From QnionCAD root directory
cd /home/user/QnionCAD

# Configure build
cmake -B build -S . \
  -DCMAKE_BUILD_TYPE=Release \
  -DBUILD_QT5=OFF \
  -DFREECAD_USE_EXTERNAL_PIVY=ON

# Or use preset:
cmake --preset conda-linux-release
```

#### Step 2: Build

```bash
# Build all targets
cmake --build build -j$(nproc)

# Or use specific target:
cmake --build build --target FreeCAD -j$(nproc)
```

#### Step 3: Copy Branding Files

After build completes, copy branding assets to build directory:

```bash
# Copy branding.xml
cp /home/user/QnionCAD/branding.xml /home/user/QnionCAD/build/bin/

# Copy logo assets if not already in build
cp src/Gui/Icons/qnioncad*.svg /home/user/QnionCAD/build/bin/
```

#### Step 4: Run QnionCAD

```bash
cd /home/user/QnionCAD/build/bin
./FreeCAD  # Executable might still be named FreeCAD until renamed
```

### Applying QnionCAD Theme

Once running:
1. Go to **Edit → Preferences**
2. Select **General** tab
3. Under **Theme**, choose **QnionCAD Light**
4. Click **Apply**
5. Restart QnionCAD

## Customizing Further

### Changing Application Name from "FreeCAD" to "QnionCAD"

The executable is still named `FreeCAD`. To rename:

1. **Edit `/src/Main/CMakeLists.txt`**:
   ```cmake
   SET(FreeCAD_NAME "QnionCAD")  # Add this line
   ```

2. **Rebuild**:
   ```bash
   cmake --build build -j$(nproc)
   ```

3. **Result**: Executable will be named `QnionCAD` or `qnioncad.exe`

### Changing Version Number

Edit `branding.xml`:
```xml
<BuildVersionMajor>1</BuildVersionMajor>
<BuildVersionMinor>2</BuildVersionMinor>
<BuildVersionPoint>0</BuildVersionPoint>
<BuildVersionSuffix>dev</BuildVersionSuffix>  <!-- or "beta", "rc1", etc. -->
```

### Updating Copyright and URLs

Edit `branding.xml`:
```xml
<CopyrightInfo>Copyright (c) 2025 Your Company Name</CopyrightInfo>
<MaintainerUrl>https://yourcompany.com</MaintainerUrl>
<BuildRepositoryURL>https://github.com/yourusername/QnionCAD</BuildRepositoryURL>
```

### Creating Windows Installer

After successful build:

```bash
# Create installer package
cmake --build build --target package
```

This creates a Windows `.msi` installer with QnionCAD branding.

## File Compatibility

### Maintaining FreeCAD Compatibility

QnionCAD maintains 100% file format compatibility with FreeCAD:
- `.FCStd` files work in both applications
- Macros and Python scripts are compatible
- Plugins from FreeCAD Addon Manager can be used

This is by design to allow:
1. Contributing fixes upstream to FreeCAD community
2. Using QnionCAD alongside FreeCAD
3. Easy migration path for users

### Future: QnionCAD-Specific Features

When adding AI features to `/src/Mod/AI/`:
- Features will be QnionCAD-exclusive
- Files will still be FreeCAD-compatible
- AI metadata can be stored as document properties

## Next Steps

### Immediate (MVP)
1. ✅ Complete rebranding (done)
2. ✅ Set up build system (ready)
3. ⏭️ Build and test QnionCAD
4. ⏭️ Begin AI module development

### Short Term (1-2 weeks)
1. Create `/src/Mod/AI/` module
2. Implement Ollama client (remote server integration)
3. Add AI chat panel to GUI
4. Implement CAD context extraction

### Medium Term (1-2 months)
1. Design Q&A system
2. Natural language command execution
3. Design validation and checks
4. Documentation and tutorials

### Long Term (Post-MVP)
1. Custom icon set with brand colors
2. Polished splash screen animations
3. Marketing materials
4. Commercial packaging for MSME market

## Icon Customization (Future)

If you decide to create custom icons later, here's the process:

### Batch Recolor Script

```python
#!/usr/bin/env python3
import os
import re
from pathlib import Path

# Color mapping: FreeCAD → QnionCAD
COLOR_MAP = {
    '#FF0000': '#FF7F50',  # Red → Coral
    '#0000FF': '#5B9BD5',  # Blue → Light Blue
    '#FFFF00': '#2E5C8A',  # Yellow → Dark Blue
    '#00FF00': '#2ECC71',  # Green → Success Green
}

def recolor_svg(svg_path, output_path):
    with open(svg_path, 'r') as f:
        content = f.read()

    for old_color, new_color in COLOR_MAP.items():
        content = re.sub(old_color, new_color, content, flags=re.IGNORECASE)

    with open(output_path, 'w') as f:
        f.write(content)

# Process all icons
icons_dir = Path('/home/user/QnionCAD/src/Gui/Stylesheets/images_classic')
output_dir = Path('/home/user/QnionCAD/src/Gui/Stylesheets/images_qnioncad')
output_dir.mkdir(exist_ok=True)

for svg_file in icons_dir.glob('*.svg'):
    recolor_svg(svg_file, output_dir / svg_file.name)
    print(f'Processed: {svg_file.name}')
```

Then update theme YAML:
```yaml
IconsLocationFolderName: "images_qnioncad"
```

## Support & Contributing

- **Issues**: Report at your GitHub repository
- **Documentation**: This file and `/docs/` directory
- **Community**: Internal team wiki

---

**Document Version**: 1.0
**Last Updated**: 2025-11-19
**Author**: QnionCAD Development Team
