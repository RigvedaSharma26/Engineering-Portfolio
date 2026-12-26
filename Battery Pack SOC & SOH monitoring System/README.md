# 🔋 Battery Pack SOC & SOH Monitoring System

Monitors a **7S7P lithium-ion (18650) battery pack** and estimates its state of charge (SOC) and state of health (SOH).

![Pack](https://img.shields.io/badge/Pack-7S7P_(49_cells)-1b6ca8?style=flat-square)
![Cells](https://img.shields.io/badge/Cells-18650_Li--ion-2c7da0?style=flat-square)

## How it works

```mermaid
flowchart LR
    A[7S7P battery pack] --> B[Voltage monitoring]
    A --> C[Current sensing]
    B --> D[Microcontroller]
    C --> D
    D --> E[SOC estimate]
    D --> F[SOH estimate]
```

## Features
- State of charge estimation
- Battery health monitoring and performance diagnostics
- Multi-cell safety monitoring

## Applications
Electric vehicles · Energy storage · Battery management research
