# ResizeOverlay

## Overview

The `ResizeOverlay` provides lightweight visual feedback during container resize operations. It displays a semi-transparent overlay that follows the container geometry during resize operations, helping users visualize the final size before completing the resize action.

## Location

`src/JCDock/widgets/resize_overlay.py`

## Class Definition

```python
class ResizeOverlay(QWidget):
    """
    Lightweight overlay widget that provides visual feedback during container resize operations 
    with performance optimization and semi-transparent rendering.
    """
```

## Constructor

### `__init__(parent=None)`

Creates a semi-transparent resize overlay with optimized performance characteristics.

**Parameters:**
- `parent` (QWidget, optional) - Parent widget (typically None for top-level overlay)

**Window Configuration:**
- **Window Flags**: 
  - `Qt.FramelessWindowHint` - No window frame or decorations
  - `Qt.WindowStaysOnTopHint` - Always visible above other windows
  - `Qt.Tool` - Tool window behavior for minimal taskbar presence
- **Attributes**:
  - `Qt.WA_TranslucentBackground` - Supports transparent background rendering
  - `Qt.WA_ShowWithoutActivating` - Doesn't steal focus when shown
  - `Qt.NoFocus` - Cannot receive keyboard focus

**Visual Properties:**
- **Overlay Color**: Light blue with transparency (`QColor(100, 150, 200, 80)`)
- **Border Color**: Slightly more opaque border (`QColor(100, 150, 200, 150)`)
- **Anti-aliased Rendering**: Smooth edges and borders

## Core Methods

### Geometry Management

#### `set_original_geometry(geometry: QRect)`

Sets the original geometry of the container being resized and positions the overlay.

**Parameters:**
- `geometry` (QRect) - Original container geometry to match

**Behavior:**
- Stores reference geometry for comparison
- Positions overlay to match container bounds
- Prepares overlay for resize tracking

**Usage Example:**
```python
# Initialize overlay with container's current geometry
overlay = ResizeOverlay()
container_geometry = container.geometry()
overlay.set_original_geometry(container_geometry)
```

#### `update_overlay_geometry(new_geometry: QRect)`

Updates the overlay's geometry during active resize operations.

**Parameters:**
- `new_geometry` (QRect) - New geometry to display

**Behavior:**
- Updates overlay position and size in real-time
- Triggers immediate repaint for visual feedback
- Optimized for high-frequency updates during mouse movement

**Usage Example:**
```python
# Update overlay during resize drag
def mouseMoveEvent(self, event):
    new_rect = self.calculate_resize_geometry(event.pos())
    self.resize_overlay.update_overlay_geometry(new_rect)
```

### Display Control

#### `show_overlay()`

Shows the overlay and brings it to the front of the window stack.

**Behavior:**
- Makes overlay visible above all other windows
- Ensures overlay appears on top during resize operations
- Non-blocking call that returns immediately

**Usage Example:**
```python
# Show overlay when resize operation begins
def startResize(self):
    self.resize_overlay.show_overlay()
```

#### `hide_overlay()`

Hides the overlay and removes it from display.

**Behavior:**
- Makes overlay invisible
- Stops visual feedback display
- Maintains overlay state for potential reuse

**Usage Example:**
```python
# Hide overlay when resize operation completes
def endResize(self):
    self.resize_overlay.hide()
```

## Visual Rendering

### `paintEvent(event)`

Custom painting method that renders the semi-transparent overlay with border.

**Rendering Features:**
- **Anti-aliasing**: Smooth edges and borders for professional appearance
- **Semi-transparent Fill**: Light blue overlay that doesn't obscure underlying content
- **Border Highlight**: More opaque border for clear geometry definition
- **Optimized Drawing**: Minimal drawing operations for smooth performance

**Visual Characteristics:**
- Fill color with 31% opacity (80/255) for subtle feedback
- Border color with 59% opacity (150/255) for clear definition
- 2-pixel border width for visibility without being intrusive
- Rectangle adjusted by 1 pixel to ensure border is fully visible

## Performance Considerations

### Lightweight Design

The ResizeOverlay is designed for optimal performance during resize operations:

**Minimal Resource Usage:**
- No complex widget hierarchy or child components
- Efficient paint operations with minimal drawing calls
- Optimized window flags to reduce system overhead

**Responsive Updates:**
- Immediate geometry updates via `setGeometry()`
- Fast repaint cycles using `update()` method
- No layout calculations or constraint processing

**Memory Efficiency:**
- Single overlay instance reused across operations
- Minimal state storage (only geometry references)
- No dynamic memory allocation during resize

### Integration with Resize System

Works seamlessly with the resize performance optimization system:

**60fps Compatibility:**
- Updates smoothly at 16ms intervals (~60fps)
- No blocking operations during geometry updates
- Compatible with ResizeThrottler for batched updates

**Cache Integration:**
- Works with ResizeCache for optimized constraint checking
- Doesn't interfere with hit-test cache operations
- Coordinates with performance monitoring systems

## Usage Examples

### Basic Resize Feedback

```python
# Create and configure resize overlay
overlay = ResizeOverlay()

# Start resize operation
def begin_resize(self, container):
    original_geom = container.geometry()
    overlay.set_original_geometry(original_geom)
    overlay.show_overlay()

# Update during resize
def update_resize(self, new_geometry):
    overlay.update_overlay_geometry(new_geometry)

# End resize operation
def end_resize(self):
    overlay.hide()
```

### Integration with Container Resize

```python
class DockContainer(QWidget):
    def __init__(self):
        super().__init__()
        self.resize_overlay = ResizeOverlay()
    
    def mousePressEvent(self, event):
        if self.can_resize_at_position(event.pos()):
            self.resize_overlay.set_original_geometry(self.geometry())
            self.resize_overlay.show_overlay()
            self.resizing = True
    
    def mouseMoveEvent(self, event):
        if self.resizing:
            new_geom = self.calculate_resize_geometry(event.globalPos())
            self.resize_overlay.update_overlay_geometry(new_geom)
    
    def mouseReleaseEvent(self, event):
        if self.resizing:
            self.resize_overlay.hide()
            self.resizing = False
```

### Multi-Monitor Support

```python
# Ensure overlay works correctly across monitors
def update_resize_with_constraints(self, new_geometry):
    # Apply multi-monitor constraints
    constrained_geom = self.apply_screen_constraints(new_geometry)
    
    # Update overlay with constrained geometry
    self.resize_overlay.update_overlay_geometry(constrained_geom)
```

## Related Components

- **[DockContainer](DockContainer.md)** - Primary container that uses resize overlays for user feedback
- **[ResizeThrottler](ResizeThrottler.md)** - Throttling system that coordinates with overlay updates
- **[ResizeCache](ResizeCache.md)** - Caching system for resize constraints used with overlays
- **[PerformanceMonitor](PerformanceMonitor.md)** - Performance tracking for resize operations
- **[ResizeGestureManager](ResizeGestureManager.md)** - Advanced resize gesture handling that may use overlays