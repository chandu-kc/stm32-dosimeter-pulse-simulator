# UART Command Protocol  
STM32-Based Pulse Generator for Dosimeter Testing

---

## 1. Purpose
This document describes the **UART command protocol** used to control pulse generation for radiation dosimeter testing.

The protocol allows a host PC to configure:
- Timer selection
- Pulse output mode
- Pulse rate (pulses per minute)

All commands are sent via **UART** using a terminal application (e.g., Bray’s Terminal).

---

## 2. Communication Details
- **Interface**: UART
- **Direction**: Host → STM32
- **Command Type**: ASCII text
- **Termination Character**: `@`

---

## 3. Command Format

<TIMER><PIN_MODE><PULSE_RATE>@


---

## 4. Command Fields

### 4.1 Timer Field
| Value | Description |
|-----|-------------|
| `1` | Select Timer 1 |
| `2` | Select Timer 2 |

---

### 4.2 Pin Mode Field
| Value | Description |
|-----|-------------|
| `PIN` | Normal pulse output |
| `PNI` | Inverted pulse output |

---

### 4.3 Pulse Rate Field
- Numeric value
- Represents **pulses per minute**
- Range depends on timer clock and configuration

**Example:**
2000 → 2000 pulses per minute


---

### 4.4 End Character
| Character | Description |
|----------|-------------|
| `@` | Marks end of command |

---

## 5. Example Commands

### Normal Pulse
1PIN2000@

### Inverted Pulse
1PNI2000@

---

## 6. Pulse Timing Behavior

### 6.1 Normal Pulse Mode (`PIN`)
- **OFF time**: Fixed **20 µs**
- **ON time**: Remaining portion of the pulse period
- Suitable for standard radiation pulse simulation

|20µs OFF|========== ON (remaining period) =========|


---

### 6.2 Inverted Pulse Mode (`PNI`)
- **ON time**: Fixed **20 µs**
- **OFF time**: Remaining portion of the pulse period
- Used for inverse pulse logic testing

|====20µs ON====|____________ OFF (remaining period) ____________|


---

## 7. Pulse Period Calculation

Pulse period is derived from the pulse rate:

Pulse Period (seconds) = 60 / Pulses per Minute

### Example (2000 pulses/min):
60 / 2000 = 30 ms


| Mode | Fixed Time | Variable Time |
|----|-----------|--------------|
| PIN | OFF = 20 µs | ON ≈ 29.98 ms |
| PNI | ON = 20 µs | OFF ≈ 29.98 ms |

---

## 8. Error Handling
- Commands without `@` are ignored
- Invalid timer or pin mode values are rejected
- No pulse output is generated on invalid commands

---

## 9. Design Rationale
- Simple ASCII-based protocol for ease of testing
- Human-readable commands
- Deterministic timing using hardware timers
- Supports dosimeters sensitive to both rising and falling edges

---

## 10. Notes
- Timing accuracy depends on STM32 timer clock configuration
- UART baud rate must match terminal settings
- Pulse outputs are hardware-timer driven (no software delays)

---

## 11. Revision History
| Version | Description |
|-------|-------------|
| 1.0 | Initial release |
