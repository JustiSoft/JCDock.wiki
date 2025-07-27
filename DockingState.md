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

## State Machine

The DockingManager uses these states to ensure operations don't conflict:

- Operations are blocked when not in IDLE state
- State transitions are managed centrally through `_set_state()`
- Debug mode shows state transitions in console
- Event filtering prevents unwanted events during non-IDLE states