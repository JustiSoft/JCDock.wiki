# DockingSignals API

[← Back to Home](Home)

Event emission system for layout changes and widget operations (widget_docked, widget_undocked, widget_closed, layout_changed).

## Overview

DockingSignals is a QObject-based class that provides Qt signals for applications to connect to and respond to layout changes and widget operations within the docking framework. These signals are emitted by the DockingManager and can be accessed via `manager.signals`.

## Available Signals

### widget_docked
```python
widget_docked = Signal(object, object)
```
Emitted when a widget is successfully docked into a container.

**Signal Parameters:**
- `widget: DockPanel` - The widget that was docked
- `container: DockContainer` - The container that now hosts the widget

**Usage Example:**
```python
manager.signals.widget_docked.connect(on_widget_docked)

def on_widget_docked(widget, container):
    print(f"Widget '{widget.windowTitle()}' docked into container")
```

### widget_undocked
```python
widget_undocked = Signal(object)
```
Emitted when a widget is undocked and becomes floating.

**Signal Parameters:**
- `widget: DockPanel` - The widget that was undocked

**Usage Example:**
```python
manager.signals.widget_undocked.connect(on_widget_undocked)

def on_widget_undocked(widget):
    print(f"Widget '{widget.windowTitle()}' is now floating")
```

### widget_closed
```python
widget_closed = Signal(str)
```
Emitted before a widget is closed and removed from the docking system.

**Signal Parameters:**
- `persistent_id: str` - The persistent ID of the widget being closed

**Usage Example:**
```python
manager.signals.widget_closed.connect(on_widget_closed)

def on_widget_closed(persistent_id):
    print(f"Widget with ID '{persistent_id}' is being closed")
```

### layout_changed
```python
layout_changed = Signal()
```
Emitted after any layout modification occurs, such as docking, undocking, or container changes.

**Signal Parameters:** None

**Usage Example:**
```python
manager.signals.layout_changed.connect(on_layout_changed)

def on_layout_changed():
    print("Layout has been modified")
    # Save layout state, update UI, etc.
```

## Usage Patterns

### Connecting Multiple Signals
```python
# Connect to multiple signals for comprehensive monitoring
manager.signals.widget_docked.connect(self.handle_widget_docked)
manager.signals.widget_undocked.connect(self.handle_widget_undocked)
manager.signals.widget_closed.connect(self.handle_widget_closed)
manager.signals.layout_changed.connect(self.handle_layout_changed)
```

### Automatic Layout Persistence
```python
def setup_auto_save(self):
    """Automatically save layout when changes occur"""
    self.manager.signals.layout_changed.connect(self.save_layout)
    
def save_layout(self):
    """Save current layout to file"""
    layout_data = self.manager.save_layout_to_bytearray()
    with open("layout.dat", "wb") as f:
        f.write(layout_data)
```

### Widget State Tracking
```python
def __init__(self):
    self.docked_widgets = set()
    self.floating_widgets = set()
    
    manager.signals.widget_docked.connect(self.track_docked)
    manager.signals.widget_undocked.connect(self.track_undocked)
    manager.signals.widget_closed.connect(self.track_closed)

def track_docked(self, widget, container):
    if widget in self.floating_widgets:
        self.floating_widgets.remove(widget)
    self.docked_widgets.add(widget)

def track_undocked(self, widget):
    if widget in self.docked_widgets:
        self.docked_widgets.remove(widget)
    self.floating_widgets.add(widget)

def track_closed(self, persistent_id):
    # Remove from tracking by persistent_id
    pass
```

## Signal Timing

- **widget_docked**: Emitted after the widget is successfully placed in the container
- **widget_undocked**: Emitted after the widget is removed from its container and made floating
- **widget_closed**: Emitted before the widget is actually destroyed (last chance for cleanup)
- **layout_changed**: Emitted after any structural change to the layout

## Notes

- All signals are emitted from the main UI thread
- Signal connections should be made after creating the DockingManager instance
- Use Qt's queued connections if signal handlers perform time-consuming operations
- The layout_changed signal may be emitted multiple times during complex operations