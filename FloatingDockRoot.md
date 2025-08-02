# ⚠️ FloatingDockRoot API - DEPRECATED

[← Back to Home](Home)

> **WARNING**: This component has been deprecated and replaced by `DockContainer` with new configuration options.
> Please see [DockContainer API](DockContainer) for the new unified container system.

## Overview

FloatingDockRoot is a specialized DockContainer that provides unified functionality for both main application windows and independent floating windows. With the elimination of MainDockWindow, FloatingDockRoot now handles all container scenarios through flexible constructor parameters.

## Enhanced Constructor

```python
def __init__(self, manager, parent=None, is_main_window: bool = False, title: str = None, title_bar_color=None, title_text_color=None, icon=None)
```
Creates a new FloatingDockRoot with flexible configuration for different use cases, comprehensive color customization, and icon support.

**Parameters:**
- `manager` - The DockingManager instance to coordinate with
- `parent` *(optional, default=None)* - Parent widget
- `is_main_window: bool` *(optional, default=False)* - If True, quit application when closed
- `title: str` *(optional, default=None)* - Window title (None = no title bar)
- `title_bar_color` *(optional, default=None)* - Custom color for the title bar
- `title_text_color` *(optional, default=None)* - Custom color for the title text
- `icon` *(optional, default=None)* - Icon for the title bar (file path, Unicode character, Qt standard icon name, or QIcon object)

**Key Features:**
- **Title Control**: `title=None` hides title bar, any string shows title bar with that text
- **Main Window Mode**: `is_main_window=True` makes closing quit the application
- **Flexible Shadow**: Automatically configured based on title bar presence
- **Menu Integration**: When used as main window, menu bar appears below title bar

## Usage Scenarios

### Main Window (replaces MainDockWindow)
```python
# Create main application window with title bar
main_window = FloatingDockRoot(manager, is_main_window=True, title="My Application")
main_window.show()  # Shows with title bar and closes app when closed
```

### Floating Container with Title
```python
# Create floating container with custom title
floating_window = FloatingDockRoot(manager, title="Tools")
floating_window.show()  # Shows with "Tools" title bar
```

### Embedded Container (no title bar)
```python
# Create container without title bar (for embedding)
embedded_container = FloatingDockRoot(manager, title=None)
# No title bar, suitable for embedding in other widgets
```

### Customized Appearance
```python
# Create floating window with custom colors and icon
custom_window = FloatingDockRoot(
    manager, 
    title="File Manager",
    title_bar_color=QColor("#2D3748"),      # Dark blue-gray
    title_text_color=QColor("#E2E8F0"),     # Light gray text
    icon="📁"                               # Folder emoji icon
)
custom_window.show()

# Create main window with company branding
brand_window = FloatingDockRoot(
    manager,
    is_main_window=True,
    title="MyApp Pro",
    title_bar_color=QColor("#1A365D"),      # Company blue
    title_text_color=QColor("#FFFFFF"),     # White text
    icon=":/resources/company-logo.png"     # Company logo
)
brand_window.show()
```

## Lifecycle Management

### closeEvent()
```python
def closeEvent(self, event)
```
Qt event handler for window close events (Alt+F4, system close, etc.).

**Parameters:**
- `event` - The Qt close event

**Behavior:**
- Emits `widget_closed` signals for all contained widgets
- Removes itself from the layout model
- Removes itself from the manager's containers list
- Emits `layout_changed` signal
- Accepts the close event

## Event Handling

### on_activation_request()
```python
def on_activation_request(self)
```
Overrides the parent method to add special activation behavior for floating roots.

**Parameters:** None  
**Returns:** None

### eventFilter()
```python
def eventFilter(self, watched, event)
```
Handles activation events to ensure consistent stacking with the main window.

**Parameters:**
- `watched` - The watched object
- `event` - The Qt event

**Behavior:**
- Handles `WindowActivate` events to sync with manager's window activation
- Ensures proper window stacking coordination

**Returns:** Result of parent event filter

## Properties

### _original_title
The preserved original title of the floating dock root.

**Type:** `str`  
**Default:** "Docking Application Layout"

## Special Characteristics

### Persistent Root Behavior
- Marked as persistent root (`set_persistent_root(True)`)
- Cannot be automatically closed by the docking system
- Requires explicit user action or programmatic closure
- Handles its own cleanup when closed

### Title Bar Configuration
- **Color**: Dark Teal (#2F4F4F) - distinctive from other containers
- **Title**: Fixed as "Docking Application Layout"  
- **Close Button**: Custom behavior for proper cleanup
- **Shadow**: Enabled for floating appearance

### Window Management
- **Initial Position**: (400, 400)
- **Initial Size**: 600x500 pixels
- **Stacking**: Coordinates with main window through manager
- **Activation**: Syncs activation state with docking manager

## Usage Example

```python
from JCDock import DockingManager, FloatingDockRoot, DockPanel

# Create manager
manager = DockingManager()

# Create floating dock root
floating_root = FloatingDockRoot(manager)

# Register with manager (automatic during construction)
# manager.register_dock_area(floating_root)  # Already done

# Create and add widgets
widget1 = DockPanel("Widget 1", manager=manager, persistent_id="widget1")
widget1.setContent(MyCustomWidget())
manager.register_widget(widget1)

# Move widget to floating root
manager.move_widget_to_container(widget1, floating_root)

# Show the floating window
floating_root.show()
```

## Comparison with DockContainer

| Feature | FloatingDockRoot | DockContainer |
|---------|------------------|---------------|
| Title Bar | Always enabled | Optional |
| Shadow Effect | Always enabled | Optional |
| Title Changes | Prevented | Allowed |
| Close Behavior | Custom cleanup | Standard |
| Persistent Root | Always true | Optional |
| Window Type | Independent window | Can be embedded |

## Integration with Docking System

### Automatic Registration
FloatingDockRoot automatically registers itself with the DockingManager during construction, eliminating the need for manual registration.

### Layout Model Integration
- Appears in the layout model as a root container
- Manages its own node in the layout hierarchy
- Properly cleans up model references on close

### Signal Coordination
- Emits appropriate signals during widget operations
- Coordinates with manager for layout change notifications
- Handles widget closure signals for contained widgets

## Default Configuration

- **Window Title**: "Docking Application Layout"
- **Title Bar Color**: Dark Teal (#2F4F4F)
- **Initial Size**: 600x500 pixels
- **Initial Position**: (400, 400)
- **Shadow Effect**: Enabled
- **Persistent Root**: Yes
- **Close Button**: Custom cleanup behavior

## Notes

- FloatingDockRoot maintains a fixed title that cannot be changed
- Closing a FloatingDockRoot properly cleans up all contained widgets
- The distinctive dark teal title bar helps users identify it as a special container
- Window activation is coordinated with the main docking system
- All standard DockContainer docking operations are supported