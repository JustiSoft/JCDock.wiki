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

### Internal Components
- **State Machine**: Manages operational states (IDLE, RENDERING, DRAGGING_WINDOW, RESIZING_WINDOW, DRAGGING_TAB)
- **Widget Registry Integration**: Automatic widget lifecycle management and persistence
- **Layout Engine**: Coordinates layout persistence and restoration
- **Performance Monitoring**: Optional comprehensive operation tracking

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
**Universal window creation method** - Handles all widget creation scenarios in a single streamlined API.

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

## Widget Registration and Factories

### register_widget_factory()
```python
def register_widget_factory(self, key: str, factory: Callable[[], QWidget], title: str)
```
Registers a factory function for creating widgets during layout restoration.

**Parameters:**
- `key: str` - Unique identifier for the widget type
- `factory: Callable[[], QWidget]` - Function that creates widget instances
- `title: str` - Default window title for instances

**Example:**
```python
def create_text_editor():
    editor = QTextEdit()
    editor.setPlainText("New document")
    return editor

manager.register_widget_factory(
    "text_editor", 
    create_text_editor,
    "Text Editor"
)

# Later, widgets can be created from registry during layout restoration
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
def undock_widget(self, widget_to_undock: DockPanel) -> DockContainer | None
```
Undocks a widget from its current container and creates a floating window.

**Parameters:**
- `widget_to_undock: DockPanel` - The widget to make floating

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

### get_persistent_id()
```python
def get_persistent_id(self, widget_or_panel) -> str | None
```
**Convenience method** to get the persistent ID from either a DockPanel or the content widget inside it.

This method provides multiple access paths for retrieving persistent IDs and is optimized for performance using back-references.

**Parameters:**
- `widget_or_panel: QWidget | DockPanel` - Either a DockPanel or the content widget inside it

**Returns:** `str | None` - The persistent ID string, or None if not found

**Access Methods (in order of performance):**
1. **Back-reference**: Content widgets have `._dock_panel` reference (fastest)
2. **Direct access**: If already a DockPanel, returns `persistent_id` directly  
3. **Search fallback**: Searches managed widgets if back-reference unavailable

**Example Usage:**
```python
# Works with either the DockPanel or the content widget
persistent_id = manager.get_persistent_id(my_content_widget)
persistent_id = manager.get_persistent_id(dock_panel)  # Same result

# Alternative: Direct access via back-reference
persistent_id = my_content_widget._dock_panel.persistent_id
```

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

## Working with the Widget Registry

The DockingManager integrates seamlessly with the widget registry system for persistent layouts:

```python
from JCDock import DockingManager, persistable

# Register widget class for automatic recreation
@persistable("text_editor", "Text Editor")
class TextEditorWidget(QTextEdit):
    def __init__(self):
        super().__init__()
        self.setPlainText("# New document")
        
    def get_dock_state(self):
        return {"content": self.toPlainText()}
        
    def set_dock_state(self, state):
        self.setPlainText(state.get("content", ""))

# Create manager and windows
manager = DockingManager()

# Create persistent widget window
editor_window = manager.create_window(
    content=TextEditorWidget(),
    key="main_editor",  # Matches @persistable key
    title="Main Editor",
    persist=True
)

# Layout persistence automatically handles widget recreation
layout_data = manager.save_layout_to_bytearray()
# ... save to file for next session ...
manager.load_layout_from_bytearray(layout_data)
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

### Factory Function Registration
```python
# Register factory functions for complex widget initialization
def create_configured_editor():
    editor = QTextEdit()
    editor.setPlainText("# Welcome to the editor")
    editor.setStyleSheet("background-color: #2b2b2b; color: #ffffff;")
    return editor

manager.register_widget_factory(
    "configured_editor",
    create_configured_editor,
    "Configured Editor"
)
```

### Window Positioning
```python
# Windows are positioned using the create_window() parameters
window = manager.create_window(
    content=MyWidget(),
    title="Positioned Window",
    x=100,        # X position
    y=100,        # Y position 
    width=600,    # Window width
    height=400    # Window height
)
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