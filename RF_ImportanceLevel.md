# RF_ImportanceLevel API Documentation


## Variable Declaration
```cpp
uint8_t RF_ImportanceLevel = value;
```

**Type:** `uint8_t` (an unsigned 8-bit integer)

**Value:** One of: `0`, `1`, or `2`


## Overview
`RF_ImportanceLevel` is a module configuration variable that determines when your module gets initialized and executed compared to other modules in the Re:Fined framework. Think of it like a priority system - modules with higher priority run first.


## Valid Values
| Value | Name | Meaning |
|-------|------|---------|
| `0` | Standard | Default priority. Runs after Critical and Important modules. |
| `1` | Important | Elevated priority. Runs after Critical modules but before Standard ones. |
| `2` | Critical | Highest priority. Runs before all other modules. |

**Note:** While `uint8_t` can technically hold values from 0-255, the Re:Fined framework only recognizes `0`, `1`, and `2`.


## When to Use Each Priority Level
- **Critical (2):**: When your module provides essential functionality that other modules depend on, such as core patches or foundational systems.
- **Important (1):**: When your module needs to run before most other features but isn't critical to the framework itself.
- **Standard (0):**: Optional features, quality-of-life improvements, or modules that don't have dependencies on execution order.

### Execution Order
1. **First:** `RF_ImportanceLevel = 2` (Critical)
2. **Second:** `RF_ImportanceLevel = 1` (Important)
3. **Third:** `RF_ImportanceLevel = 0` (Standard)

**Applies to both module initialization and per-frame execution.**


## Important Notes
- **Export required:** Place `RF_ImportanceLevel` inside an `extern "C"` block and export it with `__declspec(dllexport)` so the framework can read it.
- **Optional declaration (spec):** If omitted, the intended default is Standard (`0`).
- **Load timing (spec):** Intended to be read before any other module functions/constructors.

## Usage Example
```cpp
#define _CRT_SECURE_NO_WARNINGS

#include <Windows.h>

using namespace std;

HMODULE MAIN_HANDLE;

extern "C"
{
    // Exported priority (design intent: 2=Critical, 1=Important, 0=Standard)
    __declspec(dllexport) uint8_t RF_ImportanceLevel = 2;

    // Module initialization (called once after load)
    __declspec(dllexport) void RF_ModuleInit(const wchar_t* mod_path)
    {
        // Your initialization code here
    }

    // Per-frame execution
    __declspec(dllexport) void RF_ModuleExecute()
    {
        // Your per-frame code here
    }
}
```
