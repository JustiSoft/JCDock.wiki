# DockPanel API

[← Back to Home](Home)

Widget wrapper that provides docking capabilities to any QWidget, including title bars and docking controls.

## Constructor

```python
def __init__(self, title, parent=None, manager=None, persistent_id=None, title_bar_color=None)
```
Creates a new DockPanel that wraps content widgets to make them dockable.

**Parameters:**
- `title` - The title displayed in the title bar and window title
- `parent` *(optional, default=None)* - Parent widget
- `manager` *(optional, default=None)* - Reference to the DockingManager instance
- `persistent_id` *(optional, default=None)* - Unique identifier for layout persistence
- `title_bar_color: QColor` *(optional, default=None)* - Custom color for the title bar (defaults to "#E0E1E2")

## Content Management

### setContent()
```python
def setContent(self, widget, margin_size=5)
```
Sets the main content widget that will be displayed inside the dock panel.

**Parameters:**
- `widget` - The QWidget to be wrapped and displayed as content
- `margin_size: int` *(optional, default=5)* - Margin size around the content widget in pixels

**Returns:** None

**Automatic Back-Reference:**
This method automatically adds a `_dock_panel` back-reference to the content widget, allowing easy access to the DockPanel from the content widget:

```python
# After setContent() is called:
content_widget._dock_panel  # -> Reference to this DockPanel
content_widget._dock_panel.persistent_id  # -> The persistent ID
```

**Use Cases:**
- **Event Handlers**: Content widgets can access their persistent ID in event handlers
- **State Management**: Content widgets can identify themselves for configuration/state saving
- **Dynamic Operations**: Content widgets can trigger operations on their parent DockPanel

## Title Bar Methods

### set_title()
```python
def set_title(self, new_title: str)
```
Updates the title of the dock panel, changing both the window title and title bar text.

**Parameters:**
- `new_title: str` - The new title to display

**Returns:** None

### set_title_bar_color()
```python
def set_title_bar_color(self, new_color: QColor)
```
Sets the background color of the widget's title bar.

**Parameters:**
- `new_color: QColor` - The new color for the title bar background

**Returns:** None

## Overlay and Docking Feedback

### show_overlay()
```python
def show_overlay(self)
```
Displays the docking overlay that shows valid drop zones during drag operations.

**Parameters:** None  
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
Determines the dock location based on the global mouse position over the overlay.

**Parameters:**
- `global_pos` - Global screen position to test for dock location

**Returns:** Dock location string ("center", "left", "right", "top", "bottom") or None

### show_preview()
```python
def show_preview(self, location)
```
Shows a visual preview of where a widget would be docked at the specified location.

**Parameters:**
- `location` - The dock location to preview

**Returns:** None

## Activation and Focus

### on_activation_request()
```python
def on_activation_request(self)
```
Handles activation requests by raising the widget and notifying the manager to bring it to front.

**Parameters:** None  
**Returns:** None

## Event Handling

### showEvent()
```python
def showEvent(self, event)
```
Qt event handler called when the widget is shown. Reinstalls event filters on content widgets.

**Parameters:**
- `event` - The Qt show event

**Returns:** None

### closeEvent()
```python
def closeEvent(self, event)
```
Qt event handler called when the widget is being closed. Cleans up manager references.

**Parameters:**
- `event` - The Qt close event

**Returns:** None

### changeEvent()
```python
def changeEvent(self, event)
```
Qt event handler for various change events, particularly parent changes to reinstall content filters.

**Parameters:**
- `event` - The Qt change event

**Returns:** None

## Properties

- `content_widget` - The wrapped content widget
- `parent_container` - Reference to the hosting DockContainer (if docked)
- `persistent_id` - Unique identifier for layout persistence
- `manager` - Reference to the DockingManager
- `title_bar` - The TitleBar widget instance
- `is_tabbed` - Boolean indicating if the panel is displayed in a tabbed interface