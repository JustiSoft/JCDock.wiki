# ResizeCache API

[← Back to Home](Home)

Caching system for resize operations that eliminates expensive screen geometry queries and constraint calculations during mouse move events, providing significant performance improvements for resize operations.

## Overview

ResizeCache is a performance optimization utility that caches resize constraints and screen geometry information at the beginning of resize operations. This eliminates the need for repeated expensive system calls during mouse movement, resulting in smoother and more responsive resize gestures.

## Constructor

```python
def __init__(self)
```
Creates a new ResizeCache with empty constraint cache.

**Parameters:** None

**Initialization:**
- Initializes empty constraint cache
- Sets up screen validation tracking
- Configures edge detection caching with 3-pixel threshold
- Prepares performance monitoring integration

## Core Methods

### cache_resize_constraints()
```python
def cache_resize_constraints(self, widget: QWidget, has_shadow: bool = False, blur_radius: int = 0) -> ResizeConstraints
```
Caches all resize constraints at the start of a resize operation to eliminate expensive recalculations during mouse moves.

**Parameters:**
- `widget: QWidget` - The widget being resized
- `has_shadow: bool` *(optional, default=False)* - Ignored, kept for compatibility  
- `blur_radius: int` *(optional, default=0)* - Ignored, kept for compatibility

**Returns:** `ResizeConstraints` - Cached constraint data including min dimensions and screen geometry

**Performance:** This method performs the expensive queries once and caches results for the entire resize operation.

### apply_constraints_to_geometry()
```python
def apply_constraints_to_geometry(self, new_geometry: QRect, resize_edge: str) -> QRect
```
Applies cached resize constraints to a proposed geometry without performing expensive queries.

**Parameters:**
- `new_geometry: QRect` - The proposed new geometry
- `resize_edge: str` - The edge being resized ("left", "right", "top", "bottom", "top-left", etc.)

**Returns:** `QRect` - Constrained geometry that respects minimum sizes and screen boundaries

**Performance:** Uses cached data to avoid system calls during mouse movement.

### validate_cached_screen()
```python
def validate_cached_screen(self, widget: QWidget) -> bool
```
Validates that cached screen information is still accurate for the given widget.

**Parameters:**
- `widget: QWidget` - Widget to validate screen information for

**Returns:** `bool` - True if cached screen is still valid, False if recaching is needed

**Usage:** Call this to determine if cache invalidation is necessary due to monitor changes.

## Edge Detection Caching

### cache_edge_detection()
```python
def cache_edge_detection(self, position: QPoint, edge: str)
```
Caches edge detection results to avoid repeated calculations for nearby mouse positions.

**Parameters:**
- `position: QPoint` - Mouse position where edge was detected
- `edge: str` - The detected edge type

**Returns:** None

**Threshold:** Uses 3-pixel threshold - positions within 3 pixels use cached result.

### get_cached_edge()
```python
def get_cached_edge(self, position: QPoint) -> Optional[str]
```
Retrieves cached edge detection result if position is within threshold.

**Parameters:**
- `position: QPoint` - Current mouse position

**Returns:** `Optional[str]` - Cached edge type or None if no valid cache

## Performance Integration

### set_performance_monitor()
```python
def set_performance_monitor(self, monitor)
```
Sets reference to performance monitor for cache statistics tracking.

**Parameters:**
- `monitor` - PerformanceMonitor instance for statistics collection

**Returns:** None

**Benefits:** Enables tracking of cache hit rates and performance improvements.

## Utility Methods

### clear_cache()
```python
def clear_cache(self)
```
Clears all cached constraint and edge detection data.

**Parameters:** None  
**Returns:** None

**Usage:** Call when resize operation completes or widget context changes significantly.

### is_cache_valid()
```python
def is_cache_valid(self) -> bool
```
Checks if the current constraint cache is valid and ready for use.

**Parameters:** None  
**Returns:** `bool` - True if cache contains valid constraint data

## Data Classes

### ResizeConstraints
```python
@dataclass
class ResizeConstraints:
    min_width: int
    min_height: int
    screen_geometry: QRect
    desktop_geometry: QRect
```

Contains all cached resize constraint information:
- **min_width/min_height**: Widget minimum size constraints
- **screen_geometry**: Available screen area (excluding taskbars)
- **desktop_geometry**: Full desktop area across all monitors

## Usage Examples

### Basic Resize Caching
```python
from JCDock.utils.resize_cache import ResizeCache

# Create cache instance
cache = ResizeCache()

# At start of resize operation
constraints = cache.cache_resize_constraints(widget)

# During mouse movement (fast operation using cached data)
constrained_rect = cache.apply_constraints_to_geometry(new_geometry, "right")
widget.setGeometry(constrained_rect)

# Clean up when resize completes
cache.clear_cache()
```

### With Performance Monitoring
```python
# Enable performance tracking
cache.set_performance_monitor(performance_monitor)

# Cache constraints (expensive operation - done once)
constraints = cache.cache_resize_constraints(widget)

# Multiple constraint applications (fast - uses cache)
for new_geo in proposed_geometries:
    final_geo = cache.apply_constraints_to_geometry(new_geo, resize_edge)
    # Performance monitor tracks cache hits
```

### Edge Detection Optimization
```python
# Cache edge detection result
cache.cache_edge_detection(mouse_pos, "right")

# Later, for nearby positions (within 3 pixels)
cached_edge = cache.get_cached_edge(nearby_pos)
if cached_edge:
    # Use cached result - no expensive edge calculation needed
    handle_edge_resize(cached_edge)
```

## Multi-Monitor Support

ResizeCache fully supports multi-monitor setups:

- **Screen validation**: Detects when widgets move between monitors
- **Cross-monitor constraints**: Handles resizing across monitor boundaries  
- **Desktop geometry**: Tracks full multi-monitor desktop area
- **Automatic invalidation**: Clears cache when monitor configuration changes

## Performance Benefits

### Before ResizeCache
```python
# Expensive operations on every mouse move:
screen = QApplication.screenAt(widget.pos())
available_geometry = screen.availableGeometry()
min_size = widget.minimumSize()
# ... constraint calculations ...
```

### After ResizeCache
```python
# Expensive operations done once:
constraints = cache.cache_resize_constraints(widget)

# Fast operations during mouse movement:
constrained_rect = cache.apply_constraints_to_geometry(new_rect, edge)
```

**Typical Performance Improvement:** 5-10x faster mouse movement handling during resize operations.

## Integration Points

### DockContainer Integration
DockContainer automatically uses ResizeCache for all resize operations:
```python
# ResizeCache is created per container
self._resize_cache = ResizeCache()
self._resize_cache.set_performance_monitor(self.manager.performance_monitor)
```

### ResizeGestureManager Integration  
ResizeGestureManager coordinates with ResizeCache for optimal performance during gesture-based resizing.

## Best Practices  

1. **Cache Early**: Call `cache_resize_constraints()` at the start of resize operations
2. **Clear When Done**: Call `clear_cache()` when resize operations complete
3. **Validate Monitors**: Use `validate_cached_screen()` for long-running operations
4. **Monitor Performance**: Enable performance monitoring to track cache effectiveness
5. **Edge Threshold**: Trust the 3-pixel edge detection threshold for smooth operation

## Notes

- Cache is invalidated automatically when screen configuration changes
- Edge detection caching reduces cursor flicker during resize operations  
- All geometry calculations respect Qt's coordinate system and DPI scaling
- Performance monitoring integration provides detailed cache hit/miss statistics
- Multi-monitor support handles complex desktop configurations seamlessly