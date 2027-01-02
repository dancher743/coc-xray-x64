# Changelog

All notable changes to this project will be documented in this file.

## [1.0.0] - Unreleased

### Features
- Added `npc_on_item_before_trade` callback
- Enabled the grenade HUD indicator for thrown grenades
- Added engine version logging to `xrCore`
- Added debug symbols (`.pdb`) generation for `Release` to simplify crash dump analysis
- Made revision of main files in the folders: `xrEngine`, `xrCore`, `xrServerEntities`, `xrGame`, `xrSound`, `Layers`, `xrParticles`, `xrPhysics`, `xrCDB`
- Replaced LuaJIT 2.0.4 with 2.1.0-beta3 with GC64 enabled (from [OpenXRay LuaJIT](https://github.com/OpenXRay/LuaJIT)) to fix Lua out-of-memory crashes on x64

### Improvements
- Corrected the reading of vector from `user.ltx`
- Corrected zooming in/out command handler
- Removed flickering after game item usage
- Added inversion of cartridges' order when switching to grenade mode
- Improved Lua bone lookup safety and added diagnostic logging for invalid or empty bone names
- Used render-target sampler for wallmark shader
- Corrected xrCompress progress percentage
- Improved memory cleanup on save reload and level transition
- Added assertion to `NET_Packet` writing

### Fixes
- Fixed rain sound after reloading a save
- Fixed Cyrillic character input in text controls
- Fixed occlusion culler buffer boundaries
- Fixed pointer-sized arguments of debugger thread-name exceptions
- Fixed thread leak and index overflow in the Resource Manager
- Fixed detection of AMD processors
- Fixed library paths in the x64 configurations for R1–R4
- Fixed handling of 64-bit region sizes and memory traversal in ptmalloc3
- Added `size` check to fix potential unsigned wrap-around on invalid size in ptmalloc3
- Fixed an unsafe conversion of the bit representation of a float in `ParticleEffect.cpp`
- Fixed OpenAL source restarting after buffer processing to prevent looping audio issues
- Fixed uninitialized ALife creature flags
- Fixed the occasion where the visibility indicator on the HUD was stuck, due to an enemy changing relations
- Fixed set current power to max power if max power is less than current power
- Fixed display on HUD of transparent surfaces
- Fixed incorrect ammotype changing
- Fixed incorrect zoom after attaching 'custom' scope to the weapon
- Fixed grenade disappearing
- Fixed detector active state holding after it was dropped
- Fixed broken leaning behavior when trying to lean left and right simultaneously
- Fixed improper removal of duplicate inventory cells after `std::unique` in drag-and-drop lists
- Fixed weapon magazine weight accounting
- Fixed weapon and item holstering animations restarting if triggered again while already hiding
- Fixed the code of wound and bleeding speed
- Fixed mutants stuck running in place (from [xray-monolith](https://github.com/themrdemonized/xray-monolith/) engine)
- Fixed a crash when applying grass density changes in the DX11 renderer due to unsynchronized background tasks
- Fixed a sound target resource cleanup issue that could cause missing audio and memory access violations
- Fixed a 3-second delay before corpse looting by checking death animation completion instead
- Fixed a logless crash when a client object fails to spawn
- Added fixes to the code of transferring from x32 to x64
- Fixed thread race conditions and crashes in particle simulation
- Fixed a memory access violation in `ISpatial_NODE::_remove` function during level unload
- Fixed crash in `dxgi.dll` on exit in DX10/DX11 renderers
- Fixed false-positive "bad node in heap" crash by replacing `_heapwalk` with WinAPI HeapWalk
- Fixed a `dinput8.dll` crash on game exit caused by releasing DirectInput devices after window destruction
- Fixed crash on game exit caused by `SSpecificCharacterData` memory corruption

### Optimization
- Optimized particle destruction by avoiding temporary stack allocations
