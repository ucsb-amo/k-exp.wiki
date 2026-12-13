# Fitting Module: Design Philosophy and Usage Guide

> Partly AI-generated; corrections welcome.

`waxa.fitting` fits data to analytical models (`waxa` is the analysis and data package). **Every fit class inherits from `Fit`: instantiate it with data, read results as named attributes, call `plot_fit()`. Most classes print the error and give `NaN` attributes on a failed fit instead of raising; always test `np.isnan(fit.<param>)` before trusting a result.**

- ⚠️ Exceptions: `ExponentialDecayFit` and `GaussianTemperatureFit` raise on a failed fit. `Sine`, `LinearFit`, `SineEnvelope` and `QuadraticFit` try to return `NaN` but use `np.NaN`, which raises under numpy 2; `KinematicFit` hits an undefined `pcov`. All five can crash on a failed fit. Wrap the call in `try/except` in analysis code that must keep going.
- Most fits discard the covariance matrix. Uncertainties exist only as `GaussianTemperatureFit.err_T` and `pcov` on `Sine`, `SineEnvelope`, `KinematicFit` and `QuadraticFit`; otherwise call `scipy.optimize.curve_fit` yourself and keep `pcov`.

## Quick start

```python
from waxa.fitting import GaussianFit

fit = GaussianFit(xdata, ydata)
print(fit.amplitude, fit.sigma, fit.x_center, fit.y_offset)
y_fit = fit.y_fitdata      # fitted curve at xdata
fit.plot_fit()
```

## Available fit classes

| Class | Model | Result attributes |
|---|---|---|
| `GaussianFit` | Gaussian peak | `amplitude`, `sigma`, `x_center`, `y_offset`, `area` |
| `MultiGaussianFit` | Several Gaussian peaks | lists of parameters, one per peak |
| `LorentzianFit` | Lorentzian peak | `amplitude`, `gamma`, `x_center`, `y_offset`, `area` |
| `LinearFit` | Line | `slope`, `offset` |
| `QuadraticFit` | Quadratic | `a0`, `a1`, `a2` |
| `KinematicFit` | Kinematic motion | `x0`, `v0`, `a` |
| `Sine` | Sinusoid | `amplitude`, `y_offset`, `k`, `phase` |
| `SineEnvelope` | Sinusoid under a Gaussian envelope (fringes) | `amplitude`, `sigma`, `x_center`, `y_offset`, `contrast`, `k`, `phase` |
| `GaussianTemperatureFit` | Temperature from a TOF (time of flight) series: x = TOF time (s), y = cloud width (m) | `T` (K), `err_T`, `sigma0` (m) |
| `ExponentialDecayFit` | Exponential decay, `ExponentialDecayFit(x, y, allow_offset=True)` (no `include_idx`) | `coefficient`, `time_constant`, `y_offset` |
| `BECFit` | Bimodal (Gaussian thermal + inverted-parabola Thomas-Fermi BEC); **not** exported, import with `from waxa.fitting.gaussian import BECFit` | `g_amp`, `g_sigma`, `g_center`, `tf_trap_coeff`, `tf_center`, `tf_offset` |

`LorentzianFit` also takes `force_zero_offset`; `GaussianFit` and `MultiGaussianFit(x, y, N_peaks)` have more guess options (peak prominence, smoothing): read their `__init__` in `waxa/fitting/gaussian.py`.

## The `Fit` base class

```python
Fit(xdata, ydata, include_idx=[0,-1], exclude_idx=[], savgol_window=5, savgol_degree=3)
```

| Feature | What it does |
|---|---|
| `include_idx`, `exclude_idx` | Fit only part of the data (cropped by index) |
| NaN/Inf removal | Done automatically before fitting |
| `ydata_smoothed` | Savitzky-Golay smoothed data (`savgol_window`, `savgol_degree`) for guess algorithms |
| `popt`, `y_fitdata` | Fitted parameters and fitted curve |
| `get_fitplot_arrays(Ninterp=10000)` | `(x, y)` of the fit on a dense grid, to draw it yourself |
| `plot_fit(N_interp=10000, legend=True)` | Data as points, fit as dashed line on a dense grid, legend `["Data", "Fit"]` |

Subclasses override `_fit_func(x, *params)` (the model) and `_fit(x, y)` (the `curve_fit` call).

<details>
<summary><b>Reference: writing a new fit class (steps, full example, best practices)</b></summary>

## Writing a new fit

⚠️ Check first: the fit you want may exist (e.g. `ExponentialDecayFit`). The example below is a teaching pattern for an exponential decay, `y = A exp(-x/tau) + C`, so it is named `MyDecayFit`. Use `np.nan`, not `np.NaN` (removed in numpy 2).

- [ ] **Create the file**, e.g. `waxa-src/waxa/fitting/my_fit.py`.
- [ ] **Follow the structure:** call the parent constructor, try the fit (NaN on failure), store `popt`, unpack to named attributes, compute `y_fitdata`, add derived quantities.
- [ ] **Name `_fit_func` parameters like the attributes.**
- [ ] **Give bounds** to keep values physical, and **write a robust guess function** (use `self.ydata_smoothed` for peaks, handle empty or all-NaN data, provide fallbacks). Good guesses matter most.
- [ ] **Export it** in `waxa-src/waxa/fitting/__init__.py`, or `from waxa.fitting import ...` will not find it:
    ```python
    from .my_fit import MyDecayFit
    ```
  The current `__init__.py` imports from `fit`, `gaussian` (`GaussianFit`, `GaussianTemperatureFit`, `MultiGaussianFit`), `lorentzian`, `fringes`, `sine`, `linear`, `parabolic` and `exponentials`. Classes not listed there (such as `BECFit`) must be imported from their own module.
- [ ] **Docstring:** the model, what each parameter means, units, derived attributes.

```python
import numpy as np
from scipy.optimize import curve_fit
from waxa.fitting.fit import Fit

class MyDecayFit(Fit):
    """y = amplitude * exp(-x / tau) + offset.  Derived: half_life = tau * ln 2."""

    def __init__(self, xdata, ydata, include_idx=[0,-1], exclude_idx=[]):
        super().__init__(xdata, ydata, include_idx=include_idx, exclude_idx=exclude_idx)
        try:
            popt = self._fit(self.xdata, self.ydata)
        except Exception as e:
            print(f"Fit failed: {e}")
            popt = [np.nan, np.nan, np.nan]
        self.popt = popt
        self.amplitude, self.tau, self.offset = popt
        self.y_fitdata = self._fit_func(self.xdata, *popt)
        self.half_life = self.tau * np.log(2)

    def _fit_func(self, x, amplitude, tau, offset):
        return amplitude * np.exp(-x / tau) + offset

    def _fit(self, x, y):
        guesses = self._guesses(x, y)
        bounds = ((0, 0, -np.inf), (np.inf, np.inf, np.inf))   # amplitude, tau > 0
        popt, pcov = curve_fit(self._fit_func, x, y, p0=guesses, bounds=bounds)
        return popt

    def _guesses(self, x, y):
        offset = y[-1]                                  # decay: asymptote at the end
        amplitude = y[0] - offset
        y_norm = (y - offset) / (amplitude + 1e-10)
        tau = x[np.argmin(np.abs(y_norm - 1/np.e))] - x[0]   # where it fell to 1/e
        if tau <= 0:
            tau = (x[-1] - x[0]) / 3                    # fallback
        return [amplitude, tau, offset]
```

| Method | Purpose |
|---|---|
| `__init__` | Call parent, attempt fit, store results as attributes |
| `_fit_func` | The model `y = f(x, params...)` |
| `_fit` | `curve_fit` with guesses and bounds |
| guess method (here `_guesses`) | Initial parameters from the data |
| `plot_fit` | Inherited |

Usage: `fit = MyDecayFit(x, y); fit.tau; fit.half_life; fit.plot_fit()`

## Best practices

| Do | Why / how |
|---|---|
| Wrap the fit in `try/except`, fill `popt` with `np.nan` | Downstream code can test `np.isnan(fit.amplitude)` instead of crashing |
| Set bounds | e.g. Gaussian: `bounds_min = (0, 0, -np.inf, -np.inf)` (amplitude > 0, sigma > 0) |
| Keep names consistent | `_fit_func(self, x, amplitude, sigma, x_center, y_offset)` then `self.amplitude = popt[0]`, ... |
| Write robust guesses | Smoothed data, edge cases, fallbacks |

## Variable number of peaks

For fits like `MultiGaussianFit`, take `*args` in `_fit_func`:

```python
def _fit_func(self, x, y_offset, *args):
    y = np.ones(x.shape) * y_offset
    for idx in range(len(args) // 3):
        amplitude, sigma, x_center = args[3*idx], args[3*idx + 1], args[3*idx + 2]
        y += amplitude * np.exp(-(x - x_center)**2 / (2 * sigma**2))
    return y
```

</details>

## If something's wrong

- **Fit returns NaN:** the fit failed (the exception is printed above). Check the data window (`include_idx`), the guesses and the bounds.
- **Fit raises an exception:** see the exceptions list at the top; catch it, or window the data with `include_idx`.
- **`ImportError` for your new class:** add it to `waxa/fitting/__init__.py`.
