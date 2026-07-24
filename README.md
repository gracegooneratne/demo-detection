# Product Detector — browser demo

Self-contained static page that runs the shelf product-detection model client-side
with [ONNX Runtime Web](https://onnxruntime.ai/docs/tutorials/web/). No server/backend
needed — it's just `index.html` + a model file + a few sample images.

- `index.html` — the whole demo (upload a photo or pick a sample, draws bounding boxes on a canvas)
- `model/best.onnx` — YOLOv8n, single class (`product`), static 640×640 input, exported from
  `training data/runs/detect/shelf_run5/weights/best.pt` (opset 12, simplified)
- `samples/*.jpg` — a few validation-set shelf photos, downscaled for fast loading



