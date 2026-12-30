# Nivalis Graphics Controller (NGC)

By RetchERezzed\*

In-game graphics menu for Nivalis Nights with less glow

**[Download v1.2](https://github.com/RetchERez/Nivalis-Graphics-Controller/releases/latest)** · [Nexus Mods page](https://www.nexusmods.com/nivalisnights/mods/10) · [Legal notice](LEGAL.md)

![Nivalis Graphics Controller](images/screenshot-1.jpg)

You need your own copy of Nivalis Nights. The game is not included.

---

**NIVALIS GRAPHICS CONTROLLER v1.2**

## ABOUT

Nivalis Graphics Controller adds an in-game F4 graphics menu for Nivalis Nights. It lets you switch between Vanilla, Low Glow, and No Glow presets, and control verified in-game post-processing and glow-light targets while playing. The mod is focused on reducing the strong glow-heavy look of Nivalis Nights without using external tools or editing save files

## WHY USE THIS?

Maybe you want a cleaner image with less glow

Maybe you want to reduce the game’s heavy post-processing

Maybe you want to use your own custom ReShade after turning off the game's post-processing. Now you can

IMPORTANT: Nivalis Graphics Controller only works during gameplay, not menus like Main Menu

## AND

There is a small delay (5-10 seconds) between adjustments to ensure accuracy

## CORE FEATURES

✓ F4 opens and closes the in-game graphics menu

✓ Three top-level presets: Vanilla, Low Glow, and No Glow

✓ Vanilla restores the game’s original cached graphics state

✓ Low Glow reduces the verified post-processing glow stack

✓ No Glow disables verified neon / sign / lantern glow-light targets

✓ Individual ON/OFF controls for included graphics targets

✓ Remember Preferences is enabled by default

✓ Menu is blocked outside gameplay scenes

✓ Main menu / title screen is not modified

✓ No debug overlays, scanners, dumps, or development hotkeys

✓ Does not directly modify normal save files

## PRESETS

**Vanilla** | Restores the original cached post-processing and glow-light state

**Low Glow** | Reduces verified post-processing glow while keeping the game’s general lighting intact

**No Glow** | Disables verified neon / sign / lantern glow-light targets for a cleaner low-glow look

## MENU OPTIONS

✓ Bloom: verified camera bloom control

✓ Lens Flare: verified sign and lantern halo control

✓ Yellow Fog / Haze: verified post-process haze control

✓ Neon Glow Lights: verified neon / sign / lantern glow-light control

✓ Color Grading: scene color pass control

✓ Post Processing: main post-processing layer control

✓ Remember Preferences: saves the selected preset and option states

## HOW THE TOGGLES WORK

ON means the effect is active

OFF means Nivalis Graphics Controller disables that effect

Restore Vanilla restores the original cached values for the current gameplay scene

Reset Defaults returns the mod to its default preference state

## REQUIREMENTS

✓ Nivalis Nights for Windows / Steam

✓ BepInEx 6 Unity IL2CPP Windows x64

✓ Tested BepInEx build: BepInEx-Unity.IL2CPP-win-x64-6.0.0-be.788+5b766a3.zip

✕ Do not use BepInEx 5

✕ Do not use Unity Mono builds

✕ Do not use x86 builds

## INSTALLATION

**1.** Close Nivalis Nights

**2.** Install BepInEx 6 Unity IL2CPP Windows x64 if it is not already installed

**3.** Open your Nivalis Nights installation folder

**4.** Copy the included BepInEx folder into the Nivalis Nights folder

**5.** Allow Windows to merge folders if prompted

**6.** Confirm the plugin is located at: Nivalis Nights\BepInEx\plugins\NivalisGraphicsController\NivalisGraphicsController.dll

**7.** Launch the game

**8.** To verify the mod loaded, check BepInEx\LogOutput.log for: Loading [NivalisGraphicsController 1.0.0]

## FIRST USE

**1.** Start or load a game

**2.** Wait until a playable gameplay scene loads

**3.** Press **F4** to open the Nivalis Graphics Controller menu

**4.** Choose Vanilla, Low Glow, or No Glow

**5.** Adjust individual ON/OFF options if desired

**6.** Press **F4** again or use Close Menu to close the menu

**7.** Your selected preferences will be remembered by default

## NOTES

✓ The mod applies only in gameplay scenes

✓ The title screen and main menu are intentionally not changed

✓ Vanilla restores cached original values for the loaded gameplay scene

✓ No Glow targets verified neon / sign / lantern glow-light behavior found during testing

! No Glow may make some areas look darker because it disables selected glow-light targets

! This does not remove every emissive material, shader glow, or baked lighting effect in the game

! This is a post-processing and glow-light controller, not a full lighting overhaul

## UPDATING FROM OLD TEST BUILDS

**1.** Close Nivalis Nights

**2.** Delete old test folders if present:

Nivalis Nights\BepInEx\plugins\NivalisGraphicController

Nivalis Nights\BepInEx\plugins\NivalisGraphicsController

Nivalis Nights\BepInEx\plugins\NivalisBloomControl

Nivalis Nights\BepInEx\plugins\NivalisPostProcessDiagnostics

Nivalis Nights\BepInEx\plugins\NivalisBloomUltimateDiagnostic

Nivalis Nights\BepInEx\plugins\NivalisBloomDeepDiagnostic

**3.** Install v1.0 normally

**4.** Launch the game and verify the log loads NivalisGraphicsController 1.0.0

## KNOWN LIMITATIONS

! The mod does not claim to remove every visible glow source in the game

! Some brightness comes from real scene lighting, emissive materials, shaders, and baked environment lighting

! No Glow disables verified likely glow-light targets, but it does not redesign every light in every scene

! Preferences apply after gameplay scenes load, not on the title screen or main menu

## TROUBLESHOOTING

**F4 menu does not open:** Make sure you are in a playable gameplay scene. The menu is intentionally blocked on the title screen and main menu

**Plugin does not load:** Confirm that BepInEx\LogOutput.log exists, the log contains Loading [NivalisGraphicsController 1.0.0], the DLL is located at BepInEx\plugins\NivalisGraphicsController\NivalisGraphicsController.dll, and BepInEx 6 Unity IL2CPP Windows x64 is installed

**Main menu looks changed:** Remove old test builds listed in the update section. v1.0 is designed to leave the main menu alone

**Glow still exists after No Glow:** Some glow-like brightness comes from emissive materials, shaders, baked lighting, or ordinary scene lights that are not part of the safe v1.0 target list

**Old behavior appears:** Remove old diagnostic and test plugin folders, then restart the game

## UNINSTALLATION

**1.** Close Nivalis Nights

**2.** Delete: Nivalis Nights\BepInEx\plugins\NivalisGraphicsController

**3.** Restart the game without the plugin installed

## CHANGELOG

**v1.0.0**

✓ Added F4 in-game graphics menu

✓ Added Vanilla preset

✓ Added Low Glow preset

✓ Added No Glow preset

✓ Added Bloom control

✓ Added Lens Flare control

✓ Added Yellow Fog / Haze control

✓ Added Neon Glow Lights control

✓ Added Color Grading control

✓ Added Post Processing control

✓ Added Remember Preferences support

✓ Added Restore Vanilla button

✓ Added Reset Defaults button

✓ Added gameplay-scene guard so the title screen and main menu are not modified

✓ Removed all diagnostic hotkeys, dump tools, scanners, and development controls from the release package

✓ Packaged as a clean BepInEx plugin release

\*AI-Directed by Retch
