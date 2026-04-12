# Adding a New Creation Kit Version

This document covers the full process of registering a new Creation Kit executable version with CKPE and building its `.database` file from `.relb` patches.

---

## Overview

CKPE identifies supported Creation Kit executables via two mechanisms:

1. **CRC32 hash** of the exe file
2. **Key offset** — a known RVA in the loaded exe image where the version string lives

Both must be present in `VersionLists.cpp` for CKPE to accept the executable. If either is missing, CKPE will refuse to load with "Unsupported version of CreationKit".

---

## Step 1: Get the CRC32 Hash of the New Exe

CKPE uses standard CRC32 (zlib/gzip compatible, init `0xFFFFFFFF`, final XOR `0xFFFFFFFF`).

**cmd / bash (rhash):**
```sh
rhash --crc32 CreationKit_1_16_236_0.exe
```

Output:
```
79019BB6  CreationKit_1_16_236_0.exe
```

The rightmost column is already hexadecimal. Use it directly.

**PowerShell:**
```powershell
$bytes = [System.IO.File]::ReadAllBytes("CreationKit_1_16_236_0.exe")
$crc = [System.IO.Hashing.Crc32]::Hash($bytes)
"0x{0:X8}" -f ([System.BitConverter]::ToUInt32($crc, 0))
```

> Note: `System.IO.Hashing` requires .NET 6+. On older systems use a CRC32 tool or rhash instead.

---

## Step 2: Find the Version String Offset (RVA)

CKPE also checks a hardcoded RVA in the loaded exe image for the version string (e.g. `"1.16.236.0"`).

You can find this by opening the CreationKit in Ghidra/IDA and searching for that string to find its RVA.

For reference, known offsets from prior versions (Starfield):

| Version     | RVA        |
|-------------|------------|
| 1.14.78.0   | 0x875F550  |
| 1.15.216.0  | 0x84D9B40  |
| 1.15.222.0  | 0x84C7B20  |

---

## Step 3: Update the Header Enum

File: `CKPE.Starfield/Include/CKPE.Starfield.VersionLists.h`

Add the new entry to `EDITOR_EXECUTABLE_TYPE` and update `EDITOR_STARFIELD_LAST`:

```cpp
EDITOR_STARFIELD_1_15_222_0,
EDITOR_STARFIELD_1_16_236_0,
EDITOR_STARFIELD_LAST = EDITOR_STARFIELD_1_16_236_0,
```

---

## Step 4: Update VersionLists.cpp

File: `CKPE.Starfield/Src/CKPE.Starfield.VersionLists.cpp`

Add entries to all five maps/vectors:

### `_sallowedEditorVersion` (CRC32 hash map)
```cpp
{ 0x79019BB6ul, VersionLists::EDITOR_STARFIELD_1_16_236_0 },
```

### `_sallowedEditorVersion2` (key offset map)
```cpp
{ 0xXXXXXXXul, { "1.16.236.0", VersionLists::EDITOR_STARFIELD_1_16_236_0 } },
```
Replace `0xXXXXXXX` with the RVA found in Step 2.

### `_sEditorVersionStr` (display name — order must match enum)
```cpp
L"Starfield [v1.16.236.0]",
```

### `_sEditorVersion` (packed version number — order must match enum)
```cpp
MAKE_EXE_VERSION_EX(1, 16, 236, 0),
```

### `_sallowedDatabaseVersion` (database filename map)
```cpp
{ VersionLists::EDITOR_STARFIELD_1_16_236_0, L"CreationKitPlatformExtended_SF_1_16_236_0.database" },
```

---

## Step 5: Add .relb Patch Files

Place the `.relb` files for the new version under:

```
Database/SF/1_16_236_0/
```

Each `.relb` is a text file describing a single patch relocation entry.

---

## Step 6: Rebuild CKPE

Recompile the Starfield CKPE project. The new version will now be recognized on load.

---

## Step 7: Build the .database File

The `-PE*` command-line flags are injected by CKPE into the Creation Kit process. The `.bat` scripts must therefore run **from the CK install directory** where both the CK exe and CKPE `.asi`/`.dll` are present.

Recommended layout inside the CK install directory:

```
CreationKit_1_16_236_0.exe
CKPE_SF.asi
__CreateDatabase_sf_1_16_236.bat
__CreateDatabase_sf_1_16_236.ps1
base_sf_1_16_236_0/
    *.relb
```

### Create an empty database

**cmd (.bat):**
```bat
CreationKit_1_16_236_0 -PECreateDatabase
```

**PowerShell (.ps1):**
```powershell
& ".\CreationKit_1_16_236_0.exe" -PECreateDatabase
```

### Populate it from .relb files

**cmd (.bat):**
```bat
for %%I in (base_sf_1_16_236_0\*.relb) do CreationKit_1_16_236_0 -PEUpdateDatabase "%%I"
```

**PowerShell (.ps1):**
```powershell
Get-ChildItem ".\base_sf_1_16_236_0\*.relb" | ForEach-Object {
    & ".\CreationKit_1_16_236_0.exe" -PEUpdateDatabase $_.FullName
}
```

Or combine both steps in one script (see `Stuffs/__CreateDatabase_*.bat` for examples).

---

## Other Useful Database Commands

| Command | Description |
|---|---|
| `-PECreateDatabase` | Create empty database and save |
| `-PEUpdateDatabase "file.relb"` | Add or update a patch from a `.relb` file |
| `-PERemoveFromDatabase "name"` | Remove a patch by name |
| `-PEExtractFromDatabase "name" "out.relb"` | Export one patch to `.relb` |
| `-PEExtractAllFromDatabase "dir"` | Export all patches to a directory |

---

## Reference Files

| File | Purpose |
|---|---|
| `CKPE.Starfield/Include/CKPE.Starfield.VersionLists.h` | Enum definition |
| `CKPE.Starfield/Src/CKPE.Starfield.VersionLists.cpp` | Detection maps and version data |
| `CKPE/Src/CKPE.HashUtils.cpp` | CRC32 implementation |
| `CKPE.Common/Src/CKPE.Common.Interface.cpp` | PE command-line flag handling |
| `CKPE.Common/Src/CKPE.Common.RelocatorDB.cpp` | Database read/write implementation |
| `Stuffs/__CreateDatabase_*.bat` | Reference batch scripts |
| `Database/SF/` | Source `.relb` files by version |
