# Experimental-Build-VP64-5.5.1-
Codex work with Astra/Sol models(No Gameplay alterations tested so far)
# VP64 Performance Beta for Vox Populi 5.5.1

This is an unofficial performance build based on **Vox Populi 5.5.1 and VP64 0.1b8h2**. It supports up to 43 major civilizations and includes the EUI compatibility files and Squads for VP v1. The main goal is to shorten AI turns, especially on large maps, while preserving the existing AI and game rules.

## What changes from regular VP64

- **AI turns.** More work uses CPU worker threads, including trade route searches, route scoring, and some city distance calculations. Tactical AI also reuses map data for land and naval searches and skips building lookup tables it doesn't use.
- **Autosaves.** The game writes save data in larger blocks. Optional settings can move Steam post-turn save compression and writing to a background worker, reuse save buffers, and shorten waits when tactical AI yields control.
- **Rendering and UI.** During AI turns, the DX11 client aims for 30 FPS and can cut a frame wait short when the simulation is ready. Normal rendering settings apply on your turn. The Beta also adjusts terrain texture scheduling, lets the game request its next update sooner after End Turn, and defers updates to the hidden research panel.
- **Map setup and autoplay.** The pack includes the Communitu and Continental Drift scripts. An AI Autoplay menu lets the AI take over your civilization for a chosen number of turns.

## Install and play

The source files are for code review and development. To play, use the matching compiled Windows ZIP.

1. Close Civ V. Use an existing Steam installation of VP 5.5.1 with VP64 0.1b8h2. Keep its `UI_bc1` and `VPUI` folders in place.
2. If you already have a VP DLC modpack installed, move it out of `Assets/DLC`. Extract `VP64-BetaH2-551-Squads.zip` into Civ V's **`Assets`** folder. The ZIP places `VP_MODPACK` in `Assets/DLC` and the two Lua map scripts in `Assets/Maps`.
3. To enable background post-turn autosaves, save buffer reuse, and shorter tactical waits, copy [`O.M. Experimental.ini`](compiled/O.M.%20Experimental.ini) next to `VP64Options.ini` in `Documents/My Games/Sid Meier's Civilization 5`. You can keep your own `VP64Options.ini`. The optional file keeps your existing autosave frequency.
4. Start Civ V from Steam using **DirectX 11**, then start a new game through **Single Player → Set Up Game**. The pack loads as DLC, so there is nothing to enable in the Mods menu.

The matching archive and its [SHA-256 checksums](compiled/SHA256SUMS.txt) are kept with the [compiled files](compiled/).

## Known issues

- AI Autoplay: To open it, choose **Additional Information → AI Autoplay** during your turn. You can enter 1–999 turns. Autoplay needs a free major civilization slot, so leave at least one of the 43 slots available.
- Communitu and Continental Drift are bundled under `Assets/Maps`. Their appearance under **Advanced Setup → Map Type** 
- Multiplayer, hotseat, and saves created with other mod setups remain unverified.

## Review or build the source

| Directory | What it contains |
| --- | --- |
| [`gameplay/`](gameplay/) | The 64-bit gameplay DLL source, including AI, pathfinding, and save changes |
| [`runtime/64bit/`](runtime/64bit/) | The VP64 server, renderer, Win32 proxy, shell composite, autosave worker, and build scripts |
| [`package/`](package/) | The DLC layout with Lua, XML, SQL, settings, maps, and assets |

The Beta gameplay source is revision `676ffbfebee7553cc105b2d347b886b67c38f841`. For a line-by-line comparison, use the gameplay revision `b13925c160f1cb192779e8df2f21ddb75f11d545` shipped with upstream H2 and the [upstream VP64 runtime revision](https://github.com/VoxPopuliTeam/VP64/commit/b3539b0f8087ba10b6a7db59b3368a15add3d345). The [source receipt](source-receipt.json) records the exact revisions, build-input fingerprint, and archive checksums.

- **Gameplay DLL.** Use the [x64 DLL builder](runtime/64bit/tools/x64-dll/build.py) with `--major-civs 43` and the [source and profile lock](runtime/64bit/deps/dll.lock). The reference build used LLVM 19, the Windows SDK, import libraries, closed-library stubs, and the separately retained `steam-om.profdata` profile.
- **VP64 runtime.** See the [server builder](runtime/64bit/server/build_server.py) and [proxy builder](runtime/64bit/proxy/build_proxy.py). The reference build also used third-party dependencies and Civ V executable tables. The Win32 proxy used VC9. The server builder's `--civ5save-only` mode builds the autosave worker. Regenerate the packaged manifest and shell fingerprint if you compile replacement binaries.

A rebuild from this source snapshot has yet to be verified.

## Licenses

See the [gameplay license](gameplay/License.rtf), [VP64 runtime license](runtime/64bit/LICENSE), and [packaged VP64 notice](package/DLC/VP_MODPACK/Mods/%281%29%20Community%20Patch/VP64-LICENSE.txt), along with the retained notices for individual components.
