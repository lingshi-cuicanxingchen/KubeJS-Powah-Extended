# KubeJS Powah Extended

An unofficial MIT-licensed fork of [KubeJS Powah](https://github.com/BobVarioa/kjspowah) for
Minecraft 1.20.1 Forge.

## Base

- Upstream: `BobVarioa/kjspowah`
- Base commit: `92edd3978cd0f68cba1b3a4043df9f7b07a883cd` (the 1.20.1 source line)
- License: MIT (original Copyright (c) 2023 BobVarioa; see `LICENSE`)

This project does not include code from KubeJS Powah Reborn. The extra APIs are independently
implemented against Powah's public `PowahAPI` maps.

## Features

In addition to the official KubeJS Powah 1.20.1 APIs, this fork provides:

- `PowahEvents.registerCoolants`
  - `addFluid(resourceLocation, cool)`
  - `addSolid(itemStack, cool)`
  - `addSolid(itemStack, size, cool)`
  - `removeFluid(resourceLocation)`
  - `removeSolid(itemStack)`
- `PowahEvents.registerHeatSource`
  - `add(resourceLocation, heat)`
  - `remove(resourceLocation)`
- `PowahEvents.registerMagmaticFluid`
  - `add(resourceLocation, heat)`
  - `remove(resourceLocation)`
- Aliases: `PowahEvents.coolants`, `PowahEvents.heatSource`, `PowahEvents.magmaticFluid`
- The `powah:energizing` recipe schema registration from official KubeJS Powah 1.20.1

## Example

```js
PowahEvents.registerCoolants(event => {
    event.removeFluid('minecraft:water')
})

PowahEvents.heatSource(event => {
    event.add('minecraft:magma_block', 500)
})

PowahEvents.magmaticFluid(event => {
    event.remove('minecraft:lava')
})
```

## Compatibility

- Minecraft: 1.20.1
- Loader: Forge 47.x
- KubeJS: 2001.6.4-build.95 or newer
- Powah: 5.0.4 or newer
- Mod ID: `kubejspowah`

This jar keeps the same mod ID and `PowahEvents` event group as the official KubeJS Powah 1.20.1 jar
so existing scripts do not need to change. It replaces the official KubeJS Powah jar; do not
install both at the same time.

## Build

Use Gradle 8.1 or newer:

```bash
gradle build --no-daemon --console=plain
```

The output jar is under `build/libs/`.
