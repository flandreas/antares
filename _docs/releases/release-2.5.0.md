---
layout: single
header:
overlay_image: /assets/images/splash2.png
show_overlay_excerpt: false
sidebar: { nav: "releases" }
---

**Release Date**: December 5, 2026

For this release, we've done an extensive review of the code base to search for technical defects and potential for all sorts of improvements. We've found quite a number of those, and fixed them all.

This release also come with a couple of new feature which deserve to be mentioned explicitly.

### Subcircuit windows

The new feature "Subcircuit" window allows to display the inner circuit of a subcircuit instead of its symbol. In a subcircuit's properties, choose "Circuit" for the new property "Display" to switch to this new display mode. This might be useful when writing tutorials where displaying a subcircuit's internals are important to understand how the surrounding circuit works, especially during simulation.

![Subcircuit window](/assets/images/user-manual/subcircuits/subcircuit-window-edit.png)

### Karnaugh maps

Truth tables now have a new tab "Karnaugh Map" that displays a truth table's output variable as an interactive Karnaugh map. You can change the table's cells by clicking on them, and the Karnaugh map and the output's logic expression get updated immediately.

![Karnaugh map](/assets/images/user-manual/circuits/karnaugh-map.png)

### Built-in counter component

The folder "Counter" in the "Standard Library" now contains a new built-in, versatile counter components that uses the IEC 60617 symbol style. This is a slight deviation from Antares' principle that as many library components as possible are not built-in, but contain an inner circuit you can dive into. It turned out that for some components, there are simply too many different variants to apply this principle consistently, and counter is definitively one of them. We consider adding more built-in components like this in the future, e.g. for arithmetic components like adders.

![Counter](/assets/images/user-manual/base-library/counter-edit.png)

### Miscellaneous

Other notable feature include Verilog export, exporting waveform (.vcd) files from oscilloscope, importing / exporting Logisim memory files, and a new action palette that helps quickly find actions in the main menu.

### Breaking changes

> :warning: **Breaking Change #1292**: We've changed the behavior when starting the simulation. The new approach in Antares now is to suppress edge-triggering during the start-up phase. This might change the behavior of your existing circuits.

> :warning: **Breaking Change #1293**: Asynchronous preset/clear in flip-flops didn't have precedence over clock tick handling, which was fixed with this release.  This might change the behavior of your existing circuits.

# Features

**#710: "Subcircuit window" component:** Subcircuits have a new property "Display" whose value "Circuit" displays the inner circuit within a subsystem rectangle instead of the subcircuit's symbol.

**#1275: Improvements in memory contents dialog:**
- Paging: the memory editor stopped at 1,024 rows. It now pages through the whole address space with an address field (Ctrl/Cmd+G), previous/next and "Show current".
- Jumping: Jump to a particular memory address
- Logisim memory images: import of v2.0 raw and v3.0 hex word images; export as raw or addressed.
- Sparse memory: reads no longer allocate segments; compressed persistence writes and skips zero runs instead of walking every address.

**#1276: Export waveforms (.vcd) from oscilloscope:** Use "File → Export → Export Waveforms" to export a .vcd file during simulation.

**#1277: Action palette:** "Help → Find Action" shows a list of all menu actions, including a search field. Double-clicking on an action in the list executes the action.

**#1279: "Up" and "Down" in "Search" palette:** SHIFT + CMD + F opens the search palette for searching components in a circuit. If a search finds many matches, the new buttons "Up" and "Down" selects one match after the other.

**#1280: Karnaugh maps:** Display truth tables as Karnaugh maps, including editing cells and instant recalculation of logic expressions.

**#1281: Verilog export:** Export an Antares circuit as Verilog file.

**#1295: Set memory cell value in use case:** Introduce a new DSL function that allows an Antares use case to alter a cell in a memory.

**#1296: Built-in counter component:** The "Counter" folder in the "Standard Library" not contains a versatile built-in counter using the IEC 60617 symbol style.

# Improvements

**#1134: Don't create non-hidden directories in user's home:** The initial app data directory on Linux is now according to the XDG standard.

**#1270: Build separate archives for core and UI code:** The previous source repository produced a single fat JAR containing the core logic and the entire Java Swing UI (including dependencies), which was also deployed to the Antares backend application. This led to an unnecessarily large memory footprint, resulting in cloud hosting costs that are higher than necessary. Separated the core code from the UI code, built separate JAR files, and deploy only the core JAR to the backend.

**#1272: Display warning if Antares.jar is started with newer JVM that recommended:** See bug #1271.

**#1274: Many internal technical fixes and improvements:** We've performed a deep code analysis that search for technical bugs and possibilities for improvements:
- Fixed state issues during simulation
- Oscillation detection
- Performance and memory consumption during simulation
- Possible file truncation or loss due to errors during file saving
- Undo history truncation after 50 snapshots
- Memory leaks
- EDT blocking during remote calls from dialogs
- Editor performance with large selections

**#1278: Circuit input/output naming with copy/paste:** Pasted or clashing circuit pins kept their base name and count up (A3 → A4, Clk → Clk2) instead of becoming I7/O3; a pasted group keeps its order with one common offset (D0, D1 into a circuit with D0..D3 → D4, D5).

**#1282: Change default "Connect method" to "Set points manually":** The previous default method in new installations was "Auto-connect", which was historically the first method implemented. Over the years, "Set points manually" has been incrementally improved, and I personally now use it as my default. I think it is the better option for beginners too.

**#1283: Mouse clicks not recognized if mouse is moved between pressing and releasing the mouse button:** Java delivers mouseClicked event only to the application if the mouse hasn't been moved between mousePressed and mouseReleased. This is the reason why relying on mouseClicked events is regarded as antipattern in Java. Antares has a couple of places where it relies on mouseClicked, most notably when creating wires in "Set points" mode. These have to be fixed.

**#1286: Export subcircuit from standard library / import in custom project:** In the previous version, exporting a circuit from the Standard Library created an empty bundle. This was because re-importing it in a custom projects would have resulted in a clash with the same circuit already present in the Standard Library. There is however the use case that you might want to export a standard circuit to re-import it in order to create a derived version of it. Example: Export "JK MS Flip-Flop PRE/NEG" and adjust it to have negated inputs. This is now possible: A circuit from the Standard Library is now included in the exported bundle During re-import, Antares detects the conflict and asks whether you want import it in your custom project/library as a copy with new identities. The name stays the same.

**#1292: Rework simulation start-up behavior:** The previous simulation algorithm didn't really distinguish between start-up and normal simulation. Even if components were asked to establish their default output signals during start-up, these signals were immediately propagated along wires and could kick off another simulation round of components at the other end of the wire.

Sub circuits consisting of real circuit implementations might have handled start-up specifically, e.g. by using pull registers or "Power-on reset" components, but scripted circuits (used in shallow simulation mode) didn't.

This could lead to undesired behavior, or difference between shallow and deep simulation. For example, a frequency divider circuit consisting of a series of T flip-flops might be initialized with a non-zero output, because the flip-flops could trigger each other to count up already during start-up. From an educational perspective, it would be desirable if such a circuit would settle into 0 during start-up, without the need to apply special reset circuitry real circuits would use.

Logisim Evolution seems to start simulation with an explicit start-up phase, where edge-triggered impulses are suppressed during start-up (although a 3-bit frequency divider correctly starts as 0, but then goes to 7 with the first clock tick). Hneemann Digital seems to initialize flip-flops randomly.

The new approach in Antares now is to also suppress edge-triggering during the start-up phase. Note: This new behavior might break some existing circuits that rely on the old behavior. 

# Bugfixes

**#1271: Error in property editor dropdown menus (Java 27):** Users who use the deployed .JAR file sometimes run it with a Java 27 JRE. Antares is built for and tested with Java 26. This mismatch caused errors in dropdown editors in the properties pane. Implemented a workaround for this error.

**#1273: Wrong xor/xnor DSL calculation:** These new DSL functions were introduced with 2.4 and contained an error, which was now fixed.

**#1284: Various smaller fixes and improvements:** In particular:
- Keyboard shortcuts
- General error handling
- Leaks and lifecycle
- Test vector update
- Properties window initially not visible on small screens
- Activate first view when closing other view in desktop manager

**#1285: Subcircuit symbol's tooltip show its description twice:** This has been fixed.

**#1287: "Out of memory" error when exporting circuit as image:** Error dump from production. The export dialog didn't impose any upper limit on the image size. Unfortunately, the log didn't show the size the user chose. Changes:
- Log the requested image size
- Impose an upper image size limit
- Catch OutOfMemory and display a reasonable error dialog

**#1288: Exported circuit as image is not zoomed above 100% to fill entire image size:** "File → Export → Export as raster image". If you chose a large image size like 2000 x 1000, the produced image often contained a large padding. The content is now zoomed to fit the image size.

**#1289: Incorrect test execution of scripted circuits with edge-triggered inputs:** The script runner for circuit tests didn't treat edge-triggered inputs correctly. That means, not the same way as when using the circuit as a sub-circuit. Detected in the context of "T Flip-Flop (Neg)", whose execution script initializes the FF to Q=1, whereas the inner circuit initializes it to Q=0. Also, the test script correctly expects Q=0 after start-up, but the script test runner didn't detect the discrepancy.

**#1290: T flip-flop (Neg) initializes to Q=1 in shallow (scripted) simulation:** Should initialize to Q=0, the same as the inner circuit in deep simulation.

**#1293: Asynch flip-flop PRE/CLR interferes with clock:** Asynchronous preset/clear must have precedence over clock tick handling. Detected while trying to implement a Modulo-5 counter with 3 consecutive T flip-flops (built from neg. triggered JK FF). Fixed reset logic all corresponding flip-flop implementations

**#1294: Dial popup picks wrong magnitude if starting exactly at "North" position:** This is used e.g. on clocks to change the "Period / frequency" during simulation. If the clock had an initial value of 1 s, and I picked the dial and turned it counter-clockwise, I got values like 8 s. Instead, I would have expected 800 ms. Only went wrong when starting exactly in north-pointing positions. Other movements across north position worked correctly.

**#1297: Error when launching the system's web browser (Windows):** A user in production faced an unexpected error when clicking on a link leading to the online system library documentation. The error occurred in the JVM when starting a new OS process for the Edge browser, possibly due to a corrupted Edge installation. Antares now catches exceptions and displays a regular error message.