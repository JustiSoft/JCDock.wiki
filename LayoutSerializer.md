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