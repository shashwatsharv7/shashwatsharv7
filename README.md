# Shashwat Sharv

I study data science at FAU Erlangen-Nürnberg. I work on computer vision and machine learning, especially the gap between a model’s benchmark score and the decisions people make from its output.

### Three experiments

[**VisionGuard**](https://github.com/shashwatsharv7/visionguard) · PyTorch, industrial inspection

A patch detector caught 62 of 63 defective bottles but just 28 of 119 defective screws. Doubling the resolution helped localize screw defects, yet fewer crossed the alert threshold. [See the comparison](https://github.com/shashwatsharv7/visionguard/blob/main/comparison.png).

[**MachineGuard AI**](https://github.com/shashwatsharv7/machineguard-ai) · scikit-learn, FastAPI

On a synthetic maintenance benchmark, lowering the threshold caught seven additional failures at the cost of 46 extra false alarms. The [experiment report](https://github.com/shashwatsharv7/machineguard-ai/blob/main/reports/RESULTS.md) shows how feature engineering and the cost of a miss change the decision.

[**Underwater image enhancement**](https://github.com/shashwatsharv7/underwater_image_enhancement) · OpenCV, TensorFlow

A white balance correction improved more than half of 515 images, yet mean similarity to the reference images fell. The [paired evaluation](https://github.com/shashwatsharv7/underwater_image_enhancement/blob/main/evaluate.py) measures both the direction and the size of each change.

### Research

I co-authored [A Novel Approach for Identifying and Eliminating the Degradations in Real Time Images](https://doi.org/10.1109/ACCESS.2025.3580634) in *IEEE Access* (2025). Our team combined wavelet statistics and CNN features for satellite image noise classification and used a U-Net for restoration.
