# DragProxy API

[← Back to Home](Home)

Lightweight proxy widget that displays a screenshot of a container during drag operations, eliminating the need to repaint complex widgets during movement and dramatically improving drag performance.

## Overview

DragProxy creates a visual representation of a widget using a captured screenshot, which is displayed during drag operations instead of moving the actual widget. This approach provides significant performance benefits by avoiding complex widget repainting and layout calculations during mouse movement.

## Constructor

```python
def __init__(self, source_widget, parent=None)
```
Creates a new DragProxy with a screenshot of the source widget.

**Parameters:**
- `source_widget` - The widget to create a proxy for
- `parent` *(optional, default=None)* - Optional parent widget

**Initialization:**
- Captures screenshot of source widget using `widget.grab()`
- Configures proxy as frameless, translucent, stay-on-top window
- Applies slight transparency to indicate drag state
- Sizes proxy to match source widget dimensions

## Core Methods

### update_position()
```python
def update_position(self, global_pos: QPoint)
```
Updates the proxy position to follow the mouse cursor during drag operations.

**Parameters:**
- `global_pos: QPoint` - Global screen position for the proxy

**Returns:** None

**Performance:** Extremely lightweight operation - only moves a screenshot, no widget repainting.

### show_proxy()
```python
def show_proxy(self, global_pos: QPoint = None)
```
Shows the drag proxy at the specified position or current mouse position.

**Parameters:**
- `global_pos: QPoint` *(optional, default=None)* - Position to show proxy at

**Returns:** None

**Behavior:** Makes proxy visible and positions it appropriately for drag feedback.

### hide_proxy()
```python
def hide_proxy(self)
```
Hides the drag proxy widget.

**Parameters:** None  
**Returns:** None

**Usage:** Call when drag operation completes or is cancelled.

### cleanup()
```python
def cleanup(self)
```
Cleans up proxy resources and hides the widget.

**Parameters:** None  
**Returns:** None

**Important:** Always call this when drag operation completes to prevent resource leaks.

## Visual Customization

### set_opacity()
```python
def set_opacity(self, opacity: float)
```
Sets the transparency level of the drag proxy.

**Parameters:**
- `opacity: float` - Opacity value from 0.0 (transparent) to 1.0 (opaque)

**Returns:** None

**Default:** Proxies are created with slight transparency (typically 0.8) to indicate drag state.

### refresh_screenshot()
```python
def refresh_screenshot(self)
```
Recaptures the source widget screenshot for the proxy.

**Parameters:** None  
**Returns:** None

**Usage:** Call if source widget appearance changes significantly during drag preparation.

## Window Properties

### Window Flags
The proxy is configured with specific Qt window flags for optimal drag behavior:
- **FramelessWindowHint**: No window decorations
- **Tool**: Doesn't appear in taskbar
- **WindowStaysOnTopHint**: Always visible above other windows

### Widget Attributes
- **WA_TranslucentBackground**: Supports transparency effects
- **MouseTracking disabled**: Doesn't interfere with drag operations
- **No focus**: Doesn't steal input focus from drag operation

## Usage Examples

### Basic Drag Proxy
```python
from JCDock.interaction.drag_proxy import DragProxy

# Create proxy for drag operation
proxy = DragProxy(source_container)

# Start drag operation
proxy.show_proxy(initial_mouse_pos)

# During mouse movement
def on_mouse_move(global_pos):
    proxy.update_position(global_pos)

# End drag operation
proxy.hide_proxy()
proxy.cleanup()
```

### With Custom Opacity
```python
# Create proxy with custom transparency
proxy = DragProxy(source_widget)
proxy.set_opacity(0.6)  # More transparent

# Show and use proxy
proxy.show_proxy(mouse_pos)
# ... drag operations ...
proxy.cleanup()
```

### Conditional Proxy Usage
```python
# Only use proxy for complex widgets
if widget_is_complex(source_widget):
    proxy = DragProxy(source_widget)
    use_proxy_drag(proxy)
else:
    use_direct_widget_drag(source_widget)
```

## Performance Benefits

### Without DragProxy (Traditional Approach)
```python
# Move actual widget during drag
def on_mouse_move(pos):
    widget.move(pos)  # Triggers full widget repaint
    widget.update()   # Repaints all child widgets
    # Result: Complex repainting on every mouse move
```

### With DragProxy (Optimized Approach)
```python
# Move lightweight screenshot during drag
def on_mouse_move(pos):
    proxy.update_position(pos)  # Only moves pixmap
    # Result: Minimal drawing operations
```

**Performance Improvement:** 10-50x faster drag operations for complex widgets with many child elements.

## Integration Points

### TearableTabWidget Integration
TearableTabWidget uses DragProxy automatically for tab detachment operations:
```python
# Proxy is created during tab drag initiation
self._drag_proxy = DragProxy(detached_container)
self._drag_proxy.show_proxy(mouse_pos)
```

### DockingManager Coordination
DockingManager coordinates with DragProxy for optimal drag performance across the entire docking system.

## Screenshot Capture

### Capture Quality
- Uses Qt's `widget.grab()` method for high-quality screenshot capture
- Includes all child widgets and their current state
- Preserves widget styling, shadows, and visual effects
- Captures at current device pixel ratio for sharp display

### Capture Timing
- Screenshot is captured once at proxy creation
- Can be refreshed manually if widget appearance changes
- Capture occurs only when source widget is visible
- Failed captures result in empty proxy (graceful degradation)

## Memory Management

### Pixmap Storage
- Single QPixmap stores the widget screenshot
- Pixmap is automatically scaled for device pixel ratio
- Memory usage proportional to widget size
- Pixmap is freed automatically on cleanup

### Resource Cleanup
```python
# Proper cleanup sequence
proxy.hide_proxy()    # Hide visual representation
proxy.cleanup()       # Free resources
proxy = None          # Release reference
```

## Best Practices

1. **Create Just Before Drag**: Create proxy immediately before drag starts to capture current state
2. **Always Cleanup**: Call `cleanup()` when drag operation completes
3. **Use for Complex Widgets**: Most beneficial for widgets with complex child hierarchies
4. **Set Appropriate Opacity**: 0.7-0.8 opacity provides good visual feedback
5. **Handle Failed Captures**: Check if proxy creation succeeded before using

## Advanced Usage

### Custom Proxy Appearance
```python
# Create proxy with custom modifications
proxy = DragProxy(source_widget)

# Customize appearance
proxy.set_opacity(0.5)
proxy.resize(source_widget.size() * 0.8)  # Slightly smaller

# Custom positioning offset
offset = QPoint(10, 10)
proxy.show_proxy(mouse_pos + offset)
```

### Performance Monitoring
```python
# Monitor proxy performance
with performance_monitor.context_timer("drag_proxy_creation"):
    proxy = DragProxy(complex_widget)

with performance_monitor.context_timer("drag_proxy_movement"):
    proxy.update_position(new_pos)
```

## Platform Considerations

### Windows
- Native shadow effects are preserved in screenshots
- High DPI scaling is handled automatically
- Window layering works correctly with stay-on-top flag

### Cross-Platform
- Screenshot quality may vary between platforms
- Transparency support depends on desktop composition
- Performance characteristics may differ based on graphics acceleration

## Notes

- Proxy widgets don't receive mouse events - they're purely visual
- Screenshot capture may fail for hidden or minimized widgets
- Proxy positioning uses global screen coordinates
- Memory usage is proportional to source widget size and complexity
- Multiple proxies can exist simultaneously for multi-widget drag operations