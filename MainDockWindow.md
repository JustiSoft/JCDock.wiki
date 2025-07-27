# MainDockWindow API

[← Back to Home](Home)

Main application window that hosts the central dock area and manages the primary docking interface.

## Overview

MainDockWindow is a QMainWindow that provides a central area for docking widgets. It serves as a blank slate for applications to add their own menus, toolbars, and application logic while providing the core docking functionality through an embedded DockContainer.

## Constructor

```python
def __init__(self, manager: DockingManager, parent=None)
```
Creates a new MainDockWindow with an embedded DockContainer as the central widget.

**Parameters:**
- `manager: DockingManager` - The DockingManager instance to coordinate with
- `parent` *(optional, default=None)* - Parent widget

**Initialization Details:**
- Creates a central DockContainer with no title bar and no shadow
- Sets the container as a persistent root (cannot be closed)
- Registers the dock area with the manager
- Sets default window geometry (300, 300, 800, 600)
- Sets default window title "Docking Application"

## Properties

### dock_area
The central DockContainer that hosts all docked widgets.

**Type:** `DockContainer`  
**Configuration:**
- `create_shadow=False` - No shadow effect for embedded container
- `show_title_bar=False` - No title bar since it's embedded in main window
- `is_persistent_root=True` - Cannot be closed or removed
- `objectName="MainDockArea"` - Identifier for the central dock area

### manager
Reference to the DockingManager coordinating all docking operations.

**Type:** `DockingManager`

## Event Handling

### closeEvent()
```python
def closeEvent(self, event)
```
Qt event handler called when the main window is being closed. Handles cleanup and application termination.

**Parameters:**
- `event` - The Qt close event

**Behavior:**
- Unregisters the dock area from the manager
- Calls `QApplication.instance().quit()` to terminate the application
- Ensures proper cleanup of docking system resources

### eventFilter()
```python
def eventFilter(self, watched, event)
```
Qt event filter for handling window-level events.

**Parameters:**
- `watched` - The watched object
- `event` - The Qt event

**Returns:** `bool` - Result of parent event filter

## Usage Example

```python
from PySide6.QtWidgets import QApplication
from JCDock import DockingManager, MainDockWindow, DockPanel

# Create application
app = QApplication([])

# Create docking manager
manager = DockingManager()

# Create main window
main_window = MainDockWindow(manager)

# Create and add widgets
widget1 = DockPanel("Widget 1", manager=manager, persistent_id="widget1")
widget1.setContent(MyCustomWidget())
manager.register_widget(widget1)

# Move widget to main dock area
manager.move_widget_to_container(widget1, main_window.dock_area)

# Show and run
main_window.show()
app.exec()
```

## Integration Points

### Menu and Toolbar Integration
Since MainDockWindow inherits from QMainWindow, you can add standard Qt menus and toolbars:

```python
# Add menu bar
menubar = main_window.menuBar()
file_menu = menubar.addMenu('File')
file_menu.addAction('Open', self.open_file)

# Add toolbar
toolbar = main_window.addToolBar('Main')
toolbar.addAction('Save', self.save_file)

# Add status bar
status_bar = main_window.statusBar()
status_bar.showMessage('Ready')
```

### Custom Layout Management
Access the central dock area for layout operations:

```python
# Get the central dock area
dock_area = main_window.dock_area

# Check if dock area has widgets
if dock_area.contained_widgets:
    print(f"Main area contains {len(dock_area.contained_widgets)} widgets")

# Access the docking manager
manager = main_window.manager
```

## Default Configuration

- **Window Title**: "Docking Application"
- **Initial Size**: 800x600 pixels
- **Initial Position**: (300, 300)
- **Central Widget**: DockContainer with no title bar
- **Margins**: 5px on all sides
- **Persistent Root**: Yes (cannot be closed)
- **Shadow Effect**: Disabled for embedded container

## Lifecycle Management

1. **Initialization**: MainDockWindow creates and configures the central DockContainer
2. **Registration**: The dock area is automatically registered with the DockingManager
3. **Widget Addition**: Widgets are added to the central area through the manager
4. **Cleanup**: On close, the dock area is unregistered and application exits

## Notes

- The central dock area is automatically registered as a persistent root
- Closing the main window terminates the entire application
- The embedded DockContainer has no title bar since it's part of the main window
- All docking operations should go through the DockingManager, not direct manipulation
- The main window serves as the primary host for the docking system