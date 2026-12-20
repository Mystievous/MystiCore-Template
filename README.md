# MystiCore Template

A [Copier](https://copier.readthedocs.io) template for mods and plugins built on MystiCore. These mods can run on
Fabric, NeoForge, _and Paper_ from one source project.

## Creating a Project

```
copier copy --vcs-ref 1.21.11 /path/to/MystiCore-Template MyProject
```

Copier asks for:

| Question      | Used for                                                                              |
| ------------- | ------------------------------------------------------------------------------------- |
| `mod_name`    | Display name.                                                                         |
| `mod_id`      | Mod ID, in mod metadata and `Constants.MOD_ID`.                                       |
| `class_name`  | Prefix for the entrypoint classes (`<Name>Common`, `<Name>Fabric`, ...).              |
| `group`       | Maven group and Java package.                                                         |
| `mod_author`  | Author in the mod and plugin metadata.                                                |
| `description` | Description in the metadata and README.                                               |
| `license`     | `MPL-2.0` (default), `MIT` or `All-Rights-Reserved`: the `LICENSE` file and metadata. |
| `use_vanilla` | Adds a `minecraft-common` module for vanilla code (Fabric and NeoForge).              |

Generated projects build MystiCore from a local checkout, set per Minecraft version with the
`mysticore.path.<minecraft_version>` Gradle property (for example in `~/.gradle/gradle.properties`). Without it, they
fall back to MystiCore published to `mavenLocal`. See the generated README for details.

## Layout

- `copier.yml`: the questions and Copier settings.
- `licenses/`: the license texts. `template/LICENSE.jinja` includes the one matching the `license` answer. They sit
  outside `template/`, so they are not copied into projects themselves.
- `template/`: the generated project. Files ending in `.jinja` are rendered, and the suffix is removed. All other files
  are copied unchanged. Folder and file names can contain Jinja, for example `{{ package_path }}` for the Java package
  folders, and `{% if use_vanilla %}minecraft-common{% endif %}` for the optional module.

Gradle's own `${...}` placeholders, such as those in `fabric.mod.json` and `paper-plugin.yml`, are left alone by Copier.
Gradle fills them in from `gradle.properties` at build time.

## Minecraft Versions and Branches

The template follows the same branch rules as MystiCore. Each Minecraft version has its own branch, named after the
version (for example `1.21.11`). Shared changes are made on the oldest supported branch and merged forward, never
backward. See the MystiCore README for the full workflow.

Generated projects choose a branch with `--vcs-ref`:

```
# Pick up template changes for the same Minecraft version
copier update --vcs-ref 1.21.11

# Move a project to another Minecraft version
copier update --vcs-ref <new-version>
```

Copier compares the template commit a project was generated from with the requested one, and merges the difference into
the project. Keep version-specific changes (dependency versions, mappings, API changes) on their version's branch, so
moving between versions only brings in those changes.

### Porting the template to a new Minecraft version

1. Port MystiCore first, and set `mysticore.path.<new-version>` to its checkout in `~/.gradle/gradle.properties`.
2. Create the new branch from the newest existing branch: `git checkout -b <new-version> <newest-version>`.
3. Update the version numbers in `template/gradle.properties.jinja`, the plugin versions in `template/build.gradle`, and
   the `--vcs-ref` and `mysticore.path` examples in both READMEs.
4. Generate a project with each `use_vanilla` choice and build it, as described below.

## Testing Changes

Generate both variants into a scratch folder and build them. Copier reads committed files only, so commit first, or pass
`--vcs-ref HEAD` to include uncommitted changes:

```
copier copy --trust --defaults --vcs-ref HEAD -d mod_name="Test Mod" . /tmp/test-mod
copier copy --trust --defaults --vcs-ref HEAD -d mod_name="Test Mod" -d use_vanilla=true . /tmp/test-mod-vanilla
(cd /tmp/test-mod && ./gradlew build spotlessCheck)
(cd /tmp/test-mod-vanilla && ./gradlew build spotlessCheck)
```

## License

The template itself is licensed under [MIT No Attribution](LICENSE): generated projects can use any license, with no
notice to keep. Each project's own license is chosen with the `license` question.
