# DockContainer API

[← Back to Home](Home)

Host containers with drag-and-drop support, visual overlays, and sophisticated tab/splitter management.

## Constructor

```python
def __init__(self, orientation=Qt.Horizontal, margin_size=5, parent=None, manager=None, create_shadow=True, show_title_bar=True, title_bar_color=None)
```
Creates a new DockContainer that can host docked widgets with optional title bar and shadow effects.

**Parameters:**
- `orientation` *(optional, default=Qt.Horizontal)* - Initial splitter orientation for the container
- `margin_size: int` *(optional, default=5)* - Margin size around content in pixels
- `parent` *(optional, default=None)* - Parent widget
- `manager` *(optional, default=None)* - Reference to the DockingManager instance
- `create_shadow: bool` *(optional, default=True)* - Whether to create shadow effects for floating containers
- `show_title_bar: bool` *(optional, default=True)* - Whether to display a title bar
- `title_bar_color: QColor` *(optional, default=None)* - Custom color for the title bar (defaults to "#C0D3E8")

## Shadow and Visual Effects

### enable_shadow()
```python
def enable_shadow(self)
```
Enables shadow effects for the container (typically used for floating windows).

**Parameters:** None  
**Returns:** None

### disable_shadow()
```python
def disable_shadow(self)
```
Disables shadow effects for the container (typically used for docked containers).

**Parameters:** None  
**Returns:** None

### set_drag_transparency()
```python
def set_drag_transparency(self, opacity=0.4)
```
Sets the container opacity during drag operations for visual feedback.

**Parameters:**
- `opacity: float` *(optional, default=0.4)* - Opacity value between 0.0 (transparent) and 1.0 (opaque)

**Returns:** None

### restore_normal_opacity()
```python
def restore_normal_opacity(self)
```
Restores the container to normal opacity after drag operations.

**Parameters:** None  
**Returns:** None

## Window Management

### toggle_maximize()
```python
def toggle_maximize(self)
```
Toggles the maximized state of the container window.

**Parameters:** None  
**Returns:** None

### is_persistent_root()
```python
def is_persistent_root(self) -> bool
```
Checks if this container is marked as a persistent root (should not be automatically closed).

**Parameters:** None  
**Returns:** `bool` - True if persistent root, False otherwise

### set_persistent_root()
```python
def set_persistent_root(self, is_persistent: bool = True)
```
Marks or unmarks this container as a persistent root.

**Parameters:**
- `is_persistent: bool` *(optional, default=True)* - Whether to mark as persistent root

**Returns:** None

## Title and Display

### set_title()
```python
def set_title(self, new_title: str)
```
Sets a custom title for the container, overriding automatic title generation.

**Parameters:**
- `new_title: str` - The new title to display in the title bar

**Returns:** None

### update_dynamic_title()
```python
def update_dynamic_title(self)
```
Updates the title bar to reflect the currently active widget or generate a dynamic title.

**Parameters:** None  
**Returns:** None

## Tab Management

### handle_tab_close()
```python
def handle_tab_close(self, index, tab_widget=None)
```
Handles closing a tab at the specified index.

**Parameters:**
- `index: int` - The index of the tab to close
- `tab_widget` *(optional, default=None)* - The specific tab widget containing the tab

**Returns:** None

### handle_tab_changed()
```python
def handle_tab_changed(self, index)
```
Handles tab selection changes and updates the active widget.

**Parameters:**
- `index: int` - The index of the newly selected tab

**Returns:** None

### handle_undock_tab_group()
```python
def handle_undock_tab_group(self, tab_widget)
```
Undocks an entire tab group into a floating window.

**Parameters:**
- `tab_widget` - The tab widget to undock

**Returns:** None

### handle_close_all_tabs()
```python
def handle_close_all_tabs(self, tab_widget)
```
Closes all tabs in the specified tab widget.

**Parameters:**
- `tab_widget` - The tab widget whose tabs should be closed

**Returns:** None

### handle_tab_reorder()
```python
def handle_tab_reorder(self, from_index, to_index)
```
Handles reordering of tabs within the container.

**Parameters:**
- `from_index: int` - The original index of the tab being moved
- `to_index: int` - The new index where the tab should be placed

**Returns:** None

## Drag and Drop Support

### dragEnterEvent()
```python
def dragEnterEvent(self, event: QDragEnterEvent)
```
Qt event handler for drag enter events, validates and accepts valid widget drags.

**Parameters:**
- `event: QDragEnterEvent` - The drag enter event

**Returns:** None

### dragMoveEvent()
```python
def dragMoveEvent(self, event: QDragMoveEvent)
```
Qt event handler for drag move events, provides visual feedback during drag operations.

**Parameters:**
- `event: QDragMoveEvent` - The drag move event

**Returns:** None

### dragLeaveEvent()
```python
def dragLeaveEvent(self, event: QDragLeaveEvent)
```
Qt event handler for drag leave events, cleans up visual feedback.

**Parameters:**
- `event: QDragLeaveEvent` - The drag leave event

**Returns:** None

### dropEvent()
```python
def dropEvent(self, event: QDropEvent)
```
Qt event handler for drop events, completes the docking operation.

**Parameters:**
- `event: QDropEvent` - The drop event

**Returns:** None

## Overlay and Visual Feedback

### show_overlay()
```python
def show_overlay(self, preset='standard')
```
Shows the docking overlay with visual drop zones.

**Parameters:**
- `preset: str` *(optional, default='standard')* - The overlay preset to use

**Returns:** None

### hide_overlay()
```python
def hide_overlay(self)
```
Hides the docking overlay.

**Parameters:** None  
**Returns:** None

### get_dock_location()
```python
def get_dock_location(self, global_pos)
```
Determines the dock location based on the global mouse position.

**Parameters:**
- `global_pos` - Global screen position to test for dock location

**Returns:** Dock location string or None

### show_preview()
```python
def show_preview(self, location)
```
Shows a visual preview of where a widget would be docked.

**Parameters:**
- `location` - The dock location to preview

**Returns:** None

## Target Detection

### get_target_at()
```python
def get_target_at(self, global_pos)
```
Finds the specific widget or container target at the given global position.

**Parameters:**
- `global_pos` - Global screen position to test

**Returns:** Target widget or container, or None

### get_edge()
```python
def get_edge(self, pos)
```
Determines which edge of the container the position is near (for resizing).

**Parameters:**
- `pos` - Local position within the container

**Returns:** Edge identifier string or None

## Event Handling

### mousePressEvent()
```python
def mousePressEvent(self, event)
```
Qt event handler for mouse press events, handles window dragging and resizing initiation.

**Parameters:**
- `event` - The mouse press event

**Returns:** None

### mouseMoveEvent()
```python
def mouseMoveEvent(self, event: QMouseEvent)
```
Qt event handler for mouse move events, handles window dragging and resizing.

**Parameters:**
- `event: QMouseEvent` - The mouse move event

**Returns:** None

### mouseReleaseEvent()
```python
def mouseReleaseEvent(self, event)
```
Qt event handler for mouse release events, completes dragging and resizing operations.

**Parameters:**
- `event` - The mouse release event

**Returns:** None

### resizeEvent()
```python
def resizeEvent(self, event)
```
Qt event handler for resize events, updates shadow effects and validates geometry.

**Parameters:**
- `event` - The resize event

**Returns:** None

### closeEvent()
```python
def closeEvent(self, event)
```
Qt event handler for close events, manages container cleanup and widget migration.

**Parameters:**
- `event` - The close event

**Returns:** None

## Properties

- `manager` - Reference to the DockingManager
- `title_bar` - The TitleBar widget instance (if show_title_bar=True)
- `content_area` - The main content area widget
- `splitter` - QSplitter for managing layout divisions
- `overlay` - DockingOverlay for visual feedback
- `contained_widgets` - List of widgets currently hosted by this container
- `parent_container` - Reference to parent container (if nested)