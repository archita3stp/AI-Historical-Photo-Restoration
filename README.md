# 🎨 AI-Powered Historical Photo Restoration and Colorization

An image restoration project that combines **Computer Vision and Deep Learning** to restore damaged historical photographs and bring black-and-white images back to life.

## 📌 Project Overview

Old photographs often suffer from scratches, stains, faded details, and the absence of color. This project explores how traditional image processing and deep learning can work together to improve these photographs.

The system uses OpenCV for damage detection and image inpainting, followed by DDColor for AI-powered colorization and LAB-based color correction.

## ✨ Features

- **Damage Detection:** Identifies potential damaged regions using image thresholding.
- **Image Restoration:** Uses OpenCV inpainting to fill detected damaged regions.
- **AI Colorization:** Uses the pretrained DDColor model to add realistic-looking colors to grayscale photographs.
- **Color Correction:** Applies LAB color-space adjustments to improve the final color appearance.
- **Visual Comparison:** Displays the original, restored, colorized, and final images side by side.

## ⚙️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| OpenCV | Image processing and inpainting |
| NumPy | Numerical operations |
| PyTorch | Deep learning framework |
| DDColor | AI image colorization |
| Matplotlib | Image visualization |

## 🔄 Project Workflow

1. Input a damaged historical photograph.
2. Convert the image into grayscale for damage-mask generation.
3. Apply thresholding and dilation to identify potential damaged regions.
4. Use OpenCV Telea inpainting to restore the detected regions.
5. Pass the restored image through the pretrained DDColor model.
6. Apply LAB color correction to adjust the color output.
7. Save and display the final restored photograph.

## 🧠 Models and References

**DDColor:** [Official GitHub Repository](https://github.com/piddnad/DDColor)

**Pretrained Model:** [DDColor Paper Tiny on Hugging Face](https://huggingface.co/piddnad/ddcolor_paper_tiny)

## 🚀 Installation and Usage

This project was developed using Google Colab.

### 1. Clone this repository

```bash
git clone https://github.com/archita3stp/AI-Historical-Photo-Restoration.git
cd AI-Historical-Photo-Restoration
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Open the notebook

Open `historical_photo_restoration.ipynb` using Google Colab or Jupyter Notebook.

### 4. Prepare your image

Upload your damaged photograph to the Colab environment and update the image path in the notebook.

### 5. Run the notebook

Execute the notebook cells in order. The DDColor repository and pretrained model weights are downloaded during setup.

The final restored image is saved in the `final_results` folder.

## ⚠️ Current Limitations

- Bright areas may sometimes be incorrectly identified as damaged regions because the current damage detection method uses a fixed threshold.
- Large scratches and missing regions may produce blurry results with traditional inpainting.
- AI colorization generates plausible colors and cannot guarantee historically accurate colors.
- LAB color correction uses fixed adjustment values that may not work equally well for every photograph.

## 🔮 Future Improvements

- Train a deep learning-based damage detection and restoration model.
- Improve restoration of large missing regions using AI-based inpainting.
- Develop adaptive damage detection instead of fixed thresholding.
- Improve color accuracy across different lighting conditions and historical photographs.
- Build a user-friendly web application for uploading and restoring photographs.

  ## 🖼️ Restoration Results

The following images demonstrate the different stages of the restoration pipeline.

### 1. Original Damaged Photograph

![Original Damaged Photo](sample_images/damaged_01.jpg)

### 2. OpenCV Restored Photograph

![OpenCV Restored Photo](sample_images/damaged_01_restored.png)

### 3. Final AI Colorized Photograph

![Final Colorized Photo](sample_images/damaged_01_final.png)

The pipeline combines traditional image inpainting with AI-powered colorization to improve old and damaged photographs.

## 👩‍💻 Author

**Archita Verma**

GitHub: [@archita3stp](https://github.com/archita3stp)

---

*This project explores the combination of traditional computer vision and deep learning for historical photograph preservation.*
