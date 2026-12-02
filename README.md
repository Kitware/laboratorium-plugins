# Laboratorium plugins

Public distribution catalog for Laboratorium integrations. Application source repositories are maintained separately.

## Downloads

The `.labplugin` files are attached to the [initial release](https://github.com/Kitware/laboratorium-plugins/releases/tag/v0.1.0), under **Assets**:

- [Measurement](https://github.com/Kitware/laboratorium-plugins/releases/download/v0.1.0/measurement-0.1.0-py314.labplugin)
- [Auctoris](https://github.com/Kitware/laboratorium-plugins/releases/download/v0.1.0/auctoris-0.1.0-py314.labplugin)
- [Conspectus](https://github.com/Kitware/laboratorium-plugins/releases/download/v0.1.0/conspectus-0.1.0-py314.labplugin)
- [Cinema](https://github.com/Kitware/laboratorium-plugins/releases/download/v0.1.0/cinema-0.1.0-py314.labplugin)
- [Imaginari](https://github.com/Kitware/laboratorium-plugins/releases/download/v0.1.0/imaginari-0.1.0-py314.labplugin)
- [Operis](https://github.com/Kitware/laboratorium-plugins/releases/download/v0.1.0/operis-0.1.0-py314.labplugin)
- [AMReX](https://github.com/Kitware/laboratorium-plugins/releases/download/v0.1.0/amrex-0.1.0-py314.labplugin)
- [SHA-256 checksums](https://github.com/Kitware/laboratorium-plugins/releases/download/v0.1.0/SHA256SUMS.txt)

## Install

In Laboratorium open **Plugins → Find plugins**, choose a compatible package, review and confirm trust, then install. Restart Laboratorium to load installed or updated code.

The catalog provides **Measurement**, **Auctoris**, **Conspectus**, **Cinema**, **Imaginari**, **Operis**, and **AMReX**. Each package includes its Laboratorium backend and Knowledge. Measurement, Auctoris, and Conspectus use host-rendered controls; Cinema also bundles its compiled browser viewer and styles. These integrations do not install the standalone applications, simulator executables, or visualization runtimes.

Cinema, Imaginari, and Operis require the updated initial Laboratorium release with plugin API 2 support. Update older Laboratorium builds before using this catalog. API 1 packages remain supported.

Packages currently target Python 3.14. Installation verifies the catalog's exact checksum, size, identity, and Python compatibility. Plugins execute trusted Python code after restart; integrity verification is not a sandbox or publisher signature.

## Imaginari native runtime

Imaginari bundles its backend, browser UI, private worker source, and user Knowledge. Installing the standalone Imaginari application is not required. Native rendering requires a separate compatible ParaView installation and a Python dependency environment matching ParaView's Python ABI. Configure `IMAGINARI_PARAVIEW` and `IMAGINARI_WORKER_SITE` before starting Laboratorium. This release does not automatically provision that runtime.

Verified native rendering, missing-runtime errors, and worker cleanup on macOS ARM64, Linux ARM64, and Windows x64 under ARM64 emulation. The mounted Laboratorium viewer, Knowledge, and session revocation were checked on macOS. These are plugin checks, not new frozen-host certifications. The full Imaginari behavioral suite has one unresolved MCP subprocess/stdout test error; the focused plugin checks pass.

## Operis explorer integration

Operis includes scenario, sweep, and run presentation, its compiled output toolbar,
Knowledge, cleanup and worker contracts, and private package-validation sources.
Explorer browsing does not require installed Operis, Auctoris, or Imaginari apps.
Remote inventories remain references until scientific files are explicitly retrieved.
Scientific viewing requires compatible viewer plugins. Scenario registration uses
the simulator's scientific adapter; cluster execution requires separately deployed
Operis workers and solvers. Those runtimes are not installed by this archive.

Verified isolated archive installation/loading with desktop application imports
blocked, scenario tamper rejection, source behavioral checks, frontend module
checks, and mounted output controls on macOS ARM64. Separate Linux, Windows,
and frozen-host verification have not been run for this Operis archive.

## AMReX catalog integration

AMReX bundles native ParmParse inspection, authored-package integrity checks and
Knowledge. Its controls use the host renderer. No standalone applications or
AMReX solver installation are needed. Inspection checks captured schema, revisions,
inventory, previews and checksums; it does not certify solver execution readiness.

Verified native inputs, real authored archives, rejection of tampered files and
installation with suite-application imports blocked on macOS ARM64. Linux/Windows
and frozen-host checks have not been run for this archive.

## Shared scientific contracts

Scientific catalog plugins and Auctoris consume application-independent package
contracts from `scientific-plugin-support`. The contracts are privately bundled
in each archive; they do not require a separately installed support package or
application. Auctoris retains authoring policy and simulator readiness checks.
The initial Auctoris, Operis, and AMReX archives use these shared contracts.

## MFEM catalog integration

MFEM bundles mesh v1.0 text-header inspection, shared authored-package integrity
checks, and Knowledge. Laboratorium renders the recorded facts. Neither an
installed Auctoris application nor an MFEM solver is required. Header inspection
reports dimension and element, boundary, and vertex counts; it does not validate
mesh topology or decode companion GridFunctions. Viewing native results requires
a compatible viewer plugin.

Verified source behaviors and isolated installation, native inspection, authored
inspection, invalid-header rejection, and tamper rejection on macOS ARM64.
Linux, Windows, and frozen-host checks have not been run for this archive.

## MOOSE catalog integration

MOOSE bundles self-contained input inspection, shared authored-package integrity
checks, and Knowledge. Laboratorium renders the recorded facts. No installed
Auctoris application or MOOSE solver is required. Native inspection checks block
structure and single-line assignments in one `.i` file; includes, substitutions,
and multiline values require the native HIT parser and are rejected. This is
not physics validation or execution-readiness certification. Native results need
a compatible viewer plugin.

Verified source behaviors and isolated installation, native and authored
inspection, unsupported-input rejection, and tamper rejection on macOS ARM64.
Linux, Windows, and frozen-host checks have not been run for this archive.

## PHASTA catalog integration

PHASTA bundles native solver-input inspection, shared authored-package integrity
checks, and Knowledge. Laboratorium renders the recorded facts. No installed
Auctoris application or PHASTA solver is required. Native inspection accepts one
`solver.inp` with unique `Key: value` assignments. Selected binary companions
are retained without decoding or certifying them as solver-ready. Native results
require a compatible viewer plugin.

Verified source behaviors and isolated installation, native and authored
inspection, invalid-input rejection, and tamper rejection on macOS ARM64.
Linux, Windows, and frozen-host checks have not been run for this archive.

## Maintainers

Build and test plugins in their owning application repositories. Upload verified `.labplugin` assets to this repository's release, then update `plugins/catalog.json` with their exact manifest, repository, tag, filename, byte size, and SHA-256. Test an anonymous download and installation before announcing availability. Do not commit credentials, personal catalogs, or application build artifacts here.

Catalog format: `{"format": 1, "plugins": [...]}`. Releases contain the downloadable packages and checksums. The first release is `v0.1.0`.


## VTP and VTI browser viewers (API 3)

- [VTP PolyData viewer](https://github.com/Kitware/laboratorium-plugins/releases/download/v0.1.0/vtp-0.1.0-py314.labplugin)
- [VTI image viewer](https://github.com/Kitware/laboratorium-plugins/releases/download/v0.1.0/vti-0.1.0-py314.labplugin)

Both archives include their backend, compiled React frontend and Knowledge.
No installed VTP/VTI Python package, full application, or native VTK is required.
The installer downloads one shared, checksum-pinned VTK-WASM browser runtime;
subsequent installation reuses it and startup works offline. VTI handles image-data
PVD series without VTP. Polygonal PVD series require VTP; image series require VTI.

These releases require the updated API 3 Laboratorium host. The new host reads
`plugins/catalog-runtime.json` alongside the existing catalog. Old hosts keep
receiving only compatible API 1/2 entries. Updated `Laboratorium-v0.1.0-plugins-*`
[desktop bundles](https://github.com/Kitware/laboratorium/releases/tag/v0.1.0)
support API 3 on macOS ARM64, Linux ARM64, and Windows x64 (tested under ARM64
emulation). The Laboratorium repository remains private; access is required for
those desktop downloads.

Verified on macOS ARM64: isolated archives with installed viewer imports blocked,
shared runtime integrity and lifecycle, authenticated mounted VTP geometry and
PVD controls, VTI slices/contours/surfaces/volume/PVD, missing/invalid data, and
API 3 install review followed by restart. Both published viewers also passed
rendering in the rebuilt frozen applications on all three platforms. Linux used
a disposable Xvfb/session bus; Windows used x64 emulation. All 27 focused host
plugin contract tests passed in both guests. Linux x64 and native Windows ARM64
were not rebuilt. VTK upstream archive SHA-256:
`cd04fc747e6a1b897f02eb2dae056e33d5363810c58d493196282c2b410efabd`.
