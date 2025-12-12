# 🌿 Farm Disease Detection Machine Learning App

<div align="center">

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Streamlit](https://img.shields.io/badge/Streamlit-Latest-red.svg)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

**An intelligent web application for detecting plant diseases using deep learning and providing comprehensive treatment recommendations**

[Features](#-features) • [Installation](#-installation) • [Usage](#-usage) • [Model Architecture](#-model-architecture) • [Supported Plants](#-supported-plants)

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Technology Stack](#-technology-stack)
- [Installation](#-installation)
- [Usage](#-usage)
- [Project Structure](#-project-structure)
- [Model Architecture](#-model-architecture)
- [Supported Plants & Diseases](#-supported-plants--diseases)
- [Screenshots](#-screenshots)
- [Contributing](#-contributing)
- [License](#-license)
- [Contact](#-contact)

---

## 🎯 Overview

The **Farm Disease Detection Machine Learning App** is a comprehensive web application designed to help farmers, gardeners, and plant enthusiasts identify plant diseases from leaf images. The application leverages state-of-the-art Convolutional Neural Networks (CNN) to classify 39 different plant disease categories and provides detailed treatment recommendations for each detected disease.

### Key Highlights

- 🖼️ **Image-Based Detection**: Upload plant leaf images for instant disease identification
- 🤖 **Deep Learning Model**: Powered by TensorFlow/Keras CNN architecture
- 📊 **39 Disease Classes**: Supports multiple plant species and their diseases
- 💡 **Actionable Recommendations**: Get comprehensive treatment and prevention strategies
- 🎨 **Modern UI**: Beautiful, responsive interface built with Streamlit
- 📱 **User-Friendly**: Intuitive navigation and easy-to-use diagnostic tool

---

## ✨ Features

### 🔍 Disease Detection
- **Real-time Image Analysis**: Upload images and get instant predictions
- **High Accuracy**: Trained on extensive plant disease datasets
- **Multi-Class Classification**: Detects 39 different plant disease categories
- **Visual Feedback**: Display uploaded images with prediction results

### 📝 Comprehensive Recommendations
For each detected disease, the system provides:
- **Description**: Detailed information about the disease
- **Diagnosis**: Professional diagnosis explanation
- **Recommended Action**: Immediate steps to take
- **Treatment**: Specific treatment methods
- **Treatment Timing**: When to apply treatments
- **Prevention**: Preventive measures to avoid future occurrences
- **Monitoring**: How to monitor plant health
- **Cultural Practices**: Best practices for plant care
- **Physical Controls**: Physical methods to control diseases
- **Biological Controls**: Natural and biological treatment options

### 🌐 Web Application Features
- **Multi-Page Navigation**: Easy access to different sections
- **Home Page**: Welcome page with project overview
- **Diagnostic Tool**: Main disease detection interface
- **About Page**: Information about the system
- **FAQs**: Frequently asked questions
- **Contact**: Contact form and information

---

## 🛠️ Technology Stack

### Core Technologies
- **Python 3.8+**: Programming language
- **Streamlit**: Web application framework
- **TensorFlow/Keras**: Deep learning framework
- **PIL (Pillow)**: Image processing
- **NumPy**: Numerical computations

### Machine Learning
- **CNN Architecture**: Convolutional Neural Network for image classification
- **Model Format**: Keras Sequential model with saved weights (.h5)
- **Input Size**: 224x224x3 RGB images
- **Output Classes**: 39 plant disease categories

### Frontend
- **Streamlit Components**: Interactive UI elements
- **Custom CSS**: Styled components for modern appearance
- **HTML Integration**: Enhanced visual presentation

---

## 📦 Installation

### Prerequisites

- Python 3.8 or higher
- pip (Python package manager)
- Git (for cloning the repository)

### Step-by-Step Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/Farm-Detect-Machine-Learning-App.git
   cd Farm-Detect-Machine-Learning-App
   ```

2. **Create a virtual environment** (recommended)
   ```bash
   python -m venv venv
   
   # On Windows
   venv\Scripts\activate
   
   # On macOS/Linux
   source venv/bin/activate
   ```

3. **Install required packages**
   ```bash
   pip install streamlit tensorflow pillow numpy
   ```

   Or use the provided `requirements.txt`:
   ```bash
   pip install -r requirements.txt
   ```

4. **Download model weights**
   - Ensure you have the `model.weights.h5` file in the project root directory
   - Ensure you have the `PlantVillageRecommendations.json` file in the project root directory

5. **Verify installation**
   ```bash
   streamlit --version
   python -c "import tensorflow as tf; print(tf.__version__)"
   ```

---

## 🚀 Usage

### Running the Application

1. **Start the Streamlit app**
   ```bash
   streamlit run app1.py
   ```

2. **Access the application**
   - The app will automatically open in your default web browser
   - Default URL: `http://localhost:8501`

3. **Navigate the application**
   - Use the sidebar navigation to switch between pages
   - Click on "Diagnostic Tool" to access the disease detection feature

### Using the Diagnostic Tool

1. **Upload an Image**
   - Navigate to the "Diagnostic Tool" page
   - Click on "Choose an image..." button
   - Select a plant leaf image (JPG, JPEG, or PNG format)
   - Recommended: Use clear, well-lit images of plant leaves

2. **View Results**
   - The uploaded image will be displayed
   - Prediction results appear in the right column
   - Review the predicted disease class
   - Read through the comprehensive recommendations

3. **Follow Recommendations**
   - Review all recommendation sections
   - Implement suggested treatments
   - Monitor your plants as advised

### Best Practices for Image Upload

- ✅ Use clear, high-resolution images
- ✅ Ensure good lighting
- ✅ Focus on the affected leaf area
- ✅ Remove background distractions when possible
- ✅ Upload images of individual leaves for best results
- ❌ Avoid blurry or dark images
- ❌ Don't use images with multiple plants

---

## 📁 Project Structure

```
Farm-Detect-Machine-Learning-App/
│
├── app1.py                          # Main application entry point
├── README.md                        # Project documentation
├── requirements.txt                 # Python dependencies
│
├── web_app/                         # Web application pages
│   ├── home.py                      # Home page
│   ├── diagnostic.py                # Disease detection tool
│   ├── about.py                     # About page
│   ├── faqs.py                      # Frequently asked questions
│   ├── contacts.py                  # Contact page
│   │
│   ├── config.json                  # Configuration file
│   ├── metadata.json                # Model metadata
│   │
│   ├── css/                         # Stylesheets
│   │   └── styles.css
│   │
│   ├── images/                      # Image assets
│   │   ├── logo.jpg
│   │   └── ...
│   │
│   ├── Diagnostic_toolpage/         # Diagnostic tool assets
│   │   ├── diagnostic.html
│   │   ├── diagnostic.css
│   │   └── diagnostic.js
│   │
│   ├── contact.html                 # Contact page HTML
│   ├── FAQS.html                    # FAQs HTML
│   ├── index.html                   # Index page
│   ├── script.js                    # JavaScript files
│   └── farming-banner-with-logo.jpg # Banner image
│
├── model.weights.h5                 # Trained model weights (required)
└── PlantVillageRecommendations.json # Disease recommendations (required)
```

---

## 🧠 Model Architecture

### CNN Architecture

The model uses a Convolutional Neural Network with the following architecture:

```
Input Layer:     224x224x3 (RGB images)
    ↓
Conv2D:          32 filters, 3x3 kernel, ReLU activation
    ↓
MaxPooling2D:    2x2 pool size
    ↓
Conv2D:          64 filters, 3x3 kernel, ReLU activation
    ↓
MaxPooling2D:    2x2 pool size
    ↓
Flatten:         Flatten to 1D
    ↓
Dense:           128 units, ReLU activation
    ↓
Dropout:         0.5 rate (for regularization)
    ↓
Dense:           39 units, Softmax activation (Output)
```

### Model Specifications

- **Input Shape**: (224, 224, 3)
- **Total Parameters**: ~1.2M trainable parameters
- **Output Classes**: 39
- **Activation Function**: Softmax (for multi-class classification)
- **Loss Function**: Categorical Crossentropy
- **Optimizer**: Adam (default)
- **Metrics**: Accuracy

### Training Details

- **Dataset**: PlantVillage dataset (or similar)
- **Image Preprocessing**: Resize to 224x224, normalize to [0,1]
- **Data Augmentation**: Applied during training
- **Model Format**: Keras Sequential model

---

## 🌱 Supported Plants & Diseases

The application can detect diseases for the following plants:

### Fruits
- **Apple**: Apple scab, Black rot, Cedar apple rust, Healthy
- **Blueberry**: Healthy
- **Cherry**: Powdery mildew, Healthy
- **Grape**: Black rot, Esca (Black Measles), Leaf blight, Healthy
- **Orange**: Haunglongbing (Citrus greening)
- **Peach**: Bacterial spot, Healthy
- **Raspberry**: Healthy
- **Strawberry**: Leaf scorch, Healthy

### Vegetables
- **Corn**: Cercospora leaf spot, Common rust, Northern Leaf Blight, Healthy
- **Pepper (Bell)**: Bacterial spot, Healthy
- **Potato**: Early blight, Late blight, Healthy
- **Soybean**: Healthy
- **Squash**: Powdery mildew
- **Tomato**: 
  - Bacterial spot
  - Early blight
  - Late blight
  - Leaf Mold
  - Septoria leaf spot
  - Spider mites (Two-spotted spider mite)
  - Target Spot
  - Tomato Yellow Leaf Curl Virus
  - Tomato mosaic virus
  - Healthy

### Other
- **Background without leaves**: For non-plant images

**Total: 39 Classes**

---

## 📸 Screenshots

### Home Page
The welcoming home page provides an overview of the application and guides users to the diagnostic tool.

### Diagnostic Tool
The main feature where users can upload images and receive disease predictions with comprehensive recommendations.

### Results Display
Detailed prediction results showing the disease class and all treatment recommendations.

---

## 🤝 Contributing

We welcome contributions to improve this project! Here's how you can help:

### How to Contribute

1. **Fork the repository**
   ```bash
   git fork https://github.com/yourusername/Farm-Detect-Machine-Learning-App.git
   ```

2. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Make your changes**
   - Follow the existing code style
   - Add comments for complex logic
   - Test your changes thoroughly

4. **Commit your changes**
   ```bash
   git commit -m "Add: Description of your feature"
   ```

5. **Push to your fork**
   ```bash
   git push origin feature/your-feature-name
   ```

6. **Create a Pull Request**
   - Provide a clear description of your changes
   - Reference any related issues

### Areas for Contribution

- 🐛 Bug fixes
- ✨ New features
- 📚 Documentation improvements
- 🎨 UI/UX enhancements
- 🔧 Performance optimizations
- 🧪 Additional test cases
- 🌍 Support for more plant diseases

### Code Style

- Follow PEP 8 for Python code
- Use meaningful variable names
- Add docstrings for functions and classes
- Keep functions focused and modular

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 📞 Contact

### Project Maintainer
- **Email**: support@farmdetect.com
- **Phone**: (123) 456-7890
- **Website**: www.farmdetect.com

### Support

For questions, issues, or feature requests:
- Open an issue on [GitHub Issues](https://github.com/yourusername/Farm-Detect-Machine-Learning-App/issues)
- Contact us through the Contact page in the application
- Check the FAQs section for common questions

---

## 🙏 Acknowledgments

- **PlantVillage Dataset**: For providing the training data
- **Streamlit**: For the excellent web framework
- **TensorFlow/Keras**: For the deep learning capabilities
- **Open Source Community**: For inspiration and support

---

## 🔮 Future Enhancements

- [ ] Support for more plant species
- [ ] Mobile app version
- [ ] Real-time camera integration
- [ ] Multi-language support
- [ ] Export results as PDF
- [ ] Historical tracking of plant health
- [ ] Integration with weather data
- [ ] Community forum for farmers
- [ ] Expert consultation feature
- [ ] Offline mode support

---

<div align="center">

**Made with ❤️ for farmers and plant enthusiasts**

⭐ Star this repo if you find it helpful!

[⬆ Back to Top](#-farm-disease-detection-machine-learning-app)

</div>

