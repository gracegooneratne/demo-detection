# Product Detector — browser demo

Self-contained static page that runs the shelf product-detection model client-side
with [ONNX Runtime Web](https://onnxruntime.ai/docs/tutorials/web/). No server/backend
needed — it's just `index.html` + a model file + a few sample images.

## What's here
- `index.html` — the whole demo (upload a photo or pick a sample, draws bounding boxes on a canvas)
- `model/best.onnx` — YOLOv8n, single class (`product`), static 640×640 input, exported from
  `training data/runs/detect/shelf_run5/weights/best.pt` (opset 12, simplified)
- `samples/*.jpg` — a few validation-set shelf photos, downscaled for fast loading

## Deploying to GitHub Pages
1. In this repo's Settings → Pages, set the source to the `main` branch, root folder.
2. That's it — no build step. `index.html` loads `onnxruntime-web` from a CDN
   (jsDelivr) and reads `model/best.onnx` and `samples/*.jpg` as relative paths.

Keep `model/` and `samples/` alongside `index.html` if you ever move things — the paths
in the JS are relative.

## Notes
- Runs single-threaded WASM on purpose (`ort.env.wasm.numThreads = 1`) so it works on
  GitHub Pages without cross-origin-isolation headers (multi-threaded WASM needs
  `SharedArrayBuffer`, which GitHub Pages doesn't enable by default).
- All inference happens locally in the visitor's browser — no image ever leaves their machine.
- To re-export the model after retraining, from the project root:
  ```bash
  python3 -m venv .onnx_export_venv && source .onnx_export_venv/bin/activate
  pip install ultralytics onnx onnxsim onnxruntime
  python3 -c "
  from ultralytics import YOLO
  m = YOLO('training data/runs/detect/<run>/weights/best.pt')
  m.export(format='onnx', imgsz=640, opset=12, simplify=True, dynamic=False)
  "
  ```
  then copy the resulting `best.onnx` over `demo/model/best.onnx`.
