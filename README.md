================================================================================

  PELAGIC S60 SUBMARINE MOD — The Last Caretaker (Voyage)

================================================================================



REQUIREMENTS

------------

1. The Last Caretaker (Voyage) installed via Steam.

2. UE4SS installed in:

   <Game>\Voyage\Binaries\Win64\ue4ss\

   (Close the game before installing.)



HOW TO INSTALL (AUTOMATIC — RECOMMENDED)

----------------------------------------

1. Extract this ENTIRE ZIP folder (do not run from inside the ZIP preview).

2. Double-click:  Install-S60.cmd

3. It auto-detects your Steam Voyage folder on any drive (or lets you paste

   a custom path), copies all 6 mod files, and configures the custom icon and

   reserve/blueprint save paths for that PC.

4. Launch The Last Caretaker!



HOW TO INSTALL (MANUAL)

-----------------------

Copy the contents of the "Files" folder directly into:

  <SteamLibrary>\steamapps\common\Voyage\Voyage\



Files copied:

  - Content\Paks\~mods\DLS60_P.pak

  - Content\Paks\~mods\DLS60_P.ucas

  - Content\Paks\~mods\DLS60_P.utoc

  - Binaries\Win64\ue4ss\Mods\DLS60\enabled.txt

  - Binaries\Win64\ue4ss\Mods\DLS60\S60_Icon.png

  - Binaries\Win64\ue4ss\Mods\DLS60\Scripts\main.lua



(main.lua also auto-detects its own DLS60 folder at runtime on any drive,

so manual copying works without editing any paths.)



HOW TO BUILD THE S60 IN-GAME

----------------------------

1. Stand near the original boat (within streaming range) and aim over open water.

2. Press B to open the Build Menu -> Modules -> "Pelagic S60 Submarine"

   (or press Ctrl+Alt+B directly).

3. Parts are pulled automatically from your backpack + chests within 25 m:

     - Alloy Frame        x12

     - Adv. Alloy Mesh    x6

     - Connector Ports    x6

     - Battery Cell       x4

     - Storage Cylinder   x4

     - Compression Pump   x2

     - Turbine Blade      x2

     - Display Screen     x2

     - Optical Lens       x2

     - Cooling Radiator   x2

4. In Hologram Preview:

     - Scroll Wheel / Left-Right Arrows : Rotate heading

     - Left-Click / Enter / Ctrl+Alt+B  : Construct (15 s build sequence)

     - Right-Click / Esc / BackSpace    : Cancel



CONTROLS

--------

General / Blueprint:

  B               Open native Build Menu -> Pelagic S60 Submarine

  Ctrl + Alt + B  Open S60 Blueprint Hologram / Confirm Build

  Ctrl + Alt + N  Launch / Stow your built S60

  Ctrl + Alt + X  Dismantle S60 (refunds parts to backpack / nearby chests)

  Ctrl + Alt + P  Flip direction (IN / OUT / ANY) on nearest connected port

  Ctrl + Alt + H  Dump diagnostics to UE4SS.log

  Ctrl + Alt + G  Toggle twin-pane / single-pane bow glass test



Moonpool & Boarding:

  E               Cycle nearest moonpool door (or board helm near wheel)

  U / O           Inside moonpool well: Upper (cabin) / Lower (sea) door

  Ctrl + Alt + M  Moonpool entry/exit assist through open door

  Ctrl + Alt + J  Enter / Force-release helm



At the Helm:

  Space / Ctrl    Forward / Reverse thrust

  W / S           Pitch down / up

  A / D           Steer left / right

  Q / R           Ballast dive / surface

  B               Emergency ballast blow (rapid ascent using O2)

  X               Full stop brake

  V               Switch camera (Bridge / External Orbit)

  - (Hyphen / Num -)        Toggle Periscope (N = Night Vision, Z / Scroll = Zoom)

  Home            Reset camera view

  L               Toggle outside floodlights (front + 6 underneath belly lights)

  I               Toggle cabin interior lights

  K               Silent running mode (30% speed, sonar/lights off)

  T / G           Toggle active sonar / Cycle sonar range (50/100/250/500 m)

  U / O           Open/close upper / lower moonpool door

  Y               Moonpool lock override

  E               Exit helm



UNINSTALL

---------

Double-click Uninstall-S60.cmd (with the game closed) to remove all S60 files.

