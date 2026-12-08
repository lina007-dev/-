# 🐱 Pet Image Segmentation

## 📌 Project Description

This project focuses on image segmentation of pets using Deep Learning techniques. The main goal is to automatically separate animals from the background and identify object boundaries in images.

The project uses the Oxford-IIIT Pet Dataset and compares two neural network architectures: U-Net and Encoder-Decoder.

## 🎯 Project Objectives

- Load and prepare pet image datasets.
- Resize and preprocess images and masks.
- Build and train a U-Net model.
- Build and train an Encoder-Decoder model.
- Compare the performance of both models.
- Evaluate segmentation results using Pixel Accuracy and Mean IoU.

## 🛠️ Technologies Used

- Python
- TensorFlow
- TensorFlow Datasets
- NumPy
- Matplotlib
- Google Colab
- Deep Learning

## 📂 Dataset

**Oxford-IIIT Pet Dataset**

The dataset contains images of cats and dogs with corresponding segmentation masks.

The images are divided into three classes:
- Pet (Animal)
- Background
- Boundary

## 🧠 Models Used

### 1. U-Net
U-Net is a convolutional neural network designed for image segmentation. It uses Skip Connections to preserve important image details and improve segmentation accuracy.

### 2. Encoder-Decoder
This model consists of two main parts:
- Encoder – extracts important image features.
- Decoder – reconstructs the segmentation mask.

## 📊 Model Results

| Metric | U-Net | Encoder-Decoder |
|---|---:|---:|
| Pixel Accuracy | 88.09% | 69.23% |
| Mean IoU | 70.61% | 37.04% |
| Training Time | 626.11 sec | 390.07 sec |

## 📈 Evaluation Metrics

- **Pixel Accuracy:** Measures the percentage of correctly classified pixels.
- **Mean IoU:** Measures the overlap between predicted and ground truth segmentation masks.

## 📁 Project Structure

```text
Pet-Image-Segmentation/
│
├── Pet_Image_Segmentation_Full_Project.ipynb
└── README.md
```

## 🚀 How to Run

1. Download or clone this repository.
2. Open Google Colab.
3. Upload the `.ipynb` notebook.
4. Run the notebook cells step by step.
5. View the segmentation results and model comparison.

## ✅ Conclusion

The project demonstrates the use of Deep Learning for pet image segmentation.

Two models were trained and compared. Based on the evaluation results, U-Net achieved better segmentation performance than the Encoder-Decoder model.

This project shows the importance of Skip Connections in image segmentation.

---

**Project:** Pet Image Segmentation  
**Language:** Python  
**Platform:** Google Colab
