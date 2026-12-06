---
layout: single
title:  "PCBUSB-Library - Version 0.13.1 released"
tag: PCBUSB-Library
categories: Change-log Drivers macOS Peak PCBUSB
artifacts: https://github.com/mac-can/PCBUSB-Library/releases/tag/v0.13.1
release: Version 0.13.1 (Build 2203 of December 3, 2026)
---
[**{{ page.release }}**]({{ page.artifacts }}):

### Major changes:
- synchronized PCBUSB header with PCANBasic header from PEAK's version 4.10.1
- deployment target set to macOS 15 (Sequoia); machine type x86_64 and arm64
- fixed a bug with occasional timestamp jumps of ~2.8 seconds (PCAN-USB only)
- fixed a bug with setting listen-only mode off after initialization
- fixed a scheduling issue with CAN_WriteFD in burst mode
- fixed a bug with parameter PCAN_MESSAGE_FILTER
- optimized CAN FD bitrate string conversion
- activated logging of raw URB frames
- updated the 'blocking read' example
- updated the Python wrapper

### Discontinuation note:
Support for legacy Intel-based macOS versions, dating back to macOS 10.13 (High Sierra), is being discontinued.
Future releases will continue to be provided as Universal Binaries for both Intel and Apple Silicon, but will target only officially supported macOS versions.
Existing releases will remain available but will no longer receive updates, bug fixes, or technical support for legacy macOS versions.

### Artifacts:
- library as Universal macOS Binary ([macOS_Library_for_PCANUSB_v0.13.1.tar.gz](https://github.com/mac-can/PCBUSB-Library/releases/download/v0.13.1/macOS_Library_for_PCANUSB_v0.13.1.tar.gz))
