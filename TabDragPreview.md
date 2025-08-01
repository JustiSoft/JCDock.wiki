# TabDragPreview

## Overview

The `TabDragPreview` provides a floating transparent preview window that follows the mouse cursor during tab drag operations. It renders a clean, custom representation of the dragged tab without artifacts, offering visual feedback independent of Qt's native drag system.

## Location

`src/JCDock/interaction/tab_drag_preview.py`

## Class Definition

```python
class TabDragPreview(QWidget):
    """
    Floating transparent preview window that follows the mouse cursor during tab drag operations.
    Provides visual feedback without using Qt's native drag system.
    """
```

## Constructor

### `__init__(tab_widget, tab_index, parent=None)`

Create a new tab drag preview for a specific tab.

**Parameters:**
- `tab_widget` - The QTabWidget containing the tab being dragged
- `tab_index` - Index of the tab being dragged
- `parent` (optional) - Parent widget (usually None for floating behavior)

**Window Configuration:**
- **Window Flags**: 
  - `Qt.WindowStaysOnTopHint` - Always visible above other windows
  - `Qt.FramelessWindowHint` - No window frame or title bar
  - `Qt.Tool` - Tool window behavior
  - `Qt.WindowTransparentForInput` - Doesn't interfere with mouse input
- **Attributes**:
  - `Qt.WA_TranslucentBackground` - Supports transparent background
  - `Qt.WA_ShowWithoutActivating` - Doesn't steal focus when shown

**Size Calculation:**
- Base size from original tab rectangle
- 12px margin added on all sides for shadow/glow effects
- Automatic resize to accommodate enhanced visuals

## Tab Content Rendering

### `_cache_tab_content()`

Creates a clean, custom tab rendering without visual artifacts.

**Rendering Features:**
- **Anti-aliasing**: Smooth edges and text rendering
- **Gradient Background**: Subtle light gray gradient (245→235)
- **Rounded Corners**: 3-pixel radius for modern appearance
- **Border**: Light gray border (200, 200, 200)
- **Icon Support**: 16x16 pixel icons with proper positioning
- **Text Rendering**: Segoe UI font with text eliding for long titles

**Visual Elements:**

#### Background Gradient
```python
gradient = QLinearGradient(0, 0, 0, tab_rect.height())
gradient.setColorAt(0, QColor(245, 245, 245))  # Light top
gradient.setColorAt(1, QColor(235, 235, 235))  # Slightly darker bottom
```

#### Icon Positioning
- **Size**: 16x16 pixels for consistent appearance
- **Position**: 8px from left edge, vertically centered
- **Spacing**: 4px gap between icon and text
- **Fallback**: Graceful handling when no icon present

#### Text Rendering
- **Font**: Segoe UI, 12px for optimal readability
- **Color**: Dark gray (50, 50, 50) for good contrast
- **Eliding**: Automatic truncation with ellipsis for long text
- **Positioning**: Left-aligned with proper vertical centering

**Cache Management:**
- Renders tab content to QPixmap for efficient reuse
- Handles empty tab rectangles gracefully
- Uses transparent background for clean compositing

## Position Management

### `update_position(global_pos)`

Updates the preview window position to follow the mouse cursor.

**Parameters:**
- `global_pos` (QPoint) - Global mouse position coordinates

**Positioning Logic:**
- **Horizontal**: Centers preview under cursor (`width() // 2`)
- **Vertical**: Positions slightly above cursor (`height() // 3`)
- **Smooth Tracking**: Immediate position updates for responsive feedback

**Usage Example:**
```python
# In mouse move event handler
def mouseMoveEvent(self, event):
    if self.drag_preview:
        global_pos = event.globalPosition().toPoint()
        self.drag_preview.update_position(global_pos)
```

## Visual Appearance

### `paintEvent(event)`

Custom painting with enhanced visual effects for the dragged tab preview.

**Paint Process:**
1. **Shadow/Glow**: Subtle drop shadow around tab preview
2. **Tab Content**: Renders cached tab pixmap with margin
3. **Enhancement Effects**: Additional visual indicators for drag state
4. **Transparency**: Maintains semi-transparent appearance

**Visual Enhancements:**
- Margin space used for shadow or glow effects
- Maintains original tab appearance with improvements
- Transparent background allows underlying content to show
- Smooth edges through anti-aliasing

## Integration with Drag System

### TearableTabWidget Coordination

Works with TearableTabWidget for:
- **Creation**: Instantiated when tab drag begins
- **Updates**: Position updates during mouse movement
- **Cleanup**: Destruction when drag operation completes

### Performance Optimization

Efficient rendering through:
- **Content Caching**: Tab appearance rendered once, reused during drag
- **Minimal Repaints**: Only position changes, no content re-rendering
- **Lightweight Window**: Minimal overhead for smooth movement

### Event Handling Integration

Designed for event-driven usage:
- **Non-Interfering**: Transparent for input, doesn't block mouse events
- **Responsive**: Immediate position updates for smooth tracking
- **Focus-Safe**: Doesn't steal focus from drag operation

## Lifecycle Management

### Creation Process

```python
# Create preview for tab drag
preview = TabDragPreview(tab_widget, tab_index)
preview.show()  # Make visible
preview.update_position(initial_cursor_pos)  # Position at cursor
```

### During Drag Operation

```python
# Update position during mouse movement
def handle_mouse_move(self, global_pos):
    if self.drag_preview:
        self.drag_preview.update_position(global_pos)
```

### Cleanup Process

```python
# Clean up after drag completion
if self.drag_preview:
    self.drag_preview.hide()
    self.drag_preview.deleteLater()
    self.drag_preview = None
```

## Customization Options

### Visual Styling

The preview appearance can be customized by modifying:
- **Gradient Colors**: Background gradient start/end colors
- **Border Style**: Color and width of tab border
- **Corner Radius**: Rounded corner radius (default 3px)
- **Font Settings**: Font family, size, and color for text

### Positioning Behavior

Adjust positioning by modifying offset calculations:
```python
# Custom positioning logic
def update_position(self, global_pos):
    # Offset preview relative to cursor
    offset_x = self.width() // 2    # Horizontal centering
    offset_y = self.height() // 4   # Custom vertical offset
    preview_pos = global_pos - QPoint(offset_x, offset_y)
    self.move(preview_pos)
```

## Performance Considerations

### Memory Efficiency

- **Pixmap Caching**: Single rendering stored for reuse
- **Minimal Window**: Lightweight widget structure
- **Resource Cleanup**: Proper cleanup prevents memory leaks

### Rendering Performance

- **One-Time Rendering**: Tab content rendered once during creation
- **Position-Only Updates**: Only position changes during drag
- **Hardware Acceleration**: Leverages Qt's optimized rendering pipeline

## Usage Examples

### Basic Tab Drag Preview

```python
# Create and show preview for dragged tab
def start_tab_drag(self, tab_index):
    self.drag_preview = TabDragPreview(self.tab_widget, tab_index)
    self.drag_preview.show()
    
    # Position at current cursor
    cursor_pos = QCursor.pos()
    self.drag_preview.update_position(cursor_pos)
```

### Integrated Drag Operation

```python
class TearableTabWidget(QTabWidget):
    def mousePressEvent(self, event):
        if event.button() == Qt.LeftButton:
            tab_index = self.tabBar().tabAt(event.pos())
            if tab_index >= 0:
                self.drag_preview = TabDragPreview(self, tab_index)
                self.drag_preview.show()
    
    def mouseMoveEvent(self, event):
        if self.drag_preview:
            global_pos = event.globalPosition().toPoint()
            self.drag_preview.update_position(global_pos)
    
    def mouseReleaseEvent(self, event):
        if self.drag_preview:
            self.drag_preview.hide()
            self.drag_preview.deleteLater()
            self.drag_preview = None
```

## Error Handling

### Robust Content Rendering

- **Empty Rectangle Handling**: Graceful handling of invalid tab rectangles
- **Icon Validation**: Safe handling when tab icons are null/invalid
- **Text Validation**: Proper handling of empty or None tab text
- **Painter Safety**: Proper painter lifecycle management

### Window Management

- **Focus Safety**: Doesn't interfere with focus during drag operations
- **Z-Order Management**: Stays on top without disrupting window stack
- **Memory Safety**: Proper Qt object cleanup and deletion

## Related Components

- **[TearableTabWidget](TearableTabWidget.md)** - Primary component that creates and manages tab drag previews
- **[DragDropController](DragDropController.md)** - Higher-level drag operation coordination
- **[DragProxy](DragProxy.md)** - Alternative drag preview system for window movement
- **[OverlayManager](OverlayManager.md)** - Manages visual feedback during drag operations