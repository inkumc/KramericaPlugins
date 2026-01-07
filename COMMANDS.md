# Essential Commands for KramericaPlugins

This document outlines key commands and information for working with this repository.

## 1. Project Overview

*   **Solution**: `KramericaPlugins.sln`
*   **Framework**: .NET Framework 4.5
*   **Type**: NopCommerce Plugins (Visual Studio 2012 solution)

## 2. Git Workflow

Common commands for version control:

*   **Check Status**:
    ```bash
    git status
    ```
    *Shows modified, staged, and untracked files.*

*   **View Commit History**:
    ```bash
    git log --oneline --graph --decorate --all
    ```
    *Visualizes the commit graph.*

*   **View Changes**:
    ```bash
    git diff
    ```
    *Shows unstaged changes in the working directory.*

*   **Create a Branch**:
    ```bash
    git checkout -b feature/your-feature-name
    ```
    *Creates and switches to a new branch.*

## 3. Code Navigation (Linux/Terminal)

Since this is a large codebase, these commands help find files and content:

*   **Find C# Files**:
    ```bash
    find . -name "*.cs"
    ```

*   **Search for Text** (e.g., finding where "Payment" is used):
    ```bash
    grep -r "Payment" .
    ```

*   **Count Lines of Code** (in C# files):
    ```bash
    find . -name "*.cs" | xargs wc -l
    ```

## 4. Build & Run (Prerequisites)

This project requires a .NET Framework 4.5 build environment.

*   **Windows**: Open `KramericaPlugins.sln` in Visual Studio 2012 or later.
*   **Linux**: Requires Mono.
    *   Build command (if Mono is installed):
        ```bash
        xbuild KramericaPlugins.sln
        ```
        *Note: `xbuild` is the Mono equivalent of MSBuild for older projects.*

## 5. Directory Structure

*   `Plugins/`: Contains source code for various NopCommerce plugins.
*   `packages/`: NuGet packages (dependencies).
