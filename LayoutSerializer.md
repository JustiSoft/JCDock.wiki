# LayoutSerializer API

[← Back to Home](Home)

Dedicated controller for layout serialization and deserialization with robust error handling, widget state persistence, and binary format efficiency. **Extracted from DockingManager for improved separation of concerns.**

## Overview

LayoutSerializer is a specialized controller responsible for converting the current docking layout into persistent storage format and restoring layouts from saved data. It features robust error handling, widget state preservation, and efficient binary serialization.

**Key Improvements:**
- **Binary Format**: Uses pickle serialization for efficiency and reliability
- **Dual State Persistence**: Supports both built-in widget methods and ad-hoc state handlers
- **Graceful Degradation**: Failed widget recreation doesn't corrupt the entire layout
- **Window Geometry**: Preserves window positions, sizes, and maximized state
- **Splitter Sizes**: Maintains proportional splitter sizing across sessions

## Constructor

```python
def __init__(self, manager)
```
Initializes the serializer with a reference to the DockingManager.

**Parameters:**
- `manager` - Reference to the DockingManager instance

**Returns:** None

## Serialization Methods

### save_layout_to_bytearray()
```python
def save_layout_to_bytearray(self) -> bytearray
```
Serializes the entire layout state to binary data for persistence.

**Parameters:** None  
**Returns:** `bytearray` - Serialized layout data that can be saved to file

**Features:**
- Captures window geometry and maximized state
- Saves splitter proportions to maintain visual layout
- Extracts widget-specific state via `get_dock_state()` methods
- Handles both main window and floating window layouts
- Uses efficient pickle serialization

### load_layout_from_bytearray()
```python
def load_layout_from_bytearray(self, data: bytearray)
```
Restores a layout from serialized binary data with robust error handling.

**Parameters:**
- `data: bytearray` - Previously serialized layout data

**Returns:** None

**Enhanced Features:**
- **Graceful Degradation**: Continues loading even when individual widgets fail
- **Widget Recreation**: Uses registered factory functions to recreate widgets
- **State Restoration**: Applies saved state via `set_dock_state()` methods
- **Window Management**: Restores window positions and maximized state
- **Tree Integrity**: Filters out failed widget nodes to maintain layout structure

## Widget State Persistence

### Built-in Method Support
The serializer automatically detects and uses widget state methods:

```python
class MyWidget(QWidget):
    def get_dock_state(self):
        """Return widget state as dictionary"""
        return {
            'property1': self.value1,
            'property2': self.value2,
            'complex_data': self.extract_complex_state()
        }
    
    def set_dock_state(self, state_dict):
        """Restore widget state from dictionary"""
        self.value1 = state_dict.get('property1', default_value1)
        self.value2 = state_dict.get('property2', default_value2)
        self.restore_complex_state(state_dict.get('complex_data'))
```

### Ad-hoc State Handlers
For widgets that cannot be modified, use external state handlers:

```python
# Register state handlers for third-party widgets
manager.register_instance_state_handlers(
    "ThirdPartyWidget",
    lambda widget: {"data": widget.exportData()},  # State provider
    lambda widget, state: widget.importData(state["data"])  # State restorer
)
```

## Toolbar Persistence

LayoutSerializer provides comprehensive toolbar state persistence, maintaining toolbar positions, breaks, and configurations across application sessions.

### _serialize_toolbar_state()
```python
def _serialize_toolbar_state(self, container) -> dict
```
**INTERNAL METHOD** - Serializes complete toolbar state for a DockContainer including positions, breaks, and visibility.

**Parameters:**
- `container: DockContainer` - Container whose toolbar state should be serialized

**Returns:** `dict` - Serialized toolbar state with area-based organization

**Serialized Data Structure:**
```python
{
    'top': [
        {'type': 'TOOLBAR', 'title': 'File', 'object_name': 'file_toolbar', 'visible': True, 'orientation': 1},
        {'type': 'TOOLBAR', 'title': 'Edit', 'object_name': 'edit_toolbar', 'visible': True, 'orientation': 1},
        {'type': 'BREAK'},
        {'type': 'TOOLBAR', 'title': 'Format', 'object_name': 'format_toolbar', 'visible': False, 'orientation': 1}
    ],
    'bottom': [
        {'type': 'TOOLBAR', 'title': 'Status', 'object_name': 'status_toolbar', 'visible': True, 'orientation': 1}
    ]
}
```

**Features:**
- **Area-based organization**: Toolbars grouped by area (top, bottom, left, right)
- **Break preservation**: BREAK entries maintain toolbar row/column structure
- **Metadata capture**: Title, object name, visibility, and orientation for each toolbar
- **Sparse storage**: Only areas with content are included in serialization

### _deserialize_toolbar_state()
```python
def _deserialize_toolbar_state(self, container, toolbar_state: dict)
```
**INTERNAL METHOD** - Restores toolbar state for a DockContainer with robust error handling and cleanup.

**Parameters:**
- `container: DockContainer` - Target container for toolbar restoration
- `toolbar_state: dict` - Previously serialized toolbar state data

**Returns:** None

**Restoration Process:**
1. **Cleanup Phase**: Removes all existing toolbars from container
2. **Area Processing**: Processes each area (top, bottom, left, right) sequentially
3. **Item Restoration**: Recreates toolbars and breaks in original sequence
4. **State Application**: Applies visibility, orientation, and metadata

**Features:**
- **Graceful cleanup**: Safely removes existing toolbars before restoration
- **Sequential processing**: Maintains toolbar order within each area
- **Break restoration**: Recreates toolbar breaks to preserve layout structure
- **Fallback handling**: Continues processing even if individual toolbars fail
- **Area mapping**: Converts area names to Qt.ToolBarArea enums

### Toolbar Persistence Integration

Toolbar persistence is automatically integrated into the main layout serialization workflow:

```python
# Automatic toolbar serialization during layout save
def save_layout_to_bytearray(self) -> bytearray:
    # ... other serialization code ...
    if hasattr(container, '_toolbars'):  # Check for toolbar support
        container_data['toolbar_state'] = self._serialize_toolbar_state(container)
    # ... continue serialization ...

# Automatic toolbar restoration during layout load  
def load_layout_from_bytearray(self, data: bytearray):
    # ... other restoration code ...
    if 'toolbar_state' in container_data:
        self._deserialize_toolbar_state(container, container_data['toolbar_state'])
    # ... continue restoration ...
```

## Toolbar State Data Format

### Individual Toolbar Entry
```python
{
    'type': 'TOOLBAR',           # Entry type (TOOLBAR or BREAK)
    'title': 'File Operations',  # Toolbar window title
    'object_name': 'file_tb',    # QObject name for identification
    'visible': True,             # Visibility state
    'orientation': 1             # Qt.Orientation value (1=Horizontal, 2=Vertical)
}
```

### Toolbar Break Entry
```python
{
    'type': 'BREAK'             # Indicates a toolbar break (new row/column)
}
```

### Complete State Example
```python
toolbar_state = {
    'top': [
        {'type': 'TOOLBAR', 'title': 'File', 'object_name': 'file_toolbar', 'visible': True, 'orientation': 1},
        {'type': 'TOOLBAR', 'title': 'Edit', 'object_name': 'edit_toolbar', 'visible': True, 'orientation': 1},
        {'type': 'BREAK'},
        {'type': 'TOOLBAR', 'title': 'Format', 'object_name': 'format_toolbar', 'visible': False, 'orientation': 1}
    ],
    'bottom': [
        {'type': 'TOOLBAR', 'title': 'Status', 'object_name': 'status_toolbar', 'visible': True, 'orientation': 1}
    ],
    'left': [],    # Empty areas can be omitted or included as empty lists
    'right': []
}
```

## Toolbar Persistence Features

### Comprehensive State Capture
- **Toolbar Metadata**: Title, object name, visibility, orientation
- **Layout Structure**: Breaks, area assignments, sequential ordering
- **Multi-Area Support**: All four toolbar areas (top, bottom, left, right)
- **Sparse Serialization**: Only areas with content are stored

### Robust Restoration
- **Cleanup Strategy**: Removes existing toolbars before restoration
- **Error Tolerance**: Continues processing even if individual items fail
- **Sequential Integrity**: Maintains original toolbar and break sequence
- **Area Validation**: Validates area names and provides fallbacks

### Integration with Layout System
- **Automatic Processing**: No manual calls required - integrated into save/load workflow
- **Container Detection**: Automatically detects containers with toolbar support
- **State Synchronization**: Toolbar state saved/restored alongside widget layouts

## Usage Examples

### Manual Toolbar State Operations
```python
# Access toolbar serialization (typically not needed - automatic)
serializer = LayoutSerializer(manager)

# Serialize current toolbar state
toolbar_data = serializer._serialize_toolbar_state(container)
print(f"Serialized {len(toolbar_data)} toolbar areas")

# Restore toolbar state (typically not needed - automatic)
serializer._deserialize_toolbar_state(container, saved_toolbar_data)
```

### Toolbar Persistence Workflow
```python
# Normal workflow - toolbar persistence is automatic
manager = DockingManager()
container = DockContainer(manager=manager)

# Add toolbars
file_toolbar = container.addToolBar("File")
edit_toolbar = container.addToolBar("Edit") 
container.addToolBarBreak()
format_toolbar = container.addToolBar("Format")

# Save layout (toolbars included automatically)
layout_data = manager.save_layout_to_bytearray()

# ... application restart ...

# Restore layout (toolbars restored automatically)
manager.load_layout_from_bytearray(layout_data)
```

## Error Handling and Recovery

### Robust Deserialization
- **Widget Recreation Failures**: Returns `None` instead of corrupt nodes
- **Tree Filtering**: Removes `None` values during node construction
- **Partial Restoration**: Layout loading continues despite individual failures
- **Recovery Mode**: Application remains stable even with incomplete layouts

### Error Scenarios Handled
- **Missing Widget Types**: Gracefully skips widgets with unregistered factory functions
- **State Restoration Failures**: Continues layout loading without widget-specific state
- **Corrupt Data**: Handles pickle deserialization errors with fallback behaviors
- **Window Creation Issues**: Skips problematic windows while preserving others

## Storage Format Integration

### Binary Efficiency
- **Compact Storage**: Pickle format more efficient than JSON
- **Performance**: Faster serialization/deserialization than text formats
- **Reliability**: Native Python object serialization reduces format errors

### Layered Storage
When used with file storage, supports layered format:
```ini
[layout]
data = <base64-encoded binary data>

[metadata] 
version = 1.0
application = MyApp
timestamp = 2025-07-31 21:14:14
```

## Usage Example

```python
# Get serializer from manager
serializer = manager.layout_serializer

# Save current layout
layout_data = serializer.save_layout_to_bytearray()

# Store to file (example)
with open('layout.dat', 'wb') as f:
    f.write(layout_data)

# Later, restore layout
with open('layout.dat', 'rb') as f:
    layout_data = bytearray(f.read())
    
serializer.load_layout_from_bytearray(layout_data)
```

## Integration with DockingManager

The LayoutSerializer integrates seamlessly with the DockingManager's controller architecture:

```python
# Access through manager property
layout_bytes = manager.layout_serializer.save_layout_to_bytearray()
manager.layout_serializer.load_layout_from_bytearray(layout_bytes)

# Automatic state machine coordination
# - Sets RENDERING state during layout operations
# - Emits layout_changed signals after restoration
# - Coordinates with other controllers for complete restoration
```

## Performance Considerations

- **Binary Format**: Significantly faster than JSON serialization
- **Incremental Loading**: Widget creation happens progressively during restoration
- **Memory Efficiency**: Pickle format optimized for Python object storage
- **State Isolation**: Widget state extracted only when widgets support it

## Migration from JSON Format

The LayoutSerializer replaces the deprecated JSON serialization with improved binary format:

```python
# OLD (deprecated)
# json_data = manager.save_layout_to_json()
# manager.load_layout_from_json(json_data)

# NEW (current)
binary_data = manager.layout_serializer.save_layout_to_bytearray()
manager.layout_serializer.load_layout_from_bytearray(binary_data)
```