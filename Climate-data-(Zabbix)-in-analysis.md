# Climate data (Zabbix) in analysis

`waxa.climate` reads the lab's temperature, humidity and airflow sensors (Vertiv Watchdog, one reading a minute, stored in the Zabbix monitoring server on `weldlabaio1.physics.ucsb.edu`) so you can line it up with run data. **It is read-only, uses the guest login, and needs the Broida VPN.** Hardware and adding sensors: [weldwiki — Climate Monitoring and Zabbix](https://github.com/ucsb-amo/weldwiki/wiki/Climate-Monitoring-and-Zabbix).

## What is available

| Host (Zabbix name) | What |
|---|---|
| `K` | Machine Table, Laser Table, Vent Temp / Humidity / Airflow / Dew Point, K Watchdog Temp / Humidity / Dew Point |
| `Li`, `Sr`, `GL` | the other machines and the general-lab watchdog |
| `Banana Stand` | the data server's own temperature and health |

- **Retention:** raw 1-minute history for 90 days; hourly min/avg/max trends for 365 days.
- **Units:** Zabbix stores temperature in °F. `waxa.climate` returns **°C by default** (`series.units == 'C'`, `series.source_units == 'F'`); pass `temperature_unit='F'` for stored values. Humidity is %RH; airflow is the Watchdog's unitless 0-100 index. Times are unix seconds.

## Command line

```
python -m waxa.climate hosts                                # Zabbix hosts
python -m waxa.climate now                                  # latest reading of every K sensor
python -m waxa.climate items                                # sensor names and keys
python -m waxa.climate history "Machine Table" --since 24h  # raw 1-min samples
python -m waxa.climate trends  "Machine Table" --since 90d  # hourly min/avg/max
python -m waxa.climate room --since 8h --csv k_room.csv     # every sensor, one wide CSV
python -m waxa.climate --host Li now
python -m waxa.climate -F now                              # leave temperatures in °F
```

`--since` / `--until` take a duration back from now (`30m`, `6h`, `7d`) or a local time (`2026-09-24`, `"2026-09-24 08:00"`). The sensor name is the Zabbix item name (`items` lists them). `history` and `trends` print 20 rows unless `-n N` (`-n 0` = all); `--csv FILE` writes everything. ⚠️ Do not write CSVs into the data drive.

## In Python

```python
from waxa.climate import ClimateClient

cc = ClimateClient()                                  # host "K", guest login, °C
s = cc.history("Machine Table", "2026-09-23", "2026-09-24")
s.t, s.v, s.units                                     # unix s, values, 'C'
s.local_datetimes                                     # for plt.plot(...)
s.summary()                                           # n, mean, std, min, max
room = cc.room("2026-09-24 08:00", "2026-09-24 18:00")   # {name: ClimateSeries}
tr = cc.trends("Laser Table", "2026-07-01")           # hourly; tr.extra['min'], ['max']
```

## Lining up with runs

```python
from waxa import atomdata
from waxa.climate import climate_for_run, shot_times

ad = atomdata(80785, roi_id='auto')
clim = climate_for_run(ad)          # {sensor name: array (*xvardims,)}, plus '_t_shot'
plt.plot(clim["Machine Table"], ad.atom_number, 'o')
plt.xlabel("Machine Table (°C)"); plt.ylabel("atom number")
plt.title(f"run {ad.run_info.run_id}")
```

- **Shot clock**, first one available: the per-shot `timestamp_shot_end`; then `ad.img_timestamp_atoms` (camera-PC `time.time()` stamped by liveOD on each atoms frame; shape `(*xvardims,)`; survives shuffling and vault stacking); then the run start parsed from the file name, the same for every shot. `shot_times(ad, return_source=True)` says which was used.
- Each shot takes the nearest sensor sample (`method='nearest'`; `'interp'` for linear). A shot more than `max_gap_s` (default 180 s) from any sample is `NaN`, so a sensor outage shows as missing, not stale.
- `climate_for_run(ad, attach=True)` sets `ad.climate` and `ad.climate_series` **in memory only**; nothing is written to the run file.
- Works on an `AtomdataVault` too: shot times are concatenated, so a batch gets one value per shot.

## Caveats

- One sample a minute resolves drift over a run or a day, **not shot-to-shot**.
- kong (the camera PC) and Zabbix are separate NTP-synced clocks; expect ~1 s agreement.
- ⚠️ Do not use `run_info.run_datetime` as the run clock on files after 2026-05-18: it is the load time (see `run_start_time`).

## If something's wrong

- **Connection error or timeout:** the Zabbix server is only reachable on the lab network or the Broida VPN. Connect, then retry.
- **`NaN` for some shots:** the shot is more than `max_gap_s` (180 s) from any sensor sample, so a sensor outage shows as missing. Check `python -m waxa.climate history "<sensor>" --since 24h`.
- **No raw data for an old run:** raw 1-minute history is kept 90 days. Use `cc.trends(...)` (hourly, 365 days) for older times.
- **Sensor name not found:** copy the name exactly from `python -m waxa.climate items`.

Code: `wax/waxa-src/waxa/climate/` (`zabbix.py` transport, `client.py`, `attach.py`, `__main__.py`). Tests: `wax/waxa-src/tests/test_climate.py` (canned server, no network).
