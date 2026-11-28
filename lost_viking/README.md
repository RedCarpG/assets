# Lost Viking

English | [中文](README_zh.md)

A vertical shoot 'em up made with Python and pygame, set in the StarCraft II universe. You fly a
Terran **Viking** from a Terran Starport, through an asteroid field and the Protoss lines, up to a
Protoss **Stargate**, which warps out a **Carrier** before it falls.

It runs on the desktop and in the browser (built with pygbag).

- Code: [RedCarpG/LostViking-pygame](https://github.com/RedCarpG/LostViking-pygame)
- Pixel art (Aseprite sources and exported sheets): [RedCarpG/LostViking-pixel_art](https://github.com/RedCarpG/LostViking-pixel_art)

| | |
| --- | --- |
| ![Launch](route_1_launch.png) **Launch**: the Viking takes off from the Terran Starport | ![Asteroid field](route_2_asteroids.png) **Asteroid field**: rocks break into smaller rocks, and they block enemy shots |
| ![Protoss patrol](route_3_patrol.png) **Protoss patrol**: Scout formations, Phoenixes, Oracles | ![Protoss outposts](route_4_outposts.png) **Protoss outposts**: destroy the Pylon to cut the Photon Cannons |
| ![Stargate](route_5_stargate.png) **Stargate**: the first boss builds ships and fires rings of orbs | ![Carrier](route_6_carrier.png) **Carrier**: the last boss, with its laser and Interceptors |

## The route

The left edge of the screen shows how far the Viking has come. Each stage starts with its name.

1. **Launch**: the Viking stands on the launch pad of the Terran Starport, then flies off.
2. **Asteroid field**: spinning rocks in three sizes. A large rock breaks into two medium rocks, a
   medium rock into two small ones. Flying into a rock hurts, and rocks are cover: enemy shots stop
   at them.
3. **Protoss patrol**: Scouts in formations, Phoenixes and an Oracle.
4. **Protoss outposts**: floating platforms with a Pylon and Photon Cannons. The Pylon powers the
   cannons: destroy it and they go dark. Clear a whole platform for a bonus.
5. **Stargate** (boss): Scouts warp out of its portal, Oracles and Phoenixes arrive, rings of photon
   orbs fly out, and two cannons stand on its wings. When its health runs out, it warps out the
   Carrier and blows up.
6. **Carrier** (boss): it launches Interceptors, fires fans, rings and volleys of shots, and sweeps
   a big laser toward you. Below half health it attacks faster. Destroy it to win.

## Weapons

Like the StarCraft II Viking, the plane has two weapons and transforms to switch between them.

- **Twin gatling**: fast straight shots, best against light ships and shields. From weapon level 4
  the shots go through ships.
- **Lanzer Torpedoes**: homing torpedoes fired in pairs, with extra damage against armored targets
  (Scouts, Oracles, big rocks, structures, the Carrier).
- **Nuclear bomb**: a big blast that hits every enemy on the screen and wipes out their shots.

Supplies upgrade the weapons (5 levels), add bombs and repair the plane.

## Enemies

| Enemy | What it does |
| --- | --- |
| Scout | Weaves, dives at you, strafes across the screen or stops to fire aimed bursts, alone or in formations |
| Interceptor | Launched by the Carrier, darts from spot to spot and shoots at you |
| Phoenix | Aims its laser at you behind a shield; its **Graviton Beam** catches the plane and pulls it in until you break the shield |
| Oracle | Warps in; its **Pulsar Beam** follows you, and its **Stasis Wards** freeze the plane in a crystal |
| Photon Cannon, Pylon | Outpost structures: the cannons fire at you while their Pylon stands |
| Stargate | First boss |
| Carrier | Last boss |

## Controls

| Key | Action |
| --- | --- |
| WASD or arrow keys | Move |
| Space | Shoot |
| E | Switch weapon (the Viking transforms) |
| Q | Nuclear bomb |
| Esc or P | Pause |
| Tab | Show / hide the equipment panel |

## Made with

- Python, [pygame-ce](https://pyga.me/), [pygbag](https://pypi.org/project/pygbag/) for the browser.
- The ships were drawn in Aseprite (see the pixel art repository). The asteroids, the structures,
  the Oracle and the supplies are chibi pixel art made by the generators in the game repository
  (`tools/pixel_art`).

## Earlier versions

The first version of the game, before the route:

![Lost Viking, first version](LostViking.png)

![Lost Viking, first version](LostViking2.png)

The ships in Aseprite:

![The ships in Aseprite](LostViking_pixel.png)
