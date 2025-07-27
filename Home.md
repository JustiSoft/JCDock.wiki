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

### [MainDockWindow](MainDockWindow)
Main application window that hosts the central dock area and manages the primary docking interface.

### [FloatingDockRoot](FloatingDockRoot)
Independent floating windows that can act as docking targets for widgets.

## Utility Classes

### [DockingState](DockingState)
Enumeration defining the operational states for tracking manager operations (IDLE, RENDERING, DRAGGING_WINDOW, etc.).

### [LayoutModel](LayoutModel)
Handles layout persistence and serialization using node-based hierarchies for reliable state restoration.

### [HitTestCache](HitTestCache)
Performance optimization system for overlay hit-testing during drag operations.

### [IconCache](IconCache)
LRU cache system for icon rendering performance optimization.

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