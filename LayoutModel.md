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
- `id: uuid.UUID` - **UUID-based unique identifier** for node tracking and serialization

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
- `id: uuid.UUID` - **UUID-based unique identifier** for node tracking and serialization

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
- `id: uuid.UUID` - **UUID-based unique identifier** for node tracking and serialization

## UUID-Based Node Identification

### Unique Node Tracking
Every node in the layout model has a UUID-based identifier system:

**Benefits:**
- **Persistent Identity**: Nodes maintain identity across serialization/deserialization
- **Collision-Free**: UUIDs eliminate identifier conflicts
- **Tree Navigation**: Enables efficient node lookup and relationship tracking
- **Debug Support**: Simplifies debugging with unique node identifiers

**Usage:**
```python
# Nodes automatically generate UUIDs
widget_node = WidgetNode(widget=my_widget, id=uuid.uuid4())
tab_group_node = TabGroupNode(children=[widget_node], id=uuid.uuid4())

# UUID enables node tracking
print(f"Node ID: {widget_node.id}")
print(f"Tab Group ID: {tab_group_node.id}")
```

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

## Layered Data Format

### Storage Architecture
The layout model uses a sophisticated layered storage format for persistence:

**Format Structure:**
```ini
[layout]
data = gASV1AEAAAAAAABdlCh9lCiMBWNsYXN...  # Base64-encoded binary data

[metadata]
version = 1.0
application = JCDock Test Application
timestamp = 2025-07-31 21:14:14
```

**Layer Components:**
- **Binary Data Layer**: Pickled Python objects for efficient serialization of layout structure
- **Metadata Layer**: Human-readable INI format with version, application, and timestamp information
- **State Isolation**: Widget internal state separated from layout structure for modularity

**Benefits:**
- **Efficiency**: Binary serialization significantly faster than text formats
- **Reliability**: Native Python object serialization reduces format errors
- **Debuggability**: Human-readable metadata aids in troubleshooting
- **Versioning**: Version tracking enables migration between format versions

### Data Format Evolution
```python
# Legacy JSON format (deprecated)
{
    "windows": [...],
    "widgets": [...],
    "layout_tree": {...}
}

# Current layered format
# - Binary data: Pickle-serialized layout nodes
# - Metadata: Human-readable session information
# - State data: Widget-specific state dictionaries
```

## Serialization and Deserialization

### Enhanced Error Handling
The layout serialization system now includes robust error handling for widget recreation failures:

- **Graceful Degradation**: Failed widget deserialization returns `None` instead of corrupt nodes
- **Tree Integrity**: None values are filtered out during node tree construction
- **Defensive Traversal**: All search and traversal methods handle incomplete node structures
- **Recovery Mode**: Layout loading continues even when individual widgets fail to recreate

### Deserialization Process
1. **Format Detection**: Automatically detects binary vs. legacy JSON formats
2. **Widget Factory Lookup**: Attempts to recreate widgets using registered factory functions
3. **Fallback Handling**: Returns `None` for widgets that cannot be recreated
4. **Node Filtering**: Removes `None` values from children lists during node construction
5. **Tree Validation**: Ensures only valid nodes are added to the layout hierarchy
6. **UUID Restoration**: Restores node UUIDs for persistent identity tracking

**Enhanced Features:**
- **Partial Restoration**: Layout loading continues despite individual widget failures
- **State Recovery**: Widget-specific state restored via `set_dock_state()` methods
- **Window Geometry**: Window positions, sizes, and maximized state preserved
- **Splitter Sizes**: Proportional splitter sizing maintained across sessions

This ensures that corrupt or incomplete layout data doesn't crash the application and allows partial layout restoration.

## Usage Notes

- The model uses a tree structure to represent nested layouts
- Each node has a unique UUID for identification
- SplitterNodes can contain other SplitterNodes or TabGroupNodes
- TabGroupNodes can only contain WidgetNodes
- The model supports arbitrary nesting of splitters and tab groups
- All search operations are recursive and handle incomplete structures gracefully
- **New**: Deserialization failures are isolated and don't corrupt the entire layout