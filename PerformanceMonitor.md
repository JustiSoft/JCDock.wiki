# PerformanceMonitor API

[← Back to Home](Home)

Performance monitoring system for tracking timing, counts, and statistics for JCDock operations including drag operations and other performance-critical activities.

## Overview

PerformanceMonitor provides comprehensive performance monitoring capabilities for the JCDock framework. It tracks operation timing, maintains counters, and provides specialized statistics for different types of operations. The monitor can be enabled/disabled dynamically and provides both general and specialized performance metrics.

## Constructor

```python
def __init__(self)
```
Creates a new PerformanceMonitor with monitoring disabled by default.

**Parameters:** None

**Initialization:**
- Creates empty metrics and counter collections
- Sets enabled state to False (monitoring disabled)
- Prepares active metrics tracking dictionary

## Control Methods

### enable()
```python
def enable(self)
```
Enables performance monitoring. Must be called before metrics will be collected.

**Parameters:** None  
**Returns:** None

### disable()
```python
def disable(self)
```
Disables performance monitoring. No metrics will be collected while disabled.

**Parameters:** None  
**Returns:** None

## Timing Methods

### start_timing()
```python
def start_timing(self, name: str, metadata: Dict = None) -> str
```
Starts timing a performance metric with optional metadata.

**Parameters:**
- `name: str` - Name identifier for the metric
- `metadata: Dict` *(optional, default=None)* - Additional data to store with the metric

**Returns:** `str` - Unique identifier for this timing session (empty string if monitoring disabled)

### end_timing()
```python
def end_timing(self, metric_id: str)
```
Ends timing for a previously started performance metric.

**Parameters:**
- `metric_id: str` - Identifier returned by start_timing()

**Returns:** None

**Note:** Does nothing if monitoring is disabled or metric_id is invalid

### context_timer()
```python
def context_timer(self, name: str, metadata: Dict = None)
```
Context manager for timing operations. Automatically starts timing on enter and ends on exit.

**Parameters:**
- `name: str` - Name identifier for the metric
- `metadata: Dict` *(optional, default=None)* - Additional data to store with the metric

**Usage Example:**
```python
with monitor.context_timer("drag_operation", {"widget": "panel1"}):
    # Perform drag operation
    perform_drag()
```

## Counter Methods

### increment_counter()
```python
def increment_counter(self, name: str, amount: int = 1)
```
Increments a named performance counter.

**Parameters:**
- `name: str` - Counter name
- `amount: int` *(optional, default=1)* - Amount to increment by

**Returns:** None

## Statistics Methods

### get_drag_performance_stats()
```python
def get_drag_performance_stats(self) -> Dict
```
Returns performance statistics specific to drag operations.

**Parameters:** None  
**Returns:** `Dict` - Dictionary containing drag-specific performance metrics including:
- Total drag operations
- Average drag duration
- Drag operation counts by type
- Performance bottleneck identification

### get_cache_performance_stats()
```python
def get_cache_performance_stats(self) -> Dict
```
Returns performance statistics for caching operations.

**Parameters:** None  
**Returns:** `Dict` - Dictionary containing cache performance metrics including:
- Cache hit/miss ratios
- Cache lookup times
- Cache size statistics
- Cache efficiency metrics

### get_comprehensive_stats()
```python
def get_comprehensive_stats(self) -> Dict
```
Returns comprehensive performance statistics across all monitored operations.

**Parameters:** None  
**Returns:** `Dict` - Complete performance report including:
- All timing metrics
- All counter values
- Statistical analysis
- Performance trends

## Properties

### enabled
```python
@property
def enabled(self) -> bool
```
**Type:** `bool`  
**Read-only:** Current enabled state of the performance monitor

## Usage Examples

### Basic Timing
```python
from JCDock.utils import PerformanceMonitor

# Create and enable monitor
monitor = PerformanceMonitor()
monitor.enable()

# Time an operation
metric_id = monitor.start_timing("layout_render")
# ... perform layout rendering ...
monitor.end_timing(metric_id)

# Get statistics
stats = monitor.get_comprehensive_stats()
print(f"Layout render time: {stats['layout_render']['avg_duration']:.3f}s")
```

### Context Manager Usage  
```python
# Time with context manager
with monitor.context_timer("drag_operation", {"type": "tab_detach"}):
    manager.undock_widget(widget)
    
# Check drag performance
drag_stats = monitor.get_drag_performance_stats()
print(f"Total drags: {drag_stats['total_operations']}")
```

### Counter Tracking
```python
# Track operation counts
monitor.increment_counter("widget_activations")
monitor.increment_counter("layout_changes", 3)

# Get counter values
stats = monitor.get_comprehensive_stats()
print(f"Widget activations: {stats['counters']['widget_activations']}")
```

## Integration with DockingManager

The PerformanceMonitor integrates with DockingManager for automatic performance tracking:

```python
# Enable performance monitoring in manager
manager.enable_performance_monitoring()

# All docking operations are now monitored
manager.dock_widget(widget, container, "center")

# Get performance report
stats = manager.get_performance_stats()
```

## Performance Categories

The monitor tracks performance across several categories:

### Drag Operations
- Tab detachment timing
- Widget undocking duration  
- Drag proxy creation/destruction
- Overlay update frequency

### Layout Operations
- Layout rendering timing
- Splitter adjustments
- Container resizing
- Widget positioning

### Cache Operations
- Hit test cache performance
- Resize constraint caching
- Icon cache efficiency
- Screen geometry caching

## Best Practices

1. **Enable Only When Needed**: Performance monitoring adds overhead - enable only during development or troubleshooting
2. **Use Context Managers**: Prefer `context_timer()` for automatic cleanup
3. **Meaningful Names**: Use descriptive metric names for easier analysis
4. **Include Metadata**: Add relevant context to timing metrics
5. **Regular Analysis**: Review performance statistics periodically to identify bottlenecks

## Notes

- Performance monitoring is disabled by default to minimize overhead
- All timing uses `time.perf_counter()` for high-precision measurement
- Counters use `collections.defaultdict` for automatic initialization
- Context managers ensure proper cleanup even if exceptions occur
- Statistics methods return empty dictionaries when monitoring is disabled