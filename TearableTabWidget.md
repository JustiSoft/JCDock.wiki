# TearableTabWidget API

[← Back to Home](Home)

Enhanced tab widget that supports tear-out operations with visual feedback for detaching tabs into floating windows.

## TearableTabWidget

### Constructor

```python
def __init__(self, parent=None)
```
Creates a new TearableTabWidget with custom tab bar supporting tear-out operations.

**Parameters:**
- `parent` *(optional, default=None)* - Parent widget

## Manager Integration

### set_manager()
```python
def set_manager(self, manager)
```
Sets the DockingManager instance for coordinating drag operations.

**Parameters:**
- `manager` - The DockingManager instance to coordinate with

**Returns:** None

## Tab Dragging Operations

### start_tab_drag()
```python
def start_tab_drag(self, index)
```
Starts a custom drag operation for a tab at the specified index using a floating preview window.

**Parameters:**
- `index: int` - The index of the tab to start dragging

**Returns:** None

## Event Handling

### mouseMoveEvent()
```python
def mouseMoveEvent(self, event)
```
Qt event handler for mouse movement during custom drag operations.

**Parameters:**
- `event` - The mouse move event

**Returns:** None

### mouseReleaseEvent()
```python
def mouseReleaseEvent(self, event)
```
Qt event handler for mouse release to complete or cancel custom drag operations.

**Parameters:**
- `event` - The mouse release event

**Returns:** None

### keyPressEvent()
```python
def keyPressEvent(self, event)
```
Qt event handler for keyboard input, particularly ESC key to cancel drag operations.

**Parameters:**
- `event` - The key press event

**Returns:** None

## Properties

- `manager` - Reference to the DockingManager
- `tab_bar` - Custom TearableTabBar instance
- `drag_preview` - TabDragPreview widget for visual feedback during drag
- `dragged_tab_index` - Index of the currently dragged tab (-1 if none)
- `dragged_widget` - Widget being dragged (DockPanel instance)
- `is_custom_dragging` - Boolean indicating if a custom drag operation is active
- `mouse_grabbed` - Boolean indicating if mouse is grabbed for drag operation

---

## TearableTabBar

The custom tab bar component that handles drag detection and visual feedback.

### Constructor

```python
def __init__(self, parent=None)
```
Creates a new TearableTabBar with drag detection capabilities.

**Parameters:**
- `parent` *(optional, default=None)* - Parent widget

## Drop Indicator Management

### set_drop_indicator_index()
```python
def set_drop_indicator_index(self, index)
```
Sets the index for the drop indicator and triggers a repaint. An index of -1 hides the indicator.

**Parameters:**
- `index: int` - The tab index to show drop indicator at, or -1 to hide

**Returns:** None

### get_drop_index()
```python
def get_drop_index(self, pos: QPoint)
```
Calculates the desired insertion index based on the mouse position.

**Parameters:**
- `pos: QPoint` - Mouse position in tab bar coordinates

**Returns:** `int` - Insertion index, or -1 if not over the tab bar

## Event Handling

### paintEvent()
```python
def paintEvent(self, event)
```
Qt event handler for painting, draws the drop indicator line with enhanced bounds validation.

**Parameters:**
- `event` - The paint event

**Returns:** None

### mousePressEvent()
```python
def mousePressEvent(self, event)
```
Qt event handler for mouse press events, records drag start position.

**Parameters:**
- `event` - The mouse press event

**Returns:** None

### mouseMoveEvent()
```python
def mouseMoveEvent(self, event)
```
Qt event handler for mouse movement, detects tab tear-out gestures.

**Parameters:**
- `event` - The mouse move event

**Returns:** None

### mouseReleaseEvent()
```python
def mouseReleaseEvent(self, event)
```
Qt event handler for mouse release events, cleans up drag state.

**Parameters:**
- `event` - The mouse release event

**Returns:** None

## Properties

- `drag_start_pos` - QPoint where drag operation started
- `_drop_indicator_index` - Index for drop indicator display (-1 for hidden)

## Usage Notes

- Tab tear-out is triggered by dragging a tab vertically beyond a threshold (30 pixels)
- The system uses a custom drag preview window rather than Qt's native drag system
- Drag operations are coordinated through the DockingManager's state machine
- ESC key cancels active drag operations
- Drop indicators provide visual feedback during tab reordering