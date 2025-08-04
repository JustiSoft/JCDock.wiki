# WidgetRegistry API

[← Back to Home](Home)

Central registry for dockable widget types with class-based and factory-based widget registration. **Features @persistable decorator for automatic registration and default title management.**

## Overview

WidgetRegistry is a centralized system for managing dockable widget types in JCDock. It supports multiple registration methods including class-based registration, factory function registration, and the convenient @persistable decorator for automatic registration.

**Key Features:**
- **Multiple Registration Methods**: Class-based, factory-based, and decorator-based registration
- **@persistable Decorator**: Automatic registration with simple decoration
- **Default Title Management**: Automatic title generation from class names
- **Factory Function Support**: Custom widget creation logic
- **Persistence Integration**: Seamless integration with layout serialization system

## Registration Methods

### @persistable Decorator
```python
@persistable("my_widget", "My Custom Widget")
class MyWidget(QWidget):
    def __init__(self):
        super().__init__()
        # Widget implementation
```
Automatic registration decorator for widget classes.

**Parameters:**
- `key: str` - Unique identifier for the widget type
- `title: str` *(optional)* - Display title (defaults to generated title from class name)

**Benefits:**
- **Automatic Registration**: Widget registered immediately upon class definition
- **Declarative Style**: Clear indication that class is dockable
- **Title Generation**: Automatic title creation if not provided
- **Zero Boilerplate**: No separate registration calls needed

### register_widget_class()
```python
def register_widget_class(self, key: str, widget_class: type, title: str = None)
```
Registers a widget class for creation by the factory system.

**Parameters:**
- `key: str` - Unique identifier for the widget type
- `widget_class: type` - The widget class to register
- `title: str` *(optional, default=None)* - Display title for the widget

**Returns:** None

**Usage:**
```python
# Register widget class
registry.register_widget_class("text_editor", QTextEdit, "Text Editor")

# Create widget using factory
container = manager.widget_factory.create_floating_widget_from_key("text_editor")
```

### register_widget_factory()
```python
def register_widget_factory(self, key: str, factory_func: Callable, title: str = None)
```
Registers a factory function for creating custom widgets.

**Parameters:**
- `key: str` - Unique identifier for the widget type
- `factory_func: Callable` - Function that creates and returns widget instance
- `title: str` *(optional, default=None)* - Display title for the widget

**Returns:** None

**Usage:**
```python
# Register factory function
def create_custom_widget():
    widget = MyComplexWidget()
    widget.setup_complex_configuration()
    return widget

registry.register_widget_factory("custom_widget", create_custom_widget, "Custom Widget")

# Create widget using factory
container = manager.widget_factory.create_floating_widget_from_key("custom_widget")
```

## Query Methods

### get_factory_function()
```python
def get_factory_function(self, key: str) -> Callable | None
```
Returns the factory function for a registered widget key.

**Parameters:**
- `key: str` - The widget key to look up

**Returns:** `Callable | None` - Factory function if found, None otherwise

### get_widget_title()
```python
def get_widget_title(self, key: str) -> str | None
```
Returns the display title for a registered widget key.

**Parameters:**
- `key: str` - The widget key to look up

**Returns:** `str | None` - Widget title if found, None otherwise

### is_registered()
```python
def is_registered(self, key: str) -> bool
```
Checks if a widget key is registered in the system.

**Parameters:**
- `key: str` - The widget key to check

**Returns:** `bool` - True if registered, False otherwise

### get_all_registered_keys()
```python
def get_all_registered_keys(self) -> list[str]
```
Returns a list of all registered widget keys.

**Parameters:** None
**Returns:** `list[str]` - List of all registered widget keys

## Title Generation

### Automatic Title Creation
The registry automatically generates titles from class names when not provided:

```python
# Class name: MyComplexWidget
# Generated title: "My Complex Widget"

# Class name: XMLParser  
# Generated title: "XML Parser"

# Class name: HTMLEditor
# Generated title: "HTML Editor"
```

**Algorithm:**
1. Split camelCase/PascalCase into words
2. Handle acronyms (XML, HTML, etc.) appropriately
3. Capitalize each word
4. Join with spaces

## Integration with Factory System

### Seamless Widget Creation
The registry integrates seamlessly with the WidgetFactory:

```python
# Register widget
@persistable("data_viewer", "Data Viewer")
class DataViewer(QWidget):
    pass

# Create using factory (registry lookup happens automatically)
container = manager.widget_factory.create_floating_widget_from_key("data_viewer")
```

### Persistence Support
Registered widgets participate in layout serialization:

```python
# Widget created from registry
container = manager.widget_factory.create_floating_widget_from_key("data_viewer")

# Layout serialization includes registered widgets
layout_data = manager.layout_serializer.save_layout_to_bytearray()

# Restoration recreates widgets using registry
manager.layout_serializer.load_layout_from_bytearray(layout_data)
```

## Usage Examples

### Basic Registration with Decorator
```python
@persistable("log_viewer")  # Title auto-generated as "Log Viewer"
class LogViewer(QWidget):
    def __init__(self):
        super().__init__()
        self.setup_ui()

# Widget is automatically registered and can be created
container = manager.widget_factory.create_floating_widget_from_key("log_viewer")
```

### Custom Factory Function
```python
def create_configured_editor():
    editor = QTextEdit()
    editor.setFont(QFont("Consolas", 12))
    editor.setPlainText("// Welcome to the editor")
    return editor

# Register factory function
registry.register_widget_factory(
    "code_editor", 
    create_configured_editor, 
    "Code Editor"
)

# Create pre-configured widget
container = manager.widget_factory.create_floating_widget_from_key("code_editor")
```

### Multiple Registration Methods
```python
# Method 1: Decorator
@persistable("simple_widget")
class SimpleWidget(QLabel):
    pass

# Method 2: Class registration
registry.register_widget_class("button_widget", QPushButton, "Button")

# Method 3: Factory function
registry.register_widget_factory(
    "complex_widget",
    lambda: ComplexWidget(config=default_config),
    "Complex Widget"
)

# All can be created the same way
for key in ["simple_widget", "button_widget", "complex_widget"]:
    container = manager.widget_factory.create_floating_widget_from_key(key)
```

### Registry Inspection
```python
# Check what widgets are registered
all_keys = registry.get_all_registered_keys()
print(f"Registered widgets: {all_keys}")

# Get widget information
for key in all_keys:
    title = registry.get_widget_title(key)
    print(f"{key}: {title}")

# Check if specific widget is registered
if registry.is_registered("data_viewer"):
    container = manager.widget_factory.create_floating_widget_from_key("data_viewer")
```

## Best Practices

### Widget Registration
```python
# Use descriptive keys
@persistable("sql_query_editor", "SQL Query Editor")
class SQLQueryEditor(QWidget):
    pass

# Provide meaningful titles
registry.register_widget_class("file_browser", FileBrowser, "File Browser")

# Use factory functions for complex setup
def create_chart_widget():
    widget = ChartWidget()
    widget.load_default_settings()
    widget.connect_to_data_source()
    return widget

registry.register_widget_factory("chart_widget", create_chart_widget, "Chart Widget")
```

### State Management Integration
```python
@persistable("stateful_widget", "Stateful Widget")
class StatefulWidget(QWidget):
    def get_dock_state(self):
        """Widget state automatically saved during serialization"""
        return {"current_data": self.current_data}
    
    def set_dock_state(self, state):
        """Widget state automatically restored during deserialization"""
        self.current_data = state.get("current_data", default_data)
```

### Error Handling
```python
# Check registration before creating widgets
def create_widget_safely(key):
    if not registry.is_registered(key):
        print(f"Widget '{key}' is not registered")
        return None
    
    try:
        return manager.widget_factory.create_floating_widget_from_key(key)
    except Exception as e:
        print(f"Failed to create widget '{key}': {e}")
        return None
```