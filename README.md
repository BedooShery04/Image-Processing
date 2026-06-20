# 📷 Image Processing GUI Application

A comprehensive graphical user interface (GUI) application for image processing, built with **Python**, **CustomTkinter**, and **OpenCV**. This project provides an interactive and user-friendly platform for applying various image processing techniques to your images in real-time.

---

## ✨ Key Features

### **Interactive GUI**
- Built with **CustomTkinter** for a modern, clean interface
- Dark mode and light mode toggle
- Real-time image preview with side-by-side comparison
- Histogram visualization for input and output images
- Responsive tabbed interface for organized feature access

### **Point Operations**
- Pixel-wise mathematical operations:
  - **Add Brightness**: Increase pixel intensity uniformly
  - **Subtract Brightness**: Decrease pixel intensity uniformly
  - **Multiply Brightness**: Scale pixel values proportionally
  - **Divide Brightness**: Normalize pixel values
  - **Complement**: Invert pixel values (255 - pixel)

### **Color Image Processing**
- **Modify Red Channel**: Adjust red color intensity
- **Swap Channels**: Exchange color channels (e.g., Red ↔ Blue)
- **Eliminate Channel**: Remove specific color channels

### **Histogram Operations**
- **Histogram Stretching**: Enhance contrast by expanding the histogram range
- **Histogram Equalization**: Improve brightness and dynamic range distribution

### **Neighborhood Processing (Filters)**
- **Mean Filter**: Smooth images using averaging
- **Laplacian Filter**: Edge detection via second derivative
- **Median Filter**: Reduce noise while preserving edges
- **Max/Min Filters**: Morphological operations
- **Mode Filter**: Replace pixels with most frequent value in kernel

### **Image Restoration**
- **Noise Simulation**:
  - Salt & Pepper Noise
  - Gaussian Noise
- **Noise Removal**:
  - Average filtering
  - Median filtering
  - Outlier method
  - Image averaging (multi-frame noise reduction)

### **Image Segmentation**
- **Global Thresholding**: Manual threshold-based segmentation
- **Otsu's Method**: Automatic optimal threshold selection
- **Adaptive Thresholding**: Local threshold for varying lighting

### **Edge Detection**
- **Sobel Operator**: Gradient-based edge detection
- **Roberts Operator**: Diagonal edge detection
- **Prewitt Operator**: Horizontal and vertical edge detection

### **Mathematical Morphology**
- **Dilation**: Expand white regions in binary images
- **Erosion**: Shrink white regions in binary images
- **Opening**: Erosion followed by dilation (removes small noise)
- **Closing**: Dilation followed by erosion (fills small holes)
- **Internal Boundary**: Extract interior boundaries
- **External Boundary**: Extract exterior boundaries
- **Morphological Gradient**: Difference between dilation and erosion

### **Utility Features**
- Image upload (PNG, JPG, JPEG)
- Convert images to grayscale
- Reset to original image
- Save processed images
- Toggle histogram display on/off

---

## 📋 Project Structure

```
Image-Processing-Project-main/
├── main.py                          # Entry point
├── README.md                        # Original README
├── data_loader.py                   # Data loading utilities
├── preprocessing.py                 # Data preprocessing (pandas/sklearn)
├── modeling.py                      # ML modeling utilities
├── visualizations_before.py         # Before processing visualizations
├── visualizations_after.py          # After processing visualizations
│
├── libraries/
│   └── libs.py                      # Central import hub for all dependencies
│
├── logic/                           # Image processing algorithms
│   ├── point_ops.py                 # Brightness and pixel operations
│   ├── color_ops.py                 # Color channel operations
│   ├── histograms.py                # Histogram operations
│   ├── filters.py                   # Filtering algorithms
│   ├── restoration.py               # Noise simulation and removal
│   ├── segmentation.py              # Thresholding and segmentation
│   ├── edge_detection.py            # Edge detection operators
│   └── morphology.py                # Morphological operations
│
├── ui/                              # User interface components
│   ├── app_layout.py                # Main application layout
│   ├── point_ops_ui.py              # Point operations UI
│   ├── color_ops_ui.py              # Color operations UI
│   ├── histogram_ui.py              # Histogram UI
│   ├── filters_ui.py                # Filters UI
│   ├── restoration_ui.py            # Restoration UI
│   ├── segmentation_ui.py           # Segmentation UI
│   ├── morphology_ui.py             # Morphology UI
│   └── edge_detection_ui.py         # Edge detection UI
│
├── assets/
│   ├── logo.ico                     # Application icon
│   └── 2.jpg                        # Sample test image
│
└── __pycache__/                     # Python cache (auto-generated)
```

---

## 🔧 Installation

### Prerequisites
- **Python 3.8+**
- **pip** (Python package manager)

### Step 1: Clone or Extract the Project
```bash
# If you have the ZIP file, extract it
# Or clone from repository (if applicable)
cd Image-Processing-Project-main
```

### Step 2: Install Dependencies
Create a `requirements.txt` file in the project root with:

```
customtkinter>=5.0.0
opencv-python>=4.5.0
numpy>=1.21.0
Pillow>=8.3.0
matplotlib>=3.4.0
scikit-image>=0.18.0
scipy>=1.7.0
pandas>=1.3.0
scikit-learn>=0.24.0
```

Then install all dependencies:

```bash
pip install -r requirements.txt
```

### Step 3: Run the Application
```bash
python main.py
```

The GUI window should open automatically.

---

## 🚀 Usage Guide

### 1. **Load an Image**
- Click the **"Upload Image"** button in the left sidebar
- Select a PNG, JPG, or JPEG file
- The original image appears in the left panel

### 2. **Enable Histogram (Optional)**
- Check the **"Show Histogram"** checkbox to display histograms
- Histograms appear below the images for analysis

### 3. **Apply Image Processing**
- Select a tab (Point Ops, Filters, Segmentation, etc.)
- Adjust parameters in input fields if required
- Click the operation button
- Processed result appears in the right panel

### 4. **Reset or Save**
- **Reset Image**: Revert to the original uploaded image
- **Save Image**: Export the processed image as PNG or JPG

### 5. **Convert to Grayscale**
- Click **"Convert to Grayscale"** to process in grayscale (useful for some operations)

### 6. **Toggle Theme**
- Use the **"Dark Mode"** switch to change between dark and light themes

---

## 💡 Example Workflows

### Reduce Noise from Image
1. Upload noisy image
2. Go to **Restoration** tab
3. Click **"Remove Gaussian Noise (Averaging)"**
4. Save the denoised image

### Detect Edges
1. Upload image
2. Convert to grayscale (optional for better results)
3. Go to **Edge Detection** tab
4. Click **"Sobel"**, **"Roberts"**, or **"Prewitt"**
5. View the edge-detected result

### Segment Image by Brightness
1. Upload image
2. Go to **Segmentation** tab
3. Set threshold value or use **Otsu's Method**
4. Click **Apply Global Threshold** or **Apply Otsu's Threshold**
5. Result shows binary segmentation

### Enhance Contrast
1. Upload image
2. Go to **Histogram** tab
3. Click **Histogram Equalization**
4. Result shows improved dynamic range

---

## 🔧 Technical Details

### Dependencies

| Library | Purpose |
|---------|---------|
| **customtkinter** | Modern GUI framework |
| **opencv-python** | Image processing and CV algorithms |
| **numpy** | Numerical computations |
| **Pillow** | Image manipulation and display |
| **matplotlib** | Histogram plotting |
| **scikit-image** | Advanced image processing |
| **scipy** | Scientific computing |

### Architecture

- **Modular Design**: Each image processing technique is in a separate module for maintainability
- **UI Separation**: User interface logic is separated from processing logic
- **Centralized Imports**: All dependencies imported through `libraries/libs.py`
- **Real-time Processing**: Results update instantly after applying operations

---

## 🐛 Troubleshooting

### Issue: Icon not found
**Solution**: Ensure `assets/logo.ico` exists in the project directory. The app will continue without the icon if it's missing.

### Issue: Dependencies not installing
**Solution**: Update pip first:
```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### Issue: "tkinter not found" error
**Solution**: Install tkinter for your OS:
- **Ubuntu/Debian**: `sudo apt-get install python3-tk`
- **MacOS**: Should come with Python
- **Windows**: Already included with Python

### Issue: Image operations are slow
**Solution**: Use smaller images or reduce kernel sizes in filter operations.

---

## 📝 Code Quality Improvements Made

✅ **Fixed cross-platform path compatibility** in `ui/app_layout.py`
- Changed from Windows-style backslash (`assets\logo.ico`) to cross-platform pathlib approach
- Application now works on Windows, macOS, and Linux

---

## 🎨 Customization

### Change Window Size
Edit `ui/app_layout.py` line 8:
```python
self.geometry("1100x750")  # Change width and height
```

### Change Default Theme
Edit `ui/app_layout.py` line 48:
```python
self.theme_switch.select()  # Change to .deselect() for light mode
```

### Add New Image Processing Operation
1. Create function in appropriate `logic/` module
2. Create UI builder in corresponding `ui/` module
3. Add function call in `ui/app_layout.py`

---

## 📚 Educational Value

This project is excellent for learning:
- **Image Processing Fundamentals**: Pixel operations, filtering, morphology
- **GUI Development**: Building desktop applications with CustomTkinter
- **OpenCV Integration**: Using OpenCV with Python
- **Software Architecture**: Modular design and separation of concerns
- **Python Best Practices**: Clean code organization and reusability

---

## 🤝 Contributing

Feel free to extend this project by:
- Adding new image processing algorithms
- Improving the UI/UX
- Optimizing performance
- Adding more filter types
- Creating batch processing capabilities

---

## 📄 License

This project is provided as-is for educational and personal use.

---

## ✅ Checklist for Running the Project

- [ ] Python 3.8+ installed
- [ ] Dependencies installed (`pip install -r requirements.txt`)
- [ ] Project folder extracted/cloned
- [ ] No file permission issues
- [ ] Terminal/Command Prompt in project directory
- [ ] Run `python main.py`
- [ ] GUI window opens successfully
- [ ] Test by uploading an image

---

## 📞 Support

If you encounter issues:
1. Check the **Troubleshooting** section above
2. Verify all dependencies are installed: `pip list`
3. Ensure Python version is 3.8 or higher: `python --version`
4. Test with the sample image in `assets/2.jpg`

---

**Happy Image Processing! 🎉**
