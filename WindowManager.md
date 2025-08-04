# WindowManager

## Overview

The `WindowManager` handles window stacking, geometry validation, and floating root creation in the JCDock system. It manages Z-order tracking, window positioning logic, and multi-monitor support to ensure windows remain visible and properly organized.

## Location

`src/JCDock/factories/window_manager.py`

## Class Definition

```python
class WindowManager:
    """
    Manages window stacking, geometry validation, and floating root creation.
    Handles the Z-order tracking and window positioning logic.
    """
```

## Constructor

### `__init__(manager)`

Initialize the window manager with a reference to the DockingManager.

**Parameters:**
- `manager` - Reference to the DockingManager instance for coordination

## Core Methods

### Window Stacking Management

#### `bring_to_front(widget)`

Brings a window to the top of the manual stack managed by the system.

**Parameters:**
- `widget` - The widget/window to bring to front

**Behavior:**
- Removes widget from current position in window stack
- Appends widget to end of stack (top position)
- Maintains consistent Z-order tracking across all windows

**Usage Example:**
```python
# Bring a floating window to front when user clicks on it
window_manager.bring_to_front(floating_window)
```

#### `sync_window_activation(activated_widget)`

Synchronizes the window stack when a window is activated through Qt's native system.

**Parameters:**
- `activated_widget` - The widget that was activated

**Behavior:**
- Updates internal window stack to match Qt's activation
- Brings activated widget to front of managed stack
- Invalidates hit-test cache to reflect new window order
- Ensures Z-order tracking stays consistent with actual window stacking

**Usage Example:**
```python
# Called from window activation event handlers
def on_window_activated(self):
    self.manager.window_manager.sync_window_activation(self)
```

### Geometry Validation

#### `validate_window_geometry(geometry: QRect) -> QRect`

Validates and corrects a window's geometry to ensure visibility across multi-monitor setups.

**Parameters:**
- `geometry` - The proposed window geometry

**Returns:**
- `QRect` - Corrected geometry ensuring window visibility on desktop

**Validation Features:**
- **Minimum Dimensions**: Ensures windows are at least 200x150 pixels
- **Multi-Monitor Support**: Calculates bounds across all available screens
- **Cross-Monitor Spanning**: Allows windows to span monitors while maintaining visibility
- **Minimum Visibility**: Ensures at least 50 pixels remain visible on screen
- **Size Limiting**: Prevents unreasonably large windows (desktop + 200px overhang)

**Usage Example:**
```python
# Validate geometry before creating floating window
proposed_geometry = QRect(100, 100, 400, 300)
safe_geometry = window_manager.validate_window_geometry(proposed_geometry)
floating_window.setGeometry(safe_geometry)
```

### Desktop Bounds Calculation

#### `_calculate_desktop_bounds() -> QRect`

Calculates the bounding rectangle encompassing all available screen real estate.

**Returns:**
- `QRect` - Combined geometry of all screens

**Multi-Monitor Handling:**
- Enumerates all available screens using `QApplication.screens()`
- Calculates united bounds of all screen geometries
- Falls back to primary screen if no screens detected
- Provides fallback geometry (1920x1080) if no screens available

**Implementation Details:**
- Uses `screen.availableGeometry()` to respect taskbars/dock areas
- Handles negative coordinates for multi-monitor setups
- Creates union of all screen rectangles for total desktop area

### Minimum Visibility Enforcement

#### `_ensure_minimum_visibility(geometry: QRect, desktop_bounds: QRect)`

Ensures windows maintain minimum visibility while allowing cross-monitor positioning.

**Parameters:**
- `geometry` - Window geometry to adjust (modified in-place)
- `desktop_bounds` - Total desktop area bounds

**Visibility Rules:**
- **Minimum Visible Pixels**: 50 pixels must remain on screen
- **Edge Cases**: Only adjusts if window completely outside bounds
- **Cross-Monitor Support**: Allows spanning across monitor boundaries
- **Size Limiting**: Caps maximum size to desktop bounds + 200px overhang

**Adjustment Logic:**
- Horizontal: Adjusts if completely left or right of all screens
- Vertical: Adjusts if completely above or below all screens
- Preserves user positioning preferences when possible

### Floating Root Creation

#### `create_new_floating_root() -> DockContainer`

Creates, registers, and shows a new floating root window for secondary docking areas.

**Returns:**
- `DockContainer` - The newly created floating root window

**Creation Process:**
1. Instantiates new `DockContainer` with appropriate configuration
2. Registers as dock area with the DockingManager
3. Shows, raises, and activates the new window
4. Brings to front in the window stack

**Configuration:**
- `is_main_window=False` - Marks as secondary dock area
- `title="Floating Dock Root"` - Default title for new roots
- Inherits manager reference for coordination

**Usage Example:**
```python
# Create new floating dock area for user
new_dock_area = window_manager.create_new_floating_root()
# new_dock_area is now ready to accept docked widgets
```

## Integration with Core Systems

### DockingManager Coordination

The WindowManager works with the DockingManager for:
- Window stack management (`manager.window_stack`)
- Hit-test cache invalidation for Z-order changes
- Dock area registration and lifecycle management
- Coordination with overall system state

### Multi-Monitor Support

Comprehensive multi-monitor handling includes:
- **Screen Enumeration**: Detection of all available displays
- **Coordinate Systems**: Handling negative coordinates and offset screens
- **Available Geometry**: Respecting OS-level UI elements (taskbars, docks)
- **Dynamic Updates**: Adapting to screen configuration changes

### Performance Considerations

#### Hit-Test Cache Integration

Window stacking changes trigger cache invalidation:
- Z-order changes affect overlay positioning calculations
- Cache invalidation ensures accurate drop target detection
- Optimized for frequent window activation scenarios

#### Geometry Calculation Efficiency

Efficient geometry validation:
- Caches desktop bounds calculation when possible
- Minimal geometry adjustments preserve user preferences
- Fast rectangle operations for visibility checking

## Usage Patterns

### Window Lifecycle Management

```python
# Creating and positioning a new floating window
geometry = QRect(x, y, width, height)
validated_geometry = window_manager.validate_window_geometry(geometry)

floating_window = DockContainer(manager, show_title_bar=True, window_title="Custom Window")
floating_window.setGeometry(validated_geometry)
floating_window.show()

window_manager.bring_to_front(floating_window)
```

### Event-Driven Stack Management

```python
# In window activation event handlers
def focusInEvent(self, event):
    super().focusInEvent(event)
    if self.manager and self.manager.window_manager:
        self.manager.window_manager.sync_window_activation(self)
```

### Multi-Monitor Development

```python
# Positioning windows across multiple monitors
desktop_bounds = window_manager._calculate_desktop_bounds()
# Position window on secondary monitor if available
if desktop_bounds.width() > 1920:  # Multiple monitors detected
    secondary_pos = QPoint(1920, 100)  # Assume standard primary width
    geometry = QRect(secondary_pos, QSize(800, 600))
else:
    geometry = QRect(100, 100, 800, 600)  # Single monitor fallback

validated_geometry = window_manager.validate_window_geometry(geometry)
```

## Error Handling and Resilience

### Screen Detection Failures

Robust handling of screen detection issues:
- Graceful fallback to primary screen if enumeration fails
- Default geometry (1920x1080) if no screens available
- Safe handling of screen geometry API failures

### Window Management Edge Cases

Comprehensive edge case handling:
- Deleted widget detection before stack operations
- Boundary validation for extreme positioning scenarios
- Size constraint enforcement for stability

## Related Components

- **[DockingManager](DockingManager.md)** - Central coordination and window stack management
- **[DockContainer](DockContainer.md)** - Floating windows managed by this system
- **[HitTestCache](HitTestCache.md)** - Cache invalidation coordination for Z-order changes
- **[DragDropController](DragDropController.md)** - Window positioning during drag operations