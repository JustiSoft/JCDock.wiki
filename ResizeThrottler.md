# ResizeThrottler API

[← Back to Home](Home)

Throttles resize operations to improve performance during rapid mouse movements by batching multiple resize requests into single geometry updates at approximately 60fps (16ms intervals).

## Overview

ResizeThrottler is a performance optimization utility that prevents excessive geometry updates during resize operations. Instead of applying every mouse movement immediately, it batches resize requests and applies them at a controlled rate, resulting in smoother performance and reduced system load during intensive resize operations.

## Constructor

```python
def __init__(self, widget: QWidget, interval_ms: int = 16)
```
Creates a new ResizeThrottler for the specified widget.

**Parameters:**
- `widget: QWidget` - Widget being resized
- `interval_ms: int` *(optional, default=16)* - Throttling interval in milliseconds (16ms ≈ 60fps)

**Default Performance:** 60fps update rate provides smooth visual feedback while limiting system overhead.

## Core Methods

### request_resize()
```python
def request_resize(self, new_geometry: QRect)
```
Requests a resize operation that will be throttled and applied after the configured interval.

**Parameters:**
- `new_geometry: QRect` - Requested geometry for the widget

**Returns:** None

**Behavior:**
- Stores the geometry request
- Starts/resets throttling timer
- Multiple rapid requests are batched into single update

### flush_pending()
```python
def flush_pending(self)
```
Immediately applies any pending resize operation, bypassing the throttling timer.

**Parameters:** None  
**Returns:** None

**Usage:** Call this to ensure final geometry is applied immediately when resize operation completes.

### cancel_pending()
```python
def cancel_pending(self)
```
Cancels any pending resize operation without applying it.

**Parameters:** None  
**Returns:** None

**Usage:** Call this to abort resize operations cleanly.

## Configuration Methods

### set_performance_monitor()
```python
def set_performance_monitor(self, monitor)
```
Sets reference to performance monitor for throttling statistics tracking.

**Parameters:**
- `monitor` - PerformanceMonitor instance for statistics collection

**Returns:** None

**Benefits:** Enables tracking of resize request counts and throttling effectiveness.

### set_geometry_callback()
```python
def set_geometry_callback(self, callback: Callable[[QRect], None])
```
Sets callback function to execute when geometry is actually applied.

**Parameters:**
- `callback: Callable[[QRect], None]` - Function to call with the final geometry

**Returns:** None

**Usage:** Allows custom handling of geometry application beyond simple `setGeometry()`.

### set_throttling_interval()
```python
def set_throttling_interval(self, interval_ms: int)
```
Changes the throttling interval dynamically.

**Parameters:**
- `interval_ms: int` - New throttling interval in milliseconds

**Returns:** None

**Performance Presets:**
- **16ms (60fps)**: Smooth performance, standard default
- **33ms (30fps)**: Reduced CPU usage, still smooth
- **50ms (20fps)**: Minimal CPU usage, noticeable but acceptable

## Status Methods

### has_pending_resize()
```python
def has_pending_resize(self) -> bool
```
Checks if there is a pending resize operation waiting to be applied.

**Parameters:** None  
**Returns:** `bool` - True if resize is pending, False otherwise

### get_pending_geometry()
```python
def get_pending_geometry(self) -> Optional[QRect]
```
Gets the current pending geometry without applying it.

**Parameters:** None  
**Returns:** `Optional[QRect]` - Pending geometry or None if no operation is pending

## Cleanup Methods

### cleanup()
```python
def cleanup(self)
```
Cleans up timer resources and applies any final pending geometry.

**Parameters:** None  
**Returns:** None

**Important:** Always call this when the throttler is no longer needed to prevent resource leaks.

## Usage Examples

### Basic Resize Throttling
```python
from JCDock.utils.resize_throttler import ResizeThrottler

# Create throttler for a widget
throttler = ResizeThrottler(widget, interval_ms=16)  # 60fps

# During mouse movement (rapid calls)
def on_mouse_move(new_geometry):
    # This will be throttled automatically
    throttler.request_resize(new_geometry)

# When resize operation completes
throttler.flush_pending()  # Apply final geometry immediately
throttler.cleanup()        # Clean up resources
```

### With Performance Monitoring
```python
# Enable performance tracking
throttler.set_performance_monitor(performance_monitor)

# During resize operation
for geometry in rapid_geometry_changes:
    throttler.request_resize(geometry)
    # Performance monitor tracks request counts

# Check throttling effectiveness
stats = performance_monitor.get_comprehensive_stats()
requests = stats['counters']['resize_requests']
actual_updates = stats['counters']['geometry_updates']
print(f"Throttled {requests} requests into {actual_updates} updates")
```

### Custom Geometry Application
```python
# Custom callback for geometry application
def apply_with_validation(geometry):
    # Custom validation logic
    validated_geometry = validate_geometry_constraints(geometry)
    widget.setGeometry(validated_geometry)
    update_layout_model(widget, validated_geometry)

throttler.set_geometry_callback(apply_with_validation)

# Geometry will be applied through custom callback
throttler.request_resize(new_geometry)
```

### Dynamic Performance Adjustment
```python
# Adjust throttling based on system performance
def adjust_throttling_for_performance():
    if system_under_load():
        throttler.set_throttling_interval(33)  # 30fps - reduce load
    else:
        throttler.set_throttling_interval(16)  # 60fps - smooth operation

# Monitor and adjust during operation
adjust_throttling_for_performance()
```

## Performance Benefits

### Without Throttling
```python
# Every mouse move triggers immediate geometry update
def on_mouse_move(event):
    new_geometry = calculate_geometry(event.pos())
    widget.setGeometry(new_geometry)  # Expensive system call
    # Result: 100+ geometry updates per second during fast mouse movement
```

### With Throttling
```python
# Mouse moves are batched and applied at controlled rate
def on_mouse_move(event):
    new_geometry = calculate_geometry(event.pos())
    throttler.request_resize(new_geometry)  # Lightweight request
    # Result: Maximum 60 geometry updates per second
```

**Typical Performance Improvement:** 2-5x reduction in geometry update calls during rapid resize operations.

## Integration Points

### DockContainer Integration
DockContainer uses ResizeThrottler automatically for all resize operations:
```python
# Throttler is created per container
self._resize_throttler = ResizeThrottler(self, interval_ms=16)
self._resize_throttler.set_performance_monitor(self.manager.performance_monitor)
```

### ResizeGestureManager Coordination
ResizeGestureManager works with ResizeThrottler to provide smooth gesture-based resizing with optimal performance.

## Timer Management

### Internal Timer Behavior
- **Timer Type**: QTimer for precise, non-blocking operation
- **Single Shot**: Each request resets the timer (only final geometry in burst is applied)
- **Thread Safe**: Timer operations are handled on the main Qt thread
- **Resource Management**: Timer is properly cleaned up on destruction

### Timer States
1. **Idle**: No pending operations, timer is stopped
2. **Pending**: Geometry request received, timer is running
3. **Applying**: Timer fired, geometry is being applied
4. **Flushing**: Manual flush requested, bypassing timer

## Best Practices

1. **Use Standard Interval**: 16ms (60fps) provides good balance of smoothness and performance
2. **Flush on Completion**: Always call `flush_pending()` when resize operations complete
3. **Clean Up Resources**: Call `cleanup()` when throttler is no longer needed
4. **Monitor Performance**: Use performance monitoring to validate throttling effectiveness
5. **Adjust for System Load**: Consider longer intervals on resource-constrained systems

## Advanced Configuration

### Performance Presets
```python
# Ultra-smooth (high CPU usage)
throttler = ResizeThrottler(widget, interval_ms=8)   # 125fps

# Standard smooth (balanced)
throttler = ResizeThrottler(widget, interval_ms=16)  # 60fps

# Power saving (low CPU usage)
throttler = ResizeThrottler(widget, interval_ms=33)  # 30fps

# Minimal updates (very low CPU usage)
throttler = ResizeThrottler(widget, interval_ms=50)  # 20fps
```

## Notes

- Throttling only affects the rate of geometry application, not geometry calculation
- Final geometry is always applied when `flush_pending()` is called
- Timer precision depends on system timer resolution (typically 1-16ms on modern systems)
- Throttling is most beneficial during rapid, continuous resize operations
- Single resize requests are applied immediately if no other requests are pending