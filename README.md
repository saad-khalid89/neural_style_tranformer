# Neural Style Transformer

A powerful deep learning project that applies artistic neural style transfer to both static images and video streams using OpenCV and pre-trained models.

## Overview

Neural Style Transformer leverages convolutional neural networks (CNNs) to transfer the artistic style of one image onto another image or video stream. This creates stunning artistic effects by separating the content of an image from its style and recombining them in novel ways.

## Features

✨ **Core Capabilities:**
- **Image Style Transfer**: Apply artistic styles to static images
- **Real-time Video Stream Processing**: Apply style transfer to live video feeds and video files
- **Multiple Artistic Styles**: 6 pre-trained style models included
- **GPU Acceleration Support**: Compatible with CUDA-enabled GPUs via OpenCV DNN
- **Easy Integration**: Jupyter notebook-based implementation for easy experimentation

🎨 **Available Styles:**
- **Candy** - Colorful, pop-art style
- **Feathers** - Detailed, textured artistic style
- **La Muse** - Classical artistic rendering
- **Mosaic** - Geometric, mosaic-like patterns
- **The Scream** - Inspired by Edvard Munch's famous painting
- **Udnie** - Abstract, cubist style

## Requirements

### Python Packages
```
opencv-python >= 4.0.0
opencv-contrib-python >= 4.0.0
numpy
matplotlib
jupyter
```

### System Requirements
- Python 3.6+
- 4GB RAM minimum (8GB recommended for video processing)
- GPU (Optional but recommended for real-time video processing)

## Installation

1. **Clone or download the repository:**
```bash
cd 01_Neural_Style_Transfer
```

2. **Install required packages:**
```bash
pip install opencv-python opencv-contrib-python numpy matplotlib jupyter
```

3. **Ensure models are in place:**
The project expects pre-trained `.t7` model files in:
```
./models/instance_norm/
```

Available models should include:
- `candy.t7`
- `feathers.t7`
- `la_muse.t7`
- `mosaic.t7`
- `the_scream.t7`
- `udnie.t7`

## Usage

### Option 1: Static Image Style Transfer

Launch the Jupyter notebook:
```bash
jupyter notebook 01_Neural_Style_Transfer_Image.ipynb
```

**Basic workflow:**
1. Load your input image
2. Select a style model from the available options
3. Configure image dimensions
4. Run inference
5. Display or save the stylized output

### Option 2: Video Stream Style Transfer

Launch the Jupyter notebook:
```bash
jupyter notebook 01_Neural_Style_Transfer_Vid_Stream.ipynb
```

**Basic workflow:**
1. Specify video source (file path or webcam index)
2. Select desired artistic style
3. Configure processing parameters (frame size, codec, etc.)
4. Process video frames in real-time
5. Save output video or stream live

## Project Structure

```
01_Neural_Style_Transfer/
├── README.md                                    # This file
├── 01_Neural_Style_Transfer_Image.ipynb        # Image style transfer notebook
├── 01_Neural_Style_Transfer_Vid_Stream.ipynb   # Video stream style transfer notebook
├── models/
│   └── instance_norm/
│       ├── candy.t7
│       ├── feathers.t7
│       ├── la_muse.t7
│       ├── mosaic.t7
│       ├── the_scream.t7
│       └── udnie.t7
├── n_style_transfer.gif                         # Sample output demonstration
└── .ipynb_checkpoints/                          # Jupyter checkpoint files
```

## Key Functions

### `predict(img, h, w)`
Performs inference on input image using the loaded neural network model.

**Parameters:**
- `img`: Input image (BGR format)
- `h`: Output height
- `w`: Output width

**Returns:**
- Stylized output image

### `resize_img(img, width=None, height=None, inter=cv2.INTER_AREA)`
Resizes image while maintaining aspect ratio.

**Parameters:**
- `img`: Input image
- `width`: Target width (None to maintain aspect)
- `height`: Target height (None to maintain aspect)
- `inter`: Interpolation method

**Returns:**
- Resized image

## How It Works

1. **Image Preprocessing**: Input image is converted to a blob with normalized pixel values
2. **Feature Extraction**: The neural network extracts content and style features
3. **Style Transfer**: Features are processed through the trained style transfer network
4. **Postprocessing**: Output is denormalized and converted back to standard image format
5. **Display/Save**: Result is displayed or saved to disk

## Performance Tips

- **Resize images** to smaller dimensions for faster processing (e.g., 600x400)
- **Use GPU acceleration** if available for significant speedup
- **Process video at lower resolutions** for real-time video streams
- **Batch process** multiple images for efficiency

## Example Output

The project includes `n_style_transfer.gif` demonstrating the style transfer effect on a video sequence.

## Limitations

- Real-time processing speed depends on GPU availability
- Large images may require significant memory
- Pre-trained models are fixed and cannot be fine-tuned without additional setup
- Style transfer works best on images with clear artistic intent

## Future Enhancements

- [ ] Add custom model training capability
- [ ] Implement style interpolation (blend multiple styles)
- [ ] Add batch processing utilities
- [ ] Create standalone Python script versions
- [ ] Add webcam capture optimization
- [ ] Implement style strength parameter

## References

- **OpenCV DNN Module**: https://docs.opencv.org/master/d6/d0f/group__dnn.html
- **Deep Neural Networks for Style Transfer**: https://cs.stanford.edu/people/jcjohns/papers/eccv16/JohnsonEtAl16.pdf
- **Instance Normalization for Fast Stylization**: https://arxiv.org/abs/1607.08022

## License

This project uses pre-trained models and OpenCV library. Please refer to their respective licenses.

## Troubleshooting

**Model not found error:**
- Verify model files are in `./models/instance_norm/`
- Check file names match exactly (case-sensitive)

**Out of memory errors:**
- Reduce image/frame dimensions
- Process fewer frames per batch

**Slow processing:**
- Enable GPU acceleration in OpenCV
- Reduce image resolution
- Check system resource availability

## Contributing

Feel free to fork, modify, and improve this project. Contributions are welcome!

---

**Created**: 2024  
**Last Updated**: June 2026  
**Status**: Active
