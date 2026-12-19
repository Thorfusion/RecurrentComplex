# Recurrent Complex TF-E

Recurrent Complex adds structures, dungeons and mazes to Minecraft 1.7.10. Pack authors can edit structures in game, export them and choose where and how often they appear. Thorfusion maintains this Forge fork for Terralization.

[GitHub releases](https://github.com/Thorfusion/RecurrentComplex/releases) · [CurseForge](https://www.curseforge.com/minecraft/mc-mods/recurrent-complex-patched) · [Modrinth](https://modrinth.com/mod/recurrent-complex-tf-e) · [Maven versions](https://mavenfiles.thorfusion.com/thorfusion/ivorius/reccomplex/RecurrentComplex/maven-metadata.xml)

## Installation

1. Start with Minecraft 1.7.10 and Forge. The mod targets Java 8.
2. Install [IvToolkit TF-E 1.2.1](https://github.com/Thorfusion/IvToolkit/releases).
3. Put the Recurrent Complex TF-E runtime JAR in `mods/`. Remove any older copies and update the client and server together.

## Changes in 0.9.7.6

### Editing weights

The **Weight** label and tooltip now appear in the editor. Changes to natural structure weights, biome and dimension modifiers, replacement blocks, maze pieces and spawn commands now reach the saved structure.

The button shows the current mode. Click **D** (default) to enable the slider, then adjust the weight. Click **C** (custom) to restore the default. Save and reopen the structure to check the value. If an earlier version lost an edit, enter it again. Existing saved weights and bundled templates stay unchanged.

A weight controls the relative chance of choosing an eligible entry. For example, `StoneMazeSmall` has a base weight of 1 and `StoneMaze` has a base weight of about 0.5. When both are eligible with equal biome and dimension modifiers, the small maze is about twice as likely to be selected. The Adventure category has its own separate spawn chance.

### Maze placement

The generator now accepts a piece that fits even when it is the last or only candidate. If the last open exit leads to a dead end, the generator finishes backtracking and tries any remaining choices within the configured limit.

Existing chunks stay as they are. Newly generated mazes can differ for the same seed where either fix applies. The update keeps the same generation frequencies and `mazePlacementReversesPerRoom` setting.

## Earlier TF-E changes

- **0.9.7.5** adopted [Ivorforce's maze connector](https://github.com/Ivorforce/RecurrentComplex/commit/ff7b1f319cba201b3beb28c846d15e3426734687). It tracks what each placement changed so it can undo that step without copying the whole maze. It calculates room and exit positions on demand.
- **0.9.7.4** backported [Ivorius's August 2026 server fixes](https://www.curseforge.com/minecraft/mc-mods/recurrent-complex/files/8563477). Server editing requires operator privileges, saves and exports stay inside their intended directories, and compressed NBT reads have a size limit. Earlier TF-E versions follow a separate numbering sequence.
- **0.9.7.4** also corrected maze connection checks after backtracking. The `disablingsomeloggings` option in `reccomplex.cfg` hides registration messages while keeping structures, loot and poem themes available.
- **0.9.7.3** fixed excessive air clearing above underground structures. Fire shrines can still generate beneath oceans without cutting shafts to the surface. Existing holes remain.

## Notes for pack and add-on authors

- Treat exported `.rcst` structures as binary files. Text conversion can corrupt their contents.
- Since 0.9.7.5, maze components live in `ivorius.reccomplex.structures.generic.maze.components`. Add-ons that pass these types to Recurrent Complex should update their imports from `ivorius.ivtoolkit.maze.components` and recompile. IvToolkit remains a required dependency.
- This fork includes extra frequency presets, configurable logging and a biome selection fix from [quentin452's Arcana RPG Continuation Edition](https://github.com/quentin452/RecurrentComplex). Arcana RPG is optional.
- [Miradae's Recurrent Complex Unofficial](https://www.curseforge.com/minecraft/mc-mods/recurrent-complex-unofficial/files/3108489) documented the weight editor problems. TF-E fixes them in its own shared editor control.

## Build from source

Use JDK 25 to launch the Gradle 9.3.1 wrapper. RetroFuturaGradle compiles the mod with a Java 8 toolchain. The first build needs internet access to resolve dependencies.

```sh
./gradlew clean fullBuild
```

On Windows, run `.\gradlew.bat clean fullBuild`. The build checks the Forge JAR and its version metadata. Find the playable JAR in `build/libs/` without a `-dev` or `-sources` suffix.

## Releases

1. Set a new `mod_version` in [gradle.properties](gradle.properties).
2. In [release.properties](release.properties), set `curseforge_id` and `modrinth_id` for this fork. Leave an ID empty to skip that platform. Choose `stable`, `beta` or `alpha` for `release_type`. This setting controls both platforms independently of GitHub's prerelease checkbox.
3. Publish a GitHub release with a tag that matches `mod_version` exactly. The workflow attaches runtime, development and source JARs to the release. Only the runtime JAR goes to the configured mod platforms, using the release notes as the changelog.

Use `CURSEFORGE_TOKEN` and `MODRINTH_TOKEN` for enabled platforms. GitHub assets use the workflow token unless `RELEASE_GITHUB_TOKEN` is set. Release jobs use the `release` environment.

For Reposilite, set the `MAVEN_URL`, `MAVEN_USERNAME` and `MAVEN_TOKEN` secrets. Set `MAVEN_REPO` for releases and `MAVEN_DEVREPO` for development builds. An unset repository skips that upload. Local `./gradlew publish` writes to `build/maven-repository/` by default.

Branch pushes, scheduled runs and manual builds use the self-hosted runner when available and fall back to `ubuntu-latest`. Pull requests always build on GitHub without publishing. Actions keeps unpublished build artifacts for one day.

## Credits and license

Based on [Recurrent Complex by Ivorius](https://github.com/Ivorforce/RecurrentComplex). The [repository license](LICENSE.md) includes the original MIT notice.

The maze components from IvToolkit carry Lukas Tenbrink's [Apache License 2.0](licenses/Apache-2.0.txt) notice.

Thorfusion's changes are covered by the [repository terms](LICENSE.md), including the [EUPL 1.2](licenses/EUPL-1.2.txt) with the Commons Clause. Artwork and other non-software assets use [CC BY-NC-SA 4.0](licenses/CC-BY-NC-SA-4.0.txt).
