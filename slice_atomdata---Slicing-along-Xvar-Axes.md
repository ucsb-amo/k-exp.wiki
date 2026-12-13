# `slice_atomdata` — Selecting Shot Subsets by Xvar Value

`ad.slice_atomdata(...)` cuts a subset of shots along one xvar axis and returns a **new** `atomdata`; the original is not modified. **Use it to turn a 2-D scan into a 1-D one at a fixed value of one variable, or to keep only a range of a scan.**

- An **xvar** is a scanned variable (`ad.xvarnames`, `ad.xvars`); `which_xvar_idx` is its position in that list.
- Check the result with `print(ad2.xvarnames, ad2.xvardims)`.

```python
ad_sliced = ad.slice_atomdata(
    which_shot_idx=0,        # index (or list of indices) on the axis
    which_xvar_idx=0,        # which xvar axis to cut along
    ignore_repeats=False,    # single-axis scans only, see Repeats
    xvar_value=None,         # select by value instead of index
    xvar_tolerance=0.05,     # matching window, fraction of mean spacing
)
```

## Select by index

```python
# 2-D scan [t_tof (10), frequency_imaging (5)]: pick the 3rd t_tof, keep all frequencies
ad2 = ad.slice_atomdata(which_shot_idx=2, which_xvar_idx=0)        # 1-D, xvars = [frequency_imaging]
ad2 = ad.slice_atomdata(which_shot_idx=[1, 2, 3], which_xvar_idx=0)  # keeps dimensionality
```

## Select by value: `xvar_value`

Use instead of `which_shot_idx` (not both).

```python
ad2 = ad.slice_atomdata(xvar_value=20e-3, which_xvar_idx=0)                 # nearest value
ad2 = ad.slice_atomdata(xvar_value=(10e-3, 30e-3), which_xvar_idx=0)        # range [min, max]
ad2 = ad.slice_atomdata(xvar_value=[10e-3, 20e-3, 30e-3], which_xvar_idx=0) # list of values
```

- A scalar picks the nearest value (and warns if that is the edge of the axis). A tuple keeps every value from min to max. A list picks the nearest to each.
- `xvar_tolerance` is a fraction of the mean spacing between neighbouring values (default 0.05 = 5 %).
- ⚠️ **"no xvar value matched"** (a floating-point mismatch, or the value is not on the grid): increase `xvar_tolerance`.

## Dimensionality of the result

| Selection | Result |
|---|---|
| Single index on a multi-axis scan | One axis fewer (that axis disappears) |
| List of indices | Same axes, selected axis shortened |
| Any selection on a 1-D scan | Stays 1-D |

## Repeats (`N_repeats > 1` on the sliced axis)

- **Multi-axis scan:** repeats are moved to an adjacent axis first, so none are lost.
- **Single-axis scan:** all repeat shots for the selected value(s) come back (index `2` with 3 repeats returns 3 shots). `ignore_repeats=True` returns only the single shot at that index.

## What gets sliced

Everything consistently: `od`, `atom_number`, `fit_sd_x/y`, `cloudfit_x/y`, `data.<key>`, `scope_data`, all image arrays. The result works like any other `atomdata`.

## Common patterns

```python
ad_fixed_t = ad.slice_atomdata(xvar_value=50e-3, which_xvar_idx=0)    # 2-D -> 1-D at fixed hold time
plt.plot(ad_fixed_t.xvars[0], ad_fixed_t.atom_number)
ad_fixed_f = ad.slice_atomdata(xvar_value=110e6, which_xvar_idx=1)    # a frequency on the inner axis
ad_mid = ad.slice_atomdata(which_shot_idx=list(range(7, 12)), which_xvar_idx=0)  # middle 5 of 20
```
