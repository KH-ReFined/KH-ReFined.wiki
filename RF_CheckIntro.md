# RF_CheckIntro API Documentation

## Function Declaration
```cpp
uint32_t* RF_CheckIntro();
```


**Arguments:** None

**Must Return:** A packed representation of `ReFined::Intro::Entry` (as uint32_t*), which Re:Fined converts into an entry for the New Game options.


## Overview
`RF_CheckIntro` lets your module add a new custom choice to the game’s **New Game / Intro** options.

This entry supports up to **3 states**.

- If your module does not export `RF_CheckIntro`, nothing happens.
- If your module does export `RF_CheckIntro`, the main Re:Fined mod reads what you return and adds a new selection entry to the New Game menu.


## Required Companion Export: `INTRO_SEEK`
If you export `RF_CheckIntro`, you **must also** export a variable named `INTRO_SEEK`.

```cpp
    __declspec(dllexport) uint8_t* INTRO_SEEK; // Set by the main mod.
```

What it means:
- The main mod sets `INTRO_SEEK` to point at the **stored selection value** for the Intro entry your module added.
- Read `*INTRO_SEEK` as the module’s selection state.

Selection values:
- `0` = first option
- `1` = second option
- `2` = third option

What you do with it:
- `INTRO_SEEK` is only valid once the main mod has installed your entry, so read it during `RF_ModuleExecute`.

**Note:** The exported name must be exactly `INTRO_SEEK`. Using `extern "C"` avoids C++ name mangling.


## Return Data Layout (Packed Entry)
`RF_CheckIntro` returns a pointer to an array of 32-bit integers that the main mod interprets like this:

1. `arr[0]` = `Count` (how many choices/buttons)
2. `arr[1]` = `FlairID`
3. `arr[2]` = `TitleID`
4. Next `Count` values = `ButtonIDs` list
5. Next `Count` values = `DescriptionIDs` list

So the total length is:
$$3 + 2 \times Count$$


## Example

```cpp
#define _CRT_SECURE_NO_WARNINGS

#include <Windows.h>
#include <cstdint>
#include <cstdlib>
#include <cstring>

using namespace std;

HMODULE MAIN_HANDLE;

extern "C"
{
   __declspec(dllexport) uint8_t* INTRO_SEEK; // Set by the main mod.

   __declspec(dllexport) uint32_t* RF_CheckIntro()
   {
      char* _allocMemory = (char*)malloc(0x07 * 0x04); // Allocate the space for the New Game entry.
      uint32_t _tempInt[] = { 0x02, 0x5730, 0xFFFF, 0x5738, 0x5739, 0x5731, 0x5732 }; // Define the New Game entry.

      memcpy(_allocMemory, _tempInt, 0x07 * 0x04); // Copy the New Game entry to the allocated memory (This is necessary because C++ is C++)
      return reinterpret_cast<uint32_t*>(_allocMemory); // Return the pointer to the entry, which Main Mod will make use of.
   }

    __declspec(dllexport) void RF_ModuleExecute()
    {
      if (INTRO_SEEK != nullptr && *INTRO_SEEK != 0x00) // If the New Game option is set to a non-zero state
        {
          ...
        }
    }
}
```