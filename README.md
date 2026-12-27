# Voltage-Meter

[Legacy / Archived]

## Overview

Analog voltage measurement sketch; signal input on an analog pin with serial readout.

## Source-Derived Parameters

Pin assignments and constants are defined in the sketch source
(e.g. analog input on A0 where specified). Supply voltage, reference
components, and physical wiring are
`[Not specified in source; verify against physical hardware]`.

## System Flow

```mermaid
flowchart LR
  N0["Input"] --> N1["Analog pin"] --> N2["Convert"] --> N3["Serial"]
```

## Dependencies

Arduino core only

## License

MIT License. Copyright (c) 2026 Yi-Xuan (Starke) Wang.
