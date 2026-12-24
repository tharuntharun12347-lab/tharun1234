# Roadwatch · Traffic Safety Vision

Roadwatch is a browser-based YOLO11n prototype that reviews traffic photos or sampled video frames for motorcycles, riders, helmet evidence, and possible triple riding. It draws detections over source-frame evidence and exports an annotated image plus a JSON review record.

## Run the presentation demo

1. Extract `roadwatch-website.zip` into a normal folder.
2. Open `traffic-watch/index.html` in Chrome. No server or black command window is needed.
3. Select **Sample video**, **Helmet sample**, or **Triple-riding sample**, then choose **Run YOLO scan**. You can also upload a JPG, PNG, or WEBP photo, or an MP4, WEBM, or MOV video up to 100 MB.

For video, Roadwatch samples up to 30 frames across the clip, runs the detector on each, and shows a report for each visually distinct sampled scene. Select a report to display its annotated frame, update the result summary to that scene, and seek the paused player to its timestamp. The JSON report includes both per-frame detections and grouped scene summaries: motorcycles, riders, helmet evidence, possible no-helmet cues, and possible triple-riding cues. Similar adjacent views are grouped to reduce duplicate rows; this is visual scene grouping, not person identity recognition. The bundled sample video is a short animated montage of held-out sample photos, not continuous road footage. This is sparse sampling, not continuous video analysis.

The model is embedded in the page. An internet connection is needed once to load ONNX Runtime Web from its CDN; inference and image storage stay in the browser. The sample images come from the held-out test split.

## Retraining and benchmark

The included YOLO11n checkpoint was fine-tuned from pretrained weights for 8 epochs at 512px on a balanced 600-image subset of the training split: 300 image groups with triple-riding labels and 300 without. Validation used the separate 117-image split; final metrics were computed on the separate 78-image test split. The test set was not used for training or checkpoint selection.

Held-out test mAP@50 improved from **0.721** to **0.768**. Triple-riding AP@50 improved from **0.762** to **0.883**, helmet-worn AP@50 from **0.650** to **0.683**, and no-helmet AP@50 from **0.694** to **0.739**. The browser requires at least **35% confidence** before surfacing a triple-riding alert; at that cutoff, held-out precision was **84.8%** and recall **73.7%** for that class. Full per-class results are in `training/model-evaluation.md`; the page shows these alongside the validation learning curve.

To reproduce training, convert the cited dataset with `training/prepare_yolo_data.py`, make the balanced training subset with `training/make_balanced_subset.py`, and run `training/train_yolo.py`. Evaluate the best checkpoint and export it to ONNX with `training/evaluate_export_yolo.py`. `training/build_performance_panel.py` writes the measured results into the presentation page; `training/package_browser_demo.py` embeds the model and app; `training/build_release.py` rebuilds the ZIP.

## Dataset, license, and limits

The source is the [Traffic Rule Violation Detection Dataset in Dhaka Urban Traffic Environment](https://data.mendeley.com/datasets/ycv2mbph4b/1), Mendeley Data v1, DOI 10.17632/ycv2mbph4b.1, licensed CC BY-NC 4.0. This demo and derived weights are for non-commercial classroom use under the dataset terms; attribute the authors and source.

This is a small research prototype. AP scores are dataset-specific object-detection metrics, not percentages of correct real-world decisions. The test split is small, and new viewpoints may perform differently. A missing box never proves compliance. Helmet outputs and all other detections require visual review; the website avoids declaring helmet status when no helmet evidence is detected. The model does not detect wheelies or red-light violations. Video input does not add signal detection: this model has no traffic-light or stop-line classes, and sampled frames alone cannot establish that a vehicle crossed while the signal was red.

## Files

- `index.html` — presentation site and local-browser demo, self-contained.
- `roadwatch-yolo.onnx` — standalone ONNX export used to update the page.
- `training/` — data conversion, balancing, training, evaluation, and packaging scripts plus benchmark notes.
- `sample-helmet-review.jpg`, `sample-triple-riding.jpg` — visual demo examples from the held-out test set.
