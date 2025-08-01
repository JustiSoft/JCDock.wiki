# LayoutModel API

[← Back to Home](Home)

Handles layout persistence and serialization using node-based hierarchies for reliable state restoration. **Enhanced with robust deserialization error handling.**

## Overview

LayoutModel manages the hierarchical representation of the docking layout using a node-based structure. It provides methods for traversing, searching, and manipulating the layout tree, enabling reliable state restoration and layout operations.

**Recent Improvements:**
- **Robust Deserialization**: Gracefully handles failed widget recreation without corrupting the layout tree
- **Enhanced Error Recovery**: None filtering prevents corrupted nodes from being added to the layout
- **Defensive Programming**: All traversal methods handle None nodes and incomplete structures

## Node Types

### WidgetNode
```python
@dataclass
class WidgetNode:
    widget: DockPanel
    id: uuid.UUID
```
Represents a single, concrete DockPanel in the layout.

**Properties:**
- `widget: DockPanel` - The DockPanel instance
- `id: uuid.UUID` - Unique identifier for the node

### TabGroupNode
```python
@dataclass
class TabGroupNode:
    children: list[WidgetNode]
    id: uuid.UUID
```
Represents a QTabWidget that can only contain WidgetNodes.

**Properties:**
- `children: list[WidgetNode]` - List of widget nodes in the tab group
- `id: uuid.UUID` - Unique identifier for the node

### SplitterNode
```python
@dataclass
class SplitterNode:
    orientation: Qt.Orientation
    children: list[Union[TabGroupNode, SplitterNode]]
    sizes: list[int]
    id: uuid.UUID
```
Represents a QSplitter that can contain TabGroupNodes or other SplitterNodes.

**Properties:**
- `orientation: Qt.Orientation` - Horizontal or Vertical orientation
- `children: list[Union[TabGroupNode, SplitterNode]]` - Child nodes
- `sizes: list[int]` - Splitter sizes for each child
- `id: uuid.UUID` - Unique identifier for the node

## Constructor

```python
def __init__(self)
```
Initializes a new LayoutModel with an empty roots dictionary.

**Parameters:** None

## Root Management

### register_widget()
```python
def register_widget(self, widget: DockPanel)
```
Legacy method - DockPanel instances should NOT be registered as floating windows. Use create_floating_window() in DockingManager instead.

**Parameters:**
- `widget: DockPanel` - The widget to register (deprecated usage)

**Returns:** None

### unregister_widget()
```python
def unregister_widget(self, widget: QWidget)
```
Removes a top-level widget (and its entire layout) from the model.

**Parameters:**
- `widget: QWidget` - The top-level widget to remove

**Returns:** None

## Layout Information and Debugging

### pretty_print()
```python
def pretty_print(self, manager=None)
```
Outputs the current state of the entire layout model to the console for debugging.

**Parameters:**
- `manager` *(optional, default=None)* - DockingManager instance for active widget detection

**Returns:** None

## Widget Search and Traversal

### find_host_info()
```python
def find_host_info(self, widget: DockPanel) -> tuple[TabGroupNode, AnyNode, QWidget] | tuple[None, None, None]
```
Finds all context for a given widget.

**Parameters:**
- `widget: DockPanel` - The widget to find

**Returns:** `tuple` - (TabGroupNode hosting the widget, its parent node, top-level QWidget window) or (None, None, None) if not found

### find_widget_node()
```python
def find_widget_node(self, root_node: AnyNode, target_widget) -> WidgetNode
```
Recursively searches through the node tree to find the WidgetNode that contains the specified target widget.

**Parameters:**
- `root_node: AnyNode` - The root node to start searching from
- `target_widget` - The widget to find

**Returns:** `WidgetNode` - The node containing the widget, or None if not found

### find_widget_node_with_parent()
```python
def find_widget_node_with_parent(self, root_node: AnyNode, target_widget) -> tuple[WidgetNode, AnyNode]
```
Recursively searches through the node tree to find the WidgetNode and its parent node.

**Parameters:**
- `root_node: AnyNode` - The root node to start searching from
- `target_widget` - The widget to find

**Returns:** `tuple[WidgetNode, AnyNode]` - (widget_node, parent_node) or (None, None) if not found

### get_all_widgets_from_node()
```python
def get_all_widgets_from_node(self, node: AnyNode) -> list[WidgetNode]
```
Recursively traverses a node and returns a flat list of all WidgetNodes within it.

**Parameters:**
- `node: AnyNode` - The node to traverse

**Returns:** `list[WidgetNode]` - Flat list of all widget nodes in the subtree

## Tree Manipulation

### replace_node_in_tree()
```python
def replace_node_in_tree(self, root_node: AnyNode, old_node: AnyNode, new_node: AnyNode) -> bool
```
Recursively searches through the node tree and replaces old_node with new_node.

**Parameters:**
- `root_node: AnyNode` - The root node to start searching from
- `old_node: AnyNode` - The node to replace
- `new_node: AnyNode` - The replacement node

**Returns:** `bool` - True if replacement was successful, False otherwise

## Properties

- `roots: dict[QWidget, AnyNode]` - Dictionary mapping top-level widgets to their root nodes

## Type Definitions

```python
AnyNode = Union[SplitterNode, TabGroupNode, WidgetNode]
```

## Usage Example

```python
# Create layout model
model = LayoutModel()

# Find widget information
tab_group, parent, window = model.find_host_info(my_widget)
if tab_group:
    print(f"Widget found in tab group with {len(tab_group.children)} tabs")

# Get all widgets in a subtree
all_widgets = model.get_all_widgets_from_node(root_node)
print(f"Found {len(all_widgets)} widgets in layout")

# Debug layout state
model.pretty_print(manager)
```

## Serialization and Deserialization

### Enhanced Error Handling
The layout serialization system now includes robust error handling for widget recreation failures:

- **Graceful Degradation**: Failed widget deserialization returns `None` instead of corrupt nodes
- **Tree Integrity**: None values are filtered out during node tree construction
- **Defensive Traversal**: All search and traversal methods handle incomplete node structures
- **Recovery Mode**: Layout loading continues even when individual widgets fail to recreate

### Deserialization Process
1. **Widget Factory Lookup**: Attempts to recreate widgets using registered factory functions
2. **Fallback Handling**: Returns `None` for widgets that cannot be recreated
3. **Node Filtering**: Removes `None` values from children lists during node construction
4. **Tree Validation**: Ensures only valid nodes are added to the layout hierarchy

This ensures that corrupt or incomplete layout data doesn't crash the application and allows partial layout restoration.

## Usage Notes

- The model uses a tree structure to represent nested layouts
- Each node has a unique UUID for identification
- SplitterNodes can contain other SplitterNodes or TabGroupNodes
- TabGroupNodes can only contain WidgetNodes
- The model supports arbitrary nesting of splitters and tab groups
- All search operations are recursive and handle incomplete structures gracefully
- **New**: Deserialization failures are isolated and don't corrupt the entire layout