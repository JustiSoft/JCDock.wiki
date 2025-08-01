# ModelUpdateEngine API

[← Back to Home](Home)

Engine for model updates, simplification, and cleanup after widget operations with proportional space redistribution. **Extracted from DockingManager for improved separation of concerns.**

## Overview

ModelUpdateEngine is a specialized controller responsible for maintaining the layout model's integrity after widget operations. It handles model simplification, space redistribution, and cleanup operations while preserving layout relationships and proportions.

**Key Features:**
- **Proportional Space Redistribution**: Maintains balanced layouts when widgets are removed
- **Advanced Model Simplification**: Removes empty nodes and optimizes structure
- **Iterative Cleanup**: Continues simplification until layout is stable
- **Size Preservation**: Saves and restores splitter proportions
- **Relationship Management**: Preserves complex widget relationships during updates

## Constructor

```python
def __init__(self, manager)
```
Initializes the engine with a reference to the DockingManager.

**Parameters:**
- `manager` - Reference to the DockingManager instance

**Returns:** None

## Core Update Methods

### update_model_after_close()
```python
def update_model_after_close(self, widget: DockPanel)
```
Updates the layout model after a widget is closed, handling cleanup and space redistribution.

**Parameters:**
- `widget: DockPanel` - The widget that was closed

**Returns:** None

**Process:**
1. Saves current splitter sizes to preserve proportions
2. Removes widget from model tree
3. Redistributes space proportionally among remaining widgets
4. Simplifies model structure to remove empty nodes
5. Triggers layout re-rendering if needed

### simplify_model()
```python
def simplify_model(self, root_node) -> AnyNode
```
Advanced model simplification with size preservation and iterative cleanup.

**Parameters:**
- `root_node` - The root node to simplify

**Returns:** `AnyNode` - Simplified node structure

**Features:**
- **Empty Node Removal**: Removes TabGroupNodes and SplitterNodes with no children
- **Single Child Promotion**: Promotes single children up the hierarchy
- **Size Preservation**: Maintains splitter proportions during restructuring
- **Iterative Process**: Continues until no further simplification is possible

## Size Management Methods

### save_splitter_sizes_to_model()
```python
def save_splitter_sizes_to_model(self, splitter: QSplitter, splitter_node: SplitterNode)
```
Preserves current splitter sizes in the model for later restoration.

**Parameters:**
- `splitter: QSplitter` - The Qt splitter widget
- `splitter_node: SplitterNode` - The corresponding model node

**Returns:** None

**Features:**
- **Current Size Capture**: Records actual widget sizes
- **Proportion Calculation**: Converts absolute sizes to proportional values
- **Model Integration**: Stores sizes directly in model nodes
- **Persistence Support**: Enables size restoration across sessions

### redistribute_space_proportionally()
```python
def redistribute_space_proportionally(self, parent_node, removed_child_index: int)
```
Redistributes space proportionally when a child is removed from a splitter.

**Parameters:**
- `parent_node` - The parent splitter node
- `removed_child_index: int` - Index of the removed child

**Returns:** None

**Algorithm:**
1. Captures the size of the removed child
2. Distributes removed space proportionally among remaining children
3. Maintains relative proportions between remaining widgets
4. Updates model node sizes for persistence

## Simplification Algorithms

### Advanced Node Cleanup
The engine uses sophisticated algorithms to optimize layout structure:

```python
def _simplify_splitter_node(self, node: SplitterNode) -> AnyNode:
    # Remove None children (failed widget recreation)
    node.children = [child for child in node.children if child is not None]
    
    # Handle different child count scenarios
    if len(node.children) == 0:
        return None  # Remove empty splitter
    elif len(node.children) == 1:
        return node.children[0]  # Promote single child
    else:
        return node  # Keep multi-child splitter
```

**Benefits:**
- **Clean Structure**: Eliminates unnecessary container layers
- **Optimal Performance**: Reduces widget hierarchy complexity
- **Visual Clarity**: Removes confusing empty containers
- **Memory Efficiency**: Frees unused node objects

### Iterative Simplification
The engine continues simplification until the layout is stable:

```python
def simplify_model(self, root_node):
    previous_structure = None
    current_structure = root_node
    
    while current_structure != previous_structure:
        previous_structure = current_structure
        current_structure = self._simplify_iteration(current_structure)
    
    return current_structure
```

**Features:**
- **Convergence Detection**: Stops when no further changes are possible
- **Deep Optimization**: Handles complex nested structures
- **Stability Guarantee**: Ensures final layout is fully optimized
- **Performance Bounded**: Prevents infinite loops with change detection

## Space Redistribution Algorithms

### Proportional Distribution
When widgets are removed, space is redistributed proportionally:

```python
def redistribute_space_proportionally(self, parent_node, removed_index):
    removed_size = parent_node.sizes[removed_index]
    remaining_sizes = [s for i, s in enumerate(parent_node.sizes) if i != removed_index]
    
    # Calculate total remaining space
    total_remaining = sum(remaining_sizes)
    
    # Distribute removed space proportionally
    for i, size in enumerate(remaining_sizes):
        proportion = size / total_remaining
        additional_space = removed_size * proportion
        remaining_sizes[i] = size + additional_space
    
    parent_node.sizes = remaining_sizes
```

**Benefits:**
- **Balanced Layouts**: Maintains visual balance after widget removal
- **Proportional Growth**: Larger widgets get proportionally more space
- **User Expectations**: Behaves as users expect when closing widgets
- **Smooth Transitions**: Gradual space redistribution feels natural

## Complex Relationship Management

### Relationship Preservation (Deprecated)
The engine previously included complex relationship management that has been simplified:

```python
# OLD - Complex relationship preservation (deprecated)
# self._preserve_complex_relationships(parent_node, removed_widget)

# NEW - Direct size preservation (current)
self.save_splitter_sizes_to_model(splitter, splitter_node)
self.redistribute_space_proportionally(parent_node, removed_index)
```

**Reason for Change**: Direct size preservation is more reliable and easier to maintain than complex relationship tracking.

## Integration with Other Controllers

### Layout Renderer Coordination
Works seamlessly with LayoutRenderer for visual updates:

```python
# Model update triggers re-rendering
self.engine.update_model_after_close(widget)
# Renderer automatically handles layout updates
self.manager.layout_renderer.render_layout(updated_node, container)
```

### Serialization Integration
Model updates are automatically included in serialization:

```python
# Model updates preserved across sessions
self.engine.simplify_model(root_node)
layout_data = self.manager.layout_serializer.save_layout_to_bytearray()
# Simplified model structure is serialized
```

## Usage Examples

### Basic Model Update
```python
# Get engine from manager
engine = manager.model_update_engine

# Update model after widget closure
engine.update_model_after_close(closed_widget)
```

### Manual Model Simplification
```python
# Simplify complex layout structure
simplified_root = engine.simplify_model(complex_root_node)

# Check if simplification made changes
if simplified_root != complex_root_node:
    print("Layout structure was optimized")
```

### Size Preservation
```python
# Save splitter sizes before layout changes
engine.save_splitter_sizes_to_model(splitter, splitter_node)

# Perform layout modifications...

# Sizes are preserved in model for restoration
```

## Error Handling

### Robust Model Operations
The engine handles various error conditions gracefully:

- **None Node Filtering**: Removes None values from child lists
- **Empty Container Handling**: Safely removes containers with no content
- **Size Validation**: Handles invalid or missing size information
- **Tree Integrity**: Maintains valid tree structure even with errors

### Recovery Mechanisms
- **Partial Updates**: Continues operation even if individual updates fail
- **Fallback Simplification**: Uses simple removal if complex algorithms fail
- **Size Recovery**: Provides default sizes if saved sizes are invalid
- **Structure Validation**: Ensures final model structure is valid

## Performance Considerations

### Optimized Algorithms
- **Lazy Evaluation**: Only performs simplification when needed
- **Incremental Updates**: Updates only affected portions of model
- **Change Detection**: Avoids unnecessary work when structure is stable
- **Memory Efficiency**: Frees unused nodes during simplification

### Batch Operations
- **Update Batching**: Groups multiple model changes into single operations
- **Deferred Rendering**: Delays visual updates until all model changes complete
- **Size Calculation Caching**: Caches size calculations for reuse
- **Tree Traversal Optimization**: Efficient algorithms for tree manipulation

## Best Practices

### Model Maintenance
```python
# Always update model after widget operations
manager.model_update_engine.update_model_after_close(widget)

# Periodically simplify complex layouts
simplified = manager.model_update_engine.simplify_model(root_node)
if simplified != root_node:
    # Update model with simplified version
    manager.model.roots[container] = simplified
```

### Size Management
```python
# Save sizes before making layout changes
engine.save_splitter_sizes_to_model(splitter, node)

# Make changes...

# Sizes are automatically preserved in model
```

### Performance Optimization
```python
# Batch multiple model updates
with manager.model_update_engine.batch_updates():
    engine.update_model_after_close(widget1)
    engine.update_model_after_close(widget2)
    # All updates applied together for better performance
```