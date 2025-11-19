# Quick Start: Building QnionCAD

## TL;DR - Fast Build

```bash
# 1. Configure
cmake --preset conda-linux-release

# 2. Build (takes 30-60 minutes first time)
cmake --build build --preset conda-linux-release -j$(nproc)

# 3. Copy branding
cp branding.xml build/bin/
cp src/Gui/Icons/qnioncad*.svg build/bin/

# 4. Run
cd build/bin && ./FreeCAD
```

## Prerequisites Check

```bash
# Check Python version (need 3.11)
python --version

# Check CMake version (need 3.22+)
cmake --version

# Check Qt6
qmake -version

# Check if pixi is installed
pixi --version
```

If any are missing, install via pixi:
```bash
pixi install
```

## Step-by-Step Build Process

### Step 1: Clean any previous builds (optional, first time only)

```bash
rm -rf build/
```

### Step 2: Configure CMake

Using preset (recommended):
```bash
cmake --preset conda-linux-release
```

Or manual configuration:
```bash
cmake -B build -S . \
  -DCMAKE_BUILD_TYPE=Release \
  -DBUILD_QT5=OFF \
  -DFREECAD_USE_EXTERNAL_PIVY=ON \
  -DCMAKE_INSTALL_PREFIX=/usr/local
```

### Step 3: Build

Full parallel build:
```bash
cmake --build build -j$(nproc)
```

Or if you have memory constraints (16GB or less):
```bash
cmake --build build -j4  # Limit to 4 parallel jobs
```

**Build time estimate:**
- First time (clean build): 30-60 minutes
- Incremental builds: 5-15 minutes
- Python-only changes: 0 minutes (just restart)

### Step 4: Install Branding Assets

```bash
# Copy branding configuration
cp branding.xml build/bin/

# Copy logo files
cp src/Gui/Icons/qnioncad*.svg build/bin/

# Verify files are in place
ls -la build/bin/qnioncad* build/bin/branding.xml
```

### Step 5: Run QnionCAD

```bash
cd build/bin
./FreeCAD
```

The window title should now say "QnionCAD - AI-Enhanced Precision CAD"

### Step 6: Apply QnionCAD Theme

In the running application:
1. **Edit → Preferences**
2. **General** tab
3. **Stylesheet**: Select "FreeCAD Light"
4. **Theme**: Select "QnionCAD Light"
5. Click **Apply**
6. **Restart** QnionCAD

You should now see:
- Light blue color scheme
- Professional appearance
- Less jarring colors
- QnionCAD branding throughout

## Troubleshooting

### Build fails with "branding.xml not found"
**Solution:** The branding.xml is loaded at runtime from the binary directory. Build first, then copy it.

### Icons don't show QnionCAD logo
**Solution:** Make sure you copied the SVG files to `build/bin/`:
```bash
cp src/Gui/Icons/qnioncad*.svg build/bin/
```

### Theme doesn't apply
**Solution:**
1. Check preference pack is installed: `ls build/share/Gui/PreferencePacks/`
2. Should see "QnionCAD Light" directory
3. If missing, rebuild: `cmake --build build --target PreferencePacks_data`

### Executable still named "FreeCAD"
**Solution:** This is expected for MVP. To rename executable, edit `/src/Main/CMakeLists.txt`:
```cmake
set(FreeCAD_NAME "QnionCAD")
```
Then rebuild.

### Build takes forever
**Solution:**
- Reduce parallel jobs: `-j4` instead of `-j$(nproc)`
- Use ccache: `cmake -DCMAKE_CXX_COMPILER_LAUNCHER=ccache ...`
- Build only what you need: `cmake --build build --target FreeCAD`

### Out of memory during build
**Solution:**
```bash
# Limit parallel jobs
cmake --build build -j2

# Or add swap space (Linux)
sudo fallocate -l 8G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

## Incremental Development Workflow

After initial build, here's the fast workflow:

### Making Python Changes (AI Module)

```bash
# 1. Edit Python files in src/Mod/AI/
vim src/Mod/AI/AIPanel.py

# 2. NO BUILD NEEDED - just copy to build dir
cp -r src/Mod/AI build/Mod/

# 3. Restart QnionCAD
cd build/bin && ./FreeCAD
```

### Making C++ Changes

```bash
# 1. Edit C++ files
vim src/Gui/SomeFile.cpp

# 2. Incremental build (only changed files)
cmake --build build -j$(nproc)

# 3. Run
cd build/bin && ./FreeCAD
```

### Updating Theme/Branding

```bash
# 1. Edit preference pack
vim "src/Gui/PreferencePacks/QnionCAD Light/QnionCAD Light.cfg"

# 2. Copy to build directory
cp -r "src/Gui/PreferencePacks/QnionCAD Light" "build/share/Gui/PreferencePacks/"

# 3. Restart and reapply theme
```

### Updating branding.xml

```bash
# 1. Edit branding.xml
vim branding.xml

# 2. Copy to build
cp branding.xml build/bin/

# 3. Restart QnionCAD (no rebuild needed)
```

## Building for Windows (Cross-Platform)

If building on Windows:

```powershell
# Using Visual Studio
cmake -B build -S . -G "Visual Studio 17 2022"
cmake --build build --config Release

# Copy branding
copy branding.xml build\bin\Release\
copy src\Gui\Icons\qnioncad*.svg build\bin\Release\

# Run
cd build\bin\Release
.\FreeCAD.exe
```

## What's Next?

After successful build:
1. ✅ Verify QnionCAD branding appears
2. ✅ Test basic CAD operations (create part, sketch, etc.)
3. ✅ Verify theme looks professional
4. ⏭️ Start developing AI module (`/src/Mod/AI/`)

## File Locations Reference

| File Type | Source Location | Build Location |
|-----------|----------------|----------------|
| Branding XML | `/branding.xml` | `/build/bin/branding.xml` |
| Logo SVGs | `/src/Gui/Icons/qnioncad*.svg` | `/build/bin/*.svg` |
| Themes | `/src/Gui/PreferencePacks/` | `/build/share/Gui/PreferencePacks/` |
| Stylesheets | `/src/Gui/Stylesheets/` | `/build/share/Gui/Stylesheets/` |
| Python Modules | `/src/Mod/*/` | `/build/Mod/*/` |
| Executable | N/A | `/build/bin/FreeCAD` |

## Performance Tips

### Speed up builds
```bash
# Use ccache
sudo apt install ccache
cmake -DCMAKE_CXX_COMPILER_LAUNCHER=ccache ..

# Use Ninja instead of Make
sudo apt install ninja-build
cmake -G Ninja ..
ninja
```

### Speed up linking
```bash
# Use mold linker (Linux)
sudo apt install mold
cmake -DCMAKE_EXE_LINKER_FLAGS="-fuse-ld=mold" ..
```

## Build Status Indicators

Successful build should show:
```
[100%] Built target FreeCAD
```

Branding verification:
```bash
# Should show QnionCAD files
ls -la build/bin/qnioncad*.svg build/bin/branding.xml

# Run and check window title
build/bin/FreeCAD  # Should show "QnionCAD" in title bar
```

---

**Ready to build?** Run the TL;DR commands at the top of this document!
