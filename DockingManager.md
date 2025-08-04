# DockingManager API

[← Back to Home](Home)

The DockingManager class (`src/JCDock/core/docking_manager.py`) is the central orchestrator for all docking operations, widget registration, and layout persistence. It features a unified window creation API and specialized positioning strategies.

## Core Components

### State Management
- **DockingState** (`src/JCDock/core/docking_manager.py`): State machine defining operational states
  - `IDLE`: Normal operation state
  - `RENDERING`: Layout restoration in progress
  - `DRAGGING_WINDOW`: Window drag operation active
  - `RESIZING_WINDOW`: Window resize operation active
  - `DRAGGING_TAB`: Tab drag operation active

### Signal System
- **DockingSignals** (`src/JCDock/core/docking_manager.py`): Signal emission system for layout changes
  - `widget_docked(widget, container)`: Widget docked into container
  - `widget_undocked(widget)`: Widget undocked to floating window
  - `widget_closed(persistent_id)`: Widget closed and removed
  - `layout_changed()`: Any layout modification occurred

### Positioning Strategies
- **UndockPositioningStrategy**: Base class for widget positioning during undock operations
- **MousePositionStrategy**: Positions windows at mouse cursor for drag operations
- **TabPositionStrategy**: Positions windows cascaded from tab position for undock button
- **CustomPositionStrategy**: Supports custom positioning logic for specialized cases

## Constructor

```python
def __init__(self)
```

Creates a new DockingManager instance with specialized controllers and performance monitoring.

## Universal Window Creation

### create_window()
```python
def create_window(self, content=None, key=None, title=None, is_main_window=False, 
                 persist=False, x=300, y=300, width=400, height=300, **kwargs)
```
**NEW UNIFIED API** - Universal window creation for all scenarios, replacing all previous creation methods.

**Parameters:**
- `content: QWidget` *(optional)* - Widget to make dockable (optional for main windows and floating dock roots)
- `key: str` *(optional)* - User-provided persistent key (auto-generated if None)
- `title: str` *(optional)* - Window title
- `is_main_window: bool` *(default=False)* - Create main window that exits app on close
- `persist: bool` *(default=False)* - Whether to include in layout serialization
- `x: int` *(default=300)* - Window X position
- `y: int` *(default=300)* - Window Y position  
- `width: int` *(default=400)* - Window width
- `height: int` *(default=300)* - Window height
- `**kwargs` - Additional DockContainer parameters (colors, icons, etc.)

**Returns:** `DockContainer` - The created window

**Usage Examples:**
```python
# Create main application window
main_window = manager.create_window(
    title="My Application",
    is_main_window=True,
    persist=True,
    width=1000,
    height=600
)

# Create floating widget window  
editor_window = manager.create_window(
    content=QTextEdit(),
    key="text_editor",
    title="Text Editor",
    persist=True
)

# Create persistent dock root (empty container)
dock_area = manager.create_window(
    title="Dock Area", 
    persist=True,
    width=800,
    height=500
)
```

## Widget Registration

### register_widget()
```python
def register_widget(self, widget: QWidget)
```
Registers a widget with the docking system for layout management.

**Parameters:**
- `widget: QWidget` - The widget to register (will be wrapped in DockPanel)

**Returns:** None

### register_widget_factory()
```python
def register_widget_factory(self, key: str, factory: Callable[[], QWidget], title: str)
```
Registers a factory function for creating widgets from persistent keys.

**Parameters:**
- `key: str` - Unique identifier for the widget type
- `factory: Callable[[], QWidget]` - Function that creates widget instances
- `title: str` - Default window title for instances

**Returns:** None

## Positioning Strategy Usage

### MousePositionStrategy
```python
from JCDock.core.docking_manager import MousePositionStrategy

# Strategy positions window at mouse cursor
strategy = MousePositionStrategy()

# Use during undock operations
manager.undock_widget(widget, strategy=strategy)
```

### TabPositionStrategy
```python
from JCDock.core.docking_manager import TabPositionStrategy

# Strategy positions window cascaded from tab
strategy = TabPositionStrategy()

# Use for undock button operations
manager.undock_widget(widget, strategy=strategy)
```

### CustomPositionStrategy
```python
from JCDock.core.docking_manager import CustomPositionStrategy

# Define custom positioning logic
def custom_position(widget, context):
    screen = QApplication.primaryScreen()
    center = screen.availableGeometry().center()
    return QRect(center - QPoint(200, 150), QSize(400, 300))

strategy = CustomPositionStrategy()
strategy.calculate_window_geometry = custom_position

manager.undock_widget(widget, strategy=strategy)
```

## Layout Operations

### dock_widget()
```python
def dock_widget(self, source_widget: DockPanel, target_entity: QWidget, location: str)
```
Docks a widget to a specific target entity with the specified location.

**Parameters:**
- `source_widget: DockPanel` - The widget to dock
- `target_entity: QWidget` - The target widget or container to dock to
- `location: str` - Docking location: "center", "left", "right", "top", or "bottom"

**Returns:** None

### undock_widget()
```python
def undock_widget(self, widget_to_undock: DockPanel, strategy: UndockPositioningStrategy = None) -> DockContainer | None
```
Undocks a widget from its current container and creates a floating window.

**Parameters:**
- `widget_to_undock: DockPanel` - The widget to make floating
- `strategy: UndockPositioningStrategy` *(optional)* - Positioning strategy for the new window

**Returns:** `DockContainer | None` - The container of the floating widget, or None on failure

### move_widget_to_container()
```python
def move_widget_to_container(self, widget_to_move: DockPanel, target_container: DockContainer) -> bool
```
Moves a widget from its current location directly into a target container as a new tab.

**Parameters:**
- `widget_to_move: DockPanel` - The widget to move
- `target_container: DockContainer` - The destination container

**Returns:** `bool` - True if move was successful, False otherwise

## Widget Management

### find_widget_by_id()
```python
def find_widget_by_id(self, persistent_id: str) -> DockPanel | None
```
Searches all managed windows and containers to find a DockPanel by its persistent_id.

**Parameters:**
- `persistent_id: str` - The unique identifier of the widget to find

**Returns:** `DockPanel | None` - The widget instance if found, None otherwise

### get_all_widgets()
```python
def get_all_widgets(self) -> list[DockPanel]
```
Returns a flat list of all DockPanel instances currently managed by the system.

**Returns:** `list[DockPanel]` - List of all managed DockPanel instances

### is_widget_docked()
```python
def is_widget_docked(self, widget: DockPanel) -> bool
```
Checks if a specific DockPanel is currently docked in a container.

**Parameters:**
- `widget: DockPanel` - The widget to check docking status for

**Returns:** `bool` - True if docked, False if floating

## Performance Monitoring

### enable_performance_monitoring()
```python
def enable_performance_monitoring(self)
```
Enables comprehensive performance tracking for all docking operations.

**Returns:** None

### get_performance_stats()
```python
def get_performance_stats(self) -> dict
```
Returns comprehensive performance statistics across all monitored operations.

**Returns:** `dict` - Performance report including timing metrics, cache statistics, and operation counts

### clear_performance_metrics()
```python
def clear_performance_metrics(self)
```
Resets all performance counters and timing data.

**Returns:** None

## Layout Persistence

### save_layout_to_bytearray()
```python
def save_layout_to_bytearray(self) -> bytearray
```
Serializes the current layout to a bytearray for persistence.

**Returns:** `bytearray` - Serialized layout data in binary format

### load_layout_from_bytearray()
```python
def load_layout_from_bytearray(self, data: bytearray)
```
Restores a layout from serialized bytearray data.

**Parameters:**
- `data: bytearray` - Previously serialized layout data

**Returns:** None

## Instance State Management

### register_instance_state_handlers()
```python
def register_instance_state_handlers(self, persistent_key: str, state_provider: Callable, state_restorer: Callable)
```
Registers custom state handlers for widget instances, enabling state management for third-party widgets.

**Parameters:**
- `persistent_key: str` - Unique identifier for the widget type
- `state_provider: Callable` - Function that extracts state from widget instance
- `state_restorer: Callable` - Function that applies state to widget instance

**Returns:** None

## Migration from Old API

### Replaced Methods

#### create_simple_floating_widget() → create_window()
```python
# OLD API (removed)
container, panel = manager.create_simple_floating_widget(widget, "My Widget")

# NEW API
window = manager.create_window(
    content=widget,
    title="My Widget",
    persist=True
)
```

#### create_floating_widget_from_key() → create_window() with registry
```python
# OLD API (removed) 
container = manager.create_floating_widget_from_key("editor", position, size)

# NEW API
# 1. Register widget factory first
manager.register_widget_factory("editor", create_editor, "Text Editor")

# 2. Create window with registered widget
editor = get_registry().create_widget("editor")  
window = manager.create_window(
    content=editor,
    key="editor", 
    title="Text Editor",
    persist=True
)
```

#### add_as_floating_widget() → create_window()
```python
# OLD API (removed)
container = manager.add_as_floating_widget(widget, "my_widget", "My Widget")

# NEW API
window = manager.create_window(
    content=widget,
    key="my_widget",
    title="My Widget", 
    persist=True
)
```

### Updated Decorator

```python
# OLD decorator (removed)
@dockable("widget_key", "Widget Title")
class MyWidget(QWidget):
    pass

# NEW decorator  
from JCDock import persistable

@persistable("widget_key", "Widget Title")
class MyWidget(QWidget):
    pass
```

## Best Practices

### Window Creation
```python
# Create main application window
main_window = manager.create_window(
    title="My Application",
    is_main_window=True,
    persist=True,
    width=1200,
    height=800
)

# Create persistent floating widgets
editor_window = manager.create_window(
    content=create_editor(),
    key="code_editor",
    title="Code Editor",
    persist=True
)

# Create dock areas for organizing widgets
left_dock = manager.create_window(
    title="Left Dock Area",
    persist=True, 
    x=100,
    y=100,
    width=300,
    height=600
)
```

### Widget Factory Registration
```python
# Register factory functions for persistence
def create_text_editor():
    editor = QTextEdit()
    editor.setPlainText("New file")
    return editor

manager.register_widget_factory(
    "text_editor", 
    create_text_editor,
    "Text Editor"
)
```

### Positioning Strategy Usage
```python
# Use appropriate strategy for operation context
if user_dragging:
    strategy = MousePositionStrategy()
elif undock_button_clicked:
    strategy = TabPositionStrategy()
else:
    strategy = CustomPositionStrategy()

manager.undock_widget(widget, strategy=strategy)
```

### Performance Monitoring
```python
# Enable during development
manager.enable_performance_monitoring()

# Perform operations
window = manager.create_window(content=widget, persist=True)

# Check performance
stats = manager.get_performance_stats()
print(f"Window creation time: {stats['creation_time']:.2f}ms")
print(f"Cache hit rate: {stats['cache_hit_rate']:.2%}")
```

## Event System

The DockingManager provides several signals through its `signals` property:

```python
# Connect to signals
manager.signals.widget_docked.connect(lambda widget, container: print("Docked"))
manager.signals.widget_undocked.connect(lambda widget: print("Undocked"))
manager.signals.widget_closed.connect(lambda pid: print("Closed"))
manager.signals.layout_changed.connect(lambda: print("Layout changed"))
```

## Example Usage

### Complete Application Setup
```python
from JCDock import DockingManager, persistable
from PySide6.QtWidgets import QApplication, QTextEdit, QLabel

app = QApplication([])

# Create manager
manager = DockingManager()
manager.enable_performance_monitoring()

# Create main window
main_window = manager.create_window(
    title="My IDE",
    is_main_window=True,
    persist=True,
    width=1200,
    height=800
)

# Register widget types
@persistable("editor", "Text Editor")
class EditorWidget(QTextEdit):
    def __init__(self):
        super().__init__()
        self.setPlainText("New file")

@persistable("project", "Project Explorer")  
class ProjectWidget(QLabel):
    def __init__(self):
        super().__init__("Project files")

# Create floating widgets
editor = EditorWidget()
manager.register_widget(editor)
editor_window = manager.create_window(
    content=editor,
    key="main_editor",
    title="Main Editor",
    persist=True
)

# Dock widgets to main window
project = ProjectWidget()
manager.register_widget(project)
manager.dock_widget(project, main_window, "left")

# Save/restore layout
layout_data = manager.save_layout_to_bytearray()
# ... later ...
manager.load_layout_from_bytearray(layout_data)

main_window.show()
app.exec()
```