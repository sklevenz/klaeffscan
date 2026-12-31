# KlaeffScan

[![CI](https://github.com/sklevenz/klaeffscan/actions/workflows/ci.yml/badge.svg)](https://github.com/sklevenz/klaeffscan/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.15-blue)
![Platform](https://img.shields.io/badge/Platform-macOS-lightgrey)
![Version](https://img.shields.io/github/v/tag/sklevenz/klaeffscan?label=Version)

Intelligent document scanning, OCR and AI-powered file naming.

(c) 2026 by KLÄFF Soft

Version 0.1.0

## Quick Reference

### Project Directory

    cd ~/dev/github.com/sklevenz/klaeffscan

### Manual Execution

Process all available scans immediately:

    .venv/bin/python klaeffscan.py

List available scans without processing or deleting files:

    .venv/bin/python klaeffscan.py --dry-run

### Service Management

Check the current service status:

    launchctl print gui/$(id -u)/com.klaeff.klaeffscan

Trigger an immediate execution:

    launchctl kickstart gui/$(id -u)/com.klaeff.klaeffscan

Stop automatic processing:

    launchctl bootout gui/$(id -u)/com.klaeff.klaeffscan

Start automatic processing:

    launchctl bootstrap gui/$(id -u) \
      ~/Library/LaunchAgents/com.klaeff.klaeffscan.plist

Restart the service after modifying the launch agent:

    launchctl bootout gui/$(id -u)/com.klaeff.klaeffscan

    cp launchd/com.klaeff.klaeffscan.plist \
      ~/Library/LaunchAgents/

    launchctl bootstrap gui/$(id -u) \
      ~/Library/LaunchAgents/com.klaeff.klaeffscan.plist

### Logging

Watch the application log in real time:

    tail -f ~/Library/Logs/KlaeffScan/klaeffscan.log

Show the last 50 log entries:

    tail -n 50 ~/Library/Logs/KlaeffScan/klaeffscan.log

Show application errors:

    grep ERROR ~/Library/Logs/KlaeffScan/klaeffscan.log

Show launchd errors:

    cat ~/Library/Logs/KlaeffScan/launchd-error.log

Open the log directory in Finder:

    open ~/Library/Logs/KlaeffScan

### Configuration

Edit the application configuration:

    nano config.json

Validate the configuration:

    .venv/bin/python -m json.tool config.json

Configuration changes take effect on the next execution.

### Scanner and Network Share

Check available scans:

    tree /Volumes/Scans/

Open the scanner directories in Finder:

    open /Volumes/Scans/Inbox
    open /Volumes/Scans/Bilder

### Diagnostics

Check the Python environment:

    .venv/bin/python --version

Check Python dependencies:

    .venv/bin/python -m pip check

Check OCRmyPDF:

    ocrmypdf --version

Check installed OCR languages:

    tesseract --list-langs

Verify OpenAI Keychain access without displaying the key:

    security find-generic-password \
      -a "$USER" \
      -s "KlaeffScan.OpenAI" \
      -w >/dev/null && echo "API key found"

### Update

Pull the latest version from GitHub:

    git pull

Update Python dependencies:

    .venv/bin/python -m pip install -r requirements.txt

Validate Python syntax:

    .venv/bin/python -m py_compile klaeffscan.py

Python source and configuration changes do not normally
require a service restart. KlaeffScan starts a new Python
process on each scheduled execution.


## Overview

KlaeffScan processes scanned documents and images from
a network share on macOS.

Images are moved directly to the desktop.
PDF documents are processed locally using OCRmyPDF.
OpenAI generates meaningful German document filenames without a leading date.
PDFs without readable text after successful OCR keep their original content
and filename, prefixed with `Unknown - `. The source modification time is
preserved. Filesystem creation time is not guaranteed to be preserved, and
neither filesystem timestamp necessarily represents the document date.

## Workflow

1. Scan documents using the network scanner.
2. Store scans in /Volumes/Scans/Bilder or /Volumes/Scans/Inbox.
3. KlaeffScan discovers new files.
4. Images are copied unchanged to the desktop.
5. PDF documents are converted into searchable PDFs.
6. OpenAI generates descriptive PDF filenames for documents with readable text.
   PDFs without readable text are labeled `Unknown - ` without an AI request.
7. Completed files are saved to the desktop.
8. Source files are deleted after successful processing.

## Requirements

- macOS
- Homebrew
- Python 3
- OCRmyPDF
- Tesseract with German and English language support
- OpenAI API key

## Installation

Install the required system packages:

    brew install python ocrmypdf tesseract-lang

Create the Python virtual environment:

    python3 -m venv .venv
    source .venv/bin/activate
    python -m pip install -r requirements.txt

## Configuration

Edit config.json to customize:

- Source directories
- Destination directory
- OCR languages
- OpenAI model
- Minimum file age
- Source deletion
- Logging

## OpenAI API Key

KlaeffScan uses the environment variable:

    OPENAI_API_READONLY_KEY

Alternatively, store the API key in the macOS Keychain:

    security add-generic-password \
      -a "$USER" \
      -s "KlaeffScan.OpenAI" \
      -w "$OPENAI_API_READONLY_KEY" \
      -U

## Manual Execution

    .venv/bin/python klaeffscan.py

## Dry Run

List available files without processing them:

    .venv/bin/python klaeffscan.py --dry-run

## Automatic Execution

The launchd configuration is located in:

    launchd/com.klaeff.klaeffscan.plist

Adjust all absolute paths in the plist to match the
local installation before copying it.

Install the launch agent:

    mkdir -p ~/Library/LaunchAgents
    mkdir -p ~/Library/Logs/KlaeffScan
    cp launchd/com.klaeff.klaeffscan.plist \
      ~/Library/LaunchAgents/

    launchctl bootstrap gui/$(id -u) \
      ~/Library/LaunchAgents/com.klaeff.klaeffscan.plist

KlaeffScan runs every 60 seconds while the user is logged in.

## Service Management

Check service status:

    launchctl print gui/$(id -u)/com.klaeff.klaeffscan

Run immediately:

    launchctl kickstart gui/$(id -u)/com.klaeff.klaeffscan

Stop automatic execution:

    launchctl bootout gui/$(id -u)/com.klaeff.klaeffscan

## Logging

    ~/Library/Logs/KlaeffScan/klaeffscan.log
    ~/Library/Logs/KlaeffScan/launchd.log
    ~/Library/Logs/KlaeffScan/launchd-error.log

## Safety

Source files are deleted only after successful publication.

Existing destination files are never overwritten.

Concurrent program executions are prevented using a file lock.

Interrupted processing may result in duplicate files.

No database is required.

## Privacy

OCR processing runs locally on the Mac.

A limited amount of extracted document text is transmitted
to the OpenAI API for filename generation.

API response storage is disabled. Other provider retention
policies may still apply.

API keys are not stored in the repository.

## Copyright

(c) 2026 by KLÄFF Soft
