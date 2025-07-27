# DockingManager API

[← Back to Home](Home)

The central orchestrator that manages all docking operations, widget registration, layout persistence, and emits signals for layout changes.

## Constructor

```python
def __init__(self)
```
Initializes the docking manager with default state, signal system, and component controllers.

**Parameters:** None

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

### save_layout_to_bytearray()
```python
def save_layout_to_bytearray(self) -> bytearray
```
Serializes the current layout to a bytearray for persistence.

**Parameters:** None  
**Returns:** `bytearray` - Serialized layout data

### load_layout_from_bytearray()
```python
def load_layout_from_bytearray(self, data: bytearray)
```
Restores a layout from serialized bytearray data.

**Parameters:**
- `data: bytearray` - Previously serialized layout data

**Returns:** None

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
Brings a widget's window to the front of the window stack.

**Parameters:**
- `widget` - The widget whose window should be brought to front

**Returns:** None

### activate_widget()
```python
def activate_widget(self, widget_to_activate: DockPanel)
```
Activates a specific widget and brings its container to focus.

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