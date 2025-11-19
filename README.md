# Depth Estimation with MiDaS

## Description

A Python application for **real-time depth estimation** using Intel's **MiDaS** (Monodepth in the Wild) model. This project captures video from your webcam and generates a colored depth map that represents the distance of objects from the camera.

## Features

- 📹 **Real-time video streaming** from your webcam
- 🌈 **Colored depth map** (MAGMA colormap)
- ⚡ **Lightweight model** (MiDaS Small) optimized for performance
- 🔄 **Simultaneous display** of original video and depth map
- 🖥️ **GPU/CPU compatible** (CPU execution by default)

## Prerequisites

- Python 3.7 or higher
- A connected webcam
- Minimum 2 GB of available RAM

## Installation

1. **Clone or download the project**
   ```bash
   cd depth_estimation_midas
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

   Dependencies include:
   - `torch`: PyTorch framework for the AI model
   - `torchvision`: Computer vision utilities
   - `opencv-python`: Video processing
   - `numpy`: Numerical computations
   - `timm`: Models for PyTorch

## Usage

Run the Python script:

```bash
python midascv.py
```

### Controls

- **Display**: Two windows will appear:
  - `Webcam`: Original video stream
  - `Depth Map`: Colored depth map
  
- **Exit**: Press the **Q** key to quit the application

## Technical Workflow

1. **Model Loading**: MiDaS Small is loaded from Intel ISL
2. **Video Capture**: The stream is captured in real-time via OpenCV
3. **Preprocessing**: Each frame is converted to RGB and normalized
4. **Prediction**: The model generates a depth map
5. **Post-processing**: The map is interpolated and normalized for display
6. **Visualization**: The map is colorized using the MAGMA colormap

## Performance Notes

- ⏱️ MiDaS Small model is optimized for speed
- 💻 CPU execution is sufficient for real-time processing
- 📊 For better performance, change `'cpu'` to `'cuda'` (requires NVIDIA GPU)

## Troubleshooting

| Issue | Solution |
|-------|----------|
| "Webcam not found" error | Verify your webcam is connected and not used by another application |
| Slow application | Reduce resolution or use an NVIDIA GPU |
| Model not downloaded | Internet connection required on first launch |

## Output Example

The depth map uses the MAGMA colormap where:
- **Violet/Blue** = Distant objects
- **Yellow/Red** = Close objects

## Author

Created with PyTorch and OpenCV

## License

Open source
