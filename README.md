# How to Arrange Children of Docking Containers Like a Grid with 3 Columns, Two Rows, and Cell Merging

This sample demonstrates how to arrange children of **Syncfusion WPF DockingManager** containers in a layout similar to a grid with three columns, two rows, and cell merging. The DockingManager control provides advanced docking capabilities for WPF applications, allowing developers to create flexible and customizable layouts.

## Overview
In this example, multiple content controls such as Solution Explorer, PropertyGrid, TreeView, PdfViewer, and Properties are arranged using DockingManager properties like `SideInDockedMode` and `TargetNameInDockedMode`. This approach simulates a grid layout where certain cells are merged to accommodate larger content areas.

### Key Concepts
- **DockFill**: Ensures the DockingManager fills the entire container.
- **SideInDockedMode**: Specifies the docking side (Top, Right, etc.) for each child.
- **TargetNameInDockedMode**: Allows merging cells by docking one child relative to another.

## How It Works
1. Define a DockingManager in XAML and set `DockFill="True"`.
2. Add multiple `ContentControl` elements as docking children.
3. Use `SideInDockedMode` to position children in specific rows and columns.
4. Apply `TargetNameInDockedMode` to merge cells by docking controls relative to others.

### Example Layout
- **Solution Explorer**: Docked in the main area.
- **PropertyGrid**: Docked to the right.
- **TreeView**: Docked at the top.
- **PdfViewer**: Docked at the top and merged with TreeView.
- **Properties**: Docked at the top and merged with PropertyGrid.

## Benefits
- Creates a structured layout similar to a grid without using Grid panels.
- Provides flexibility to rearrange panels dynamically.
- Enhances user experience by organizing related tools and views.

## Documentation
For more details, refer to the official Syncfusion documentation:  
[Dealing with Docking Child](https://help.syncfusion.com/windowsforms/docking-manager/dealing-with-docking-child)

---

### Requirements
Ensure that the **Syncfusion.Shared.WPF** and **Syncfusion.Tools.WPF** assemblies are referenced in your WPF application to use DockingManager successfully.
