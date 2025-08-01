# JCDock API Documentation

## Overview

This wiki provides comprehensive API documentation for the JCDock docking framework. Click on any class below to view its detailed method definitions and parameter descriptions.

## Core API Classes

### [DockingManager](DockingManager)
Central orchestrator that manages all docking operations, widget registration, layout persistence, and emits signals for layout changes.

### [DockPanel](DockPanel)
Widget wrapper that provides docking capabilities to any QWidget, including title bars and docking controls.

### [DockContainer](DockContainer)
Host containers with drag-and-drop support, visual overlays, and sophisticated tab/splitter management.

### [TearableTabWidget](TearableTabWidget)
Enhanced tab widget that supports tear-out operations with visual feedback for detaching tabs into floating windows.

### [FloatingDockRoot](FloatingDockRoot)
Unified container solution for both main application windows and independent floating windows. **Replaces the deprecated MainDockWindow class.**

## Utility Classes

### [DockingState](DockingState)
Enumeration defining the operational states for tracking manager operations (IDLE, RENDERING, DRAGGING_WINDOW, etc.).

### [LayoutModel](LayoutModel)
Handles layout persistence and serialization using node-based hierarchies for reliable state restoration.

### [HitTestCache](HitTestCache)
Performance optimization system for overlay hit-testing during drag operations.

### [IconCache](IconCache)
LRU cache system for icon rendering performance optimization.

## Performance Optimization Classes

### [PerformanceMonitor](PerformanceMonitor)
Comprehensive performance monitoring system for tracking timing, counts, and statistics for drag operations and other JCDock operations.

### [ResizeCache](ResizeCache)
Caching system that eliminates expensive screen geometry queries during resize operations for significant performance improvements.

### [ResizeThrottler](ResizeThrottler)  
Throttles resize operations to ~60fps (16ms intervals) by batching multiple requests into single geometry updates.

### [DragProxy](DragProxy)
Lightweight proxy widget displaying screenshots during drag operations to dramatically improve performance by eliminating complex widget repainting.

### [ResizeGestureManager](ResizeGestureManager)
Universal resize gesture detection and smooth resize system using static snapshots to eliminate layout recalculation overhead during resize operations.

## Signal System

### [DockingSignals](DockingSignals)
Event emission system for layout changes and widget operations (widget_docked, widget_undocked, widget_closed, layout_changed).

## Method Documentation Format

Each API page includes:
- Complete method signatures with type hints
- Detailed parameter descriptions
- Default values for optional parameters
- Return value specifications
- Brief descriptions of method purposes