# Android ADB Optimization

Read-only diagnostics for a phone you own, then a short list of approved tune-ups over ADB. No root.

Phase 1 only reads memory, CPU, thermals, Doze whitelists, display, ART, storage, and the network. Nothing is changed until you name the items. Every change has a one-line rollback. `pm clear`, thermal-limit changes, and the system Doze whitelist are out of scope.

This is a [Hermes Agent](https://github.com/NousResearch/hermes-agent) skill. The procedure is in `SKILL.md`. Copy-paste commands are in `references/commands.md`.

## Install

User-global (skills CLI):

```bash
npx skills add https://github.com/hybridego/android-adb-optimization --skill android-adb-optimization -g -y
```

Hermes only, from a local checkout: copy this directory to `~/.hermes/skills/software-development/android-adb-optimization/`.

Requires `adb` and USB debugging. An Android emulator is a different skill.

## License

MIT. See `LICENSE`.
