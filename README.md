# PySentinel
Python-based system health monitoring and analysis tool.


# PySentinel – System Health Monitoring Tool

PySentinel is a Python-based system monitoring tool that scans
configured folders and reports disk usage, folder size, and
the largest files.

## Features

- Disk space monitoring
- Folder size analysis
- Large file detection
- Configurable warning thresholds
- OK, WARN and FAIL health statuses
- Coloured terminal output
- JSON configuration
- Persistent health history
- Historical failure summary
- Object-oriented programming
- Modular code structure
- Exception handling

## Project Structure

- main.py – Main application
- checks.py – System monitoring classes
- config.py – Configuration and history management
- config.json – Application settings
- history.json – Saved health reports

## Requirements

Python 3.8 or later.

No external packages are required.

## How to Run

Run the system health monitor:

    python main.py

View historical health statistics:

    python main.py --summary

## Configuration

Edit config.json to change folders, warning thresholds,
failure thresholds, and the number of largest files displayed.

## Health Statuses

OK – System check is within acceptable limits.

WARN – System check has reached a warning threshold.

FAIL – System check has reached a failure threshold.

## Technologies

- Python
- Object-Oriented Programming
- Inheritance
- JSON
- File Handling
- Exception Handling
- Command-Line Arguments
