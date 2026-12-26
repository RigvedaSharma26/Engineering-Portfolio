# 🔌 Inverter Circuit Using SG3524

A power electronics project that converts **DC from a battery into AC**, using an SG3524 PWM controller to switch MOSFETs that drive a step-up transformer.

![SG3524](https://img.shields.io/badge/SG3524_PWM-1b6ca8?style=flat-square)
![Conversion](https://img.shields.io/badge/DC_→_AC-2c7da0?style=flat-square)
![Power](https://img.shields.io/badge/Power_Electronics-468faf?style=flat-square)

## How it works

```mermaid
flowchart LR
    A[DC battery] --> C[MOSFET power stage]
    B[SG3524 PWM controller] --> C
    C --> D[Step-up transformer]
    D --> E[AC output]
```

## Components

| Part | Role |
|---|---|
| SG3524N | PWM switching signals |
| 90NF03L MOSFETs | Power switching |
| 12-0-12 transformer | Voltage step-up |
| BC557 transistors, capacitors, Zener diodes | Supporting circuitry |

## Applications
Backup power · Renewable energy systems · Power electronics learning
