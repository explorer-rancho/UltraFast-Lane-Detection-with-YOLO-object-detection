# Ultrafast Lane Detection + YOLO Object Detection

This notebook combines the [Ultrafast Lane Detection](https://github.com/ibaiGorordo/Ultrafast-Lane-Detection-Inference-Pytorch-) model (TuSimple-trained, PyTorch) with YOLO-based object detection to produce a combined view of lane markings and detected objects (vehicles, pedestrians, etc.) on images and videos.

## What it does

1. Clones the Ultrafast Lane Detection inference repo and installs dependencies (`opencv-python`, `ultralytics`, etc.).
2. **Image mode**: Upload an image, run lane detection (TuSimple model) and YOLO (YOLOv5) object detection, then blend both outputs into a single annotated image.
3. **Video mode**: Upload a video, run lane detection frame-by-frame, and write an annotated output video (`output_with_lanes2.mp4`).

## Requirements

- Google Colab (uses `google.colab.files` for uploads)
- Python packages: `opencv-python`, `numpy`, `torch`, `ultralytics`, `matplotlib`
- Pretrained lane detection weights: `models/tusimple_18.pth` (place in the cloned repo's `models/` folder)

## Usage

1. Run all setup cells in order (clone repo, cd into it, install dependencies).
2. Run the image cell and upload an image when prompted — outputs a combined lane + object detection image.
3. Run the video cell and upload a video when prompted — outputs `output_with_lanes2.mp4` with lane overlays.

## Notes

- `use_gpu` is set to `False` by default; set to `True` if a GPU runtime is available.
- Model type is fixed to `ModelType.TUSIMPLE`.
