<p align="center">
  <img src="docs/images/kerinci_3d.jpg" alt="Lake Kerinci in Sumatra in 3D from a Sentinel-2 image and the Copernicus DEM" width="100%">
</p>
<p align="center"><sub>The study area, Lake Kerinci in Sumatra, from a real Sentinel-2 image draped on a 30 m elevation model (height x1.5).</sub></p>

<p align="center">
  <img alt="model" src="https://img.shields.io/badge/model-U--Net-222222?style=flat-square">
  <img alt="data" src="https://img.shields.io/badge/data-Landsat%202023-222222?style=flat-square">
  <img alt="framework" src="https://img.shields.io/badge/framework-Keras-222222?style=flat-square">
  <img alt="notebook" src="https://img.shields.io/badge/notebook-Colab-222222?style=flat-square">
</p>

<p align="center">
  <b>Train a small U-Net to turn a Landsat scene into a land cover map, then apply it to the whole image.</b><br>
  A learning project in semantic segmentation for Earth observation.
</p>

---

## Why this exists

Land cover maps are the base layer for most environmental and agricultural work, and they go out of date quickly. Classic pixel classifiers look at one pixel at a time. A U-Net looks at a patch and its context, which helps with edges, mixed pixels and shapes like roads and rivers.

This notebook walks through the full loop on real data: build training patches from an existing land cover map, train a U-Net, check it with a confusion matrix, and predict a full scene.

## How it works

<img src="docs/images/hero.png" alt="Land cover U-Net: pixel by pixel land cover from Landsat" width="100%">

![Landsat and a labelled map become patches, a U-Net is trained and applied to the whole scene. Diagram by the author.](docs/images/pipeline.png)

1. **Inputs.** A Landsat 2023 scene over Kerinci, Indonesia, and an existing land cover raster with its class table (`lc.json`).
2. **Patches.** 128 × 128 pixel patches, 20 per class, cut where each class occurs.
3. **Augment and split.** 80/20 split per class, then flips and rotations: 2,688 training and 672 test patches.
4. **Train.** A Keras U-Net (64 base filters, dropout 0.2), Adam at 1e-4, categorical cross entropy, early stopping.
5. **Assess.** Normalised confusion matrix and per class report on the test patches.
6. **Predict.** Run the model over the whole scene and save the result as a Cloud Optimized GeoTIFF.

## Features

<p align="center">
  <img src="image/1.png" alt="Prediction example" width="49%">
  <img src="image/2.png" alt="Prediction example" width="49%">
</p>

- End to end in one notebook, from raw rasters to a georeferenced output.
- Class balanced patch sampling, so rare classes are not drowned out.
- Output written with the source CRS and transform, ready for QGIS or Earth Engine.

## Quickstart

Open `notebook/` in Google Colab with a GPU runtime and run the cells in order. The input rasters are read from public URLs in the first cells.

## Repository layout

```
notebook/   the full workflow
image/      example predictions
```

## Limitations and next steps

- 20 patches per class is small. More samples, or patches from several scenes, would make the model generalise better.
- Only three bands go into the model. Adding near infrared and SWIR, or the PALSAR radar layer already loaded in the notebook, should help separate vegetation types.
- The same approach would transfer to Sentinel-2 at 10 m for Thai land cover.

## Credits

Built by Teerathap Yaisungnoen. The workflow and input data follow the land cover with Python tutorial by Ramadhan (ramiqcom), adapted and run end to end here.

## License

No license file yet. All rights reserved until one is added.
