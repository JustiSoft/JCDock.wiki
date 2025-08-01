# TitleBar

## Overview

The `TitleBar` provides window control functionality and visual branding for floating dock roots and containers. It supports comprehensive icon integration, color customization, and window management controls including minimize, maximize, and close operations.

## Location

`src/JCDock/widgets/title_bar.py`

## Class Definition

```python
class TitleBar(QWidget):
    """
    Custom title bar widget with icon support, color customization, and window controls.
    Provides drag-to-move functionality and integrates with the JCDock system.
    """
```

## Constructor

### `__init__(title, parent=None, top_level_widget=None, title_text_color=None, icon=None)`

Create a new title bar with comprehensive customization options.

**Parameters:**
- `title` (str) - Text to display in the title bar
- `parent` (QWidget, optional) - Parent widget
- `top_level_widget` (QWidget, optional) - Widget this title bar controls (defaults to parent)
- `title_text_color` (QColor/str, optional) - Color for title text (defaults to "#101010")
- `icon` (str/QIcon, optional) - Icon to display next to title

**Initialization Features:**
- Fixed height of 42 pixels for consistent appearance
- Horizontal layout with 8px margins and 4px spacing
- Optional icon label (24x24 pixels) with centered alignment
- Window control buttons (minimize, maximize, close)
- Mouse tracking enabled for drag operations

## Icon Management

### `set_icon(icon: Optional[Union[str, QIcon]])`

Set or update the title bar icon with support for multiple icon sources.

**Parameters:**
- `icon` - Icon source (file path, Unicode character, Qt standard icon name, or QIcon object)

**Supported Icon Types:**
- **File Paths**: `"/path/to/icon.png"`, `":/resources/icon.svg"`
- **Unicode Characters**: `"📁"`, `"⚙️"`, `"🏠"`
- **Qt Standard Icons**: `"SP_ComputerIcon"`, `"SP_FileIcon"`
- **QIcon Objects**: Pre-constructed QIcon instances

**Behavior:**
- Creates icon label if it doesn't exist
- Uses IconCache for optimized icon loading and caching
- Applies color theming to match title text color
- Automatically sizes icon to 24x24 pixels
- Hides icon label if icon loading fails

**Usage Examples:**
```python
# File path icon
title_bar.set_icon("/path/to/custom-icon.png")

# Unicode emoji icon
title_bar.set_icon("🏠")

# Qt standard icon
title_bar.set_icon("SP_ComputerIcon")

# Remove icon
title_bar.set_icon(None)
```

### `get_icon() -> Optional[QIcon]`

Get the current icon as a QIcon object.

**Returns:**
- `QIcon` - Current icon, or None if no icon set

**Usage Example:**
```python
current_icon = title_bar.get_icon()
if current_icon:
    # Use the icon for other purposes
    other_widget.setIcon(current_icon)
```

### `has_icon() -> bool`

Check if the title bar currently has an icon.

**Returns:**
- `bool` - True if icon is present and valid, False otherwise

**Usage Example:**
```python
if title_bar.has_icon():
    print("Title bar has an icon")
else:
    print("No icon set")
```

## Color Customization

### `set_title_text_color(color)`

Set the title text color and update the label stylesheet.

**Parameters:**
- `color` (QColor/str) - New color for title text

**Behavior:**
- Accepts QColor objects or color strings ("#FF0000", "red")
- Updates stylesheet immediately for visual feedback
- Color is applied through CSS color property

**Usage Example:**
```python
# Using color string
title_bar.set_title_text_color("#0066CC")

# Using QColor object
title_bar.set_title_text_color(QColor(255, 0, 0))
```

### `get_title_text_color() -> QColor`

Get the current title text color.

**Returns:**
- `QColor` - Current title text color

## Window Control Integration

### Control Buttons

The title bar includes three standard window control buttons:

#### Minimize Button
- **Icon**: System minimize icon via `_create_control_icon("minimize")`
- **Action**: Calls `showMinimized()` on the top-level widget
- **Style**: Transparent background with hover effects

#### Maximize Button  
- **Icon**: System maximize icon via `_create_control_icon("maximize")`
- **Action**: Calls `toggle_maximize()` if available on top-level widget
- **Style**: Transparent background with hover effects

#### Close Button
- **Icon**: System close icon via `_create_control_icon("close")`
- **Action**: Calls `on_close_button_clicked()` for intelligent closing
- **Style**: Transparent background with hover effects

### `on_close_button_clicked()`

Determines whether to close a single widget or a whole container based on context.

**Behavior:**
- For DockContainer: Calls `manager.request_close_container()`
- For other widgets: Calls `manager.request_close_widget()`
- Falls back to `widget.close()` if no manager available

## Visual Appearance

### `paintEvent(event)`

Custom painting for rounded corners and themed background.

**Visual Features:**
- **Rounded Top Corners**: 8-pixel radius for modern appearance
- **Background Color**: Customizable via `_title_bar_color` attribute
- **Border Drawing**: Consistent border around top and sides
- **Default Styling**: Light gray (#F0F0F0) background with blue border

**Paint Process:**
1. Creates rounded rectangle path for background
2. Fills with background color (customizable)
3. Draws border path following rounded corners
4. Uses antialiasing for smooth rendering

## Mouse Interaction

### Drag-to-Move Functionality

The title bar supports drag-to-move operations:

#### `mouseMoveEvent(event)`

Handles mouse movement for window dragging and resize cursor updates.

**Drag Behavior:**
- Sets `moving` flag during drag operations
- Calculates new position based on mouse offset
- Integrates with DockingManager for live move handling
- Updates window position in real-time

**Resize Cursor Updates:**
- Shows resize cursors when hovering over container edges
- Only applies to non-maximized DockContainer instances
- Provides visual feedback for resize operations

#### Mouse State Management

- `moving` (bool) - Flag indicating active drag operation
- `offset` (QPoint) - Mouse offset from widget origin during drag

## Integration with Core Systems

### IconCache Integration

Title bar leverages the IconCache system for:
- **Performance**: Cached icon loading and rendering
- **Theming**: Color-matched icons based on title text color
- **Consistency**: Standardized icon sizing and appearance
- **Memory Efficiency**: Shared icon instances across components

### DockingManager Coordination

Works with the DockingManager for:
- **Live Move Operations**: Real-time drag feedback and overlay display
- **Container Management**: Intelligent close operations
- **State Coordination**: Integration with docking system state

### Color Theming

Supports comprehensive color customization:
- **Title Text Color**: Customizable text appearance
- **Background Color**: Themed background via parent widget attributes
- **Icon Theming**: Icons colored to match text color
- **Border Styling**: Consistent border appearance

## Usage Examples

### Basic Title Bar Creation

```python
# Simple title bar
title_bar = TitleBar("My Window")

# Title bar with icon and custom color
title_bar = TitleBar(
    title="File Manager",
    icon="📁",
    title_text_color="#0066CC"
)
```

### Dynamic Icon Updates

```python
# Change icon based on application state
if is_connected:
    title_bar.set_icon("🔗")
else:
    title_bar.set_icon("⚠️")

# Use file-based icons
title_bar.set_icon(":/resources/app-icon.png")
```

### Color Theme Integration

```python
# Apply dark theme
title_bar.set_title_text_color("#E0E0E0")
title_bar._top_level_widget._title_bar_color = QColor("#2D2D2D")

# Apply custom brand colors
title_bar.set_title_text_color("#0066CC")
title_bar._top_level_widget._title_bar_color = QColor("#F5F5F5")
```

### Window Control Customization

```python
# Hide specific control buttons
title_bar.minimize_button.hide()
title_bar.maximize_button.hide()

# Customize button actions
title_bar.close_button.clicked.disconnect()
title_bar.close_button.clicked.connect(custom_close_handler)
```

## Related Components

- **[IconCache](IconCache.md)** - Icon loading, caching, and theming system
- **[FloatingDockRoot](FloatingDockRoot.md)** - Primary container using title bars
- **[DockContainer](DockContainer.md)** - Container integration and color theming
- **[DockingManager](DockingManager.md)** - Live move coordination and container management