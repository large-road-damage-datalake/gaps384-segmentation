# GAPs384

## Overview

GAPs384 is a pixel-level pavement crack segmentation benchmark introduced by Yang et al. (2020), constructed by manually annotating 384 images selected from the German Asphalt Pavement Distress (GAPs v1) dataset.

- Task: segmentation
- Images: 404 (384 with ground-truth mask files; 382 non-empty crack masks)
- Annotations: 2648
- Classes: 1 (crack)
- Annotation format: paired PNG masks

The distributed dataset archive (`fyangneil/pavement-crack-detection`) contains 404 top-down road-surface images (`1920x1080`, including 20 images without mask files) alongside 384 `.png` and 384 `.txt` mask files.

## Source Dataset

- Name: GAPs384
- Source URL: https://github.com/fyangneil/pavement-crack-detection
- GAPs paper: https://ieeexplore.ieee.org/abstract/document/7966101
- FPHB paper: https://ieeexplore.ieee.org/abstract/document/8694955

## Authors

- Markus Eisenbach
- Ronny Stricker
- Daniel Seichter
- Karl Amende
- Klaus Debes
- Maximilian Sesselmann
- Dirk Ebersbach
- Ulrike Stoeckert
- Horst-Michael Gross

## License

No explicit SPDX license file was identified in source repository metadata.

## Repository Links

- Package repo: https://github.com/large-road-damage-datalake/gaps384-segmentation
- Source dataset: https://github.com/fyangneil/pavement-crack-detection

## Package Contents

- METADATA.json
- stats/
- visualizations/
- ABSTRACT.md
- SUMMARY.md
- CITATION.bib
- CITATION.md
- DOWNLOAD.md
- LICENSE.md
