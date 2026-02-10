# RF_CheckConfig API Documentation


## Function Declaration
```cpp
uint32_t* RF_CheckConfig();
```

**Arguments:** None

**Must return:** A packed representation of a `ReFined::ConfigMenu::Entry` (returned as `uint32_t*`), which Re:Fined converts into a Config menu entry.


## Overview
`RF_CheckConfig` allows your module declare a Config menu entry (typically a toggle or small option set) that the main Re:Fined mod will add to the in-game Config menu. This entry has a max of 3 states.

- If your module does not export `RF_CheckConfig`, nothing is added to the Config menu.
- If your module does export `RF_CheckConfig`, the main Re:Fined mod reads what you return and appends the entry.


## Required Companion Export: `CONFIG_SEEK`
If you export `RF_CheckConfig`, you **must also** export a variable named `CONFIG_SEEK`.

```cpp
// Set by the main mod; exported name must be exactly CONFIG_SEEK.

extern "C"
{
__declspec(dllexport) uint8_t* CONFIG_SEEK;
}
```

What it means:
- The main mod sets `CONFIG_SEEK` to point at the **stored selection value** for the Config entry your module added.
- Read `*CONFIG_SEEK` as the module’s current selection/state (e.g., 0 = first option, 1 = second option, 2 = third option).
- `CONFIG_SEEK` is only valid after the main mod has processed your `RF_CheckConfig` return; read it during `RF_ModuleInit` or later.

**Note:** The exported name must be exactly `CONFIG_SEEK`. Use `extern "C"` to avoid C++ name mangling.


## When It Runs
- Runs after `RF_ImportanceLevel` is read and before `RF_ModuleInit`.
- Because it runs before ModuleInit, you can safely read `*CONFIG_SEEK` inside ModuleInit/ModuleExecute once the main mod has set it.


## Return Data Layout (Packed Entry)
`RF_CheckConfig` returns a pointer to an array of 32-bit integers that the main mod interprets like this (each value is effectively `uint16_t` data, packed into `uint32_t` slots for simplicity):

1. `arr[0]` = `Count` (how many options/buttons the entry exposes; max 3 — toggles or tri-state only)
2. `arr[1]` = `TitleID` (string ID for the Config menu label)
3. Next `Count` values = `ButtonIDs` list (string IDs for each option label)
4. Next `Count` values = `DescriptionIDs` list (string IDs for each option description)
5. Next `Count` values = Bitwise setting for each option in the entry `0x00` = OFF, `0x01` = Option1, `0x02` = Option2, `0x03` = Option3.

Total length is:
$$2 + 2 \times Count$$


## Example
```cpp
#define _CRT_SECURE_NO_WARNINGS

#include <Windows.h>
#include <cstdint>
#include <cstdlib>
#include <cstring>

extern "C"
{
    __declspec(dllexport) uint8_t* CONFIG_SEEK; // Set by the main mod; main mod guarantees it.

    __declspec(dllexport) uint32_t* RF_CheckConfig()
    {
        // Define your Config entry here (example: 2-option toggle).
        // Layout: { Count, TitleID, ButtonIDs..., DescriptionIDs... }
        uint32_t temp[] = {
            0x02,   // Count
            0xAAAA, // Title ID
            0xA001, // ButtonID1
            0xA002, // ButtonID2
            0xA011, // DescriptionID1
            0xA012, // DescriptionID2
            0x01,   // Bitwise1 
            0x02    // Bitwise2
    };

        char* alloc = (char*)malloc(sizeof(temp));
        memcpy(alloc, temp, sizeof(temp));
        return reinterpret_cast<uint32_t*>(alloc); // Main mod consumes this.
    }

    __declspec(dllexport) void RF_ModuleInit(const wchar_t* mod_path)
    {
        (void)mod_path;

        // The main mod sets CONFIG_SEEK to the selected option value; not expected to be null.
        if (*CONFIG_SEEK == 0x01)
        {
            // Apply your enabled behavior here.
        }
    }
}
```
