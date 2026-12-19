# Recurrent Complex TF-E

Recurrent Complex generates structures as players explore. Pack authors can edit structures in game, export them and control where and how often they appear.

- **Required** — Install [IvToolkit TF-E](https://github.com/Thorfusion/IvToolkit/releases) alongside this mod. This branch builds against IvToolkit 1.2.1.
- The fork includes extra frequency choices, configurable logging, improvements to large structure generation and a fix for selecting biomes in the editor.
- It incorporates work from [quentin452's Arcana RPG Continuation Edition](https://github.com/quentin452/RecurrentComplex). Arcana RPG is optional.

Keep exported `.rcst` structures as binary files. Text conversion can corrupt their contents.

## Maze generation in TF-E 0.9.7.5

TF-E now uses [Ivorforce's maze connector](https://github.com/Ivorforce/RecurrentComplex/commit/ff7b1f319cba201b3beb28c846d15e3426734687). When a piece does not fit, the generator can undo the last placement without copying the entire maze. It calculates room and exit positions only when needed. Maze weights and structure frequencies are unchanged.

Keep IvToolkit 1.2.1 installed. The maze components moved from `ivorius.ivtoolkit.maze.components` to `ivorius.reccomplex.structures.generic.maze.components`. Add-ons that use these types with Recurrent Complex should update their imports and recompile.

## Server updates

TF-E 0.9.7.4 includes the [August 2026 security fixes from Ivorius](https://www.curseforge.com/minecraft/mc-mods/recurrent-complex/files/8563477). Earlier TF-E builds use a separate version sequence. Upgrade both sides together. Server editing requires operator privileges, saves and exports stay inside their intended directories, and compressed NBT reads have a size limit.

This version also checks maze connections again after backtracking. The `disablingsomeloggings` option in `reccomplex.cfg` hides registration messages while keeping structures, loot and poem themes available.

## Downloads

[GitHub releases](https://github.com/Thorfusion/RecurrentComplex/releases) · [CurseForge](https://www.curseforge.com/minecraft/mc-mods/recurrent-complex-patched) · [Modrinth](https://modrinth.com/mod/recurrent-complex-tf-e) · [Maven versions](https://mavenfiles.thorfusion.com/thorfusion/ivorius/reccomplex/RecurrentComplex/maven-metadata.xml)

Use Minecraft 1.7.10 with Forge and Java 8. Put the runtime JAR in `mods/` and remove older copies of the same mod.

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
