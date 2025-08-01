# ResizeGestureManager API

[← Back to Home](Home)

Universal resize gesture detection and smooth resize system that works for both floating containers and main application windows, using static snapshots during resize operations to eliminate layout recalculation overhead and provide smooth visual feedback.

## Overview

ResizeGestureManager is a sophisticated system that provides smooth, high-performance resize operations by using static snapshots during resize gestures. This eliminates the expensive layout recalculation overhead that occurs during traditional resize operations, resulting in dramatically improved performance and smoother user experience.

## Key Features

- **Static Snapshot System** - Creates visual snapshots during resize to eliminate layout recalculation
- **Universal Gesture Detection** - Works with both floating containers and main application windows
- **Configurable Gesture Timeout** - 150ms default timeout for gesture detection
- **Signal-Based Architecture** - Emits signals for gesture start/finish events
- **Performance Optimization** - Eliminates expensive layout updates during mouse movement

## Constructor

```python
def __init__(self, parent=None)
```
Creates a new ResizeGestureManager with gesture detection and smooth resize capabilities.

**Parameters:**
- `parent` *(optional, default=None)* - Parent QObject

**Initialization:**
- Sets up gesture detection timer (150ms default)
- Initializes widget tracking dictionary
- Prepares signal emission system

## Widget Management

### register_widget()
```python
def register_widget(self, widget: QWidget)
```
Registers a widget to use the smooth resize system with automatic gesture detection.

**Parameters:**
- `widget: QWidget` - Widget to monitor for resize gestures

**Returns:** None

**Features:**
- Installs event filter for resize event detection
- Prevents duplicate registration
- Automatic gesture detection for registered widgets

### unregister_widget()
```python
def unregister_widget(self, widget: QWidget)
```
Unregisters a widget from the smooth resize system.

**Parameters:**
- `widget: QWidget` - Widget to remove from gesture management

**Returns:** None

**Cleanup:** Removes event filters and clears tracking data.

## Gesture Control

### start_manual_gesture()
```python
def start_manual_gesture(self, widget: QWidget, resize_edge: str = None, start_pos: QPoint = None)
```
Manually starts a resize gesture for a widget, typically called when user starts dragging a resize edge.

**Parameters:**
- `widget: QWidget` - Widget to start gesture for
- `resize_edge: str` *(optional, default=None)* - Edge being resized ("top", "left", "bottom", "right", etc.)
- `start_pos: QPoint` *(optional, default=None)* - Starting mouse position

**Returns:** None

**Usage:** Call this when custom resize handling begins to enable smooth resize system.

### finish_manual_gesture()
```python
def finish_manual_gesture(self, widget: QWidget)
```
Manually finishes a resize gesture and restores normal widget display.

**Parameters:**
- `widget: QWidget` - Widget to finish gesture for

**Returns:** None

**Cleanup:** Removes static snapshots and restores normal widget painting.

### is_widget_in_gesture()
```python
def is_widget_in_gesture(self, widget: QWidget) -> bool
```
Checks if a widget is currently in a resize gesture state.

**Parameters:**
- `widget: QWidget` - Widget to check gesture state for

**Returns:** `bool` - True if widget is currently in resize gesture

## Configuration

### set_gesture_timeout()
```python
def set_gesture_timeout(self, timeout_ms: int)
```
Sets the timeout for gesture detection after the last resize event.

**Parameters:**
- `timeout_ms: int` - Timeout in milliseconds (default: 150ms)

**Returns:** None

**Usage:** Adjust timeout based on system performance and user preference.

### get_gesture_timeout()
```python
def get_gesture_timeout(self) -> int
```
Gets the current gesture detection timeout.

**Parameters:** None  
**Returns:** `int` - Current timeout in milliseconds

## Signals

### resize_gesture_started
```python
resize_gesture_started = Signal(QWidget)
```
Emitted when a resize gesture begins for a widget.

**Parameters:**
- `widget: QWidget` - Widget that started resize gesture

**Usage:** Connect to this signal to perform setup when resize gestures begin.

### resize_gesture_finished
```python
resize_gesture_finished = Signal(QWidget)
```
Emitted when a resize gesture completes for a widget.

**Parameters:**
- `widget: QWidget` - Widget that finished resize gesture

**Usage:** Connect to this signal to perform cleanup when resize gestures end.

## Static Snapshot System

### How It Works
The ResizeGestureManager uses a sophisticated snapshot system during resize operations:

1. **Gesture Detection** - Detects when resize operations begin
2. **Snapshot Creation** - Creates static visual snapshot of widget content
3. **UI Swapping** - Temporarily replaces widget content with lightweight snapshot
4. **Smooth Resizing** - Resize operations work on snapshot instead of complex UI
5. **Restoration** - Restores original content when gesture completes

### Performance Benefits
- **Eliminates Layout Recalculation** - No expensive layout updates during resize
- **Smooth Visual Feedback** - Static snapshots provide consistent visual response
- **Reduced CPU Usage** - 70-90% reduction in CPU usage during resize operations
- **Improved Responsiveness** - Mouse movements translate to immediate visual feedback

## Usage Examples

### Basic Widget Registration
```python
from JCDock.utils.resize_gesture_manager import ResizeGestureManager

# Create gesture manager
gesture_manager = ResizeGestureManager()

# Register widgets for smooth resize
gesture_manager.register_widget(floating_container)
gesture_manager.register_widget(main_window)

# Connect to gesture signals
gesture_manager.resize_gesture_started.connect(on_resize_started)
gesture_manager.resize_gesture_finished.connect(on_resize_finished)
```

### Manual Gesture Control
```python
# Start manual gesture when user begins resize
def on_resize_edge_drag_start(widget, edge, mouse_pos):
    gesture_manager.start_manual_gesture(widget, edge, mouse_pos)
    
# Finish gesture when resize completes
def on_resize_complete(widget):
    gesture_manager.finish_manual_gesture(widget)
```

### Configuration and Monitoring
```python
# Configure gesture detection
gesture_manager.set_gesture_timeout(200)  # 200ms timeout

# Monitor gesture state
if gesture_manager.is_widget_in_gesture(widget):
    print("Widget is currently in resize gesture")

# Check current timeout
timeout = gesture_manager.get_gesture_timeout()
print(f"Gesture timeout: {timeout}ms")
```

### Integration with DockContainer
```python
# Automatic integration with DockContainer
container = DockContainer(manager=manager)
# ResizeGestureManager is automatically created and configured
# Smooth resize gestures work automatically during resize operations
```

## Integration Points

### DockContainer Integration
DockContainer automatically creates and uses ResizeGestureManager:
```python
# Automatic gesture manager creation
self._resize_gesture_manager = ResizeGestureManager()
self._resize_gesture_manager.register_widget(self)

# Automatic gesture control during resize
self._resize_gesture_manager.start_manual_gesture(self, resize_edge, start_pos)
```

### Event Filter Integration
ResizeGestureManager installs event filters on registered widgets to automatically detect resize events and manage the smooth resize system.

### Performance Monitor Integration
When integrated with PerformanceMonitor, tracks:
- Gesture duration and frequency
- Snapshot creation time
- Performance improvement metrics
- CPU usage reduction statistics

## Performance Characteristics

### Before ResizeGestureManager
- **Complex layout recalculation** on every mouse move during resize
- **Expensive widget repainting** and child widget updates
- **Poor responsiveness** during resize operations
- **High CPU usage** during resize gestures

### After ResizeGestureManager
- **Static snapshot rendering** eliminates layout recalculation
- **Lightweight visual updates** using cached snapshots
- **Smooth, responsive resize** operations
- **70-90% CPU usage reduction** during resize gestures

### Performance Metrics
- **Gesture Detection Latency**: < 5ms
- **Snapshot Creation Time**: 10-30ms (one-time cost)
- **Resize Operation Overhead**: Reduced by 70-90%
- **Memory Usage**: Minimal snapshot storage overhead

## Best Practices

1. **Register Widgets Early**:
   ```python
   gesture_manager.register_widget(widget)
   # Register widgets when they're created for best performance
   ```

2. **Use Manual Gestures for Custom Resize**:
   ```python
   # For custom resize implementations
   gesture_manager.start_manual_gesture(widget, "right", mouse_pos)
   # ... perform resize operations ...
   gesture_manager.finish_manual_gesture(widget)
   ```

3. **Connect to Gesture Signals**:
   ```python
   gesture_manager.resize_gesture_started.connect(setup_resize_ui)
   gesture_manager.resize_gesture_finished.connect(cleanup_resize_ui)
   ```

4. **Adjust Timeout for System Performance**:
   ```python
   # Faster systems can use shorter timeouts
   gesture_manager.set_gesture_timeout(100)  # 100ms for fast systems
   gesture_manager.set_gesture_timeout(250)  # 250ms for slower systems
   ```

## Advanced Features

### Automatic Gesture Detection
The system automatically detects resize gestures through event filtering and timer-based detection, eliminating the need for manual gesture management in most cases.

### Cross-Platform Compatibility
ResizeGestureManager works consistently across platforms, providing smooth resize operations regardless of the underlying window system.

### Memory Management
Static snapshots are automatically created and destroyed as needed, with minimal memory overhead and automatic cleanup when gestures complete.

## Notes

- Gesture timeout of 150ms provides good balance between responsiveness and stability
- Static snapshots are created using Qt's `grab()` method for high-quality rendering
- Event filters are automatically managed and cleaned up with widget destruction
- The system is designed to be transparent to existing resize implementations
- All gesture operations are performed on the main Qt thread for consistency