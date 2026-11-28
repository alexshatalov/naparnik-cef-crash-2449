# Evidence for 1C:EDT issue #2449

1C:Напарник panel goes white after the embedded CEF renderer crashes
(`SIGTRAP` in `libcef.so`, thread `Compositor`).

Issue: https://github.com/1C-Company/1c-edt-issues/issues/2449

## Contents (release asset `naparnik-cef-crash-evidence.zip`)

- `edt-log.txt` — workspace `.metadata/.log`
- `trace-log.txt` — `.metadata/trace.log` (infobase passwords redacted)
- `chrome-debug-log.txt` — CEF browser log of the chat panel
- `kernel-libcef-traps.txt` — kernel `traps ... libcef.so` records
- `coredump-2680453.txt` — `coredumpctl info` for the last crash
- `coredump-list-jcef.txt` — all 28 crashes (24–28.11.2026)
- `white-panel.png`, `after-reopen.png` — screenshots

Environment: 1C:EDT 2026.2.2+21, plugin 1.1.0 (CEF 152.0.6), Linux.
This repository exists only as an attachment store for the issue and can be deleted
after the issue is resolved.
