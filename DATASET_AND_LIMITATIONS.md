# Dataset, training, and evaluation

## Dataset and license

The source is the **Traffic Rule Violation Detection Dataset in Dhaka Urban Traffic Environment**, Mendeley Data v1, DOI [10.17632/ycv2mbph4b.1](https://doi.org/10.17632/ycv2mbph4b.1). It is labeled for Bike, Helmet_On, No_helmet, Rider, and Trippling (three or more riders). `prepare_yolo_data.py` maps these to `motorcycle`, `helmet_on`, `no_helmet`, `rider`, and `triple_riding`.

The published dataset uses a CC BY-NC 4.0 license. Attribute the authors and dataset, and do not use the dataset or derived model commercially without separate permission. The provided split has 4,644 training images, 117 validation images, and 78 test images. Related augmented images are grouped by source image before subset selection to avoid copying multiple near-duplicates into the balanced subset.

## Retraining procedure

The initial browser model served as a baseline. A fresh YOLO11n checkpoint was fine-tuned for 8 epochs at 512-pixel input size on CPU, starting from pretrained `yolo11n.pt` weights. `make_balanced_subset.py` selected 600 image-group representatives from the training split: 300 groups containing triple-riding labels and 300 groups without a triple-riding label. Validation used only the separate 117-image validation split; the test split was held back for final reporting. Seed 42 and the configured flips, small rotation, scale, and color augmentations made this short experiment reproducible.

The test-set benchmark improved from 0.721 to 0.768 mAP@50 overall (mAP@50-95: 0.352 to 0.385). Per-class AP@50 changed as follows:

| Detection class | Baseline | Fine-tuned | Change |
|---|---:|---:|---:|
| Motorcycle | 0.944 | 0.942 | -0.002 |
| Helmet worn | 0.650 | 0.683 | +0.033 |
| Possible no helmet | 0.694 | 0.739 | +0.045 |
| Rider | 0.557 | 0.591 | +0.034 |
| Triple riding | 0.762 | 0.883 | +0.121 |

This is a measurable improvement on this dataset, especially for triple riding. It is not evidence of equivalent performance in other locations or on other cameras. The test set contains only 78 images and its scores have high sampling uncertainty. Full final test precision, recall, and AP metrics are in `model-evaluation.md`.

## Reproduction

1. Obtain and extract the cited source dataset.
2. Run `prepare_yolo_data.py` to convert its COCO annotations to YOLO labels.
3. Run `make_balanced_subset.py` with `--triple-groups 300 --other-groups 300` against the converted data. Keep the validation and test paths pointed at the source's separate splits.
4. Run `train_yolo.py` from a Python environment with Ultralytics installed, for example with `--data <balanced-folder>/traffic.yaml --model yolo11n.pt --epochs 8 --imgsz 512 --batch 8 --device cpu`.
5. Run `evaluate_export_yolo.py` using the saved `best.pt`, the same data YAML, and `--imgsz 512`.
6. Use `build_performance_panel.py`, `package_browser_demo.py`, and `build_release.py` to update the page and release ZIP.

## Limits and appropriate use

The classes represent visual boxes, not an event-level legal decision. Helmet boxes can be small or occluded; the UI surfaces helmet candidates but reports unknown status when none is detected. Low-confidence detections can be false positives. A missing detection does not prove that a violation did not happen. Treat every result as preliminary and have a person check the original image.

The source data does not label wheelies or signal states. A single photo cannot establish red-light crossing. Assessing a signal violation requires suitable video, signal recognition, a calibrated stop line, tracking over time, and separate training and evaluation footage. This prototype does not implement those functions and is for classroom demonstration only.

The browser accepts MP4, WEBM, and MOV clips up to 100 MB and samples up to 30 evenly spaced frames. It reports sampled-frame timestamps and lets the reviewer jump back to those moments. Events between samples can be missed; no temporal tracking or red-light decision is made. The bundled sample clip is a short, lightly animated montage of held-out still photographs to demonstrate video upload and timestamped frame review; it does not depict continuous traffic movement. The clip is processed locally in the browser, and the saved video report contains per-sample detections rather than a modified video file.
