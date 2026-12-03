# Changelog

Changes introduced by this revival port. The original project's own history lives in the original repository ([arjunyg/Freeze](https://github.com/arjunyg/Freeze)) and in this fork's git history.

## [0.3-lakuna.1] — 2026-12-03

Unofficial port of [arjunyg/Freeze](https://github.com/arjunyg/Freeze) to Paper 1.21.1 / Java 21. License: GPL-3.0 (GPL.txt) (unchanged from the original).

### Port changes
- Maven build added (original makefile/javac layout kept); Paper API 1.21.1; Java 21.
- getOnlinePlayers() adapted to the Collection return type.
- Removed the defunct mcstats Metrics integration.
- Fixed an inverted whitelist condition that made /freeze off unable to disable the plugin (and reversed its messages).

### Verification
- Built successfully and verified running on a Paper 1.21.1 test server (survival2).
