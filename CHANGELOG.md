# Changelog

All notable changes to Piggyback are documented here.
This project follows [Semantic Versioning](https://semver.org/): the Papyrus API is the public
contract, and no released function ever changes signature.

## [1.4.0] - Unreleased

### Added

- **`AttachInstant(...)`**: same as `Attach`, without the entry transition. The actor is placed on its
  anchor from the first frame, for mods that bring it there themselves with a paired animation.
  Requested by the author of *Carry Me*.
- **`DetachInstant(akPet)`**: same as `Detach`, without the exit transition. The actor is released on the
  spot, for mods that set it down themselves with a paired dismount animation.
- **`GetHost(akPet)`** and **`GetRiders(akHost)`**: who carries whom.
- **Mod events** `Piggyback_Attached` (the actor reached its anchor) and `Piggyback_Released` (the actor
  is free again, with the reason: `Detached`, `Died`, `HostDied` or `Gone`). The end of `Detach` can now
  be detected exactly, instead of waiting a fixed time.
- `GetVersion()` returns `10400`.

### Changed

- **The dead are released automatically.** A carried actor that dies is let go on the spot, so its
  body falls naturally; an actor whose host dies is set down normally. `Attach` refuses a dead actor.
  Until now, a dead actor stayed attached until the mod detached it.

## [1.3.0] - 2026-10-22

Two options requested while making *Carry Them* (carrying an NPC in your arms). Nothing changes for
mods that do not use them.

### Added

- **`SetRiderCollision(akPet, abEnabled)`**: with `false`, the carried actor and its host stop
  colliding with each other, and only with each other. A running host no longer walks into an actor
  held close against it. Both keep colliding with the ground, the scenery and other characters.
  `true` by default.
- **`SetReleaseOffset(akPet, afX, afY)`**: chooses where `Detach` sets the actor down, in the host's
  facing space. Until now it was always behind the host, so an actor carried in front crossed the
  host on its way down. Default unchanged: behind.
- `GetVersion()` returns `10300`.

## [1.2.2] - 2026-10-16

### Added

- **`SetTurnSmoothing(akPet, abEnabled)`** switches off the heading smoothing for one carried actor.
  Until now, the ~125 ms lag on turns could not be disabled, which made an actor sitting on its host
  (on its back, in its arms) swing off its spot on fast turns. With `false`, it turns exactly with
  the host. `true` is the default, so existing mods keep their behaviour without any change.
- **`SetRotationOffset(akPet, afDegrees)`** turns the carried actor's facing relative to its host's,
  in degrees (`180` = facing the host). Useful for poses that face sideways or backwards, or to
  correct a slightly turned animation. `0` by default.
- **`SetHostCollision(akPet, abEnabled)`**, experimental: with `false`, the host ignores collisions
  with characters while carrying, and passes through them until the rider is released. `true` by
  default. Known limit: it does not stop an NPC rider on a running host from saying its "watch it"
  line; that is still being investigated.
- **`ApproachAndAttach(...)`**: the same as `Attach`, but the actor first walks to a spot behind its
  host, moved by the game's own AI (pathfinding, real animations), then makes a short hop onto it.
  No more long leap from wherever it stood. Written in Papyrus and latent: it returns once attached.
- `GetVersion()` returns `10202`.

### Fixed

- **Loading a save no longer keeps a carried actor attached.** Attachments lived on in memory across
  a load made without quitting the game, so an actor carried before the load was glued back onto its
  host in the loaded save, even where nobody had asked for it. Piggyback now releases every
  attachment when a save is loaded or a new game starts.

### Changed

- **Skyrim VR: should now load correctly, but is untested.** The per-frame hook used the flat
  game's slot for the player update, which differs in VR. Feedback from VR players is welcome.
- Documentation: carrying the player is supported (as *Carry Me* does); the old "do not attach the
  player" rule is gone.
- Internal clean-up: an unused follow-lag variant and a test-only build option were removed. No
  change in game.

## [1.2.1] - 2026-09-30

The follow lag's limits are now the mod's choice.

### Changed

- **No upper limit on the follow lag.** `SetFollowLag` no longer caps the delay at 2 seconds.
- **No distance limit by default.** In 1.2.0 the carried actor could never trail more than 150 units
  behind. That limit is now off by default and set per actor with the new
  **`SetFollowMaxDistance(akPet, afMaxDistance)`** (units at standard build, scaled to the host;
  `0` = no limit).
- `GetVersion()` returns `10201`.

Unchanged: a teleport of the host (fast travel, load door) still resets the delay, so the actor never
flies across the map. The five original functions and `SetFollowLag` keep their signatures.

## [1.2.0] - 2026-09-30

A new, optional feature for mod authors. Nothing changes for existing mods: without the new call,
Piggyback behaves exactly as before.

### Added

- **Natural follow lag.** `SetFollowLag(akPet, afMoveLag, afTurnLag)` gives the carried actor a delay
  on its movements and on its turns, in seconds. Instead of reacting on the very same frame as its
  host, it eases into a start, a stop, a turn or a landing, then settles back into place without
  bouncing. While the host moves steadily, the actor stays exactly at its configured offset: the delay
  only shows when something changes. The setting can be changed while the actor is carried, so it
  works with MCM sliders. Suggested by a player of *Follower Paraglide*.
  - The actor never falls more than about 150 units behind, scaled to the host's build.
  - A teleport of the host (fast travel, load door) resets the delay instead of dragging the actor
    across the map.
  - `0` for both values restores the previous behaviour exactly.
- **`GetVersion()`** returns the installed version as a single number (`10200` for 1.2.0), so a mod
  can check that a function exists before calling it. It returns `0` on older versions.

### Changed

- The plugin log adds a `[lag]` line once per second while a follow lag is active.
- Documentation: new "Natural follow lag" section; the host scale reference (89.6 units) and the
  moment collision is handed back on release are now described accurately.

### Compatibility

- Tested on Skyrim 1.7.104. Other versions and VR are not tested; feedback is welcome.
- The five existing functions are unchanged. Mods built against 1.0.0 or later keep working.
- Update `Piggyback.pex` together with the DLL: the new functions need both.

## [1.1.1] - 2026-09-11

- Added compatibility with Skyrim Special Edition 1.7.104.

## [1.1.0] - 2026-07-28

Three fixes, all reported by players on the Nexus page. No API change: mods built against 1.0.0 keep
working untouched.

### Fixed

- **The host no longer gets pushed by the actor it carries.** The rider's proxy is teleported every
  frame, and whenever its capsule overlapped the host's, havok resolved the penetration by pushing
  the *host* away, one way only. Players hit this as a jolt on jumps and when braking out of a run,
  and as a constant sideways drift when the rider was positioned close in. The host is now made
  immovable by other characters for the duration of the attachment, and returns to normal as soon as
  the rider is set down.

  This removes the distance floor that made a rider tucked against the host's back impossible.

  Suppressing the *rider's* collision instead was tried first and abandoned: teleporting a
  non-collidable body across the world leaves the broadphase holding stale information about where
  that body is, and the actor could then settle below the floor when released. Acting on the host
  keeps the rider a normally simulated actor from start to finish, so there is nothing to
  re-synchronise. The trade-off is that a carried actor can still push NPCs it passes through.

- **A rider whose host disappears is no longer left permanently ghosted.** Collision state is now
  restored on that path too.

- **`SetOffset` no longer teleports the rider.** The applied offset eases towards the requested one,
  so live position sliders slide the rider across instead of snapping it. The documentation had
  always claimed this was the behaviour; only the absence of a re-entry transition was ever true.

- **Fast turns no longer look like a teleport.** The ride position and the rider's angle were both
  rebuilt every frame from the host's instant yaw, so a quick mouse turn moved the target across the
  whole arc around the host in a single frame: the rider was re-placed rather than rotated. The rig
  now follows a smoothed heading that chases the host's with a fixed lag of roughly 125 ms,
  framerate-independent, and wrapping correctly across the +/-180 degree seam.
  Reported by *ellder4mk*.

- **Offsets are now scaled to the host's build.** They were expressed in absolute units, so on a
  smaller character the same distance was a much larger share of the body and a vertical offset meant
  for the knees ended up at the heels: the creature read as trailing behind rather than being carried.
  The scale is measured once per attachment from the host's own geometry, not from `GetScale()`, which
  does not reflect the real size depending on how the character was resized.

  **If you tuned position sliders on a resized character, re-check them after updating.**

### Changed

- Comments, log messages and the Papyrus API documentation are now in English throughout.
- The version reported in the log is read from the build instead of being hardcoded, so it can no
  longer disagree with the release it ships in.
- The diagnostic log line is deliberately kept in release builds: it is what made it possible to
  diagnose a player's report remotely, from their log alone.
- `build.ps1` auto-detects Visual Studio and vcpkg, and takes `VS_PATH` / `VCPKG_ROOT` overrides.

### Fixed in the documentation

- The comment in `Piggyback.psc` described the offset as being in the bone's local space. It never
  was: it is in the host's facing space, as `DOCUMENTATION.md` always said.

## [1.0.0] - 2026-07-26

First public release.

- `Attach`, `SetOffset`, `Detach`, `IsAttached`, `IsInstalled`.
- Frame-accurate attachment through a hook on the player's update loop.
- Smooth entry and exit transitions along a vertical arc; the rider is set down on release rather
  than dropped.
- Vertical guard so the rider never sinks below the host's feet.
- Movement and sprint animation events forwarded to the rider.
- No ESP, no MCM, and nothing written to the save.
