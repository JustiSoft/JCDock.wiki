# WidgetFactory - Internal Implementation

[← Back to Home](Home)

**⚠️ INTERNAL COMPONENT - NOT PART OF PUBLIC API**

WidgetFactory is an internal implementation detail used by DockingManager. **Users should not access WidgetFactory methods directly.** Instead, use the unified `DockingManager.create_window()` API.

## Public API Alternative

**Instead of accessing WidgetFactory directly, use:**

```python
from JCDock import DockingManager

manager = DockingManager()

# Universal window creation (replaces all factory methods)
window = manager.create_window(
    content=my_widget,
    title="My Widget",
    key="my_widget",
    persist=True,
    x=300, y=300, width=400, height=300
)
```

## Internal Architecture (For Reference Only)

WidgetFactory handles internal widget creation operations for DockingManager:

**Internal Features:**
- **Position Cascading**: Automatically offsets new windows to prevent overlap
- **Size Normalization**: Validates and adjusts window sizes to reasonable bounds
- **Widget Registry Integration**: Creates widgets from registered keys and factory functions
- **Layout Persistence**: Coordinates with serialization system

## Important Notice

**Do not instantiate WidgetFactory directly.** It is created and managed internally by DockingManager.

**Accessing internal methods may break in future versions.** Use the public `create_window()` API instead.

## Migration Guide

**These internal methods are accessed via DockingManager.create_window():**

### create_floating_widget_from_key() → create_window()
```python
# OLD (internal method - do not use)
container = manager.widget_factory.create_floating_widget_from_key("my_widget")

# NEW (public API)
window = manager.create_window(
    content=MyWidget(),  # Create widget first
    key="my_widget",
    title="My Widget", 
    persist=True
)
```

### add_as_floating_widget() → create_window()
```python
# OLD (internal method - do not use)
container = manager.widget_factory.add_as_floating_widget(
    widget, "my_key", "My Widget"
)

# NEW (public API)
window = manager.create_window(
    content=widget,
    key="my_key",
    title="My Widget",
    persist=True
)
```

### create_simple_floating_widget() → create_window()
```python
# OLD (internal method - do not use)
container, panel = manager.widget_factory.create_simple_floating_widget(
    widget, "My Widget", x=300, y=300, width=400, height=300
)

# NEW (public API)
window = manager.create_window(
    content=widget,
    title="My Widget",
    x=300, y=300, width=400, height=300
)
```

## Correct Usage Examples

### Creating Persistent Widgets
```python
from JCDock import DockingManager, persistable

# Register widget type
@persistable("my_widget", "My Widget")
class MyWidget(QWidget):
    def __init__(self):
        super().__init__()
        # Widget setup

manager = DockingManager()

# Create window using public API
window = manager.create_window(
    content=MyWidget(),
    key="my_widget",
    title="My Widget",
    persist=True,
    x=200, y=200, width=600, height=400
)
```

### Making Existing Widgets Dockable
```python
# Create existing widget
my_widget = MyComplexWidget()

# Make it dockable using public API
window = manager.create_window(
    content=my_widget,
    key="my_complex_widget",
    title="My Complex Widget",
    persist=True
)
```

### Simple Widget Creation
```python
# Create floating widget
text_edit = QTextEdit()
window = manager.create_window(
    content=text_edit,
    title="Text Editor",
    x=150, y=150,
    width=500, height=300
)
```

## Best Practices (Using Public API)

### Widget Registration and Creation
```python
# Use @persistable decorator for widget types
@persistable("my_widget", "My Widget")
class MyWidget(QWidget):
    def get_dock_state(self):
        return {"data": self.current_data}
    
    def set_dock_state(self, state):
        self.current_data = state.get("data", default_data)

# Create using DockingManager public API
manager = DockingManager()
window = manager.create_window(
    content=MyWidget(),
    key="my_widget",
    title="My Widget",
    persist=True
)
```

### Multiple Window Creation
```python
# Create multiple windows with positioning
widgets = ["editor", "project", "console"]
for i, widget_key in enumerate(widgets):
    window = manager.create_window(
        content=create_widget_by_key(widget_key),
        key=widget_key,
        persist=True,
        x=100 + i * 30,  # Manual cascading
        y=100 + i * 30
    )
```

### Factory Function Registration
```python
# Register factory functions for complex widgets
def create_configured_editor():
    editor = QTextEdit()
    editor.setPlainText("# Welcome")
    return editor

manager.register_widget_factory(
    "configured_editor",
    create_configured_editor,
    "Configured Editor"
)

# Widget will be created automatically during layout restoration
```

## Summary

WidgetFactory is an internal component that should not be accessed directly. All widget creation should use the public `DockingManager.create_window()` API, which provides a clean, unified interface for all widget creation scenarios.

**Key Takeaway:** Replace any direct WidgetFactory usage with `manager.create_window()` calls for a stable, future-proof API.