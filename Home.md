# JCDock API Documentation

## Overview

This wiki provides comprehensive API documentation for the JCDock docking framework. Click on any class below to view its detailed method definitions and parameter descriptions.

## Documentation Structure

- **[README.md](../README.md)**: Basic introduction with features and getting started
- **wiki/** (this directory): Detailed API documentation with method reference
- **[CLAUDE.md](../CLAUDE.md)**: Development context for tooling assistance

## Core API Classes

### [DockingManager](DockingManager)
Central orchestrator with **modular controller architecture** that manages all docking operations, widget registration, layout persistence, and emits signals for layout changes. Features specialized controllers for drag-drop, serialization, rendering, and widget creation.

### [DockPanel](DockPanel)
Widget wrapper that provides docking capabilities to any QWidget, including title bars and docking controls.

### [DockContainer](DockContainer)
Host containers with drag-and-drop support, visual overlays, and sophisticated tab/splitter management.

### [TearableTabWidget](TearableTabWidget)
Enhanced tab widget that supports tear-out operations with visual feedback for detaching tabs into floating windows.

### [DockContainer](DockContainer)
Unified container solution for both main application windows and independent floating windows.

### [TitleBar](TitleBar)
Custom title bar widget with comprehensive icon support, color customization, and window controls for floating dock roots and containers.

## Interaction and User Interface

### [DragDropController](DragDropController)
**NEW**: Centralized coordinator for all drag and drop operations including window movement, tab dragging, overlay management, and drag proxy operations.

### [OverlayManager](OverlayManager)
**NEW**: Manages overlay lifecycle, cleanup, and destruction to prevent memory leaks and phantom overlays during drag operations.

### [DockingOverlay](DockingOverlay)
**NEW**: Visual drop zone indicators during drag-and-drop operations with directional icons and preview areas.

### [TabDragPreview](TabDragPreview)
**NEW**: Floating transparent preview window that follows the mouse cursor during tab drag operations with custom rendering.

### [WindowManager](WindowManager)
**NEW**: Manages window stacking, geometry validation, and floating root creation with multi-monitor support and Z-order tracking.

## Persistence and Serialization Architecture

### [LayoutSerializer](LayoutSerializer)
**NEW**: Dedicated controller for layout serialization and deserialization with robust error handling, widget state persistence, and binary format efficiency.

### [LayoutRenderer](LayoutRenderer)
**NEW**: Specialized controller for rendering layout models into Qt widgets with dynamic border removal and optimized tab management.

### [WidgetFactory](WidgetFactory)
**NEW**: Factory controller for creating dockable widgets and floating windows with position cascading and size normalization.

### [ModelUpdateEngine](ModelUpdateEngine)
**NEW**: Engine for model updates, simplification, and cleanup after widget operations with proportional space redistribution.

### [WidgetRegistry](WidgetRegistry)
**NEW**: Central registry for dockable widget types with @persistable decorator for automatic registration, factory function support, and seamless integration with the persistence system.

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
**ENHANCED**: Comprehensive performance monitoring system integrated with the modular controller architecture for tracking timing, counts, and statistics across all JCDock operations including serialization, rendering, and drag operations.

### [HitTestCache](HitTestCache)
**ENHANCED**: Performance optimization system for overlay hit-testing during drag operations with intelligent cache invalidation and visible-only tab targeting to prevent phantom overlays.

### [ResizeCache](ResizeCache)
Caching system that eliminates expensive screen geometry queries during resize operations for significant performance improvements.

### [ResizeThrottler](ResizeThrottler)  
Throttles resize operations to ~60fps (16ms intervals) by batching multiple requests into single geometry updates.

### [DragProxy](DragProxy)
Lightweight proxy widget displaying screenshots during drag operations to dramatically improve performance by eliminating complex widget repainting.

### [ResizeGestureManager](ResizeGestureManager)
Universal resize gesture detection and smooth resize system using static snapshots to eliminate layout recalculation overhead during resize operations.

### [ResizeOverlay](ResizeOverlay)
Lightweight overlay widget providing visual feedback during container resize operations with semi-transparent rendering and performance optimization.

## Enhanced Performance Features

### State Machine Coordination
- **Event Filtering**: Master event filter blocks unnecessary events during non-IDLE states
- **Predictable Flow**: State machine eliminates phantom overlays and ensures smooth operations
- **Coordinated Rendering**: Layout rendering coordinated with user interactions to prevent conflicts

### Caching Optimizations
- **Hit Test Cache**: Intelligent caching of drag targets with visible-only tab consideration
- **Icon Cache**: LRU cache system for icon rendering performance optimization
- **Geometry Cache**: Cached screen geometry queries during resize operations
- **Performance Monitoring**: Optional comprehensive tracking with minimal overhead when disabled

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