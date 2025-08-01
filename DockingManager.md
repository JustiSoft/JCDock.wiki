# DockingManager API

[← Back to Home](Home)

The central orchestrator that manages all docking operations, widget registration, layout persistence, and emits signals for layout changes. **Now features modular controller architecture and comprehensive performance monitoring.**

## Overview

DockingManager has undergone major architectural improvements in the persistence-improvements branch. The monolithic design has been decomposed into specialized controllers, providing better performance, maintainability, and extensibility.

## Constructor

```python
def __init__(self)
```
Initializes the docking manager with specialized controllers, performance monitoring, and enhanced state management.

**Parameters:** None

**New Architecture:**
- Creates specialized controller components for different responsibilities
- Initializes performance monitoring system (disabled by default)
- Sets up global event filtering for enhanced coordination
- Configures instance state management for custom widgets

## State Management Methods

### is_idle()
```python
def is_idle(self) -> bool
```
Check if the docking manager is in the idle state.

**Parameters:** None  
**Returns:** `bool` - True if in IDLE state, False otherwise

### is_rendering()
```python
def is_rendering(self) -> bool
```
Check if the docking manager is currently rendering layouts.

**Parameters:** None  
**Returns:** `bool` - True if in RENDERING state, False otherwise

### is_user_interacting()
```python
def is_user_interacting(self) -> bool
```
Check if the user is currently dragging or resizing windows.

**Parameters:** None  
**Returns:** `bool` - True if in DRAGGING_WINDOW, RESIZING_WINDOW, or DRAGGING_TAB state

## Controller Architecture

The DockingManager now delegates responsibilities to specialized controllers:

### layout_serializer
```python
@property
def layout_serializer(self) -> LayoutSerializer
```
**Type:** `LayoutSerializer` - Handles all layout persistence operations

### drag_drop_controller
```python
@property  
def drag_drop_controller(self) -> DragDropController
```
**Type:** `DragDropController` - Manages drag-and-drop operations

### layout_renderer
```python
@property
def layout_renderer(self) -> LayoutRenderer
```
**Type:** `LayoutRenderer` - Handles layout rendering operations

### widget_factory
```python
@property
def widget_factory(self) -> WidgetFactory
```
**Type:** `WidgetFactory` - Creates floating widgets and windows

### window_manager
```python
@property
def window_manager(self) -> WindowManager
```
**Type:** `WindowManager` - Manages window stacking and activation

### overlay_manager
```python
@property
def overlay_manager(self) -> OverlayManager
```
**Type:** `OverlayManager` - Handles overlay lifecycle and cleanup

### model_update_engine
```python
@property
def model_update_engine(self) -> ModelUpdateEngine
```
**Type:** `ModelUpdateEngine` - Manages model updates and splitter calculations

## Performance Monitoring Methods

### enable_performance_monitoring()
```python
def enable_performance_monitoring(self)
```
Enables comprehensive performance tracking for all docking operations.

**Parameters:** None  
**Returns:** None

**Features:** Tracks drag operations, cache performance, layout rendering, and more.

### disable_performance_monitoring()
```python
def disable_performance_monitoring(self)
```
Disables performance tracking to reduce overhead.

**Parameters:** None  
**Returns:** None

### get_performance_stats()
```python
def get_performance_stats(self) -> dict
```
Returns comprehensive performance statistics across all monitored operations.

**Parameters:** None  
**Returns:** `dict` - Performance report including timing metrics, cache statistics, and operation counts

### clear_performance_metrics()
```python
def clear_performance_metrics(self)
```
Resets all performance counters and timing data.

**Parameters:** None  
**Returns:** None

## Widget Management Methods

### register_widget()
```python
def register_widget(self, widget: DockPanel)
```
Registers a DockPanel with the manager but does NOT create a floating window.

**Parameters:**
- `widget: DockPanel` - The DockPanel instance to register with the manager

**Returns:** None

### register_dock_area()
```python
def register_dock_area(self, dock_area: DockContainer)
```
Registers a container as a dock area where widgets can be placed.

**Parameters:**
- `dock_area: DockContainer` - The container to register as a docking target

**Returns:** None

### unregister_dock_area()
```python
def unregister_dock_area(self, dock_area: DockContainer)
```
Removes a dock area from management.

**Parameters:**
- `dock_area: DockContainer` - The container to remove from management

**Returns:** None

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

**Parameters:** None  
**Returns:** `list[DockPanel]` - List of all managed DockPanel instances

### is_widget_docked()
```python
def is_widget_docked(self, widget: DockPanel) -> bool
```
Checks if a specific DockPanel is currently docked in a container.

**Parameters:**
- `widget: DockPanel` - The widget to check docking status for

**Returns:** `bool` - True if docked, False if floating

## Layout Operations

### move_widget_to_container()
```python
def move_widget_to_container(self, widget_to_move: DockPanel, target_container: DockContainer) -> bool
```
Moves a widget from its current location directly into a target container as a new tab.

**Parameters:**
- `widget_to_move: DockPanel` - The widget to move
- `target_container: DockContainer` - The destination container

**Returns:** `bool` - True if move was successful, False otherwise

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
def undock_widget(self, widget_to_undock: DockPanel, global_pos: QPoint = None) -> DockContainer | None
```
Undocks a widget from its current container and creates a floating window.

**Parameters:**
- `widget_to_undock: DockPanel` - The widget to make floating
- `global_pos: QPoint` *(optional, default=None)* - Position for the new floating window

**Returns:** `DockContainer | None` - The container of the floating widget, or None on failure

## Floating Window Management

### create_floating_widget_from_key()
```python
def create_floating_widget_from_key(self, key: str, position=None, size=None) -> DockContainer
```
Creates a floating widget from a registered widget key.

**Parameters:**
- `key: str` - The registered widget key to create
- `position` *(optional, default=None)* - Position for the floating window
- `size` *(optional, default=None)* - Size for the floating window

**Returns:** `DockContainer` - The container hosting the floating widget

### add_as_floating_widget()
```python
def add_as_floating_widget(self, widget_instance: QWidget, persistent_key: str, title: str = None, position=None, size=None) -> DockContainer
```
Creates a floating window containing the specified widget instance.

**Parameters:**
- `widget_instance: QWidget` - The widget to make floating
- `persistent_key: str` - Unique identifier for the widget
- `title: str` *(optional, default=None)* - Title for the floating window
- `position` *(optional, default=None)* - Position for the floating window
- `size` *(optional, default=None)* - Size for the floating window

**Returns:** `DockContainer` - The container hosting the floating widget

### create_simple_floating_widget()
```python
def create_simple_floating_widget(self, content_widget: QWidget, title: str = "Widget", x: int = 300, y: int = 300, width: int = 400, height: int = 300) -> tuple[DockContainer, DockPanel]
```
Creates a simple floating widget with specified geometry.

**Parameters:**
- `content_widget: QWidget` - The widget content to wrap
- `title: str` *(optional, default="Widget")* - Title for the floating window
- `x: int` *(optional, default=300)* - X position of the floating window
- `y: int` *(optional, default=300)* - Y position of the floating window
- `width: int` *(optional, default=400)* - Width of the floating window
- `height: int` *(optional, default=300)* - Height of the floating window

**Returns:** `tuple[DockContainer, DockPanel]` - The container and panel of the floating widget

## Layout Persistence

**⚠️ BREAKING CHANGE:** Layout persistence now uses bytearray format instead of JSON for improved performance and reliability.

### save_layout_to_bytearray()
```python
def save_layout_to_bytearray(self) -> bytearray
```
Serializes the current layout to a bytearray for persistence. **Replaces save_layout_to_json().**

**Parameters:** None  
**Returns:** `bytearray` - Serialized layout data in binary format

**Benefits:** Faster serialization, more compact storage, improved reliability.

### load_layout_from_bytearray()
```python
def load_layout_from_bytearray(self, data: bytearray)
```
Restores a layout from serialized bytearray data. **Replaces load_layout_from_json().**

**Parameters:**
- `data: bytearray` - Previously serialized layout data

**Returns:** None

**Enhanced Features:** Improved error handling, graceful degradation for failed widget recreation.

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

**Usage Example:**
```python
def save_custom_state(widget):
    return {"custom_data": widget.get_custom_data()}

def restore_custom_state(widget, state):
    widget.set_custom_data(state["custom_data"])

manager.register_instance_state_handlers(
    "MyCustomWidget", 
    save_custom_state, 
    restore_custom_state
)
```

## Window Management

### set_main_window()
```python
def set_main_window(self, window)
```
Stores a reference to the main application window.

**Parameters:**
- `window` - The main application window instance

**Returns:** None

### bring_to_front()
```python
def bring_to_front(self, widget)
```
Brings a widget's window to the front of the window stack using enhanced window coordination.

**Parameters:**
- `widget` - The widget whose window should be brought to front

**Returns:** None

**Enhanced Features:** Improved multi-window coordination, better cross-platform behavior.

### sync_window_activation()
```python
def sync_window_activation(self, activated_widget)
```
Synchronizes window activation state across the entire docking system.

**Parameters:**
- `activated_widget` - The widget that has been activated

**Returns:** None

**New Feature:** Ensures consistent activation state across all docking windows.

### activate_widget()
```python
def activate_widget(self, widget_to_activate: DockPanel)
```
Activates a specific widget and brings its container to focus with enhanced coordination.

**Parameters:**
- `widget_to_activate: DockPanel` - The widget to activate

**Returns:** None

## Debugging

### set_debug_mode()
```python
def set_debug_mode(self, enabled: bool)
```
Enables or disables the printing of layout state to the console after operations.

**Parameters:**
- `enabled: bool` - True to enable debug output, False to disable

**Returns:** None

## Architectural Changes and Migration

### Controller-Based Architecture
The DockingManager now uses a modular controller architecture for better maintainability and performance:

**Before (Monolithic):**
```python
# All functionality was directly in DockingManager
manager.serialize_layout()  # Direct method
```

**After (Controller-Based):**
```python
# Functionality delegated to specialized controllers
layout_data = manager.layout_serializer.serialize_layout()
```

### Performance Monitoring Integration
```python
# Enable comprehensive performance tracking
manager.enable_performance_monitoring()

# Perform docking operations (automatically tracked)
manager.dock_widget(widget, container, "center") 

# Get detailed performance statistics
stats = manager.get_performance_stats()
print(f"Cache hit rate: {stats['cache_stats']['hit_rate']:.2%}")
print(f"Average drag time: {stats['drag_stats']['avg_duration']:.3f}s")
```

### Migration from JSON to Bytearray Persistence
```python
# OLD - JSON persistence (deprecated)
# layout_json = manager.save_layout_to_json()
# manager.load_layout_from_json(layout_json)

# NEW - Bytearray persistence (current)
layout_bytes = manager.save_layout_to_bytearray()
manager.load_layout_from_bytearray(layout_bytes)
```

### Enhanced Error Handling
The new architecture provides much more robust error handling:
- **Graceful degradation**: Failed widget recreation doesn't crash the system
- **Partial restoration**: Layouts can be partially restored even with missing widgets
- **Better diagnostics**: Performance monitoring helps identify issues

## Best Practices for New Architecture

1. **Use Performance Monitoring During Development**:
   ```python
   manager.enable_performance_monitoring()
   # ... develop and test ...
   manager.disable_performance_monitoring()  # In production
   ```

2. **Leverage Controller Specialization**:
   ```python
   # Access specialized functionality through controllers
   drag_controller = manager.drag_drop_controller
   layout_renderer = manager.layout_renderer
   ```

3. **Implement Custom State Handlers**:
   ```python
   # For third-party widgets requiring special state management
   manager.register_instance_state_handlers(
       "CustomWidget", 
       extract_state_func, 
       apply_state_func
   )
   ```

4. **Use Bytearray Persistence**:
   ```python
   # More efficient and reliable than JSON
   layout_data = manager.save_layout_to_bytearray()
   # Store layout_data as binary data
   ```