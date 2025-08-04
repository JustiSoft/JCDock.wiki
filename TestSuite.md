# Test Suite Architecture

## Overview

The JCDock test suite provides comprehensive testing of all framework capabilities, serving as both a validation framework and reference implementation. Located in `src/JCDock/Examples/test_suite/`, it features a modular architecture with specialized managers and test widgets.

## Component Structure

### Core Components

#### Application Entry (`main.py`)
- Entry point for test suite execution
- Command-line argument handling
- Test configuration management
- Global test environment setup

#### Application Core (`app.py`)
- Main application class
- UI coordination and test orchestration
- Global state management
- Test execution flow control

### Manager Layer (`managers/`)

#### Test Manager (`test_manager.py`)
- Test execution coordination
- Validation and verification logic
- Test case tracking and reporting
- Automatic test discovery

#### UI Manager (`ui_manager.py`)
- Menu system and user interface handling
- Test widget registration
- Interactive test control
- Visual feedback coordination

#### Layout Manager (`layout_manager.py`)
- Layout persistence testing
- File operations for layout saving/loading
- Layout validation and verification
- Test-specific layout configuration

### Test Widgets (`widgets/`)

#### Test Widget Base (`test_widgets.py`)
- Registry-based widget implementation
- `@persistable` decorator usage examples
- Widget state persistence demos
- Base classes for test widgets

#### Financial Test Suite (`financial_widgets.py`)
- Complex widget implementation examples
- Real-world use case demonstrations
- Chart, Order, and Portfolio widgets
- State persistence examples

### Utility Layer (`utils/`)

#### Test Constants (`constants.py`)
- Configuration constants
- Test parameters
- Default values
- Path definitions

#### Data Generation (`data_generator.py`)
- Test data generation utilities
- Random data creation
- Mock data providers
- Test scenario builders

#### Test Utilities (`test_utilities.py`)
- Helper functions and validation tools
- Test assertion utilities
- Common test operations
- State verification helpers

## Testing Features

### Registry-Based Testing
- Comprehensive testing of `@persistable` decorator
- Widget type registration validation
- Automatic widget recreation testing
- Registry lifecycle verification

### API Path Testing
- "By Type" registry-based widget creation
- "By Instance" existing widget operations
- Full API coverage for both paths
- Edge case handling verification

### Layout Persistence
- Layout serialization testing
- State restoration validation
- Multi-window layout persistence
- Widget state preservation testing

### Event System Testing
- Signal system validation
- Event listener integration
- Layout change notifications
- Widget lifecycle events

### Performance Testing
- Visual overlay performance testing
- Drag operation responsiveness
- State transition timing
- Cache system effectiveness

### Interactive Features
- Menu-driven test execution
- Visual test result feedback
- Manual test scenario creation
- Live test configuration

## Usage Instructions

### Running Tests
```bash
# From project root
cd src/JCDock/Examples
python run_test_suite.py

# Run specific test groups
python run_test_suite.py --group registry
python run_test_suite.py --group layout
```

### Test Results
- Console output with test status
- Visual verification dialogs
- Performance metrics output
- Layout validation results

### Adding Tests
1. Create test widget in `widgets/`
2. Register with `@persistable` decorator
3. Add test methods in `test_manager.py`
4. Update menu in `ui_manager.py`

## Related Components

- **[DockingManager](DockingManager.md)** - Core system under test
- **[LayoutModel](LayoutModel.md)** - Layout persistence testing
- **[WidgetRegistry](WidgetRegistry.md)** - Widget registration testing
- **[PerformanceMonitor](PerformanceMonitor.md)** - Performance metrics