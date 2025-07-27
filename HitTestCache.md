# HitTestCache API

[← Back to Home](Home)

Performance optimization system for overlay hit-testing during drag operations.

## Overview

HitTestCache provides high-performance caching for drag-and-drop operations by pre-calculating widget geometries and drop target information. This dramatically reduces CPU usage during drag operations by avoiding repeated calculations and widget traversals.

## Data Classes

### CachedDropTarget
```python
@dataclass
class CachedDropTarget:
    widget: QWidget
    target_type: str
    parent_container: Optional[QWidget] = None
    tab_index: int = -1
    z_order: int = 0
```
Cached information about a potential drop target.

**Properties:**
- `widget: QWidget` - The target widget
- `target_type: str` - Type of target: "widget", "container", or "tab_widget"
- `parent_container: Optional[QWidget]` - Parent container if applicable
- `tab_index: int` - Tab index for tab targets (-1 if not applicable)
- `z_order: int` - Z-order for layering priority
- `global_rect` *(property)* - Dynamically calculated global rectangle

### CachedTabBarInfo
```python
@dataclass
class CachedTabBarInfo:
    tab_widget: QTabWidget
    container: QWidget
```
Cached information about tab bars for fast hit-testing.

**Properties:**
- `tab_widget: QTabWidget` - The tab widget instance
- `container: QWidget` - Parent container
- `tab_bar_rect` *(property)* - Dynamically calculated tab bar rectangle

## Constructor

```python
def __init__(self)
```
Initializes a new HitTestCache with empty caches and invalid state.

**Parameters:** None

## Cache Management

### build_cache()
```python
def build_cache(self, window_stack: List[QWidget], dock_containers: List[QWidget])
```
Builds the cache by analyzing all visible windows and containers.

**Parameters:**
- `window_stack: List[QWidget]` - List of top-level windows in stacking order (last = topmost)
- `dock_containers: List[QWidget]` - List of dock container widgets

**Returns:** None

### invalidate()
```python
def invalidate(self)
```
Invalidates the cache, forcing a rebuild on next hit test. Call when layout changes.

**Parameters:** None  
**Returns:** None

### is_cache_valid()
```python
def is_cache_valid(self) -> bool
```
Returns whether the cache is currently valid.

**Parameters:** None  
**Returns:** `bool` - True if cache is valid, False otherwise

## Hit Testing

### find_drop_target_at_position()
```python
def find_drop_target_at_position(self, global_pos: QPoint, excluded_widget=None) -> Optional[CachedDropTarget]
```
Fast lookup of drop target at position using cached data. Returns target with highest z-order, then most specific (smallest area).

**Parameters:**
- `global_pos: QPoint` - Global screen position to test
- `excluded_widget` *(optional, default=None)* - Widget to exclude to prevent self-docking

**Returns:** `Optional[CachedDropTarget]` - Best matching drop target or None

### find_window_at_position()
```python
def find_window_at_position(self, global_pos: QPoint, excluded_widget=None) -> Optional[QWidget]
```
Fast lookup of top-level window at position using cached rectangles. Respects z-order by checking windows from top to bottom.

**Parameters:**
- `global_pos: QPoint` - Global screen position to test
- `excluded_widget` *(optional, default=None)* - Widget to exclude from search

**Returns:** `Optional[QWidget]` - Top-most window at position or None

### find_tab_bar_at_position()
```python
def find_tab_bar_at_position(self, global_pos: QPoint) -> Optional[CachedTabBarInfo]
```
Fast lookup of tab bar at position for tab insertion operations.

**Parameters:**
- `global_pos: QPoint` - Global screen position to test

**Returns:** `Optional[CachedTabBarInfo]` - Tab bar info at position or None

## Drag Operation State

### set_drag_operation_state()
```python
def set_drag_operation_state(self, in_drag: bool)
```
Sets the drag operation state and manages related cache optimizations.

**Parameters:**
- `in_drag: bool` - True if drag operation is active, False otherwise

**Returns:** None

### update_window_coordinates()
```python
def update_window_coordinates(self, window: QWidget) -> bool
```
Updates cached window coordinates during drag operations for performance.

**Parameters:**
- `window: QWidget` - Window whose coordinates need updating

**Returns:** `bool` - True if update was successful, False otherwise

## Performance Features

### Position Caching
- Caches last mouse position and hit result for micro-optimizations
- Reuses results when mouse hasn't moved significantly (3 pixel threshold)
- Avoids repeated calculations for small mouse movements

### Z-Order Optimization
- Respects window stacking order for accurate hit testing
- Prioritizes higher z-order windows and more specific targets
- Handles overlapping windows correctly

### Dynamic Coordinate Calculation
- Widget rectangles calculated dynamically to avoid stale coordinates
- Bounds validation prevents invalid rectangle calculations
- Graceful handling of deleted or invalid widgets

## Target Priority System

Targets are prioritized by:
1. **Target Type**: widget > tab_widget > container
2. **Z-Order**: Higher z-order windows preferred
3. **Specificity**: Smaller area targets preferred (more specific)

## Usage Example

```python
# Initialize cache
cache = HitTestCache()

# Build cache with current windows
cache.build_cache(window_stack, dock_containers)

# Set drag operation active
cache.set_drag_operation_state(True)

# Find drop target during drag
target = cache.find_drop_target_at_position(global_mouse_pos, dragged_widget)
if target:
    print(f"Found {target.target_type} target: {target.widget}")

# Update window position during drag
cache.update_window_coordinates(moving_window)

# End drag operation
cache.set_drag_operation_state(False)
```

## Performance Benefits

- **Reduced CPU Usage**: Avoids repeated widget traversals during drag
- **Fast Lookups**: O(1) to O(n) hit testing vs O(n²) without cache
- **Memory Efficient**: Only caches essential geometric data
- **Smart Invalidation**: Cache rebuilt only when layout changes
- **Micro-Optimizations**: Position caching for rapid mouse movements

## Usage Notes

- Cache must be rebuilt when layout changes (call `invalidate()`)
- All coordinates are in global screen space
- Cache is automatically invalidated when drag operations end
- Thread-safe for read operations (single-threaded write operations)
- Handles edge cases like deleted widgets and invalid coordinates gracefully