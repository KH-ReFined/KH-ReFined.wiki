# RF_EnsurePrerequisites API Documentation


## Function Declaration
```cpp
bool RF_EnsurePrerequisites(const wchar_t* mod_path);
```

**Arguments:** `const wchar_t* mod_path` (path to the mod root)

**Must return:** A boolean. Return `true` if all required prerequisites are present and the module should be allowed to run, otherwise `false`.


## Overview
`RF_EnsurePrerequisites` is an optional exported function to let a module **self-disable** when it depends on external patches/files that are not installed.

- If your module does not export `RF_EnsurePrerequisites`, the default is `true`.
- If your module does export `RF_EnsurePrerequisites` and it returns `false`, the module is to be excluded.


## When It Runs
- Runs after `RF_ImportanceLevel` is read and before `RF_ModuleInit`.


## Example
```cpp
#define _CRT_SECURE_NO_WARNINGS

#include <Windows.h>

using namespace std;

HMODULE MAIN_HANDLE;
using GetFileSize_t = size_t(*)(const char*);
GetFileSize_t _getFileSize;

extern "C"
{
    __declspec(dllexport) bool RF_EnsurePrerequisites(const wchar_t* mod_path)
    {
        // Load the main ReFined module from the mod path so we can import YS::FILE::GetSize.
        wchar_t filepath[MAX_PATH];
        wcscpy(filepath, mod_path);
        wcscat(filepath, L"\\dll\\ReFined.KH2.dll");

        MAIN_HANDLE = LoadLibraryW(filepath);

        // FILE::GetSize is exported as a global function pointer; GetProcAddress
        // returns the address of that pointer, so dereference once to get the callable.
        _getFileSize = *(GetFileSize_t*)GetProcAddress(MAIN_HANDLE, "?GetSize@FILE@YS@@2P6A_KPEBD@ZEA");

        // Check for required game files that your patch modifies.
        // Replace these with the actual game file paths your module depends on.
        const char* requiredFiles[] = {
            "path/to/your_modified_file1.ext",
            "path/to/your_modified_file2.ext",
        };

        for (const char* file : requiredFiles)
        {
            // If file size is 0, the file doesn't exist or the patch isn't installed
            if (_getFileSize(file) == 0)
                return false;
        }

        return true;
    }

    __declspec(dllexport) void RF_ModuleInit(const wchar_t* mod_path)
    {
        ...
    }
}
```
