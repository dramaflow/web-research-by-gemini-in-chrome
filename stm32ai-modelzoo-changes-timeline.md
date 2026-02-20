Here is a chronological timeline of the major version changes for the [STM32AI Model Zoo](https://github.com/STMicroelectronics/stm32ai-modelzoo), mapping out its rapid evolution over the past couple of years.

Looking at it this way really highlights how quickly STMicroelectronics has been pushing to make edge AI more accessible and hardware-agnostic.

### The Evolution Timeline

**February 2024 | Version 2.0.0: The Architectural Foundation**

* **Theme:** Standardization and Structure.
* **Key Changes:** This release completely overhauled the repository's architecture. It introduced a modular design allowing developers to run training, evaluation, and quantization independently or chained together. It also brought in the "Bring Your Own Model" (BYOM) feature and added Object Detection models to the zoo.

**July 2024 | Version 2.1.0: Broader Hardware & Quantization**

* **Theme:** Advanced Deployment & MPUs.
* **Key Changes:** Added support for the STM32MP257F-DK2 board (moving into microprocessors). It introduced per-tensor quantization and ONNX model evaluation, while expanding use cases into Pose Estimation and Semantic Segmentation.

**December 2024 | Version 3.0.0: The STM32N6 & Hugging Face Era**

* **Theme:** Next-Gen Hardware & Community Accessibility.
* **Key Changes:** A massive update providing full support for the new AI-accelerated STM32N6570-DK board. The repository was split (separating models from services) and the models were officially hosted on Hugging Face. Crucially, this version introduced the very first hints of PyTorch support via the Speech Enhancement use case.

**May 2025 | Version 3.1.0: Iterative Refinements**

* **Theme:** Tooling & Model Expansion.
* **Key Changes:** Added ClearML support for MLOps tracking. Expanded the object detection roster with YOLOv11 and ST YOLO X variants, and enabled direct on-device evaluation for the STM32N6 boards.

**August 2025 | Version 3.2.0: Deep Vision & Cleanups**

* **Theme:** Advanced Vision Use Cases.
* **Key Changes:** Brought in complex visual tasks like Neural Style Transfer and Depth Estimation (FastDepth). It also added Face Detection and Face Landmarks, alongside a major codebase cleanup to support the upcoming V4 architecture.

**Late 2025 / Early 2026 | Version 4.0.0: The Multi-Framework Overhaul (Current)**

* **Theme:** PyTorch Dominance & Infrastructure Scaling.
* **Key Changes:** Announced in late 2025 and finalized recently, this is the biggest shift yet. It introduces native, comprehensive PyTorch support across vision models, treating it as a first-class citizen alongside TensorFlow/ONNX. It also introduced a Docker-based setup for instant environment configuration, mixed-precision models (4-bit weights/8-bit activations), and new use cases like Arc Fault Detection.

---

### The Big Picture

In exactly two years, the Model Zoo has transformed from a strictly structured TensorFlow-heavy repository (v2.0) into a massive, multi-framework ecosystem (v4.0) that integrates seamlessly with Docker, Hugging Face, and PyTorch. ST is clearly shifting focus from *just* providing models to providing an entire **end-to-end MLOps pipeline** for edge devices.

Would you like me to walk you through how to set up the new Docker environment introduced in Version 4.0, or explore the specific models available for a certain use case?