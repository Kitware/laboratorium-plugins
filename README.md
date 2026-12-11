# Laboratorium plugins

Plugin archives for browsing scientific assets, inspecting captured files, and
connecting authoring, execution, and visualization workflows to Laboratorium.
Each plugin has its own release. The distribution repository has no version.

## Current downloads

The current plugin releases bundle linked OKF 0.2 Knowledge covering each
plugin’s capabilities, workflows, user interface, and backend. The archives
target Python 3.14 and require a Laboratorium build with the current plugin SDK.
Each release includes its checksum and validation evidence. [Plugin catalog](plugins/catalog.json)

| Plugin | Current release | Archive |
| --- | --- | --- |
| AMReX | [0.2.1](https://github.com/Kitware/laboratorium-plugins/releases/tag/amrex-v0.2.1) | [Download archive](https://github.com/Kitware/laboratorium-plugins/releases/download/amrex-v0.2.1/amrex-0.2.1-py314.labplugin) |
| Auctoris | [0.2.8](https://github.com/Kitware/laboratorium-plugins/releases/tag/auctoris-v0.2.8) | [Download archive](https://github.com/Kitware/laboratorium-plugins/releases/download/auctoris-v0.2.8/auctoris-0.2.8-py314.labplugin) |
| Cinema | [0.2.1](https://github.com/Kitware/laboratorium-plugins/releases/tag/cinema-v0.2.1) | [Download archive](https://github.com/Kitware/laboratorium-plugins/releases/download/cinema-v0.2.1/cinema-0.2.1-py314.labplugin) |
| Conspectus | [0.2.3](https://github.com/Kitware/laboratorium-plugins/releases/tag/conspectus-v0.2.3) | [Download archive](https://github.com/Kitware/laboratorium-plugins/releases/download/conspectus-v0.2.3/conspectus-0.2.3-py314.labplugin) |
| Imaginari | [0.2.2](https://github.com/Kitware/laboratorium-plugins/releases/tag/imaginari-v0.2.2) | [Download archive](https://github.com/Kitware/laboratorium-plugins/releases/download/imaginari-v0.2.2/imaginari-0.2.2-py314.labplugin) |
| MFEM | [0.2.1](https://github.com/Kitware/laboratorium-plugins/releases/tag/mfem-v0.2.1) | [Download archive](https://github.com/Kitware/laboratorium-plugins/releases/download/mfem-v0.2.1/mfem-0.2.1-py314.labplugin) |
| MOOSE | [0.2.1](https://github.com/Kitware/laboratorium-plugins/releases/tag/moose-v0.2.1) | [Download archive](https://github.com/Kitware/laboratorium-plugins/releases/download/moose-v0.2.1/moose-0.2.1-py314.labplugin) |
| Operis | [0.2.8](https://github.com/Kitware/laboratorium-plugins/releases/tag/operis-v0.2.8) | [Download archive](https://github.com/Kitware/laboratorium-plugins/releases/download/operis-v0.2.8/operis-0.2.8-py314.labplugin) |
| Oscillator | [0.1.1](https://github.com/Kitware/laboratorium-plugins/releases/tag/oscillator-v0.1.1) | [Download archive](https://github.com/Kitware/laboratorium-plugins/releases/download/oscillator-v0.1.1/oscillator-0.1.1-py314.labplugin) |
| PHASTA | [0.2.1](https://github.com/Kitware/laboratorium-plugins/releases/tag/phasta-v0.2.1) | [Download archive](https://github.com/Kitware/laboratorium-plugins/releases/download/phasta-v0.2.1/phasta-0.2.1-py314.labplugin) |
| Stratus | [0.3.1](https://github.com/Kitware/laboratorium-plugins/releases/tag/stratus-v0.3.1) | [Download archive](https://github.com/Kitware/laboratorium-plugins/releases/download/stratus-v0.3.1/stratus-0.3.1-py314.labplugin) |
| VTI image viewer | [0.2.2](https://github.com/Kitware/laboratorium-plugins/releases/tag/vti-v0.2.2) | [Download archive](https://github.com/Kitware/laboratorium-plugins/releases/download/vti-v0.2.2/vti-0.2.2-py314.labplugin) |
| VTP PolyData viewer | [0.2.2](https://github.com/Kitware/laboratorium-plugins/releases/tag/vtp-v0.2.2) | [Download archive](https://github.com/Kitware/laboratorium-plugins/releases/download/vtp-v0.2.2/vtp-0.2.2-py314.labplugin) |

## Install

Open **Plugins → Find plugins** and select the default Laboratorium catalog.
Review the plugin and its download, confirm trust, then restart Laboratorium.

## Runtime requirements

- **Imaginari** uses a compatible local ParaView installation. Set
  `IMAGINARI_PARAVIEW` and `IMAGINARI_WORKER_SITE` to the installation and
  matching worker dependencies before launching Laboratorium.
- **VTP and VTI** each have a tested VTK.wasm build selected in the catalog.
  Laboratorium downloads it directly from Kitware and verifies it at installation.
  Viewers selecting the same build share one cached download and work offline.
  Update the catalog entry to change the runtime independently of the plugin release.
  [Kitware VTK.wasm builds](https://kitware.github.io/vtk-wasm/news.html)
- **Operis** presents scenarios, sweeps, runs, and recorded outputs. The Operis
  application owns cluster execution, recovery, and remote workspace cleanup.
- **Scientific readers** validate and present captured inputs and package
  metadata. The applicable application or solver runtime owns execution.

## Maintainers

Build and test in the plugin source repository. Publish the archive, checksum,
and validation evidence. Update the catalog with the exact manifest, release tag, asset name, size, and
SHA-256, then verify installation from the published URL using the current host.
