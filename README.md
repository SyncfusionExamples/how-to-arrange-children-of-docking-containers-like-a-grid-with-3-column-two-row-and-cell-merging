# How to Arrange Children of Docking Containers Like a Grid

## Repository Description

This repository contains a WPF sample application that demonstrates how to arrange docked child panels in a grid-like layout using the Syncfusion DockingManager.

## Project Overview

The project is a .NET Framework 4.6 WPF application built to demonstrate advanced layout control with the Syncfusion DockingManager. Rather than using a traditional Grid, panel positioning is achieved through docking relationships so the UI visually appears as a grid with multiple columns and rows.

The main window is defined in XAML and hosts several ContentControl elements. Panels such as Solution Explorer, PropertyGrid, TreeView, PdfViewer, and Properties are docked relative to one another by configuring SideInDockedMode and TargetNameInDockedMode. This pattern is useful when building IDE-style desktop applications that require flexible and organized layouts.

## Technologies Used

- C# and WPF (.NET Framework 4.6)
- Syncfusion WPF DockingManager
- Syncfusion PropertyGrid, TreeViewAdv, and PdfViewer
- XAML for UI layout

## Key Concepts Demonstrated

- Docking multiple panels within a DockingManager
- Simulating grid-like layouts without a Grid control
- Aligning panels by targeting existing docked elements

## Usage

Open the solution in Visual Studio and run the application. Review the docking layout by examining the DockingManager configuration in MainWindow.xaml.
