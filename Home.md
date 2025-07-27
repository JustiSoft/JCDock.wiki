# JCDock API Documentation

## DockingManager

The central orchestrator that manages all docking operations, widget registration, layout persistence, and emits signals for layout changes.

### Constructor

```python
def __init__(self)
```
Initializes the docking manager with default state, signal system, and component controllers.

### State Management Methods

```python
def is_idle(self) -> bool
```
Check if the docking manager is in the idle state.

```python
def is_rendering(self) -> bool
```
Check if the docking manager is currently rendering layouts.

```python
def is_user_interacting(self) -> bool
```
Check if the user is currently dragging or resizing windows.

### Widget Management Methods

```python
def register_widget(self, widget: DockPanel)
```
Registers a DockPanel with the manager but does NOT create a floating window.

```python
def register_dock_area(self, dock_area: DockContainer)
```
Registers a container as a dock area where widgets can be placed.

```python
def unregister_dock_area(self, dock_area: DockContainer)
```
Removes a dock area from management.

```python
def find_widget_by_id(self, persistent_id: str) -> DockPanel | None
```
Searches all managed windows and containers to find a DockPanel by its persistent_id.

```python
def get_all_widgets(self) -> list[DockPanel]
```
Returns a flat list of all DockPanel instances currently managed by the system.

```python
def is_widget_docked(self, widget: DockPanel) -> bool
```
Checks if a specific DockPanel is currently docked in a container.

### Layout Operations

```python
def move_widget_to_container(self, widget_to_move: DockPanel, target_container: DockContainer) -> bool
```
Moves a widget from its current location directly into a target container as a new tab.

```python
def dock_widget(self, source_widget: DockPanel, target_entity: QWidget, location: str)
```
Docks a widget to a specific target entity with the specified location (center, left, right, top, bottom).

```python
def undock_widget(self, widget_to_undock: DockPanel, global_pos: QPoint = None) -> DockContainer | None
```
Undocks a widget from its current container and creates a floating window.

### Floating Window Management

```python
def create_floating_widget_from_key(self, key: str, position=None, size=None) -> DockContainer
```
Creates a floating widget from a registered widget key.

```python
def add_as_floating_widget(self, widget_instance: QWidget, persistent_key: str, title: str = None, position=None, size=None) -> DockContainer
```
Creates a floating window containing the specified widget instance.

### Layout Persistence

```python
def save_layout_to_bytearray(self) -> bytearray
```
Serializes the current layout to a bytearray for persistence.

```python
def load_layout_from_bytearray(self, data: bytearray)
```
Restores a layout from serialized bytearray data.

### Window Management

```python
def set_main_window(self, window)
```
Stores a reference to the main application window.

```python
def bring_to_front(self, widget)
```
Brings a widget's window to the front of the window stack.

```python
def activate_widget(self, widget_to_activate: DockPanel)
```
Activates a specific widget and brings its container to focus.

### Debugging

```python
def set_debug_mode(self, enabled: bool)
```
Enables or disables the printing of layout state to the console after operations.

---

## Coming Soon

- **DockPanel** - Widget wrapper API
- **DockContainer** - Container management API  
- **TearableTabWidget** - Tab operations API
- **LayoutModel** - Persistence API
- **DockingSignals** - Event system API