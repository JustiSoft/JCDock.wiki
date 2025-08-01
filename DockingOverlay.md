# DockingOverlay

## Overview

The `DockingOverlay` provides visual drop zone indicators during drag-and-drop operations. It displays directional icons (top, left, bottom, right, center) and preview areas to show users where widgets can be docked within containers.

## Location

`src/JCDock/interaction/docking_overlay.py`

## Class Definition

```python
class DockingOverlay(QWidget):
    """
    Visual overlay widget showing dock zones and preview areas during drag operations.
    Displays directional icons and preview rectangles for drag-and-drop feedback.
    """
```

## Constructor

### `__init__(parent=None, icons=None, color="lightgray", style='cluster')`

Create a new docking overlay with customizable icons and styling.

**Parameters:**
- `parent` (QWidget, optional) - Parent widget to attach overlay to
- `icons` (list, optional) - List of icon names to display (defaults to all: ["top", "left", "bottom", "right", "center"])
- `color` (str, optional) - Background color for icons (defaults to "lightgray")
- `style` (str, optional) - Icon layout style: 'cluster' (centered) or 'spread' (edges)

**Initialization Features:**
- Transparent for mouse events (`WA_TransparentForMouseEvents`)
- Transparent background (`rgba(0, 0, 255, 0)`)
- 40px fixed size for all dock icons
- Preview overlay with blue highlighting (`rgba(0, 0, 255, 128)`)

## Icon System

### Dock Direction Icons

The overlay supports five directional dock icons:

| Icon | Symbol | Font Size | Description |
|------|--------|-----------|-------------|
| `top` | ⬒ | 24px | Dock to top edge |
| `left` | ◧ | 35px | Dock to left edge |
| `bottom` | ⬓ | 24px | Dock to bottom edge |
| `right` | ◨ | 35px | Dock to right edge |
| `center` | ⧉ | 20px | Dock as tab in center |

### Icon Properties

Each icon has consistent styling:
- **Size**: 40x40 pixels fixed dimensions
- **Background**: Customizable color with black border
- **Alignment**: Centered text alignment
- **Font**: Unicode symbols with varying sizes for visual balance
- **Mouse Events**: Transparent to allow interaction with underlying widgets

## Layout Styles

### Cluster Style (Default)

Icons are arranged in a tight cluster around the center:
- **Center Icon**: Positioned at overlay center
- **Directional Icons**: 5px spacing from center in respective directions
- **Compact Layout**: Minimizes visual space usage
- **Quick Access**: All options easily reachable

### Spread Style

Icons are distributed to overlay edges:
- **Edge Icons**: Positioned 10px from respective overlay edges
- **Center Icon**: Remains at overlay center
- **Wide Distribution**: Spans entire overlay area
- **Clear Zones**: Distinct visual separation of dock areas

## Core Methods

### Icon Positioning

#### `reposition_icons()`

Repositions dock icons based on current overlay size and style.

**Cluster Style Logic:**
```python
# Center-based positioning with 5px spacing
center_x = overlay_rect.center().x() - icon_size / 2
center_y = overlay_rect.center().y() - icon_size / 2

# Icons positioned relative to center
top_pos = (center_x, center_y - icon_size - spacing)
left_pos = (center_x - icon_size - spacing, center_y)
# ... etc
```

**Spread Style Logic:**
```python
# Edge-based positioning with 10px margins
top_pos = (center_x - icon_size / 2, 10)
left_pos = (10, center_y - icon_size / 2)
bottom_pos = (center_x - icon_size / 2, overlay_rect.bottom() - icon_size - 10)
# ... etc
```

### Drop Zone Detection

#### `get_dock_location(pos) -> str`

Determines which dock location corresponds to a given position.

**Parameters:**
- `pos` (QPoint) - Position to test for dock location

**Returns:**
- `str` - Dock location name ("top", "left", "bottom", "right", "center") or None

**Usage Example:**
```python
# Test if mouse position is over a dock icon
mouse_pos = self.mapFromGlobal(QCursor.pos())
dock_location = overlay.get_dock_location(mouse_pos)
if dock_location:
    print(f"Mouse over {dock_location} dock zone")
```

### Preview Management

#### `show_preview(location)`

Shows or hides the preview rectangle for a specific dock location.

**Parameters:**
- `location` (str) - Dock location to preview ("top", "left", etc.) or None to hide

**Preview Areas:**
- **Top**: Upper half of overlay area
- **Left**: Left half of overlay area  
- **Bottom**: Lower half of overlay area
- **Right**: Right half of overlay area
- **Center**: Full overlay area

**Visual Feedback:**
- Blue semi-transparent rectangle (`rgba(0, 0, 255, 128)`)
- Shows exactly where widget will be placed
- Hides when `location` is None
- Updates immediately on location change

**Usage Example:**
```python
# Show preview for top docking
overlay.show_preview("top")

# Hide preview
overlay.show_preview(None)
```

## Lifecycle Management

### `destroy_overlay()`

Comprehensive cleanup method ensuring complete overlay destruction.

**Cleanup Process:**
1. **Preview Overlay**: Hides, orphans, and schedules destruction
2. **Dock Icons**: Destroys all icon widgets individually
3. **Icon Dictionary**: Clears the dock_icons collection
4. **Widget Hierarchy**: Removes from parent and schedules deletion
5. **Visual Update**: Forces parent repaint to clear visual artifacts

**Error Handling:**
- Graceful handling of RuntimeError exceptions
- Safe parent geometry updates
- Proper Qt object lifecycle management

**Usage Example:**
```python
# Clean shutdown of overlay
overlay.destroy_overlay()
# overlay is now scheduled for deletion and should not be used
```

## Event Handling

### `resizeEvent(event)`

Handles overlay resizing by repositioning icons.

**Behavior:**
- Calls `reposition_icons()` to update icon positions
- Maintains proper icon spacing and alignment
- Ensures icons remain visible within overlay bounds
- Called automatically when parent widget resizes

## Integration with Drag System

### Hit-Test Integration

The overlay works with the hit-test system:
- Position-based dock location detection
- Integration with HitTestCache for performance
- Real-time feedback during drag operations

### OverlayManager Coordination

Lifecycle managed by OverlayManager:
- Creation during drag operations
- Cleanup after drag completion
- Orphaned overlay detection and removal
- Memory leak prevention

### Visual Feedback Pipeline

1. **Drag Start**: Overlay created and positioned over drop target
2. **Mouse Movement**: Preview updates based on cursor position
3. **Location Detection**: Icons tested for mouse intersection
4. **Preview Display**: Blue rectangle shows drop result
5. **Drag End**: Overlay destroyed and cleaned up

## Customization Options

### Color Themes

```python
# Light theme overlay
overlay = DockingOverlay(parent, color="lightgray")

# Dark theme overlay  
overlay = DockingOverlay(parent, color="#404040")

# Accent color overlay
overlay = DockingOverlay(parent, color="lightblue")
```

### Icon Selection

```python
# Only show edge docking options
overlay = DockingOverlay(parent, icons=["top", "left", "bottom", "right"])

# Only center docking (tabbed interface)
overlay = DockingOverlay(parent, icons=["center"])

# Custom subset
overlay = DockingOverlay(parent, icons=["top", "center"])
```

### Layout Styles

```python
# Compact cluster layout (default)
overlay = DockingOverlay(parent, style='cluster')

# Distributed edge layout
overlay = DockingOverlay(parent, style='spread')
```

## Performance Considerations

### Memory Management

- Proper Qt object cleanup via `deleteLater()`
- Explicit child widget destruction
- Dictionary clearing to prevent reference cycles
- Parent repaint optimization

### Visual Performance

- Transparent background for minimal drawing overhead
- Efficient icon positioning algorithms
- Preview rectangle optimized for quick updates
- Mouse event transparency reduces processing

## Usage Examples

### Basic Overlay Creation

```python
# Create overlay for drop target
overlay = DockingOverlay(
    parent=container,
    icons=["top", "left", "bottom", "right", "center"],
    color="lightblue",
    style='cluster'
)

# Position and show overlay
overlay.setGeometry(container.rect())
overlay.show()
```

### Interactive Drag Feedback

```python
# During drag move event
mouse_pos = container.mapFromGlobal(global_mouse_pos)
dock_location = overlay.get_dock_location(mouse_pos)

if dock_location:
    overlay.show_preview(dock_location)
else:
    overlay.show_preview(None)
```

### Cleanup After Drag

```python
# When drag operation completes
overlay.destroy_overlay()
container.overlay = None  # Clear reference
```

## Related Components

- **[OverlayManager](OverlayManager.md)** - Lifecycle management and cleanup coordination
- **[DragDropController](DragDropController.md)** - Drag operation coordination and overlay display
- **[HitTestCache](HitTestCache.md)** - Performance optimization for position testing
- **[DockContainer](DockContainer.md)** - Primary container that hosts docking overlays