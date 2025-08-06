# WidgetRegistry API

[← Back to Home](Home)

The WidgetRegistry class (`src/JCDock/core/widget_registry.py`) provides centralized widget registration and lifecycle management using the `@persistable` decorator. It handles automatic widget type registration, instance tracking, and state persistence for layout restoration.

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

## Primary Usage: @persistable Decorator

### Basic Widget Registration
```python
from JCDock import persistable, get_registry

# Register widget type with decorator
@persistable("text_editor", "Text Editor")
class TextEditorWidget(QTextEdit):
    def __init__(self):
        super().__init__()
        self.setPlainText("# New document")
        
    def get_dock_state(self):
        return {"content": self.toPlainText()}
        
    def set_dock_state(self, state):
        self.setPlainText(state.get("content", ""))

# Widget is automatically registered and can be created during layout restoration
registry = get_registry()
widget = registry.create_widget("text_editor")  # Creates new TextEditorWidget
```

### Complex Widget with State Management
```python
@persistable("project_explorer", "Project Explorer")
class ProjectExplorer(QTreeView):
    def __init__(self):
        super().__init__()
        self.setWindowTitle("Project")
        # Setup model, etc.
        
    def get_dock_state(self):
        """Called during layout save"""
        return {
            "expanded_paths": self.get_expanded_paths(),
            "current_path": self.currentIndex().data()
        }
        
    def set_dock_state(self, state):
        """Called during layout restore"""
        self.expand_paths(state.get("expanded_paths", []))
        self.set_current_path(state.get("current_path", ""))

# Widget automatically registered by decorator
# Available for layout restoration and manager.create_window() usage
```

### Alternative: Factory Function Registration
```python
# For widgets that don't use @persistable decorator
def create_configured_editor():
    editor = QTextEdit()
    editor.setPlainText("# Welcome to the editor")
    editor.setStyleSheet("background-color: #2b2b2b; color: #ffffff;")
    return editor

# Register with DockingManager instead
manager = DockingManager()
manager.register_widget_factory(
    "configured_editor",
    create_configured_editor,
    "Configured Editor"
)

# Widget available for layout restoration
```

### Integration with DockingManager
```python
from JCDock import DockingManager, persistable

@persistable("my_widget", "My Widget")
class MyWidget(QWidget):
    def __init__(self):
        super().__init__()
        # Widget setup
        
    def get_dock_state(self):
        return {"value": self.current_value}
        
    def set_dock_state(self, state):
        self.current_value = state.get("value", 0)

# Use with DockingManager
manager = DockingManager()

# Create window - widget type registered automatically
window = manager.create_window(
    content=MyWidget(),
    key="my_widget",  # Must match @persistable key
    title="My Widget",
    persist=True  # Enables layout persistence
)
```

### Multiple Widget Types
```python
# Register different widget types
@persistable("code_editor", "Code Editor")
class CodeEditor(QTextEdit):
    def __init__(self):
        super().__init__()
        self.setPlainText("# Python code")
        
@persistable("markdown_editor", "Markdown Editor")
class MarkdownEditor(QTextEdit):
    def __init__(self):
        super().__init__()
        self.setPlainText("# Markdown document")
        
@persistable("file_browser", "File Browser")
class FileBrowser(QTreeView):
    def __init__(self):
        super().__init__()
        # Setup file system model
        
# All widgets automatically available for layout restoration
```

### Registry Access
```python
from JCDock import get_registry

# Access the global registry
registry = get_registry()

# Check registered types
registered_types = registry.get_registered_types()
print(f"Available widget types: {registered_types}")

# Create widget from registry (used internally during layout restore)
if "text_editor" in registered_types:
    widget = registry.create_widget("text_editor")
    print(f"Created widget: {widget.__class__.__name__}")
```

## Important Notes

### State Management Methods
For widgets to participate in layout persistence, implement these methods:

```python
@persistable("my_widget", "My Widget")
class MyWidget(QWidget):
    def get_dock_state(self):
        """Return widget state for persistence (optional)"""
        return {"data": self.get_widget_data()}
        
    def set_dock_state(self, state):
        """Restore widget state from persistence (optional)"""
        if "data" in state:
            self.set_widget_data(state["data"])
```

### Registry vs DockingManager
- **WidgetRegistry**: Handles widget type registration and creation
- **DockingManager**: Public API for window creation and management
- **Users should primarily use DockingManager.create_window()** 
- Registry is accessed internally for layout restoration

### Best Practices
```python
# DO: Use @persistable decorator for automatic registration
@persistable("my_widget", "My Widget")
class MyWidget(QWidget):
    pass

# DO: Use DockingManager for window creation
window = manager.create_window(content=MyWidget(), key="my_widget", persist=True)

# DON'T: Access registry directly unless needed
# registry = get_registry()
# widget = registry.create_widget("my_widget")  # Usually not needed
```