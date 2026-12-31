<div align="center">

<img src="assets/logo.png" alt="BhuVistaar Logo" width="140" />

# BhuVistaar V2

4× satellite image super-resolution (10m → 2.5m GSD) with Monte Carlo Dropout uncertainty mapping and georeferenced GeoTIFF export.

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![PyTorch 2.0+](https://img.shields.io/badge/PyTorch-2.0%2B-EE4C2C?style=flat&logo=pytorch&logoColor=white)](https://pytorch.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.110%2B-009688?style=flat&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Next.js 14](https://img.shields.io/badge/Next.js-14.0%2B-black?style=flat&logo=next.js&logoColor=white)](https://nextjs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

[Overview](#overview) • [Features](#features) • [Preview](#preview) • [Results](#results)

</div>

---

## Overview

BhuVistaar V2 upscales 10m Sentinel-2 satellite imagery to 2.5m using a 23-block RRDBNet (Real-ESRGAN) backbone. Since super-resolution models can invent details that aren't really there, I added test-time Monte Carlo Dropout to generate an uncertainty map (σ) alongside the output so you can spot low-confidence edges, shadows, and clouds.

## Features

- **4× Super-Resolution**: 23-block RRDBNet (`RealESRGAN_x4plus`) for building footprints, roads, and terrain texture.
- **MC Dropout Uncertainty**: 5–30 stochastic passes with spatial dropout to estimate predictive variance (σ).
- **Dashboard (Next.js 14)**:
  - Curtain-wipe slider (10m vs. 2.5m) with 1×–4× zoom, pan, and reset.
  - Synchronized side-by-side viewport.
  - Uncertainty heatmaps (`Turbo`, `Magma`, `Inferno`, `Viridis`).
  - False-color CIR composite (`B8 + B4 + B3`).
  - Live PSNR, SSIM, Tenengrad sharpness gain, mean σ, and per-band charts.
- **FastAPI Backend**: Async inference endpoints (`/api/super-resolve`, `/api/predict`) and sample catalog (`/api/samples`).
- **GeoTIFF Export**: Scales the affine transform (`A_new = A_old * 0.25`) while keeping the CRS so exports drop straight into QGIS or ArcGIS Pro.
- **Training Pipeline (`train.py`)**: L1 + VGG-19 perceptual loss, cosine annealing, augmentations, PSNR/SSIM validation, and best-checkpoint saving.

## Preview

![BhuVistaar Dashboard Studio](screenshots/dashboard_full.png)

### Curtain Wipe (10m Input vs. 2.5m Output)
![Curtain Wipe 4x Resolution Inspection](screenshots/dashboard_overview.png)

## Results

### 4× Super-Resolution (10m → 2.5m)

| 10m Input (1×) | 2.5m Output (4×) |
| :---: | :---: |
| ![Original 10m Sample](screenshots/sample_input_1x.png) | ![4x Super-Resolved 2.5m](screenshots/sample_super_res_4x.png) |

### Uncertainty Heatmap (σ)
Highlights areas with higher variance across stochastic passes (cloud edges, shadows, ambiguous boundaries).

![Epistemic Uncertainty Heatmap](screenshots/epistemic_uncertainty_map.png)

### Side-by-Side Comparison
![Side-by-Side Viewport](screenshots/side_by_side_comparison.png)

### False-Color NIR Composite (B8 + B4 + B3)
![False Color NIR Composite](screenshots/false_color_nir.png)


## 🏗️ System Architecture

```text
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                             1. FRONTEND DASHBOARD (Next.js 14)                         │
│   • Curtain Wipe Slider (1x vs 4x)           • Side-by-Side Dual Viewport              │
│   • Epistemic Uncertainty Heatmap Viewer     • False-Color NIR Composite Analyzer      │
│   • Live Telemetry (PSNR, SSIM, Sharpness)   • 1-Click 2.5m GeoTIFF Download           │
└───────────────────────────────────────────┬────────────────────────────────────────────┘
                                            │ HTTP / REST (Multipart + JSON)
                                            ▼
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                              2. BACKEND API (FastAPI)                                  │
│   • POST /api/super-resolve : 1-Click 4x Real-ESRGAN inference                         │
│   • POST /api/predict       : 4x Super-Resolution + Monte Carlo uncertainty passes     │
│   • GET  /api/samples       : Built-in Sentinel-2 L2A test catalog                     │
│   • GET  /api/download/{id} : Georeferenced GeoTIFF & High-DPI PNG streaming           │
└───────────────────────────────────────────┬────────────────────────────────────────────┘
                                            │
                                            ▼
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                        3. RADIOMETRIC INGESTION & NORMALIZATION                        │
│   • Rasterio 16-bit GeoTIFF reader & Affine Geotransform extractor                     │
│   • Multi-spectral demux: RGB (3-Band) vs RGB+NIR (4-Band)                             │
│   • Percentile dynamic range normalization [p2, p98] -> Float32 [0.0, 1.0]             │
└───────────────────────────────────────────┬────────────────────────────────────────────┘
                                            │ Normalized Tensor [1, C, H, W]
                                            ▼
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                      4. DEEP SUPER-RESOLUTION & UNCERTAINTY CORE                       │
│   • 23-Block RRDBNet (Real-ESRGAN) with 64-channel deep residual trunk                 │
│   • Test-time Monte Carlo Spatial Dropout (p = 0.06)                                   │
│   • T Stochastic passes -> Predictive Mean & Epistemic Variance (σ^2)                  │
└───────────────────────────────────────────┬────────────────────────────────────────────┘
                                            │
                                            ▼
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                         5. GIS GEOREFERENCING & SPATIAL EXPORT                         │
│   • Scaled Affine transform: A_new = A_old * Scale(0.25, 0.25)                         │
│   • Native 2.5m GeoTIFF output with preserved CRS (EPSG:4326 / UTM)                    │
│   • Direct drag-and-drop into QGIS & ArcGIS Pro                                        │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 📂 Repository Layout

```text
BhuVistaar/
├── app/                            # Core Application Package
│   ├── main.py                     # FastAPI production server & API routing
│   ├── model.py                    # 4x RRDBNet architecture & MC Dropout engine
│   ├── utils.py                    # GeoTIFF I/O, radiometric normalization, heatmaps
│   ├── inference.py                # Standalone programmatic & CLI inference pipeline
│   └── services/                   # STAC providers (Copernicus, Bhoonidhi)
├── training/                       # Deep Learning Training Pipeline
│   ├── train.py                    # Model training loop & validation orchestration
│   ├── dataset.py                  # SatelliteCropDataset & data augmentations
│   └── losses.py                   # L1, VGG-19 perceptual, Sobel edge, & SSIM/PSNR
├── frontend/                       # Next.js 14 + Tailwind CSS Dashboard
│   ├── app/dashboard/page.tsx      # Main studio dashboard view
│   ├── components/                 # SatelliteStudio, SectionCards, charts
│   └── package.json
├── weights/                        # Model weights (RealESRGAN_x4plus.pth)
├── samples/                        # Pre-packaged Sentinel-2 test scenes
├── assets/                         # Branding & visual assets
│   ├── logo.png
│   ├── logo-dark.png
│   └── screenshots/
├── screenshots/                    # Working application & studio screenshots
├── docs/                           # Documentation & architecture specifications
├── scripts/                        # Automation & testing utilities
│   ├── dev.py                      # Multi-server development runner
│   ├── run_dev.bat                 # Windows one-click launcher
│   ├── create_samples.py           # Sample generator
│   └── test_pipeline.py            # End-to-end integration test suite
├── .gitignore
├── requirements.txt                # Python dependencies
├── Dockerfile                      # Production multi-stage container
├── README.md
└── render.yaml                     # Cloud deployment blueprint
```

---
## Getting Started

BhuVistaar currently runs locally. Follow the steps below to set up the backend and frontend on your machine.

### Prerequisites

Make sure you have the following installed:

- Python 3.10 or later
- Node.js 18 or later
- npm
- Git

*Optional:* An NVIDIA GPU with a compatible CUDA setup can be used for accelerated inference. CPU execution is also supported, although processing may take longer.

### 1. Clone the Repository

### 2. Set Up the Python Environment

Create a virtual environment:

    python -m venv venv

Activate it:

**Windows:**

    venv\Scripts\activate

Install the Python dependencies:

    pip install -r requirements.txt

### 3. Install Frontend Dependencies

Open a terminal in the frontend directory:

    cd frontend
    npm install

Return to the project root after installation:

    cd ..

### 4. Start the Application

You can start the backend and frontend separately or use the included development runner.

**Option A: Unified Development Runner**

    python scripts/dev.py

**Option B: Start Backend and Frontend Separately**

Terminal 1 – Backend:

    uvicorn app.main:app --reload --host 127.0.0.1 --port 8000

Terminal 2 – Frontend:

    cd frontend
    npm run dev

### 5. Open BhuVistaar

Once both servers are running, open:

| Service | Local URL |
| --- | --- |
| Dashboard | http://localhost:3000 |
| FastAPI Backend | http://127.0.0.1:8000 |
| API Documentation | http://127.0.0.1:8000/docs |

You can now explore the dashboard, upload satellite imagery, and test the available super-resolution features.

---

## GIS Integration

One of the main goals of BhuVistaar is to make enhanced satellite imagery useful beyond the dashboard. The exported GeoTIFF retains the source CRS and uses an updated affine transformation corresponding to the 4× output dimensions.

To inspect an exported image:

1. Open the BhuVistaar dashboard.
2. Upload a supported satellite image.
3. Run the super-resolution pipeline.
4. Download the enhanced GeoTIFF.
5. Open the exported `.tif` file in QGIS or ArcGIS Pro.
6. Compare it with existing geographic layers.

The output is intended to retain the original image's geographic extent and spatial alignment.

---

## Deployment Status

An initial attempt was made to deploy BhuVistaar on Render. However, the application exceeded the resource limitations of the free hosting tier, particularly due to the computational and memory requirements of the deep learning model and its dependencies. As a result, the hosted instance was unable to run reliably and would crash during deployment or execution.

For now, BhuVistaar is designed to run locally, where sufficient system resources are available for model inference and image processing. Cloud deployment may be revisited with a suitable hosting environment in the future.

---

## Future Improvements

Some areas that can be explored in future versions include:

- Integration with additional satellite imagery providers.
- Improved multispectral super-resolution.
- More extensive validation against high-resolution reference imagery.
- Further evaluation and calibration of uncertainty estimates.
- Batch processing of larger satellite scenes.
- Improved model optimization and inference speed.
- Additional GIS analysis and visualization tools.
- Deployment on a hosting platform with sufficient compute and memory resources.

---

## Current Limitations

- The application currently runs locally and does not have a public hosted deployment.
- Super-resolution outputs are model-generated estimates, not substitutes for actual high-resolution satellite observations.
- Prediction uncertainty indicates model variability and should not be interpreted as a complete guarantee of accuracy.
- Output quality depends on the input imagery, training data, and model weights.
- Quantitative image-quality metrics require suitable reference imagery for meaningful evaluation.

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
