# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Project Is

TAMOC (Texas A&M Oilspill Calculator) is a scientific Python library for simulating subsea oil spills. It models multiphase transport and thermodynamics for gases, oils, and dispersed particles using Python APIs backed by compiled Fortran/C extension modules.

## Build & Install

The build system uses Meson via `meson-python` to compile Fortran (`.f95`) and C extension modules.

**Standard editable install (with Fortran extensions):**
```bash
pip install --no-build-isolation -e . -Cwith-fortran=true
```

**Python-only install (skips Fortran compilation):**
```bash
pip install --no-build-isolation -e . -Cpython-only=true
```

Dependencies (beyond NumPy/SciPy): install via conda using `conda_requirements.txt`, which includes `meson`, `meson-python`, `ninja`, `xarray`, `matplotlib`, `openpyxl`.

The compiled extensions (`dbm_f` from Fortran, `preos_c` from C) land in `tamoc/` alongside the Python sources. Treat them as build outputs — never edit them directly.

## Running Tests

```bash
# Run all tests
pytest tamoc/test/

# Run a single test file
pytest tamoc/test/test_dbm.py

# Run a specific test function
pytest tamoc/test/test_dbm.py::test_function_name
```

Tests are in `tamoc/test/` with one file per major module (e.g., `test_dbm.py`, `test_sbm.py`, `test_bpm.py`, `test_spm.py`). They are regression-style behavioral tests, not comparisons to measured data.

## Architecture

TAMOC follows a layered architecture:

### 1. Physics / Thermodynamics Core
- **`tamoc/dbm.py`** — High-level equation-of-state API. Key classes: `FluidMixture`, `FluidParticle`, `InsolubleParticle`. Delegates performance-critical work to compiled extensions.
- **`tamoc/src/dbm_eos.f95`, `dbm_phys.f95`, `math_funcs.f95`** — Fortran sources compiled into `dbm_f` extension via f2py.
- **`tamoc/src/preos.c`, `preos_cmodule.c`** — C sources compiled into `preos_c` extension (replaces some Fortran for speed).
- **`tamoc/seawater.py`** — Seawater thermophysical relationships.
- **`tamoc/chemical_properties.py`** — Chemical property data and unit conversion.

### 2. Environmental Context Layer
- **`tamoc/ambient.py`** — Ambient water-column profile management. Key classes: `BaseProfile`, `Profile`, `Profile3DT` (for 4D netCDF from GNOME/NOAA ocean models).

### 3. Dispersed Particle Representations
- **`tamoc/dispersed_phases.py`** — Particle wrappers linking DBM thermodynamics to plume models. Key classes: `SingleParticle`, `PlumeParticle`.

### 4. Plume & Scenario Simulators
- **`tamoc/single_bubble_model.py`** — Single bubble/droplet trajectory and dissolution.
- **`tamoc/bent_plume_model.py`** — Crossflow plume dynamics (Lagrangian element model).
- **`tamoc/stratified_plume_model.py`** — Stratified plume and subsurface intrusion modeling.
- **`tamoc/blowout.py`** — High-level blowout scenario orchestration combining the above.
- **`tamoc/subsurface_fracture_model.py`** — Subsurface fracture transport variants.

### 5. Utilities & Parameterization
- **`tamoc/utils/`** — Subpackage with `ambient_utils.py`, `bpm_utils.py`, `eos_utils.py`.
- **`tamoc/model_share.py`** — Shared interfaces across model modules.
- **`tamoc/particle_size_models.py`**, **`tamoc/sintef.py`** — Initial particle size distributions and jet parameterization.
- **`tamoc/params.py`** — Scale/parameter helpers.
- **`tamoc/dbm_utilities.py`** — DBM helper functions.

## Key Data Files

- **`tamoc/data/`** — Bundled chemical property tables and CTD profile data used at runtime.

## Version Synchronization

When preparing a release, keep the version string consistent across:
- `tamoc/__init__.py`
- `pyproject.toml`
- `meson.build`

## Debugging Tips

- `tamoc.DEBUG = True` in `tamoc/__init__.py` enables verbose numpy error output (otherwise suppressed globally via `np.seterr(all='ignore')`).
- The `Profile3DT` class requires a working `gnome` installation (NOAA's General Operational Modeling Environment); if unavailable, use `Profile` instead.
