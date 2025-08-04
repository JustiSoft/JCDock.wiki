# Windows Shadow Support

The `windows_shadow.py` module provides native Windows DWM (Desktop Window Manager) shadow effects for floating dock containers.

## Overview

Located at `src/JCDock/utils/windows_shadow.py`, this utility enhances the visual appearance of floating windows by applying native Windows drop shadows.

## Key Functions

### `apply_native_shadow(hwnd)`
Applies native Windows DWM shadow effects to a window handle.

**Parameters:**
- `hwnd` (int): The Windows handle (HWND) of the window to apply shadows to

**Usage:**
```python
from JCDock.utils.windows_shadow import apply_native_shadow

# Get the window handle from a Qt window
hwnd = window.winId()
apply_native_shadow(hwnd)
```

## Integration with DockContainer

The shadow functionality is automatically integrated with `DockContainer` when running on Windows:

1. When a container becomes floating, native shadows are applied
2. Shadows are properly managed during drag operations
3. Shadow effects respect the current Windows theme settings

## Platform Compatibility

- Windows: Full native shadow support via DWM
- Other Platforms: Gracefully falls back to Qt's built-in shadow effects