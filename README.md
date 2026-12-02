# Vision Quality Inspector

![Actual interactive concept interface — sample data](assets/preview.jpg)

An inspection interface for exploring review thresholds and the distinction between a preview and an actual prediction.

## Explore this project

- [Open the full interactive concept](https://ai.ricointegration.com/demo.php?id=32)
- [Read the technical case study](https://ai.ricointegration.com/work/vision-inspector/)

## Demonstrated behavior

Visitors choose annotated sample images and filter fixture detections by a threshold. An uploaded image is previewed locally, not analyzed.

## Architecture

Illustrative fixture → Threshold filter → Annotation review → Local review note

## Current limitations

No trained vision model, camera stream or production defect detection is connected. Fixture scores are not calibrated probabilities.

## Before a production build

Validated image ingestion, a task-specific model, representative test images, calibration and an operational review queue.

## Evidence and contribution

Demonstrates inspection UX without claiming manufacturing performance. The preview is a screenshot of the current browser-local interactive concept, not a client deployment or model-quality benchmark.

## Public/private boundary

This public repository contains only the showcase description, screenshot and copyright notice. No private implementation source, credentials, client data or model API keys are published. No paid model/provider connection is implied.

## Contact

[Rico Integration — AI Systems](https://ai.ricointegration.com/) · [CRM & automation practice](https://ricointegration.com/)
