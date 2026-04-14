# Reverse Engineering
This document contains loose instructions on how to reverse engineer the addresses for the database files (RELB).

## Glossary
|Term|Description|
|----|-----------|
| New Version | The *latest* version of the CreationKit |
| Previous Version | The version before the latest version of the CreationKit |
| Old Version | See **Previous Version** |
| Relative virtual address (RVA) | In an image file, this is the address of an item after it is loaded into memory, with the base address of the image file subtracted from it. |
| Pattern | The sequence of byte code that makes up the function/code we're trying to find. Often used to search for RVAs. |

## Requirements
- x64dbg

## RELB File Structure

## Setting up x64dbg

## Wine
1. Start CreationKit from Steam with `PROTON_LOG=1 STEAM_COMPAT_LAUNCHER_SERVICE=proton %command%`
2. Open log file in `~/steam-2722710.log` and copy the command at the top that looks like:
```bash
/home/yak/.local/share/Steam/steamapps/common/SteamLinuxRuntime_sniper/pressure-vessel/bin/steam-runtime-launch-client \
	--bus-name=:1.233 \
	-- \
	bash
```
3. Run that command, then use wine to run x64dbg in the same prefix:
```bash
wine /home/you/x64dbg/x64dbg.exe
```
4. Attach and enjoy

## How to find Addresses
### With a Pattern
If the previous version of the RELB has an RVA and a pattern like so:
```
2E0EC3F 0 4D8B00BA01040000488BCBFF15????????
```

We will want to search for the pattern in the new version and cross reference it with the ASM at the previous RVA to ensure we grab the correct RVA from the new version.

1. First navigate to the RVA in the old version:
    1. Open **x64dbg** and hit **Ctrl-G** and type `:$<RVA>` in this case its `:$2E0EC3F`
2. Right click the line it goes to, and select **Toggle Bookmark**
    1. This makes it easier to remember which line is the "first" one to get the RVA from
2. Read the assembly in the area
3. Search for the given pattern in the new version:
    1. Open **x64dbg** and hit **Ctrl-B** and paste in the pattern, in this case its 4D8B00BA01040000488BCBFF15????????
4. If it's just one result, double click the result and compare the ASM from the old version to the new version
5. If the ASM matches, find the line that looks like the line you bookmarked in step 2.1, right click and select **Copy** --> **RVA**
6. Paste the RVA into the new RELB and copy the pattern over from the old RELB also, so we end up with:
```
2EA925F 0 4D8B00BA01040000488BCBFF15????????
```

### No pattern
If the previous version of the RELB has an RVA, but no pattern like so:
```
5FE2A40 0 <nope>
```

We will want to go to the RVA in the old version and look for a pattern we can use OR strings.

#### Option 1: Find a Pattern
1. First navigate to the RVA in the old version:
    1. Open **x64dbg** and hit **Ctrl-G** and type `:$<RVA>` in this case its `:$5FE2A40`
2. Read the assembly in this area, for example:
```
0000000145FE2A40   | 8B41 14                  | mov eax,dword ptr ds:[rcx+14]                       |
0000000145FE2A43   | D1E8                     | shr eax,1                                           |
0000000145FE2A45   | A8 01                    | test al,1                                           |
0000000145FE2A47   | 74 09                    | je creationkit_sf_1_15_216_0.145FE2A52              |
0000000145FE2A49   | 48:8B49 08               | mov rcx,qword ptr ds:[rcx+8]                        |
0000000145FE2A4D   | E9 3BD90DFA              | jmp creationkit_sf_1_15_216_0.1400C038D             |
0000000145FE2A52   | 48:8D41 18               | lea rax,qword ptr ds:[rcx+18]                       |
```
3. We can try to extract a pattern here, but remove any addresses from the hexadecimal byte code and replace them with `??` per byte, like so:
```
8B 41 14 D1 E8 A8 01 74 ?? 48 8B 49 08 E9 ?? ?? ?? ?? 48 8D 41 18
```
4. Copy this pattern and change to the new version opened in **x64dbg**
5. Hit **Ctrl-B** and paste it in, make sure to uncheck **Start from Selection**
6. This part is less prescriptive, hopefully the results are only a handful, look at each result and compare the assembly it leads to and the surroundings, find the result that matches best. These results looked like:
```
Address          Disassembly                        Index
0000000145FC9CB0 mov eax,dword ptr ds:[rcx+14] <---- 0
0000000145FC9CD0 mov eax,dword ptr ds:[rcx+14] <---- 1
0000000145FCADF0 mov eax,dword ptr ds:[rcx+14] <---- 2
0000000145FCAE10 mov eax,dword ptr ds:[rcx+14] <---- 3
```
7. Right click the first line and hit **Copy** --> **RVA**, in this case it was the line that has `8B41 14`
8. Paste the RVA into the RELB
9. Paste the pattern into the RELB, if the pattern returns multiple results prefix the pattern with `v<Index>`, in this case it was the one with index 2, so our final RELB line is:
```
5FCADF0 0 v2_8B4114D1E8A80174??488B4908E9????????488D4118
```

### vtable
In some relb files you'll find a `vtable` prefixed pattern. This means you need to get the RVA of the function defined at that pattern. For example, say we have the following RELB line from the previous version:
```
B023F 0 vtable_need_4885D20F84????????48895C24??48896C24??48897424??5741544155415641574883EC??4D8BF1410FB6D84C8BE2488BF9488DB1????????4C8D6E??498BCD
```

1. Open x64dbg
2. Attach to the new version (**File** --> **Attach**)
3. Select the exe in the **Symbols**

![symbols](./images/re-symbols.png)

4. Find pattern (Ctrl-B) and paste the pattern (`4885D20F84????????48895C24??48896C24??48897424??5741544155415641574883EC??4D8BF1410FB6D84C8BE2488BF9488DB1????????4C8D6E??498BCD`)
5. Double click the reference
6. On the first line of the function, right click and select **Find references to** --> **To selected address**
7. Double click the new `jmp` reference
8. Right click the line, and choose **Copy** --> **RVA**
9. Paste the RVA in the new RELB file, and copy the pattern over like so (`B0064` is the NEW RVA)
```
B0064 0 vtable_need_4885D20F84????????48895C24??48896C24??48897424??5741544155415641574883EC??4D8BF1410FB6D84C8BE2488BF9488DB1????????4C8D6E??498BCD
```

### str
### v0

### in_
For RELB where we have `in_48895C24??4C897C24??44897C24??48894424??488D450048894424??4C8D8D????????4C8D45??488D55??488D4D??FF15????????488D4D??FF15????????448B8424????????498BD6488D8D????????E8????????` we need to do the following:

1. Search for that pattern
2. Once you find the pattern, look for a call to another function like:
```asm
CALL thunk_FUN_141b15510
```
3. Double click that function, that should bring you to a line with a `JUMP` instruction
```asm
JMP FUN_141b15510
```
4. Double click that function, and you should be at the address we need

### v_in
Some RELB have a pattern that looks like:

```
2B75650 0 v1_in_40534883EC20488BD9E8????????4885C074??488BCBE8????????80786803741E488BCBE8????????84C074??8B4368C1E816A80175??
```

For these, we need to find the function that matches the pattern `40534883EC20488BD9E8????????4885C074??488BCBE8????????80786803741E488BCBE8????????84C074??8B4368C1E816A80175??`.

1. In **x64dbg** attached to the new version, hit **Ctrl-B** and paste the pattern and search
2. Open the pattern, hopefully it's just one result
    1. If there are multiple results:
3. Right click the line it opens to (in this case its the line below) and choose **Find references to** --> **Selected addresses** OR hit **Ctrl-R**
```
00000001420112C0   | 40:53                    | push rbx                                            |
```
4. Open the reference it links to
5. On the `jmp` or instruction, right click and choose **Find references to** --> **Selected addresses** OR hit **Ctrl-R**
6. This will probably bring up multiple references (indexes added for documentation):
```
Index  Address          Disassembly                 
0      0000000142D5F870 call creationkit.14019DA71
1      0000000142D5FF4C call creationkit.14019DA71
2      0000000142DC5739 call creationkit.14019DA71
3      0000000142E6635A call creationkit.14019DA71
4      0000000142E88E34 call creationkit.14019DA71
5      0000000142EA99E7 call creationkit.14019DA71
```
7. Look at the pattern from earlier, it's prefixed with `v1` so we'll go to the reference at index `1`
8. Right click the line it brings you to and **Copy** --> **RVA**
9. Paste the RVA in the new RELB and copy the pattern over:
```
2D5FF4C 0 v1_in_40534883EC20488BD9E8????????4885C074??488BCBE8????????80786803741E488BCBE8????????84C074??8B4368C1E816A80175??
```

### .data RVAs
Some RELB (like ProgressWindow) require you to find references in `.data`. These are not findable with patterns or the above tactics. This will walk you through how to do it for Starfield's `ProgressWindow.relb`. Consider the following RELB where we've already found all of the RVAs except for `<.data RVA1>` and `<.data RVA2>`:

```
Progress Window
1
extended
2CAF05C 126 75??E8????????4C8D0D????????C6442428004C8BC648C744242000000000BAF4010000488BCFE8????????488903488B5C2440488B7424484883C4305FC3
C29600 128 E8????????458BB7180500004183FE0176??4183EE0174??458BCE4533C0488D15????????498D8F18050000E8????????8BF085C074??448D48FF4533C0488D
2F46170 112 48895C2408574883EC20488BDA8BF9FF15????????4885C074??FF15????????4C8BC38BD7488BC8E8????????488B5C24304883C4205FC3
<.data RVA1> 0 <nope>
<.data RVA2> 0 <nope>
BF6254 128 8B05????????FFC08905????????C5F057C9C4E1F22AC88B05????????C5F857C0C4E1FA2AC0C5F25EC8C5F259D6C57A2CCA443BCE74??418BF1488D47404889
```

1. Open the new version and attach **x64dbg**
2. Go to each RVA and look for `dword ptr ds:[0x<an addr>]`
3. At RVA `BF6254` we find the following asm:
```
0000000140BF6254   | 8B05 2E49EF0C            | mov eax,dword ptr ds:[14DAEAB88]                    |
0000000140BF625A   | FFC0                     | inc eax                                             |
0000000140BF625C   | 8905 2649EF0C            | mov dword ptr ds:[14DAEAB88],eax                    |
0000000140BF6262   | C5F057C9                 | vxorps xmm1,xmm1,xmm1                               |
0000000140BF6266   | C4E1F22AC8               | vcvtsi2ss xmm1,xmm1,rax                             |
0000000140BF626B   | 8B05 8B46EF0C            | mov eax,dword ptr ds:[14DAEA8FC]                    |
```
4. The addresses in the pointers in lines 254 and 26B are the ones we're interested in!

## Finding Loading Percentage
1. Open the old .exe and the RVA in the 3rd and 4th index (0 indexed) are the variables
2. At that RVA, find references. You'll probably find the string "Too many selected files to compile!" or similar in one of the functions that reference the variable
3. Find that same function in the new .exe using the string and look for the usage of the variable on a similar line in the new function

<img width="2334" height="534" alt="image" src="https://github.com/user-attachments/assets/911c9f6d-7bfc-4ebd-84d4-5a236fa3e054" />
