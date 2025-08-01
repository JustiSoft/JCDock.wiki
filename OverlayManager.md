# OverlayManager

## Overview

The `OverlayManager` is responsible for the lifecycle, cleanup, and destruction of all overlay widgets in the JCDock system. It prevents memory leaks and phantom overlays by providing comprehensive cleanup mechanisms and maintaining overlay integrity across drag-and-drop operations.

## Location

`src/JCDock/interaction/overlay_manager.py`

## Class Definition

```python
class OverlayManager:
    """
    Manages overlay lifecycle, cleanup, and destruction.
    Handles all overlay-related operations to prevent memory leaks and phantom overlays.
    """
```

## Constructor

### `__init__(manager)`

Initialize the overlay manager with a reference to the DockingManager.

**Parameters:**
- `manager` - Reference to the DockingManager instance for coordination

## Core Methods

### Container-Specific Cleanup

#### `cleanup_container_overlays(container)`

Targeted cleanup of overlays specifically on a container and its children.

**Parameters:**
- `container` - The container to clean up overlays for

**Behavior:**
- Destroys overlay on the container itself
- Recursively destroys overlays on all child widgets
- Forces repaint of container and children to ensure visual cleanup
- Handles deleted widgets gracefully using manager's deletion checking

**Usage Example:**
```python
# Clean up overlays when a container is being closed
overlay_manager.cleanup_container_overlays(floating_window)
```

### Global Overlay Cleanup

#### `destroy_all_overlays()`

Ultimate brute-force cleanup of ALL overlay widgets in the application. Uses multiple passes to ensure complete cleanup.

**Cleanup Passes:**

1. **DockingOverlay Instance Search**
   - Finds all instances of DockingOverlay class
   - Hides, closes, and schedules deletion

2. **Class Name String Search**
   - Searches for widgets with "DockingOverlay" or "Overlay" in class name
   - Handles cases where import paths may differ

3. **Characteristic-Based Search**
   - Looks for widgets with overlay-style characteristics:
     - `objectName() == "preview_overlay"`
     - Stylesheets containing rgba colors (blue, lightgray, etc.)
     - Orphaned widgets with transparency styling

**Additional Cleanup:**
- Clears overlay references on all managed widgets and containers
- Clears the `active_overlays` tracking list
- Resets drop indicators on all tab bars

**Usage Example:**
```python
# Clean up all overlays before major layout changes
overlay_manager.destroy_all_overlays()
```

### Emergency Cleanup

#### `force_cleanup_stuck_overlays() -> int`

Emergency cleanup method to find and destroy any stuck overlay widgets that may have been missed by normal cleanup processes.

**Returns:**
- `int` - Number of stuck overlays found and cleaned up

**Detection Criteria:**
- DockingOverlay class instances
- Widgets with blue preview styling (`rgba(0, 0, 255, 128)`)
- Widgets that look like overlay icons (▲, ◀, ▼, ▶, ⧉)
- Widgets with transparent mouse events and rgba styling

**Cleanup Process:**
- Destroys preview overlay children first
- Hides, orphans, and schedules deletion of stuck widgets
- Handles RuntimeError exceptions gracefully

**Usage Example:**
```python
# Emergency cleanup after complex drag operations
stuck_count = overlay_manager.force_cleanup_stuck_overlays()
if stuck_count > 0:
    print(f"Cleaned up {stuck_count} stuck overlays")
```

### Orphaned Overlay Auditing

#### `clean_orphaned_overlays()`

Audits and heals the `active_overlays` list by removing invalid entries and destroying orphaned overlay widgets.

**Validation Checks:**
- Widget deletion status using `manager.is_deleted()`
- Overlay existence and validity
- Parent-child relationship integrity
- Container-overlay association correctness

**For DockPanel:**
- Validates overlay parent is the widget's parent container
- Falls back to widget itself if no parent container

**For DockContainer:**
- Validates overlay parent is the container itself

**Cleanup Process:**
- Removes invalid entries from `active_overlays`
- Destroys orphaned overlay widgets
- Searches for and destroys parentless DockingOverlay instances

**Usage Example:**
```python
# Audit and clean orphaned overlays after layout operations
overlay_manager.clean_orphaned_overlays()
```

## Integration with Core Systems

### DockingManager Coordination

The OverlayManager works with the DockingManager for:
- Widget deletion status checking via `is_deleted()`
- Access to managed widgets and containers lists
- Coordination with `active_overlays` tracking
- Integration with layout change operations

### Widget Integration

Coordinates with dockable widgets for:
- Overlay attribute management (`widget.overlay`)
- Parent-child relationship validation
- Container association verification
- Memory cleanup coordination

### Performance Considerations

#### Memory Management

The OverlayManager prevents memory leaks by:
- Comprehensive widget searching across the entire application
- Multiple cleanup passes with different detection criteria
- Proper Qt object deletion using `deleteLater()`
- Reference clearing to prevent dangling pointers

#### Error Handling

Robust error handling includes:
- `RuntimeError` exception catching for deleted Qt objects
- Graceful handling of QApplication widget enumeration failures
- Safe attribute access with existence checking
- Deletion status validation before operations

## Overlay Detection Strategies

### Visual Characteristics

The manager detects overlays by:
- **Color Patterns**: rgba(0, 0, 255, 128) blue preview styling
- **Icon Patterns**: Arrow and center icons (▲, ◀, ▼, ▶, ⧉)
- **Style Patterns**: lightgray, lightblue, lightgreen backgrounds
- **Object Names**: "preview_overlay" naming convention

### Structural Characteristics

Detection also uses:
- **Mouse Transparency**: `Qt.WA_TransparentForMouseEvents` attribute
- **Parent Relationships**: Orphaned widgets (no parent)
- **Class Names**: DockingOverlay and related class patterns
- **Widget Hierarchy**: Child-parent overlay associations

## Usage Patterns

### During Drag Operations

```python
# Start of drag operation
overlay_manager.destroy_all_overlays()  # Clean slate

# During drag movement
# ... overlay creation and management ...

# End of drag operation
overlay_manager.destroy_all_overlays()  # Clean up
```

### Container Lifecycle Management

```python
# Before closing a container
overlay_manager.cleanup_container_overlays(container)

# After major layout changes
overlay_manager.clean_orphaned_overlays()
```

### Emergency Cleanup

```python
# In error recovery or debugging scenarios
stuck_count = overlay_manager.force_cleanup_stuck_overlays()
if stuck_count > 0:
    # Log or handle cleanup results
    overlay_manager.destroy_all_overlays()  # Full reset
```

## Related Components

- **[DragDropController](DragDropController.md)** - Coordinates drag operations and overlay display
- **[DockingOverlay](DockingOverlay.md)** - Individual overlay widgets managed by this system
- **[DockingManager](DockingManager.md)** - Central system providing widget deletion tracking
- **[HitTestCache](HitTestCache.md)** - Performance optimization for overlay positioning
- **[TearableTabWidget](TearableTabWidget.md)** - Tab bar drop indicators managed by this system