# FloatingDockRoot API

[← Back to Home](Home)

Independent floating windows that can act as docking targets for widgets.

## Overview

FloatingDockRoot is a specialized DockContainer that acts as a floating main window. It provides an independent window that can host docked widgets and serve as a docking target during drag operations. Unlike regular DockContainers, it maintains a persistent title and handles its own lifecycle management.

## Constructor

```python
def __init__(self, manager, parent=None)
```
Creates a new FloatingDockRoot as a specialized floating DockContainer.

**Parameters:**
- `manager` - The DockingManager instance to coordinate with
- `parent` *(optional, default=None)* - Parent widget

**Initialization Details:**
- Creates a DockContainer with shadow effects and title bar enabled
- Sets distinctive brown title bar color (#8B4513)
- Sets default window geometry (400, 400, 600, 500)
- Sets default window title "Docking Application Layout"
- Marks itself as a persistent root (special handling for closure)
- Overrides close button behavior for proper cleanup

## Title Management

### set_title()
```python
def set_title(self, new_title: str)
```
Overridden to prevent title changes - FloatingDockRoot keeps its original title.

**Parameters:**
- `new_title: str` - The title to set (ignored)

**Behavior:** This method is intentionally empty to preserve the original title.

### update_dynamic_title()
```python
def update_dynamic_title(self)
```
Overridden to prevent dynamic title updates - FloatingDockRoot keeps its original title.

**Parameters:** None  
**Behavior:** This method is intentionally empty to preserve the original title.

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
- **Color**: Brown (#8B4513) - distinctive from other containers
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
- **Title Bar Color**: Brown (#8B4513)
- **Initial Size**: 600x500 pixels
- **Initial Position**: (400, 400)
- **Shadow Effect**: Enabled
- **Persistent Root**: Yes
- **Close Button**: Custom cleanup behavior

## Notes

- FloatingDockRoot maintains a fixed title that cannot be changed
- Closing a FloatingDockRoot properly cleans up all contained widgets
- The distinctive brown title bar helps users identify it as a special container
- Window activation is coordinated with the main docking system
- All standard DockContainer docking operations are supported