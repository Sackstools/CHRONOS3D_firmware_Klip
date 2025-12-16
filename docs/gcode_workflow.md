# Klipper G-Code Workflow

This document provides a technical overview of how G-code commands are processed within the Klipper firmware. Understanding this workflow is essential for developers looking to add new features or customize Klipper's behavior.

## High-Level Overview

Klipper's G-code processing is designed to be modular and extensible. The workflow can be broken down into the following stages:

1.  **Input & Buffering:** G-code commands are read from an input source (e.g., a virtual serial port or a file) and buffered for processing.
2.  **Parsing:** The raw G-code text is parsed to identify the command and its parameters.
3.  **Dispatch:** The parsed command is sent to a central dispatcher, which looks up the appropriate handler function from a registry of commands.
4.  **Execution:** The registered handler function is executed, which typically involves interacting with the printer's hardware (e.g., moving the toolhead, setting a temperature).
5.  **Response:** A response (e.g., `ok`) is sent back to the input source to acknowledge the command's completion.

This entire process is managed by a few key components, which are described below.

## Key Components

The G-code workflow is primarily managed by the following files and classes:

### `klippy/gcode.py`

This file is the heart of G-code processing in Klipper. It contains two essential classes:

*   **`GCodeIO`**: This class is responsible for the low-level reading and writing of G-code commands. It reads data from a file descriptor (`gcode_fd`), buffers incoming commands, and writes responses back. In a typical setup, this file descriptor is a pseudo-tty (a virtual serial port) that allows a host application like OctoPrint to communicate with Klipper.

*   **`GCodeDispatch`**: This class acts as the central command router. Its primary responsibilities are:
    *   **Command Registration**: It provides a `register_command()` method that other parts of the Klipper code (known as "extras") can use to add new G-code commands.
    *   **Parsing**: It parses incoming G-code strings into a command and a dictionary of parameters.
    *   **Dispatching**: It looks up the command in its registry and calls the associated handler function.
    *   **Error Handling**: It manages errors that occur during command execution and sends appropriate error messages back to the host.

### `klippy/klippy.py`

This is the main entry point for the Klipper host software. During startup, it loads the printer configuration and initializes all the enabled "extra" modules found in the `klippy/extras/` directory. This initialization process is what allows the extra modules to register their custom G-code commands with the `GCodeDispatch` class.

### `klippy/extras/`

This directory contains a wide variety of modules that extend Klipper's core functionality. Many of these modules add new G-code commands to control specific hardware or implement advanced features.

## The Command Registration and Execution Flow

The power of Klipper's G-code handling lies in its dynamic registration system. Here's how it works, using the `gcode_move.py` module as an example:

1.  **Initialization**: When Klipper starts, `klippy.py` loads the `gcode_move.py` module (among others).

2.  **Registration**: The `GCodeMove` class in `gcode_move.py` is instantiated. In its `__init__` method, it gets a reference to the central `gcode` object (an instance of `GCodeDispatch`) and registers its command handlers:

    ```python
    # From klippy/extras/gcode_move.py
    class GCodeMove:
        def __init__(self, config):
            # ...
            gcode = self.printer.lookup_object('gcode')
            handlers = ['G1', 'G20', 'G21', ...]
            for cmd in handlers:
                func = getattr(self, 'cmd_' + cmd)
                gcode.register_command(cmd, func, False, desc)
            gcode.register_command('G0', self.cmd_G1)
            # ...
    ```

3.  **Processing a Command**: When a `G1` command is received by `GCodeIO`, it is passed to `GCodeDispatch`. The dispatcher finds that the `G1` command is registered to the `cmd_G1` method of the `GCodeMove` object and calls it.

4.  **Execution**: The `cmd_G1` method then executes the logic for a linear move. It parses the command's parameters (e.g., X, Y, Z, F), calculates the target position, and calls the `toolhead.move()` function to schedule the physical movement.

    ```python
    # From klippy/extras/gcode_move.py
    def cmd_G1(self, gcmd):
        # Move
        params = gcmd.get_command_parameters()
        # ... (parameter parsing logic) ...
        self.move_with_transform(self.last_position, self.speed)
    ```

This modular approach makes it straightforward to trace the implementation of any G-code command and allows developers to easily add new commands by creating new files in the `klippy/extras/` directory.

## Visual Workflow Diagram

The following sequence diagram illustrates the flow of a `G1` command through the system.

```mermaid
sequenceDiagram
    participant Host as Host (e.g., OctoPrint)
    participant GCodeIO
    participant GCodeDispatch
    participant GCodeMove as gcode_move.py
    participant Toolhead

    Host->>+GCodeIO: Sends "G1 X10 F600"
    Note right of GCodeIO: Reads from file descriptor
    GCodeIO->>+GCodeDispatch: _process_commands("G1 X10 F600")
    GCodeDispatch->>GCodeDispatch: Parse command and parameters
    Note right of GCodeDispatch: Finds handler for 'G1'
    GCodeDispatch->>+GCodeMove: cmd_G1(gcmd)
    GCodeMove->>GCodeMove: Calculate new position
    GCodeMove->>+Toolhead: move([10, ...], speed)
    Toolhead-->>-GCodeMove: Returns after scheduling move
    GCodeMove-->>-GCodeDispatch: Returns
    GCodeDispatch->>GCodeIO: gcmd.ack() -> respond_raw("ok")
    GCodeIO->>-Host: Writes "ok"
```