# XCOM 2: War of the Chosen · Faster Mission Loading

**RequestResources Fix · Public beta · Steam / Windows x64**

This patch targets a delay before tactical maps begin loading. In my heavily modded late-game campaign, the Blacksite loading screen took **85.7 seconds before the patch and 11.9 seconds after**. A new campaign or a different bottleneck may show little improvement. This is not a startup or general save-loading fix.

[Read the complete patcher](XCOM2-WotC-RequestResources-Patcher.html) · [Watch installation and comparison](https://youtu.be/2zotpYfO8ig) · [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3862452573) · [Nexus Mods](https://www.nexusmods.com/xcom2/mods/872)

## What changes

CPU profiling pointed to repeated copying of resource names in the game's `RequestResources` function. The patch moves the array header to temporary storage, clears the source header, then swaps the headers back after processing. This avoids deep copies of the strings on this path.

The HTML file contains the interface, JavaScript and both replacement blocks. It runs locally, requires no build step and creates a separate download. It cannot install the patch for you. No game executable is included.

| File offset | Bytes written | Bytes with different values |
| --- | ---: | ---: |
| `0xBBCB8F` | 22 | 22 |
| `0xBBCBCE` | 19 | 15 |
| **Total** | **41** | **37** |

Four bytes in the second block already have the intended values. A byte-by-byte comparison therefore reports 37 differences.

## Installation

**Subscribing alone does not install the fix.** Close the game and back up your saves first. Use a copy of a save for testing.

1. Open the [patcher source](XCOM2-WotC-RequestResources-Patcher.html) and choose **Download raw file**, or extract the HTML file from the Workshop or Nexus package. Open the saved HTML in Firefox or Edge.
2. Select the original `XCom2-WarOfTheChosen\Binaries\Win64\XCom2.exe` inside your XCOM 2 installation.
3. Once both checks pass, download `XCom2-RR-test.exe` to a separate folder.
4. Move the original `XCom2.exe` to a safe backup folder **outside the game installation**. Keep it for rollback.
5. Put the downloaded copy in the same `Win64` folder and rename it to **`XCom2.exe`**. Show file extensions in Explorer to avoid a double extension.
6. Launch normally. No AML checkbox is required. Check the first turn, models, equipment and audio.

**To undo:** Close the game, remove the patched copy and put your original executable back. Unsubscribing does not restore the executable.

## Compatibility and verification

Only the exact original build below is accepted. Other executable patches, including StackFix, are unsupported in combination. If verification fails, stop. Do not disable the checks. The hashes identify the expected files and do not guarantee stability with every campaign or mod list.

Both executables are 32,006,600 bytes. SHA-256 values:

~~~text
Original  d830aad0bdc5aea35e3a62f51cbd7f0c22b4d297ac3c02cdea37a746fde110ae
Patched   bf532a67089cb0069a81f595796cf1fe717b534adb97b145289ebc4c614c3f71
HTML      4a4e89e45d0b9ebe7d6cc7354d6ce76de5315686e197d26e252bbfaf9c3e00ab
~~~

To check a local file in PowerShell, run `Get-FileHash -Algorithm SHA256 .\XCom2.exe` in its folder. Substitute the HTML filename to compare the patcher itself.

## Reproduce the benchmark

Use the same strategy save just before launching the same mission. Keep hardware, mods and settings unchanged. Save a copy of `Launch.log` after each run. Compare the time from `LOADING MOVIE START` to the next tactical `LoadMap` entry. This interval is part of the loading screen, so do not add the two rows.

| Blacksite, author's test | Original | Patched |
| --- | ---: | ---: |
| Loading screen | 85.7 s | 11.9 s |
| Delay before LoadMap | 73.38 s | 0.12 s |

The video uses a separate visual measure from mission launch to the Skyranger interior. [Original, 3:04–4:38](https://youtu.be/2zotpYfO8ig?t=184) took about 94 seconds. [Patched, 5:32–5:50](https://youtu.be/2zotpYfO8ig?t=332) took about 18 seconds.

Reports of small or zero gains are useful too. Please include both times, the measurement points, campaign stage, approximate mod count and whether you use LWOTC. Please do not upload game executables or personal data.

## Credits

ZUOO (Steam) / TartamPuan (Nexus Mods). Developed with ChatGPT assistance in profiling analysis, binary patch design and patcher implementation. Gameplay tests and measurements by the author.

## License

The patcher and documentation are available under the [MIT License](LICENSE). This license does not cover XCOM 2 or its game files.
