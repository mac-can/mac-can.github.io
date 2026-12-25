---
layout: single
title:  "PCBUSB-Utilities - Version 0.6.3 released"
tag: PCBUSB-Utilities
categories: Change-log Utilities macOS Peak PCBUSB
artifacts: https://github.com/mac-can/PCBUSB-Utilities/releases/tag/v0.6.3
release: Version 0.6 SR3 (Service Release of December 24, 2026)
---
[**{{ page.release }}**]({{ page.artifacts }}):

### `can_moni` - Version 0.6 SR3 of December 24, 2026:
- Fixed findings from AI code analysis (Codex CLI with GPT-6.2-Sol)

### `can_send` - Version 0.6 SR3 of December 24, 2026:
- Added initial revision of utility `can_send`

### `can_test` - Version 0.6 SR3 of December 24, 2026:
- Added option `--extended` to send 29-bit identifier
- Fixed findings from AI code analysis (Codex CLI with GPT-6.2-Sol)

### All Utilities:
- Adapted CAN FD bitrates to Tq of 12.5 ns and CiA samplepoint recommendation
- Changed program exit codes to `1` for all possible errors that may occur
- Updated deployment target (macOS 15 according to PCBUSB Library)
- Compiled against PCBUSB v0.13.1 sources as Universal macOS Binary
