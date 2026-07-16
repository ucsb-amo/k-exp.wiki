# `slice_atomdata` — Selecting Shot Subsets by Xvar Value

`slice_atomdata` cuts out a subset of shots along one xvar axis and returns a new `atomdata` of reduced (or equal) dimensionality. The original `atomdata` is not modified.

---

## Signature

```python
ad_sliced = ad.slice_atomdata(
    which_shot_idx=0,        # index into the xvar axis to select
    which_xvar_idx=0,        # which xvar axis to cut along
    ignore_repeats=False,    # see "Repeats" below
    xvar_value=None,         # alternative to which_shot_idx — select by value
    xvar_tolerance=None,     # matching tolerance as fraction of mean spacing (default 0.05)
)
```

---

## Basic usage — select by index

```python
# 2-D scan: xvars = [t_tof (10 steps), frequency_imaging (5 steps)]
# Select the 3rd t_tof value, keeping all frequency_imaging values.
# Result: 1-D atomdata with xvars = [frequency_imaging (5 steps)]
ad2 = ad.slice_atomdata(which_shot_idx=2, which_xvar_idx=0)

# Select a range of indices (keeps dimensionality, just shortens the axis)
ad2 = ad.slice_atomdata(which_shot_idx=[1, 2, 3], which_xvar_idx=0)
```

---

## Select by physical value — `xvar_value`

Use `xvar_value` instead of `which_shot_idx` when you know the physical value, not the index. `which_shot_idx` and `xvar_value` cannot both be provided.

```python
# Nearest single value
ad2 = ad.slice_atomdata(xvar_value=20e-3, which_xvar_idx=0)

# All values in a range [min, max]
ad2 = ad.slice_atomdata(xvar_value=(10e-3, 30e-3), which_xvar_idx=0)

# A specific list of values
ad2 = ad.slice_atomdata(xvar_value=[10e-3, 20e-3, 30e-3], which_xvar_idx=0)
```

`xvar_tolerance` (default `0.05`) is the fraction of mean xvar spacing used as the matching window. Increase it if you get "no xvar value matched" errors due to floating-point mismatch.

---

## Dimensionality rules

| Selection | Dimensionality of result |
|---|---|
| Single index on a multi-axis scan | Reduced by 1 (that axis disappears) |
| List of indices on any scan | Same number of axes, but the selected axis is shortened |
| Any selection on a 1-D scan | Stays 1-D |

---

## Repeats

If the data has **repeats** (`N_repeats > 1`) on the axis being sliced:

- **Multi-axis scan**: repeats are automatically moved to an adjacent axis before slicing, so no repeats are lost.
- **Single-axis scan**: by default all repeat shots for the selected value(s) are returned together (e.g. selecting index `2` on a scan with 3 repeats returns 3 shots). Pass `ignore_repeats=True` to return only the single shot at that index.

---

## What gets sliced

All arrays are sliced consistently: `od`, `atom_number`, `fit_sd_x/y`, `cloudfit_x/y`, `data.<key>`, `scope_data`, and all image arrays. The returned `atomdata` is fully self-consistent and can be used exactly like any other `atomdata`.

---

## Common patterns

```python
# Reduce a 2-D scan to a 1-D scan at a fixed hold time
ad_fixed_t = ad.slice_atomdata(xvar_value=50e-3, which_xvar_idx=0)
plt.plot(ad_fixed_t.xvars[0], ad_fixed_t.atom_number)

# Grab a specific frequency from the inner axis
ad_fixed_f = ad.slice_atomdata(xvar_value=110e6, which_xvar_idx=1)

# Keep only the middle 5 t_tof points out of 20
ad_mid = ad.slice_atomdata(which_shot_idx=list(range(7, 12)), which_xvar_idx=0)
```
