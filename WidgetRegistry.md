# WidgetRegistry API

[← Back to Home](Home)

The WidgetRegistry class (`src/JCDock/core/widget_registry.py`) provides centralized widget registration and lifecycle management. It handles widget type registration, instance tracking, and state persistence.

## Core Components

### WidgetRegistration
Class that maintains registration information for a single widget.

```python
class WidgetRegistration:
    def __init__(self, widget_type: str, factory_func: Callable, title: str):
        self.widget_type = widget_type      # Unique type identifier
        self.factory_func = factory_func    # Function to create widget instances
        self.title = title                  # Default window title
```

## Registration Methods

### register_widget_type()
```python
def register_widget_type(self, widget_type: str, factory_func: Callable, title: str = None)
```
Registers a widget type with the registry.

**Parameters:**
- `widget_type: str` - Unique identifier for the widget type
- `factory_func: Callable` - Function that creates widget instances
- `title: str` *(optional)* - Default window title for instances

**Returns:** None

### register_instance()
```python
def register_instance(self, widget: QWidget, persistent_id: str = None)
```
Registers an existing widget instance.

**Parameters:**
- `widget: QWidget` - The widget instance to register
- `persistent_id: str` *(optional)* - Unique identifier for persistence

**Returns:** None

## Widget Management

### create_widget()
```python
def create_widget(self, widget_type: str) -> QWidget
```
Creates a new widget instance from a registered type.

**Parameters:**
- `widget_type: str` - The type identifier to create

**Returns:** New widget instance

### unregister_widget()
```python
def unregister_widget(self, widget: QWidget)
```
Removes a widget instance from the registry.

**Parameters:**
- `widget: QWidget` - The widget to unregister

**Returns:** None

### get_registered_types()
```python
def get_registered_types(self) -> List[str]
```
Gets a list of all registered widget types.

**Returns:** List of type identifiers

### find_widget_by_id()
```python
def find_widget_by_id(self, persistent_id: str) -> QWidget
```
Finds a widget instance by its persistent ID.

**Parameters:**
- `persistent_id: str` - The ID to search for

**Returns:** Widget instance or None if not found

## Example Usage

### Basic Registration
```python
registry = WidgetRegistry()

# Register widget type
def create_editor():
    editor = QTextEdit()
    editor.setPlainText("New Editor")
    return editor

registry.register_widget_type(
    widget_type="editor",
    factory_func=create_editor,
    title="Code Editor"
)

# Create instances
editor1 = registry.create_widget("editor")
editor2 = registry.create_widget("editor")
```

### Custom Widget Types
```python
class ProjectExplorer(QTreeView):
    def __init__(self):
        super().__init__()
        self.setWindowTitle("Project")
        
    def get_state(self):
        return {
            "expanded_paths": self.get_expanded_paths(),
            "current_path": self.currentIndex().data()
        }
        
    def restore_state(self, state):
        self.expand_paths(state["expanded_paths"])
        self.set_current_path(state["current_path"])

# Register with factory
def create_explorer():
    return ProjectExplorer()

registry.register_widget_type(
    "project_explorer",
    create_explorer,
    "Project Explorer"
)
```

### State Management
```python
# Register state handlers
def get_editor_state(editor):
    return {
        "text": editor.toPlainText(),
        "cursor": editor.textCursor().position()
    }

def restore_editor_state(editor, state):
    editor.setPlainText(state["text"])
    cursor = editor.textCursor()
    cursor.setPosition(state["cursor"])
    editor.setTextCursor(cursor)

registry.register_state_handlers(
    "editor",
    get_editor_state,
    restore_editor_state
)

# State is automatically handled during layout save/restore
```

### Widget Lifecycle
```python
# Track widget lifecycle
def handle_widget_created(widget):
    print(f"Widget created: {widget.windowTitle()}")
    
def handle_widget_destroyed(widget):
    print(f"Widget destroyed: {widget.windowTitle()}")
    
registry.widget_created.connect(handle_widget_created)
registry.widget_destroyed.connect(handle_widget_destroyed)
```

### Type Inheritance
```python
# Base editor type
registry.register_widget_type(
    "text_editor",
    lambda: QTextEdit(),
    "Text Editor"
)

# Specialized editors
def create_python_editor():
    editor = registry.create_widget("text_editor")
    editor.set_syntax("python")
    return editor
    
def create_markdown_editor():
    editor = registry.create_widget("text_editor")
    editor.set_syntax("markdown")
    return editor
    
registry.register_widget_type("python_editor", create_python_editor)
registry.register_widget_type("markdown_editor", create_markdown_editor)
```

### Instance Management
```python
# Register existing widget
custom_widget = QWidget()
registry.register_instance(custom_widget, "custom_widget_1")

# Find registered widget
widget = registry.find_widget_by_id("custom_widget_1")

# Cleanup on close
def handle_widget_closed():
    registry.unregister_widget(custom_widget)
    
custom_widget.closed.connect(handle_widget_closed)
```

### Registration Validation
```python
def validate_registration(widget_type, factory_func):
    # Verify unique type
    if widget_type in registry.get_registered_types():
        raise ValueError(f"Type {widget_type} already registered")
        
    # Test factory function
    try:
        widget = factory_func()
    except Exception as e:
        raise ValueError(f"Factory function failed: {e}")
        
    # Verify widget type
    if not isinstance(widget, QWidget):
        raise TypeError("Factory must return QWidget")
        
    return True

# Register with validation    
if validate_registration("my_widget", create_widget):
    registry.register_widget_type("my_widget", create_widget)
```