# TAMOC Project Description

## Overview

TAMOC (Texas A&M Oilspill Calculator) is a scientific modeling library for subsea release, plume, and fate simulations, combining high-level Python workflows with compiled numerical kernels. The package focuses on multiphase transport and thermodynamics for gases, oils, and dispersed particles, with support for ambient ocean profiles, near-field and far-field plume dynamics, and blowout-oriented scenario modeling.

Core project identity and versioning are defined in [`tamoc/__init__.py`](tamoc/__init__.py), while package scope, dependencies, and distribution metadata are captured in [`pyproject.toml`](pyproject.toml) and complemented by the project narrative in [`README.rst`](README.rst).

## Architecture

TAMOC follows a layered architecture:

1. **Physics / thermodynamics core**
   - High-level EOS and particle behavior APIs are implemented in [`tamoc/dbm.py`](tamoc/dbm.py).
   - Performance-critical calculations are delegated to compiled extensions from Fortran and C sources under [`tamoc/src/`](tamoc/src/).

2. **Environmental context layer**
   - Ambient water-column profile management, interpolation, and profile abstractions are provided in [`tamoc/ambient.py`](tamoc/ambient.py).

3. **Process / model layer**
   - Single-particle and plume-scale transport solvers are implemented in modules such as [`tamoc/single_bubble_model.py`](tamoc/single_bubble_model.py), [`tamoc/bent_plume_model.py`](tamoc/bent_plume_model.py), [`tamoc/stratified_plume_model.py`](tamoc/stratified_plume_model.py), and [`tamoc/blowout.py`](tamoc/blowout.py).

4. **Support and integration utilities**
   - Shared utilities and helper interfaces are grouped in [`tamoc/utils/`](tamoc/utils/) and supporting modules like [`tamoc/model_share.py`](tamoc/model_share.py), [`tamoc/dbm_utilities.py`](tamoc/dbm_utilities.py), and [`tamoc/chemical_properties.py`](tamoc/chemical_properties.py).

This structure keeps model formulation and user-facing APIs in Python while retaining numerical throughput through compiled components.

## Key Modules

- **Ambient data and profiles**
  - [`tamoc/ambient.py`](tamoc/ambient.py): ambient profile abstractions and interpolation.
  - Key classes include `BaseProfile`, `Profile`, and `Profile3DT`.

- **Discrete Bubble Model (DBM) and thermodynamics**
  - [`tamoc/dbm.py`](tamoc/dbm.py): fluid mixture EOS, particle thermophysical behavior, and property evaluation.
  - Key classes include `FluidMixture`, `FluidParticle`, and `InsolubleParticle`.
  - Compiled backends include [`tamoc/dbm_f.pyf`](tamoc/dbm_f.pyf), generated extension binaries in [`tamoc/`](tamoc/), and C/Fortran sources in [`tamoc/src/`](tamoc/src/).

- **Dispersed particle representations**
  - [`tamoc/dispersed_phases.py`](tamoc/dispersed_phases.py): particle wrappers and plume-linked particle behavior.
  - Key classes include `SingleParticle` and `PlumeParticle`.

- **Plume and scenario simulators**
  - [`tamoc/single_bubble_model.py`](tamoc/single_bubble_model.py): single bubble/droplet trajectory and evolution.
  - [`tamoc/bent_plume_model.py`](tamoc/bent_plume_model.py): crossflow plume dynamics.
  - [`tamoc/stratified_plume_model.py`](tamoc/stratified_plume_model.py): stratified plume and intrusion modeling.
  - [`tamoc/blowout.py`](tamoc/blowout.py): blowout scenario orchestration.
  - [`tamoc/subsurface_fracture_model.py`](tamoc/subsurface_fracture_model.py): subsurface fracture transport variants.

- **Particle size and release parameterization**
  - [`tamoc/particle_size_models.py`](tamoc/particle_size_models.py): initial size-distribution and jet-related parameter models.
  - [`tamoc/sintef.py`](tamoc/sintef.py): distribution and release-related helper methods.

- **Seawater and parameter support**
  - [`tamoc/seawater.py`](tamoc/seawater.py): seawater thermophysical relationships.
  - [`tamoc/params.py`](tamoc/params.py): scale and parameter helper constructs.

## Repository Structure

- [`tamoc/`](tamoc/): main package source, including Python modules, compiled extension artifacts, data files, tests, and low-level source.
- [`tamoc/src/`](tamoc/src/): Fortran/C source code used to build numerical extension modules.
- [`tamoc/data/`](tamoc/data/): bundled tabular and profile data (e.g., chemical property and CTD-related inputs).
- [`tamoc/test/`](tamoc/test/): pytest-based module-level regression and behavior tests.
- [`tamoc/utils/`](tamoc/utils/): utility subpackage for model-building and EOS/ambient helpers.
- [`examples/`](examples/): runnable usage examples grouped by subsystem (ambient, DBM, SBM, BPM, SPM, etc.).
- [`docs/`](docs/): generated documentation site and source artifacts.
- [`Notebooks/`](Notebooks/): exploratory and demonstration notebooks.
- Root packaging/build files: [`pyproject.toml`](pyproject.toml), [`meson.build`](meson.build), [`meson_options.txt`](meson_options.txt), [`MANIFEST.in`](MANIFEST.in).

## Build & Packaging

- Build backend is Meson via `meson-python`, configured in [`pyproject.toml`](pyproject.toml) and orchestrated by [`meson.build`](meson.build).
- The project declares Python >= 3.10 and depends primarily on NumPy/SciPy.
- Compiled components are built from mixed C/Fortran sources in [`tamoc/src/`](tamoc/src/) and wrapped for Python use.
- Build configuration includes optional paths for Python-only and Fortran-enabled flows (see Meson options in [`meson_options.txt`](meson_options.txt)).
- Distribution metadata, classifiers, and optional dependency groups (test/doc) are centralized in [`pyproject.toml`](pyproject.toml).

## Notable Technical Characteristics

- **Hybrid implementation strategy**: Python APIs over compiled numerical kernels to balance usability and performance.
- **Domain-specific object model**: class-based representations of ambient fields, fluid mixtures, particles, and plume elements.
- **Scenario composability**: subsystem modules can be combined to model end-to-end blowout workflows.
- **Strong example coverage**: extensive scripts in [`examples/`](examples/) provide practical entry points and regression-style reproducibility.
- **Scientific software conventions**: bundled reference data, deterministic tests in [`tamoc/test/`](tamoc/test/), and documented release history in [`README.rst`](README.rst) and [`CHANGES.txt`](CHANGES.txt).

## Maintenance Notes

- Keep package version declarations synchronized between [`tamoc/__init__.py`](tamoc/__init__.py), [`pyproject.toml`](pyproject.toml), and [`meson.build`](meson.build) when preparing releases.
- Preserve alignment between dependency floors and compiler/toolchain requirements across [`pyproject.toml`](pyproject.toml), [`environment.yml`](environment.yml), and [`conda_requirements.txt`](conda_requirements.txt).
- Treat compiled artifacts in [`tamoc/`](tamoc/) as build outputs; source-of-truth changes should be made in Python/C/Fortran sources and build definitions.
- Validate scientific and numerical changes with the regression suite in [`tamoc/test/`](tamoc/test/) and representative scripts in [`examples/`](examples/).
- Maintain documentation consistency between user-facing guides in [`docs/`](docs/) and source/package behavior.
