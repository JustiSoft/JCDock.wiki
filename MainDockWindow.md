# MainDockWindow API - **DEPRECATED**

[← Back to Home](Home)

**⚠️ DEPRECATED: MainDockWindow has been eliminated and replaced with FloatingDockRoot.**

## Migration Guide

MainDockWindow was redundant with FloatingDockRoot and has been completely removed to eliminate code duplication and improve architectural consistency.

### Before (MainDockWindow):
```python
from JCDock import DockingManager, MainDockWindow

manager = DockingManager()
main_window = MainDockWindow(manager)
main_window.show()
```

### After (FloatingDockRoot):
```python
from JCDock import DockingManager, FloatingDockRoot

manager = DockingManager()
main_window = FloatingDockRoot(manager, is_main_window=True, title="My Application")
main_window.show()
```

## Key Changes

- **Class Elimination**: MainDockWindow class no longer exists
- **Enhanced FloatingDockRoot**: Now handles both main windows and floating containers
- **Title Control**: Pass `title=None` to hide title bar, or provide title string to show it
- **Main Window Behavior**: Use `is_main_window=True` to quit application when closed

## What FloatingDockRoot Now Provides

All the functionality previously provided by MainDockWindow is now available in FloatingDockRoot with enhanced capabilities:

### Enhanced Constructor
```python
def __init__(self, manager: DockingManager, parent=None, is_main_window: bool = False, title: str = None)
```

**Parameters:**
- `manager: DockingManager` - The DockingManager instance to coordinate with
- `parent` *(optional, default=None)* - Parent widget  
- `is_main_window: bool` *(optional, default=False)* - If True, quit application when closed
- `title: str` *(optional, default=None)* - Window title (None = no title bar)

### Usage Examples

**Main Window (replaces MainDockWindow):**
```python
from PySide6.QtWidgets import QApplication
from JCDock import DockingManager, FloatingDockRoot, DockPanel

# Create application
app = QApplication([])

# Create docking manager
manager = DockingManager()

# Create main window with title bar
main_window = FloatingDockRoot(manager, is_main_window=True, title="My Application")

# Create and add widgets (same as before)
widget1 = DockPanel("Widget 1", manager=manager, persistent_id="widget1")
manager.register_widget(widget1)
manager.move_widget_to_container(widget1, main_window.dock_area)

# Show and run
main_window.show()
app.exec()
```

**Floating Container without title bar:**
```python
# Create floating container with no title bar (embedded style)
floating_container = FloatingDockRoot(manager, title=None)
```

## Benefits of the Change

1. **Eliminated Code Duplication**: Single class handles all container scenarios
2. **Improved Flexibility**: Title bar visibility controlled by simple parameter
3. **Cleaner Architecture**: No redundant classes with overlapping responsibilities
4. **Easier API**: One class to learn instead of two similar classes

## See Also

- **[FloatingDockRoot](FloatingDockRoot)** - The replacement class with full documentation
- **Migration examples** in the updated dock_test.py example file