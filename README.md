# CADProps Viewer

Windows desktop CAD file viewer for people who need to look at, measure or compare CAD files without owning the native CAD software.

Official downloads live at **https://www.cadprops.com/desktop/** and the Microsoft Store listing is at https://apps.microsoft.com/detail/9nkn2kk3fjfn. The installers attached to each release here are byte-identical mirrors of the official build (SHA256 listed in the release notes).

## What it opens

30+ formats, including SLDPRT/SLDASM, CATPart/CATProduct, NX PRT, Creo PRT, IPT/IAM, PAR/ASM, STEP AP203/214/242, IGES, STL, DXF and G-code.

## What it does

- 13 B-Rep measurement types on exact geometry (OpenCascade 7.9.3)
- 3D compare between two revisions
- Sheet metal unfold, G-code playback, batch CSV export
- STEP/IGES export

Free tier: STEP, IGES, STL, DXF and G-code. Pro is billed yearly with a free trial.

## Install

```powershell
winget install CADProps.CADPropsViewer
scoop bucket add cadprops https://github.com/cadprops/scoop-bucket
scoop install cadprops/cadprops-viewer
choco install cadprops-viewer
```

## Guides

- Open a CATPart without CATIA: https://www.cadprops.com/guides/open-catpart-without-catia/
- Measure a STEP file: https://www.cadprops.com/guides/measure-step-file/
- STEP vs STL: https://www.cadprops.com/guides/step-vs-stl/
