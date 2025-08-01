# DragDropController

## Overview

The `DragDropController` is a centralized coordinator for all drag and drop operations in the JCDock system. Extracted from the main DockingManager for better separation of concerns, it handles window movement, tab dragging, overlay management, and drag proxy operations.

## Location

`src/JCDock/interaction/drag_drop_controller.py`

## Class Definition

```python
class DragDropController:
    """
    Handles all drag and drop operations for the docking system.
    Extracted from DockingManager to improve separation of concerns.
    """
```

## Constructor

### `__init__(manager)`

Initialize the drag-drop controller with a reference to the DockingManager.

**Parameters:**
- `manager` - Reference to the DockingManager instance for coordination

**Attributes:**
- `manager` - Reference to the managing DockingManager
- `_overlay_update_timer` - QTimer for debounced overlay updates
- `_pending_overlay_update` - Pending overlay update data
- `_drag_proxy` - Current drag proxy widget

## Core Methods

### Window Movement Operations

#### `handle_live_move(source_container, event)`

Core live move handler that shows overlays during window movement operations.

**Parameters:**
- `source_container` - The container being moved
- `event` - The mouse move event

**Behavior:**
- Sets state to `DRAGGING_WINDOW` when title bar movement detected
- Creates and manages drag proxy for visual feedback
- Updates hit-test cache for performance optimization
- Handles overlay display and positioning
- Manages drop target detection and validation

#### `finalize_dock_from_live_move(source_container, dock_target_info)`

Completes the docking operation from live window movement.

**Parameters:**
- `source_container` - The container that was being moved
- `dock_target_info` - Information about where to dock (target, location, index)

**Behavior:**
- Cleans up drag proxy and restores container visibility
- Validates docking target and prevents persistent root movement
- Coordinates with model update system for layout changes
- Handles both regular docking and tab insertion operations

### Tab Drag Operations

#### `start_tab_drag_operation(widget_persistent_id: str)`

Initiates a Qt-native drag operation for a tab with the given persistent ID.

**Parameters:**
- `widget_persistent_id` - The persistent ID of the widget to drag

**Behavior:**
- Creates enhanced drag pixmap with floating window indicators
- Sets up MIME data for drag operation
- Manages tab visual state during drag (disabled, labeled)
- Handles drop action results and window creation on ignore

#### `dock_widget_from_drag(widget_persistent_id: str, target_entity, dock_location: str) -> bool`

Handles widget docking from drag operations.

**Parameters:**
- `widget_persistent_id` - ID of the widget being dragged
- `target_entity` - Target for docking
- `dock_location` - Where to dock relative to target

**Returns:**
- `bool` - True if successful, False otherwise

### Drag Proxy Management

#### `_create_drag_proxy(source_container) -> DragProxy`

Creates a drag proxy widget for the source container.

**Parameters:**
- `source_container` - The container to create a proxy for

**Returns:**
- `DragProxy` - The created proxy widget

#### `_update_drag_proxy_position(global_pos)`

Updates the drag proxy position to follow the mouse.

**Parameters:**
- `global_pos` - Current global mouse position

#### `_cleanup_drag_proxy()`

Cleans up and destroys the current drag proxy.

### Overlay Management

#### `_debounced_overlay_update(required_overlays, final_target, final_location)`

Debounced overlay update to prevent rapid creation/destruction cycles during fast mouse movement.

**Parameters:**
- `required_overlays` - Set of widgets that should have overlays
- `final_target` - The final drop target widget
- `final_location` - The final drop location

**Behavior:**
- Uses 16ms timer for ~60fps update rate
- Batches overlay updates during rapid mouse movement
- Prevents overlay flashing and performance issues

#### `handle_qdrag_move(global_mouse_pos)`

Centralized drag handling for QDrag operations using the existing hit-testing system.

**Parameters:**
- `global_mouse_pos` - Current global mouse position

**Behavior:**
- Coordinates with HitTestCache for drop target detection
- Manages overlay display for valid drop zones
- Handles tab bar drop indicators
- Updates last dock target information

### Utility Methods

#### `undock_single_widget_by_tear(widget_to_undock: DockPanel, global_mouse_pos: QPoint)`

Handles tab tear-out operations to create floating windows.

**Parameters:**
- `widget_to_undock` - The widget to undock
- `global_mouse_pos` - Current mouse position for window placement

**Returns:**
- `DockContainer` - The newly created floating window

#### `_create_enhanced_drag_pixmap(tab_widget, tab_index, tab_rect) -> QPixmap`

Creates an enhanced drag pixmap with visual indicators for tab undocking.

**Parameters:**
- `tab_widget` - The tab widget containing the tab
- `tab_index` - Index of the tab being dragged
- `tab_rect` - Rectangle of the tab

**Returns:**
- `QPixmap` - Enhanced drag visual with floating window indicators

**Features:**
- Adds subtle shadow and window frame effects
- Includes floating window indicator icon
- Maintains tab visual appearance with transparency
- Provides clear visual feedback for drag operations

## Integration with Core Systems

### DockingManager Coordination

The controller works closely with the DockingManager for:
- State management (IDLE, DRAGGING_WINDOW, DRAGGING_TAB)
- Container and widget registration
- Performance monitoring integration
- Signal emission for layout changes

### HitTestCache Integration

Utilizes the hit-test cache system for:
- Fast drop target detection during drag operations
- Tab bar position detection for insertion
- Performance optimization during mouse movement
- Cache invalidation after drag completion

### OverlayManager Coordination

Coordinates with overlay management for:
- Visual drop zone indication
- Overlay lifecycle management
- Debounced updates for smooth performance
- Preview positioning and display

## Performance Considerations

### Debounced Updates

The controller implements debounced overlay updates with a 16ms timer (~60fps) to:
- Prevent rapid overlay creation/destruction cycles
- Maintain smooth visual feedback during fast mouse movement
- Reduce CPU usage during drag operations
- Eliminate overlay flashing effects

### Hit-Test Optimization

Works with HitTestCache to:
- Cache drop target calculations during drag operations
- Avoid repeated widget tree traversals
- Optimize overlay positioning calculations
- Maintain responsive drag feedback

## State Management

### Drag States

The controller manages these drag-related states:
- **DRAGGING_WINDOW** - Window being moved via title bar
- **DRAGGING_TAB** - Tab being dragged for undocking/reordering
- **IDLE** - No drag operations active

### Cleanup Operations

Ensures proper cleanup after drag operations:
- Drag proxy disposal and memory management
- Container opacity restoration
- Overlay destruction and cache invalidation
- State machine reset to IDLE

## Usage Examples

### Basic Window Movement

```python
# In a title bar mouse event handler
if self.moving:
    drag_controller.handle_live_move(self.parent_container, event)
```

### Tab Drag Initiation

```python
# In a tab widget mouse event handler
drag_controller.start_tab_drag_operation(widget.persistent_id)
```

### Drag Completion

```python
# After successful drag operation
if drag_controller.manager.last_dock_target:
    drag_controller.finalize_dock_from_live_move(container, target_info)
```

## Related Components

- **[DockingManager](DockingManager.md)** - Central coordination and state management
- **[OverlayManager](OverlayManager.md)** - Visual overlay lifecycle management
- **[HitTestCache](HitTestCache.md)** - Performance optimization for drop target detection
- **[DragProxy](DragProxy.md)** - Drag preview widget management
- **[TabDragPreview](TabDragPreview.md)** - Tab-specific drag visual feedback