# Demons

Odd failure modes: things that break silently, or break in a way that looks
like something else. Each entry says what you see, what is really going on, and
what to do about it.

When you add one, date it and say how sure we are of the cause: seen and
confirmed, or a best explanation that still needs checking.

---

## The SLM ignores every pattern when its server is started over Remote Desktop

*Seen 2026-09-26.*

### What you see

In the SLM server window on the SLM PC (`192.168.1.102`):

```
Blink SDK was successfully initialized.
SLM Width: 1920, Height: 1200
Error: Failed to load LUT!
```

After that, the server still accepts commands. It prints `Received command: ...`
and `Mask: spot`, but never prints the lines that follow when a pattern is
actually applied:

```
Phase 0.3pi is mapped to gray level ...
-> mask: spot, dimension=30 um, phase=0.3 pi, center=(1022,843), ...
Waiting for next task...
```

Meadowlark's own **Blink 1920 HDMI** program says *"SLM was not found, running
in simulation mode"*.

On the experiment side nothing looks wrong: `[slm] spot: 30 um, 0.30 pi @ (1022, 843)`
prints as usual, and the run saves those SLM settings.

### What is going on

The PC talks to the SLM over two cables:

- **HDMI**: to Windows the SLM is just a second monitor. A phase pattern is a
  full-screen grayscale image shown on that monitor.
- **USB**: a serial (COM) port used to load the LUT (the gray-level → voltage
  calibration), read the temperature, and so on.

**Windows Remote Desktop gives your login a virtual screen of its own, and the
real monitors, the SLM included, are not part of it.** A program started from a
Remote Desktop session can't see the SLM. The Meadowlark software falls back to
"simulation mode", drawing into a fake window, and the LUT load fails.

When the LUT load fails, the server's pattern-writing thread stops, but the part
that listens for commands keeps running. So the server looks alive, accepts
every command, and applies none of them. Experiments send the pattern and move
on without waiting for a reply, so they can't tell either.

Two lines in the log are misleading. "Blink SDK was successfully initialized"
is printed whether or not anything was found. The Meadowlark SDK reports
1920 × 1200 even when it found no SLM (that is its default).

### Why it matters

Runs taken in this state record SLM settings that were never on the SLM. Treat
the SLM parameters of any run taken while the server was in this state as
unknown.

### What to do

- **Start the server with `server.bat`** (`wax/waxx-src/waxx/control/slm/server/`).
  From a Remote Desktop session it first hands your session back to the PC's own
  screen. Click **Yes** on the admin prompt. Your Remote Desktop window then
  closes, which is expected. It waits until Windows sees a second display (the
  SLM), then starts the server. If Windows only ever sees one display, it doesn't
  start the server.
- **Check the start-up lines.** A good start prints `LUT Loaded Successfully.`
  and `SLM Cleared to Blank Pattern.` Don't use the SLM until you've seen both.
- **To look at the SLM PC while the server runs, don't use Remote Desktop.** Use
  something that shows the PC's real screen: VNC, TeamViewer, AnyDesk or Chrome
  Remote Desktop. Connecting with Windows Remote Desktop takes the SLM away from
  the session again.
- **If the SLM isn't found even at the PC's own screen**, look at the LED on the
  front of the SLM controller. Solid green is normal. Blinking green means no
  HDMI signal (cable, or the wrong video port on the PC). Blinking amber means
  the SLM head's flex cable is disconnected. Check that Windows shows the SLM
  under Settings → Display as a second monitor: 1920 × 1200, 60 Hz, "Extend
  these displays". The Meadowlark manual's troubleshooting section has the full
  LED table: `k-jam/jing-wei/SLM/Meadowlark SLM/1920 HDMI User Manual.pdf`.

### How sure are we

- **Confirmed:** the server keeps accepting commands after the LUT fails and
  applies none of them. This is visible in the log above and in the code.
- **Best explanation, not yet confirmed:** that Remote Desktop hid the SLM. It
  fits everything seen, including Blink also running in simulation mode and no
  second display in the session. It hasn't yet been checked by a clean start at
  the PC's own screen. The hand-back in `server.bat` has not yet been tried on
  the SLM PC.
- **Expected but not yet seen:** the server re-loads the SLM and its LUT once an
  hour. If someone is connected by Remote Desktop at that moment, or has closed
  a Remote Desktop window and left the session disconnected, that re-load should
  fail the same way and the server should go quiet partway through a session.

Update this entry once these are checked.

More on the SLM setup: [SLM control and calibration (weldwiki)](https://github.com/weldlabucsb/weldwiki/wiki/Spatial-Light-Modulator-(SLM)-Control-and-Calibration).
