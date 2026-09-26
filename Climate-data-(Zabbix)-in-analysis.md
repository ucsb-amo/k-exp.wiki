# Climate data (Zabbix) in analysis

The lab's Vertiv Watchdog sensors (temperature, humidity, airflow, dew point) report once a
minute into the Zabbix server on `weldlabaio1.physics.ucsb.edu`. `waxa.climate` reads that
data over the Zabbix JSON-RPC API so it can be lined up with run data. It is read-only, uses
the **guest** login, and needs the Broida VPN. Hardware side and adding sensors:
[weldwiki — Climate Monitoring and Zabbix](https://github.com/ucsb-amo/weldwiki/wiki/Climate-Monitoring-and-Zabbix).

## What is available

| Host (Zabbix name) | What |
|---|---|
| `K` | Machine Table, Laser Table, Vent Temp / Humidity / Airflow / Dew Point, K Watchdog Temp / Humidity / Dew Point |
| `Li`, `Sr`, `GL` | the other machines and the general-lab watchdog |
| `Banana Stand` | the data server's own temperature and health |

Retention: raw **1-minute history for 90 days**, hourly min/avg/max **trends for 365 days**.

Units: Zabbix stores temperatures in **°F**. `waxa.climate` returns **°C by default** and records
both on the series (`series.units == 'C'`, `series.source_units == 'F'`). Pass
`temperature_unit='F'` to get the stored values. Humidity is %RH; airflow is the Watchdog's
unitless 0–100 index. Times are unix seconds.

## Command line

```
python -m waxa.climate now                                  # latest reading of every K sensor
python -m waxa.climate items                                # sensor names and keys
python -m waxa.climate history "Machine Table" --since 24h  # raw 1-min samples
python -m waxa.climate trends  "Machine Table" --since 90d  # hourly min/avg/max
python -m waxa.climate room --since 8h --csv k_room.csv     # every sensor, one wide CSV
python -m waxa.climate --host Li now
```

`--since` / `--until` take a duration back from now (`30m`, `6h`, `7d`) or a local time
(`2026-09-24`, `"2026-09-24 08:00"`). CSV files go wherever you point them; do not write
into the data drive.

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

The per-shot clock is `ad.img_timestamp_atoms`, the camera-PC `time.time()` stamped on each
atoms frame by liveOD (shape `(*xvardims,)`; survives shuffling and vault stacking). For runs
without images the fallbacks are `timestamp_shot_end`, then the run start parsed from the
file name. `shot_times(ad, return_source=True)` tells you which was used.

```python
from waxa import atomdata
from waxa.climate import climate_for_run, shot_times

ad = atomdata(80785, roi_id='auto')
clim = climate_for_run(ad)          # {sensor name: array (*xvardims,)}, plus '_t_shot'
plt.plot(clim["Machine Table"], ad.atom_number, 'o')
plt.xlabel("Machine Table (°C)"); plt.ylabel("atom number")
plt.title(f"run {ad.run_info.run_id}")
```

Each shot takes the nearest sensor sample (`method='nearest'`; `'interp'` for linear). A shot
more than `max_gap_s` (default 180 s) from any sample is `NaN`, so a sensor outage shows up as
missing rather than as a stale value. `climate_for_run(ad, attach=True)` also sets
`ad.climate` and `ad.climate_series` **in memory only**; nothing is written to the run file.

For an `AtomdataVault` the same call works: shot times are concatenated across runs, so a
builder batch gets one climate value per shot across the whole batch.

Caveats: one sample a minute is coarse against a shot, so this resolves drift over a run or a
day, not shot-to-shot. The camera PC and Zabbix clocks are separate NTP-synced machines;
expect ~1 s agreement. Do not use `run_info.run_datetime` as the run clock on files after
2026-05-18 — it is the load time (see `run_start_time`).

Code: `wax/waxa-src/waxa/climate/` (`zabbix.py` transport, `client.py`, `attach.py`,
`__main__.py`). Tests: `wax/waxa-src/tests/test_climate.py` (canned server, no network).
