# DockingState API

[← Back to Home](Home)

Enumeration defining the operational states for tracking manager operations (IDLE, RENDERING, DRAGGING_WINDOW, etc.).

## Overview

DockingState is an enumeration that defines the various operational states of the DockingManager, used to coordinate operations and prevent conflicts.

## Enumeration Values

### IDLE
```python
DockingState.IDLE
```
The default state when no operations are in progress. The docking manager is ready to accept new operations.

### RENDERING
```python
DockingState.RENDERING
```
State indicating that the layout is currently being rendered or updated. Prevents interference during layout operations.

### DRAGGING_WINDOW
```python
DockingState.DRAGGING_WINDOW
```
State indicating that a window is being dragged by the user. Used to coordinate window management operations.

### RESIZING_WINDOW
```python
DockingState.RESIZING_WINDOW
```
State indicating that a window is being resized by the user. Prevents other operations during resize.

### DRAGGING_TAB
```python
DockingState.DRAGGING_TAB
```
State indicating that a tab is being dragged for tear-out or reordering operations.

## Usage

The DockingState is used internally by the DockingManager to coordinate operations:

```python
# Check current state
if manager.state == DockingState.IDLE:
    # Safe to start new operation
    pass

# Use convenience methods
if manager.is_idle():
    # Manager is ready for new operations
    pass

if manager.is_user_interacting():
    # User is dragging or resizing
    pass
```

## State Machine Integration

The DockingManager implements a robust state machine using these states to ensure predictable operation flow and prevent phantom overlays:

### Core State Management
- **Centralized Control**: All state transitions go through `_set_state()` method
- **Event Filtering**: Master `eventFilter()` blocks Qt events during non-IDLE states
- **Predictable Flow**: Each operation has defined entry/exit states
- **Debug Support**: Optional console output shows all state transitions

### State Transition Examples
```python
# Layout rendering flow
manager._set_state(DockingState.RENDERING)
try:
    # Render layout operations
    pass
finally:
    manager._set_state(DockingState.IDLE)  # Always return to IDLE

# User interaction flow
manager._set_state(DockingState.DRAGGING_TAB)
# Tab drag operations...
manager._set_state(DockingState.IDLE)
```

### Phantom Overlay Prevention
The state machine eliminates phantom overlays by:
- **Blocking Events**: No mouse events processed during rendering
- **State Coordination**: Overlays only appear during appropriate drag states
- **Clean Transitions**: Proper state cleanup ensures overlays are removed
- **Hit Test Control**: Cache only considers valid targets during drag states

### Enhanced Coordination Features
- **Window Stacking Control**: `is_user_interacting()` prevents window stacking during operations
- **Render Coordination**: `is_rendering()` blocks operations during layout updates
- **User Interaction Detection**: `is_idle()` ensures system is ready for new operations
- **Focus Management**: Separate `_is_updating_focus` flag prevents GDI conflicts

### Best Practices
```python
# Enable debug mode to see state transitions
manager.set_debug_mode(True)  # Shows "STATE: idle -> rendering"

# Check state before operations
if manager.is_idle():
    # Safe to start new operation
    manager.dock_widget(widget, container, "center")

# Monitor user interaction
if manager.is_user_interacting():
    # User is actively dragging/resizing - defer operations
    pass
```