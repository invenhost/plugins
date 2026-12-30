---
title: InvenTree Common Viewer
date: 2026-12-26
description: Through the Common Viewer Plugin you can view common engineering file formats
author: Matthias Mair
tags: [plugin,inventree-common-viewer]
---

Recently we upstreamed support for generic attachment previews with [PR#13621](https://github.com/inventree/InvenTree/pull/13621) - Released in 1.8.0 . While the PR already contains support for PDF, most image formats, text files and common ACII table formats (tsv, csv) it deliberately leaves out formats that would require additional depdencies for core. 

The accompanying InvenTree Common Viewer plugin fills this gap by providing previews for additional file formats. These are mostly common engineering file formats such as CAD exchange formats (.step, .iges, .dxf), 3D models, and open source design files (KiCad and FreeCAD files).

Links:
- [PyPI page](https://pypi.org/project/inventree-common-viewer/)
- [GitHub issue tracker](https://github.com/invenhost/plugins/issues)
