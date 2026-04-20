# Arrange Docking Containers Like a Grid with 3 Columns, 2 Rows, and Cell Merging

This sample demonstrates how to arrange the child windows of Syncfusion’s WPF DockingManager in a **grid‑style layout** with **three columns, two rows, and merged cells**. It shows how docking containers can be positioned and grouped to closely resemble a traditional Grid layout while still supporting docking behavior.

## Overview
This example illustrates how to achieve a complex layout by docking multiple child panes inside a DockingManager such that they form a structured grid arrangement. The layout includes multiple vertically and horizontally aligned panes, along with merged regions where a single docked window spans multiple rows or columns.

By controlling the docking order and alignment, the sample demonstrates how DockingManager can be used to build dashboard‑style or workspace‑style interfaces without explicitly using a Grid control.

## What This Sample Demonstrates
- How to arrange docked child windows in a grid‑like structure
- How to create layouts with three columns and two rows using docking containers
- How to merge cells by allowing a docked window to span across multiple regions
- How to control docking positions using docking sides and relative alignment
- How to build complex WPF layouts using DockingManager instead of Grid

## Key Controls Used
- **DockingManager**: Manages dockable child containers and layout behavior
- **ContentControl / UserControl**: Represents the content hosted within each docked pane
- **Border / Panel elements**: Provide visual boundaries for docked regions

## How It Works
1. Multiple child windows are added to the DockingManager.
2. Each window is docked to a specific side or relative position to form rows and columns.
3. Selected docked windows are configured to span across adjacent regions, effectively merging cells.
4. The DockingManager automatically manages layout resizing and docking behavior.

## Benefits
- Enables grid‑like layouts without directly using a WPF Grid
- Supports flexible docking, resizing, and rearrangement
- Ideal for advanced dashboards, IDE‑style layouts, and tool‑based applications

This approach is useful when you need both structured layouts and interactive docking behavior within the same WPF application.
