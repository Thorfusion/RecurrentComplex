# Recurrent Complex TF-E

Thorfusion maintains this Minecraft 1.7.10 Forge fork of [Recurrent Complex](https://github.com/Ivorforce/RecurrentComplex) for Terralization. It adds structures, dungeons and mazes to your world and lets pack authors customize them in game.

[GitHub releases](https://github.com/Thorfusion/RecurrentComplex/releases) · [CurseForge](https://www.curseforge.com/minecraft/mc-mods/recurrent-complex-patched) · [Modrinth](https://modrinth.com/mod/recurrent-complex-tf-e)

**Requires IvToolkit 1.2.1.** The library is unchanged. Thorfusion provides the [Modrinth listing](https://modrinth.com/mod/ivtoolkit-tf-e). CurseForge uses [Ivorius’s original project](https://www.curseforge.com/minecraft/mc-mods/ivtoolkit).

## Faster maze generation

**Maze assembly ran 2.63× to 6.25× faster** in our Java 21 benchmarks. When the generator hits a dead end, [Ivorforce’s optimized connector](https://github.com/Ivorforce/RecurrentComplex/commit/ff7b1f319cba201b3beb28c846d15e3426734687) undoes just the last placement. It avoids copying the entire maze at every step and calculates room and exit positions only when needed.

| Maze size | Before optimization | Optimized | Speedup |
| --- | ---: | ---: | ---: |
| 8 × 8 | 3.349 ms | 1.274 ms | **2.63×** |
| 12 × 12 | 6.718 ms | 2.498 ms | **2.69×** |
| 16 × 16 | 19.707 ms | 3.155 ms | **6.25×** |

The benchmark measured assembly time per synthetic maze using eight fixed seeds per size and deliberate dead ends. Actual chunk generation time and server TPS will vary.

## What this fork fixes

- **Incomplete mazes.** The generator accepts the last or only piece that fits, finishes backtracking after a dead end and rechecks paths when the layout changes.
- **Underground structures.** Shrines can still generate beneath oceans. Clearing space for them no longer cuts a shaft through the seabed. Existing holes remain.
- **Structure editing.** The biome picker handles invalid entries safely. Weight labels and tooltips display correctly, and custom weights save for structures, biomes, dimensions, replacement blocks, maze pieces and spawn commands.
- **Server security.** [Upstream fixes](https://www.curseforge.com/minecraft/mc-mods/recurrent-complex/files/8563477) restrict editing to operators, keep saves and exports inside their intended directories and limit compressed NBT reads.
- **Quiet logging.** Enabling `disablingsomeloggings` in `reccomplex.cfg` hides registration messages while keeping structures, loot and poem themes available.

## For pack and add-on authors

- Extra frequency presets let you tune how often structures appear. Weights control which eligible structure the generator picks within a category.
- Existing chunks stay unchanged. Newly generated mazes can differ for the same seed where the placement fixes apply.
- Keep exported `.rcst` files binary. Text conversion can corrupt them.
- Add-ons that pass maze components to Recurrent Complex should update imports from `ivorius.ivtoolkit.maze.components` to `ivorius.reccomplex.structures.generic.maze.components` and recompile.

<details>
<summary>Build and release instructions for maintainers</summary>

### Build from source

Use JDK 25 to launch the Gradle 9.3.1 wrapper. RetroFuturaGradle compiles the mod with a Java 8 toolchain. The first build needs internet access to resolve dependencies.

```sh
./gradlew clean fullBuild
```

On Windows, run `.\gradlew.bat clean fullBuild`. The build checks the Forge JAR and its version metadata. Find the playable JAR in `build/libs/` without a `-dev` or `-sources` suffix.

### Publishing

1. Set a new `mod_version` in [gradle.properties](gradle.properties).
2. In [release.properties](release.properties), set `curseforge_id` and `modrinth_id` for this fork. Leave an ID empty to skip that platform. Choose `stable`, `beta` or `alpha` for `release_type`. This setting controls both platforms independently of GitHub's prerelease checkbox.
3. Publish a GitHub release with a tag that matches `mod_version` exactly. The workflow attaches runtime, development and source JARs to the release. Only the runtime JAR goes to the configured mod platforms, using the release notes as the changelog.

Use `CURSEFORGE_TOKEN` and `MODRINTH_TOKEN` for enabled platforms. GitHub assets use the workflow token unless `RELEASE_GITHUB_TOKEN` is set. Release jobs use the `release` environment.

For Reposilite, set the `MAVEN_URL`, `MAVEN_USERNAME` and `MAVEN_TOKEN` secrets. Set `MAVEN_REPO` for releases and `MAVEN_DEVREPO` for development builds. An unset repository skips that upload. Local `./gradlew publish` writes to `build/maven-repository/` by default.

Branch pushes, scheduled runs and manual builds use the self-hosted runner when available and fall back to `ubuntu-latest`. Pull requests always build on GitHub without publishing. Actions keeps unpublished build artifacts for one day.

</details>

## Credits and license

Based on [Recurrent Complex by Ivorius](https://github.com/Ivorforce/RecurrentComplex). The [repository license](LICENSE.md) includes the original MIT notice.

The extra frequency presets, configurable logging and biome picker fix come from [quentin452's Arcana RPG Continuation Edition](https://github.com/quentin452/RecurrentComplex). Arcana RPG is optional. [Miradae's Recurrent Complex Unofficial](https://www.curseforge.com/minecraft/mc-mods/recurrent-complex-unofficial/files/3108489) documented the weight editor issues that TF-E fixes independently.

The maze components from IvToolkit carry Lukas Tenbrink's [Apache License 2.0](licenses/Apache-2.0.txt) notice.

Thorfusion's changes are covered by the [repository terms](LICENSE.md), including the [EUPL 1.2](licenses/EUPL-1.2.txt) with the Commons Clause. Artwork and other non-software assets use [CC BY-NC-SA 4.0](licenses/CC-BY-NC-SA-4.0.txt).
