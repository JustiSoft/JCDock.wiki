# LayoutRenderer API

[← Back to Home](Home)

Specialized controller for rendering layout models into Qt widgets with dynamic border removal and optimized tab management. **Extracted from DockingManager for improved separation of concerns.**

## Overview

LayoutRenderer is responsible for converting abstract layout models (node trees) into concrete Qt widget hierarchies. It handles the complex process of creating splitters, tab widgets, and widget containers while optimizing visual appearance and performance.

**Key Features:**
- **Dynamic Border Removal**: Automatically removes splitter borders when only one child exists
- **Tab Bar Management**: Shows/hides tab bars based on content (single tab vs. multiple tabs)
- **State Machine Integration**: Coordinates with DockingManager state during rendering operations
- **Layout Optimization**: Simplifies model structure and removes empty nodes
- **Size Preservation**: Maintains splitter proportions during layout changes

## Constructor

```python
def __init__(self, manager)
```
Initializes the renderer with a reference to the DockingManager.

**Parameters:**
- `manager` - Reference to the DockingManager instance for accessing widgets and containers

**Returns:** None

## Core Rendering Methods

### render_layout()
```python
def render_layout(self, root_node, container: DockContainer) -> bool
```
Main rendering method that creates Qt widget hierarchy from layout model.

**Parameters:**
- `root_node` - The root node of the layout tree to render
- `container: DockContainer` - The container that will host the rendered layout

**Returns:** `bool` - True if rendering was successful, False otherwise

**Process:**
1. Sets DockingManager state to RENDERING
2. Clears existing container content
3. Recursively renders node tree into Qt widgets
4. Applies layout optimizations
5. Returns state to IDLE

### _render_node()
```python
def _render_node(self, node, parent_widget=None) -> QWidget
```
Recursively renders individual nodes into Qt widgets.

**Parameters:**
- `node` - The node to render (SplitterNode, TabGroupNode, or WidgetNode)
- `parent_widget` *(optional, default=None)* - Parent widget for the rendered node

**Returns:** `QWidget` - The Qt widget representing the rendered node

**Node Type Handling:**
- **SplitterNode**: Creates QSplitter with specified orientation and sizes
- **TabGroupNode**: Creates QTabWidget with appropriate tab bar visibility
- **WidgetNode**: Returns the DockPanel widget directly

## Layout Optimization Methods

### simplify_model()
```python
def simplify_model(self, root_node)
```
Removes empty nodes and optimizes the layout structure.

**Parameters:**
- `root_node` - The root node to simplify

**Returns:** Simplified node structure

**Optimizations:**
- Removes TabGroupNodes with no children
- Removes SplitterNodes with only one child
- Collapses unnecessary nesting levels
- Preserves widget relationships and sizes

## Dynamic Border Management

### Border Removal Logic
The renderer automatically manages splitter borders for optimal visual appearance:

```python
# Single child splitters get borderless appearance
if len(splitter_children) == 1:
    splitter.setStyleSheet("QSplitter::handle { background: transparent; }")
    splitter.setHandleWidth(0)
else:
    # Multiple children get normal splitter appearance
    splitter.setStyleSheet("")
    splitter.setHandleWidth(default_width)
```

**Benefits:**
- **Clean Appearance**: Single-child splitters look like regular containers
- **User Experience**: No confusing resize handles when not needed
- **Dynamic Updates**: Borders automatically appear/disappear as layout changes

## Tab Bar Management

### Automatic Tab Bar Visibility
Tab bars are shown/hidden based on content:

```python
# Single tab - hide tab bar for cleaner appearance
if tab_widget.count() == 1:
    tab_widget.tabBar().setVisible(False)
else:
    # Multiple tabs - show tab bar for navigation
    tab_widget.tabBar().setVisible(True)
```

**Features:**
- **Single Tab**: Tab bar hidden for cleaner appearance
- **Multiple Tabs**: Tab bar visible for navigation
- **Dynamic Updates**: Visibility changes as tabs are added/removed

## State Machine Coordination

### Rendering State Management
The renderer coordinates with the DockingManager state machine:

```python
def render_layout(self, root_node, container):
    # Enter rendering state
    self.manager._set_state(DockingState.RENDERING)
    try:
        # Perform rendering operations
        self._render_node(root_node, container)
    finally:
        # Always return to idle state
        self.manager._set_state(DockingState.IDLE)
```

**Benefits:**
- **Event Blocking**: Prevents user interactions during rendering
- **Phantom Overlay Prevention**: Eliminates visual artifacts during layout changes
- **Predictable Flow**: Ensures rendering completes before other operations

## Size Preservation

### Splitter Size Maintenance
The renderer preserves splitter proportions during layout operations:

```python
# Restore saved splitter sizes
if hasattr(splitter_node, 'sizes') and splitter_node.sizes:
    splitter.setSizes(splitter_node.sizes)
```

**Features:**
- **Proportional Sizing**: Maintains relative widget sizes
- **Session Persistence**: Sizes preserved across application restarts
- **Dynamic Updates**: Sizes updated as layout changes

## Error Handling

### Robust Rendering
The renderer handles various error conditions gracefully:

- **Missing Widgets**: Skips widgets that cannot be found or created
- **Invalid Nodes**: Filters out None or corrupt nodes
- **Container Issues**: Handles container creation failures
- **State Conflicts**: Manages state machine conflicts during rendering

## Usage Examples

### Basic Layout Rendering
```python
# Get renderer from manager
renderer = manager.layout_renderer

# Render a layout model into container
success = renderer.render_layout(root_node, target_container)
if success:
    print("Layout rendered successfully")
```

### Custom Rendering with Optimization
```python
# Simplify model before rendering
simplified_node = renderer.simplify_model(complex_node)

# Render optimized layout
renderer.render_layout(simplified_node, container)
```

## Integration with Other Controllers

### Serialization Integration
Works seamlessly with LayoutSerializer:

```python
# Serialize -> Deserialize -> Render flow
layout_data = manager.layout_serializer.save_layout_to_bytearray()
# ... save and later reload ...
manager.layout_serializer.load_layout_from_bytearray(layout_data)
# Layout automatically rendered by serializer using this renderer
```

### Model Update Integration
Coordinates with ModelUpdateEngine:

```python
# Model updates trigger re-rendering
manager.model_update_engine.update_model_after_close(widget)
# Renderer automatically handles layout updates
```

## Performance Considerations

- **Lazy Rendering**: Only renders visible layout portions
- **Widget Reuse**: Reuses existing widgets when possible
- **Optimized Structure**: Removes unnecessary container layers
- **Batch Updates**: Groups multiple changes into single render operations

## Visual Enhancement Features

### Border Optimization
- **Single Child Splitters**: Borderless appearance for cleaner look
- **Multiple Child Splitters**: Normal borders for user interaction
- **Dynamic Updates**: Borders appear/disappear automatically

### Tab Appearance
- **Single Tab Groups**: Hidden tab bars for maximum content space
- **Multiple Tab Groups**: Visible tab bars for navigation
- **Consistent Styling**: Unified appearance across all containers