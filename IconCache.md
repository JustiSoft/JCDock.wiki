# IconCache API

[← Back to Home](Home)

LRU cache system for icon rendering performance optimization.

## Overview

IconCache implements a Least Recently Used (LRU) caching system for icons used throughout the docking interface, improving rendering performance by avoiding repeated icon generation. It provides static methods for creating commonly used control icons with automatic caching.

## Icon Generation Methods

### get_control_icon()
```python
@staticmethod
@lru_cache(maxsize=50)
def get_control_icon(icon_type: str, color_hex: str = "#303030", size: int = 24) -> QIcon
```
Creates and caches window control icons (minimize, maximize, restore, close).

**Parameters:**
- `icon_type: str` - Type of icon: "minimize", "maximize", "restore", or "close"
- `color_hex: str` *(optional, default="#303030")* - Hex color string for the icon
- `size: int` *(optional, default=24)* - Size of the icon in pixels

**Returns:** `QIcon` - Cached or newly created icon

**Usage Example:**
```python
# Get a minimize icon with default settings
minimize_icon = IconCache.get_control_icon("minimize")

# Get a red close icon with custom size
close_icon = IconCache.get_control_icon("close", "#FF0000", 32)
```

### get_corner_button_icon()
```python
@staticmethod
@lru_cache(maxsize=50)
def get_corner_button_icon(icon_type: str, color_hex: str = "#303030", size: int = 18) -> QIcon
```
Creates and caches corner button icons for tab widgets.

**Parameters:**
- `icon_type: str` - Type of icon: "restore" or "close"
- `color_hex: str` *(optional, default="#303030")* - Hex color string for the icon
- `size: int` *(optional, default=18)* - Size of the icon in pixels

**Returns:** `QIcon` - Cached or newly created icon

**Usage Example:**
```python
# Get corner button icons for tab widgets
restore_icon = IconCache.get_corner_button_icon("restore")
close_icon = IconCache.get_corner_button_icon("close", "#606060")
```

## Cache Management

### clear_cache()
```python
@staticmethod
def clear_cache()
```
Clears the icon cache to free memory. Useful for memory management in long-running applications.

**Parameters:** None  
**Returns:** None

**Usage Example:**
```python
# Clear cache to free memory
IconCache.clear_cache()
```

### cache_info()
```python
@staticmethod
def cache_info()
```
Returns cache statistics for monitoring purposes.

**Parameters:** None  
**Returns:** `dict` - Cache statistics for both icon types

**Usage Example:**
```python
# Get cache statistics
stats = IconCache.cache_info()
print(f"Control icons: {stats['control_icons']}")
print(f"Corner button icons: {stats['corner_button_icons']}")
```

## Supported Icon Types

### Control Icons
- **"minimize"** - Horizontal line icon for window minimize
- **"maximize"** - Square outline icon for window maximize  
- **"restore"** - Overlapped squares icon for window restore
- **"close"** - X-shaped icon for window close

### Corner Button Icons
- **"restore"** - Smaller version of restore icon for tab widgets
- **"close"** - Smaller version of close icon for tab widgets

## Cache Configuration

- **Maximum Size**: 50 entries per icon type (control and corner button)
- **Eviction Policy**: Least Recently Used (LRU)
- **Cache Key**: Combination of icon_type, color_hex, and size
- **Thread Safety**: Safe for concurrent access from multiple threads

## Performance Benefits

- **Reduced Rendering**: Icons are generated once and reused
- **Memory Efficient**: LRU eviction prevents unlimited growth
- **Fast Lookup**: O(1) cache access for existing icons
- **Automatic Management**: No manual cache management required

## Usage Notes

- Icons are cached based on exact parameter combinations
- Changing any parameter (type, color, size) creates a new cache entry
- Cache is automatically managed by Python's `@lru_cache` decorator
- All methods are static - no instance creation required