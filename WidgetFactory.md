# WidgetFactory API

[← Back to Home](Home)

Factory controller for creating dockable widgets and floating windows with position cascading and size normalization. **Extracted from DockingManager for improved separation of concerns.**

## Overview

WidgetFactory is a specialized controller responsible for creating floating widgets and windows from registered widget types. It provides position cascading, size normalization, and integration with the widget registry system.

**Key Features:**
- **Position Cascading**: Automatically offsets new windows to prevent overlap
- **Size Normalization**: Validates and adjusts window sizes to reasonable bounds
- **Widget Registry Integration**: Creates widgets from registered keys and factory functions
- **Persistent vs. Non-Persistent**: Supports both persistent (serializable) and simple widgets
- **Custom State Handlers**: Enables state management for third-party widgets

## Constructor

```python
def __init__(self, manager)
```
Initializes the factory with a reference to the DockingManager.

**Parameters:**
- `manager` - Reference to the DockingManager instance

**Returns:** None

## Widget Creation Methods

### create_floating_widget_from_key()
```python
def create_floating_widget_from_key(self, key: str, position=None, size=None) -> DockContainer
```
Creates a floating widget from a registered widget key with persistent support.

**Parameters:**
- `key: str` - The registered widget key to create
- `position` *(optional, default=None)* - Position for the floating window (uses cascading if None)
- `size` *(optional, default=None)* - Size for the floating window (uses default if None)

**Returns:** `DockContainer` - The container hosting the floating widget

**Features:**
- **Registry Lookup**: Uses registered factory functions to create widgets
- **Persistence Support**: Created widgets participate in layout serialization
- **Position Management**: Automatic cascading prevents window overlap
- **Error Handling**: Graceful failure if widget type not registered

### add_as_floating_widget()
```python
def add_as_floating_widget(self, widget_instance: QWidget, persistent_key: str, title: str = None, position=None, size=None) -> DockContainer
```
Creates a floating window containing the specified widget instance with persistence support.

**Parameters:**
- `widget_instance: QWidget` - The widget to make floating
- `persistent_key: str` - Unique identifier for the widget (used in serialization)
- `title: str` *(optional, default=None)* - Title for the floating window
- `position` *(optional, default=None)* - Position for the floating window
- `size` *(optional, default=None)* - Size for the floating window

**Returns:** `DockContainer` - The container hosting the floating widget

**Features:**
- **Existing Widget Support**: Wraps existing widgets in dockable containers
- **Persistence Integration**: Widget state saved/restored during serialization
- **Title Management**: Uses widget title or provided title
- **Full Docking Support**: Created widgets can be docked/undocked normally

### create_simple_floating_widget()
```python
def create_simple_floating_widget(self, content_widget: QWidget, title: str = "Widget", x: int = 300, y: int = 300, width: int = 400, height: int = 300) -> tuple[DockContainer, DockPanel]
```
Creates a simple floating widget with specified geometry (non-persistent).

**Parameters:**
- `content_widget: QWidget` - The widget content to wrap
- `title: str` *(optional, default="Widget")* - Title for the floating window
- `x: int` *(optional, default=300)* - X position of the floating window
- `y: int` *(optional, default=300)* - Y position of the floating window
- `width: int` *(optional, default=400)* - Width of the floating window
- `height: int` *(optional, default=300)* - Height of the floating window

**Returns:** `tuple[DockContainer, DockPanel]` - The container and panel of the floating widget

**Features:**
- **Quick Creation**: Convenience method for simple floating widgets
- **Non-Persistent**: Not included in layout serialization
- **Fixed Positioning**: Uses explicit position instead of cascading
- **Return Tuple**: Provides access to both container and panel

## Position Management

### Automatic Cascading
The factory automatically cascades window positions to prevent overlap:

```python
# Each new window is offset from the previous
base_position = QPoint(100, 100)
cascade_offset = QPoint(30, 30)
new_position = base_position + (window_count * cascade_offset)
```

**Benefits:**
- **No Overlap**: New windows don't hide existing ones
- **Predictable Placement**: Consistent positioning behavior
- **Screen Awareness**: Positions adjusted to stay on screen
- **Reset Logic**: Cascading resets when reaching screen edges

### Size Normalization
Window sizes are validated and normalized:

```python
# Ensure reasonable minimum and maximum sizes
min_size = QSize(200, 150)
max_size = screen_geometry.size() * 0.8
normalized_size = size.bounded_to(min_size, max_size)
```

**Features:**
- **Minimum Bounds**: Prevents windows too small to be usable
- **Maximum Bounds**: Prevents windows larger than screen
- **Screen Awareness**: Sizes adjusted based on available screen space
- **Aspect Ratio**: Preserves reasonable proportions

## Registry Integration

### Widget Registry Coordination
The factory works with the widget registry to create registered widget types:

```python
# Registry provides factory function for widget key
factory_func = widget_registry.get_factory_function(key)
if factory_func:
    widget_instance = factory_func()
    # Wrap in DockPanel and create floating window
```

**Features:**
- **Factory Functions**: Uses registered creation functions
- **@persistable Decorator**: Supports decorator-registered widgets
- **Class Registration**: Handles both class and factory-based registration
- **Error Handling**: Graceful failure for unregistered widget types

## State Management Integration

### Custom State Handlers
The factory integrates with the state management system:

```python
# Register state handlers for widgets that need special handling
def extract_widget_state(widget):
    return {"custom_data": widget.export_data()}

def restore_widget_state(widget, state):
    widget.import_data(state["custom_data"])

# Factory uses these handlers during widget creation
manager.register_instance_state_handlers(
    "CustomWidget",
    extract_widget_state,
    restore_widget_state
)
```

## Usage Examples

### Creating Registered Widgets
```python
# Get factory from manager
factory = manager.widget_factory

# Create widget from registered key
container = factory.create_floating_widget_from_key("MyWidget")

# Create with custom position and size
container = factory.create_floating_widget_from_key(
    "MyWidget",
    position=QPoint(200, 200),
    size=QSize(600, 400)
)
```

### Making Existing Widgets Dockable
```python
# Create existing widget
my_widget = MyComplexWidget()

# Make it dockable and floating
container = factory.add_as_floating_widget(
    my_widget,
    persistent_key="my_complex_widget",
    title="My Complex Widget"
)
```

### Simple Widget Creation
```python
# Quick floating widget creation
text_edit = QTextEdit()
container, panel = factory.create_simple_floating_widget(
    text_edit,
    title="Text Editor",
    x=150, y=150,
    width=500, height=300
)
```

## Integration with Other Controllers

### Serialization Integration
Widgets created by the factory participate in layout serialization:

```python
# Persistent widgets are included in layout data
layout_data = manager.layout_serializer.save_layout_to_bytearray()
# Later restoration recreates widgets using factory
manager.layout_serializer.load_layout_from_bytearray(layout_data)
```

### Window Management Integration
Works with the window manager for proper stacking and activation:

```python
# Factory coordinates with window manager
container = factory.create_floating_widget_from_key("MyWidget")
# Window manager handles activation and stacking
manager.window_manager.bring_to_front(container)
```

## Error Handling

### Graceful Failure Modes
The factory handles various error conditions:

- **Unregistered Keys**: Returns None for unknown widget keys
- **Factory Failures**: Handles exceptions in widget factory functions
- **Position Issues**: Adjusts positions that would place windows off-screen
- **Size Problems**: Normalizes invalid or extreme window sizes

### Validation and Defaults
- **Key Validation**: Checks registry before attempting widget creation
- **Position Validation**: Ensures windows appear on visible screens
- **Size Validation**: Enforces minimum and maximum size constraints
- **Title Validation**: Provides default titles for widgets without them

## Performance Considerations

- **Lazy Creation**: Widgets created only when requested
- **Registry Caching**: Factory functions cached for repeated use
- **Position Calculation**: Efficient cascading algorithm
- **Size Optimization**: Quick size validation and normalization

## Best Practices

### Widget Registration
```python
# Register widgets before creating them
@persistable("my_widget", "My Widget")
class MyWidget(QWidget):
    pass

# Or register manually
widget_registry.register_widget_class("my_widget", MyWidget, "My Widget")

# Then create using factory
container = factory.create_floating_widget_from_key("my_widget")
```

### State Management
```python
# Implement state methods for persistent widgets
class PersistentWidget(QWidget):
    def get_dock_state(self):
        return {"data": self.current_data}
    
    def set_dock_state(self, state):
        self.current_data = state.get("data", default_data)
```

### Position Management
```python
# Use cascading for multiple windows
for widget_key in widget_keys:
    factory.create_floating_widget_from_key(widget_key)
    # Automatic cascading prevents overlap

# Use explicit positioning when needed
factory.create_floating_widget_from_key(
    "special_widget",
    position=special_position,
    size=special_size
)
```