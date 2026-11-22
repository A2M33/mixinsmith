# mixinsmith

[![test](https://img.shields.io/github/actions/workflow/status/A2M33/mixinsmith/test.yml?label=test&style=flat-square&labelColor=111a2d&color=22304b)](https://github.com/A2M33/mixinsmith/actions/workflows/test.yml)

Skills and scripts for coding agents that write Minecraft mods. The agent looks up the API of your
project in the jars Gradle already downloaded, so it stops guessing names from an older version.

A real session in a Fabric 1.21.1 Yarn project. The mixin targets the Mojang name `hurt`, compiles, and then fails when the server boots:

```
$ python mcbuild.py compile
COMPILE OK

$ python mcbuild.py server
FAILED
MIXIN: mixin target not found: Critical injection failure: @Inject annotation on villagerswarm$onHurt could not find any targets matching 'hurt' in net/minecraft/entity/LivingEntity.
MIXIN: mixin transformation failed: Mixin transformation of net.minecraft.entity.LivingEntity failed
  -> check the target: mcsrc.py method net.minecraft.entity.LivingEntity#hurt

$ python mcsrc.py method LivingEntity#hurt
mcsrc: LivingEntity has no method 'hurt' (searched the class and its supertypes). Similar: getHurtSound, hurtByWater, playHurtSound
In yarn mappings (this project) that name is: Entity#damage

$ python mcsrc.py method Entity#damage
public boolean damage(DamageSource source, float amount)
  mixin target: damage(Lnet/minecraft/entity/damage/DamageSource;F)Z
  full:         Lnet/minecraft/entity/Entity;damage(Lnet/minecraft/entity/damage/DamageSource;F)Z

# fix: @Inject(method = "damage(Lnet/minecraft/entity/damage/DamageSource;F)Z")
$ python mcbuild.py server
SERVER OK: world loaded in 12s and stopped cleanly.
```

An agent trained on one Minecraft version will write `damage()` where your mappings say `hurt()`, or
call methods that don't exist in your version. `mcsrc.py` reads the named Minecraft, Fabric API and
NeoForge jars of your project and prints the real signature along with the descriptor a mixin needs.
Ask for a name from the other mappings, like a Mojang name in a Yarn project, and it tells you what
the method is called in yours.

`mcbuild.py server` boots a dedicated server, so a mixin that compiles but fails at startup shows up
before you launch the game.

It supports Fabric (1.14+, Yarn or Mojang mappings) and NeoForge (1.20.2+). The scripts need Python
3.9 or newer and nothing outside the standard library.

## What's inside

| Piece | Does |
|-------|------|
| `mc-source-lookup` | `mcsrc.py`: classes, methods, fields, decompiled source, vanilla JSON resources, Mojang/Yarn translation |
| `mc-build-loop` | `mcbuild.py`: compile, build, boot a dedicated server, summarize crash reports |
| `mc-port-version` | `mcport.py`: every class and member a version bump renames or removes, where your mod uses it, import rewrites |
| `mc-project-detect` | loader, Minecraft version, mappings and Java version of the project |
| `mc-mixins`, `mc-blocks-items`, `mc-entities` | how to build each kind of feature for the version you are on |
| agents | `mod-designer`, `mixin-specialist`, `entity-specialist`, `asset-builder`, `mod-reviewer` |
| commands | `/new-mod`, `/fix-crash`, `/port-version` |

## Install

Claude Code:

```
/plugin marketplace add A2M33/mixinsmith
/plugin install mixinsmith@mixinsmith
```

Codex, Cursor and other agents: clone this repo and point your agent at `AGENTS.md`. If you copy
`skills/` somewhere else, fix the paths in `AGENTS.md` to match.

The scripts run on Windows, macOS and Linux. If `python` is missing on your system, use `python3`.

## Status

Early. I tested it on Fabric 1.21.1 (Yarn) and NeoForge 1.21.1 (ModDevGradle with Parchment), and
checked ports between 1.20.4, 1.21.1 and 1.21.4. `bench/` has a benchmark harness, but I haven't
published any results from it yet.

## Development

```
python -m unittest discover -s tests
```

The class-file tests compile small Java fixtures and skip themselves when no JDK is on `PATH` or in
`JAVA_HOME`. CI runs the suite on Windows, macOS and Linux.

`tools/demo/captures/` holds the raw outputs of the session at the top of this page.

## License

MIT
