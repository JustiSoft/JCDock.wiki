# LayoutModel API

[← Back to Home](Home)

The LayoutModel class (`src/JCDock/model/dock_model.py`) provides the core data structures for representing and persisting dock layouts. It uses a node-based hierarchy for reliable state restoration.

## Core Components

### Node Types

#### WidgetNode
Represents a single dockable widget in the layout.

```python
class WidgetNode:
    def __init__(self, persistent_id: str, title: str = None):
        self.persistent_id = persistent_id  # Unique widget identifier
        self.title = title                 # Widget window title
        self.state = None                  # Custom widget state data
```

#### TabGroupNode
Represents a group of tabbed widgets.

```python
class TabGroupNode:
    def __init__(self):
        self.widgets = []      # List of WidgetNode instances
        self.active_tab = 0    # Index of currently active tab
```

#### SplitterNode
Represents a split container with child nodes.

```python
class SplitterNode:
    def __init__(self, orientation=Qt.Horizontal):
        self.orientation = orientation   # Qt.Horizontal or Qt.Vertical
        self.children = []              # Child nodes (Widget, Tab, or Splitter)
        self.sizes = []                 # Splitter position ratios
```

## Layout Model Methods

### create_widget_node()
```python
def create_widget_node(self, persistent_id: str, title: str = None) -> WidgetNode
```
Creates a new widget node for the layout model.

**Parameters:**
- `persistent_id: str` - Unique identifier for the widget
- `title: str` *(optional)* - Window title for the widget

**Returns:** New WidgetNode instance

### create_tab_group()
```python
def create_tab_group(self) -> TabGroupNode
```
Creates a new tab group node.

**Returns:** New TabGroupNode instance

### create_splitter()
```python
def create_splitter(self, orientation=Qt.Horizontal) -> SplitterNode
```
Creates a new splitter node.

**Parameters:**
- `orientation` *(optional, default=Qt.Horizontal)* - Splitter orientation

**Returns:** New SplitterNode instance

### Layout Persistence Methods

### add_widget_to_root()
```python
def add_widget_to_root(self, widget_node: WidgetNode, root_node: Union[TabGroupNode, SplitterNode])
```
Adds a widget node to a root container node.

**Parameters:**
- `widget_node: WidgetNode` - The widget node to add
- `root_node: Union[TabGroupNode, SplitterNode]` - The root node to add to

**Returns:** None

### remove_widget_from_root()
```python
def remove_widget_from_root(self, widget_node: WidgetNode, root_node: Union[TabGroupNode, SplitterNode])
```
Removes a widget node from its root container.

**Parameters:**
- `widget_node: WidgetNode` - The widget node to remove
- `root_node: Union[TabGroupNode, SplitterNode]` - The root node to remove from

**Returns:** None

## Example Usage

### Creating Layout Structure
```python
model = LayoutModel()

# Create widget nodes
editor = model.create_widget_node("editor", "Code Editor")
explorer = model.create_widget_node("explorer", "Project Explorer")
output = model.create_widget_node("output", "Output")

# Create tab group for output panels
output_tabs = model.create_tab_group()
model.add_widget_to_root(output, output_tabs)

# Create horizontal splitter for main layout
main_split = model.create_splitter(Qt.Horizontal)
model.add_widget_to_root(explorer, main_split)
model.add_widget_to_root(editor, main_split)

# Add output tabs to vertical splitter
vsplit = model.create_splitter(Qt.Vertical)
model.add_widget_to_root(editor, vsplit)
model.add_widget_to_root(output_tabs, vsplit)
```

### Layout Traversal
```python
def visit_layout(node, depth=0):
    indent = "  " * depth
    
    if isinstance(node, WidgetNode):
        print(f"{indent}Widget: {node.title} ({node.persistent_id})")
    elif isinstance(node, TabGroupNode):
        print(f"{indent}Tab Group:")
        for widget in node.widgets:
            visit_layout(widget, depth + 1)
    elif isinstance(node, SplitterNode):
        print(f"{indent}Splitter ({node.orientation}):")
        for child in node.children:
            visit_layout(child, depth + 1)

# Traverse layout structure
visit_layout(main_split)
```

### Widget State Management
```python
# Save custom widget state
editor_node = model.create_widget_node("editor")
editor_node.state = {
    "cursor_position": 150,
    "scroll_position": 500,
    "selected_line": 25
}

# Restore state during layout loading
def restore_editor(node):
    if isinstance(node, WidgetNode) and node.persistent_id == "editor":
        editor = create_editor()
        if node.state:
            editor.setCursorPosition(node.state["cursor_position"])
            editor.setScrollPosition(node.state["scroll_position"])
            editor.setSelectedLine(node.state["selected_line"])
        return editor
```

### Layout Validation
```python
def validate_layout(node):
    if isinstance(node, WidgetNode):
        return bool(node.persistent_id)
    elif isinstance(node, TabGroupNode):
        return len(node.widgets) > 0 and all(validate_layout(w) for w in node.widgets)
    elif isinstance(node, SplitterNode):
        return (len(node.children) > 1 and 
                all(validate_layout(c) for c in node.children) and
                len(node.sizes) == len(node.children))
    return False

# Validate layout structure
is_valid = validate_layout(main_split)
```