---
permalink: /wrapper/canapi-v3/
layout: single
toc: true
toc_sticky: true
title: CAN Interface API by UV Software
---
CAN&nbsp;API&nbsp;V3 is a wrapper specification by UV&nbsp;Software that defines a uniform programming interface for CAN hardware from different vendors across multiple operating systems.
Its purpose is to facilitate the development of vendor-independent, cross-platform CAN applications.

## CAN Interface Wrapper Specification

Originally, the CAN Interface API was based on an interface definition as part of a microcontroller hardware abstraction layer for an 82527-compatible on-chip CAN controller.
It was developed for use by (simple hand-coded) CANopen applications and migrated to different microcontroller types (even if the CAN peripherals on the micro had a different design).

### CAN API V1

What works on microcontrollers should also work on PCs.
The interface definition was then used as a wrapper specification for different CAN devices from various vendors: e.g. for IXXAT, PEAK, Vector, Kvaser, and also for Linux-CAN (aka SocketCAN).

### CAN API V2

Managing 14 virtual Basic-CAN message boxes and a FIFO upon a virtual Full-CAN message box was a little bit over-engineered and error-prone.
Version 2 optimized the interface definition to have an easy-to-use API following an _init-start-read-write-stop-exit_ pattern.

### CAN API V3

Version 3 is the latest revision of the CAN Interface API specification.
It introduces support for CAN FD, including long frames and higher data bit rates, selectable operating modes, blocking read operations, and multi-channel operation.
Companion modules are provided for bit-rate conversion and CAN message formatting.

## CAN Interface API, Version 3

{% include figure image_path="/assets/images/canapi_macos.png" alt="CAN API V3 for macOS" caption="CAN API V3 on macOS<sup>&reg;</sup> (Copyright &copy; 2012-2023 by UV Software, Berlin)" %}

### API

In case of doubt the source code:
{% include figure image_path="/assets/images/canapi_c_api.png" alt="CAN API V3 (C API)" caption="CAN API V3 C Interface (Copyright &copy; 2004-2023 by UV Software, Berlin)" %}

### Documentation

The CAN API V3 reference documentation is available [here](https://uv-software.github.io/CANAPI-Docs). 

### SDKs

CAN API V3 is available either as an integral part of a native macOS driver library or through a wrapper library for a vendor-specific CAN API.
The following table lists the available SDKs for macOS and Windows.

| CAN&nbsp;API&nbsp;V3 SDK | macOS<sup>&reg;</sup><br/>Driver Library | macOS<sup>&reg;</sup><br/>Wrapper Library | Windows<sup>&reg;</sup><br/>Wrapper Library |
|:-------------- |:--------------------:|:---------------------:|:-----------------------:|
| [PCAN-USB Interfaces](/wrapper/PCANBasic/)   | :x: | :heavy_check_mark: | :heavy_check_mark: |
| [TouCAN USB Interfaces](/wrapper/RusokuCAN/) | :heavy_check_mark: | (:heavy_check_mark:)<sup>*</sup> | :x: |
| [CAN Leaf Interfaces](/wrapper/KvaserCAN/)   | :heavy_check_mark: | (:heavy_check_mark:)<sup>*</sup> | :heavy_check_mark: |

_<sup>*)</sup> The CAN API V3 interface is included in the driver library SDK. No separate wrapper SDK is required._
