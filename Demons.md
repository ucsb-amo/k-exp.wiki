# Demons

Failure modes that are silent or look like something else. Keep each entry
short: what you see, why, what to do. Date it and say whether the cause is
confirmed.

---

## SLM ignores every pattern when its server is started over Remote Desktop

*Seen 2026-09-26. Cause is the best explanation, not yet confirmed.*

- **See:** SLM server prints `Error: Failed to load LUT!` at start-up, then
  keeps printing `Received command: ...` but never `-> mask: ...`. Experiments
  look normal and save SLM settings that were never applied.
- **Why:** Remote Desktop hides the real monitors, so the SLM (an HDMI display)
  isn't found. The LUT load fails, the writer thread stops, the listener keeps
  running.
- **Fix:** start with `server.bat` (`wax/waxx-src/waxx/control/slm/server/`)
  and check for `LUT Loaded Successfully.` and `SLM Cleared to Blank Pattern.`
  View the SLM PC with VNC/AnyDesk, not Remote Desktop. Treat SLM params of runs
  taken in this state as unknown.

## Array params with the same length as a scan axis are saved permuted

*Seen in run 87285. Confirmed in code; still live.*

- **See:** a list param in `ad.p` (e.g. `v_pd_c_gmramp_list`, 100 long, in a
  100-shot scan) loads in a scrambled order. The hardware used the right list.
- **Why:** at save, `waxa/data/data_saver.py` "unshuffles" every numeric array
  param whose length matches a shuffled scan axis, as if it were per-shot data.
- **Fix:** don't trust such a list from `ad.p`; avoid scan axes whose length
  matches a list you care about (common lengths: 1, 4, 100).
