# Autoencoders-based Adversarial Perturbations Detection System

A comprehensive web application that uses autoencoders and machine learning to detect adversarial perturbations in image datasets. The system provides both single image analysis and batch processing capabilities with a modern React frontend and FastAPI backend.

## 🚀 Features

* **Single Image Analysis**: Upload individual images (PNG, JPG, JPEG) for anomaly detection
* **Batch Processing**: Upload ZIP files containing multiple images for bulk analysis
* **User Authentication**: Secure login/registration system with JWT tokens
* **Real-time Results**: Get reconstruction error scores and anomaly detection results
* **Download Results**: Download reconstructed datasets as ZIP files
* **Modern UI**: Responsive React frontend with Tailwind CSS
* **RESTful API**: FastAPI backend with comprehensive endpoints

## 🏗️ Architecture

### Frontend (React + Vite)

* **Framework**: React 18 with React Router
* **Styling**: Tailwind CSS for modern, responsive design
* **Build Tool**: Vite for fast development and building
* **Pages**: Landing, Sign In, Sign Up, Home, About

### Backend (FastAPI + Python)

* **Framework**: FastAPI for high-performance API
* **Database**: MySQL for user management
* **Authentication**: JWT-based token authentication
* **ML Model**: TensorFlow/Keras autoencoder model
* **Image Processing**: OpenCV and PIL for image manipulation

## 🛠️ Technology Stack

### Frontend

* React 18.3.1
* React Router DOM 6.27.0
* Tailwind CSS 3.4.15
* Vite 5.4.10

### Backend

* FastAPI 0.115.4
* TensorFlow 2.18.0
* Keras 3.5.0
* OpenCV 4.10.0.84
* MySQL Connector
* JWT Authentication
* Python 3.11+

## 📦 Installation

### Prerequisites

* Node.js (v16 or higher)
* Python 3.11+
* MySQL database
* Git

### Backend Setup

1. **Navigate to server directory**

   ```bash
   cd server
   ```

2. **Create virtual environment**

   ```bash
   python -m venv venv
   # On Windows
   venv\Scripts\activate
   # On macOS/Linux
   source venv/bin/activate
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables**
   Create a `.env` file in the server directory:

   ```env
   DB_HOST=localhost
   DB_PORT=3306
   DB_USER=your_username
   DB_PASSWORD=your_password
   DATABASE=your_database_name
   JWT_SECRET=your_jwt_secret_key
   ```

5. **Initialize database**

   ```bash
   python initDB.py
   ```

6. **Start the server**

   ```bash
   uvicorn main:app --reload --host 0.0.0.0 --port 8000
   ```

### Frontend Setup

1. **Navigate to client directory**

   ```bash
   cd client
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Start development server**

   ```bash
   npm run dev
   ```

## 🚀 Usage

### Starting the Application

1. **Start the backend server** (Terminal 1)

   ```bash
   cd server
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   uvicorn main:app --reload --host 0.0.0.0 --port 8000
   ```

2. **Start the frontend** (Terminal 2)

   ```bash
   cd client
   npm run dev
   ```

3. **Access the application**

   * Frontend: [http://localhost:5173](http://localhost:5173)
   * Backend API: [http://localhost:8000](http://localhost:8000)
   * API Documentation: [http://localhost:8000/docs](http://localhost:8000/docs)

### Using the Application

1. **Register/Login**: Create an account or sign in
2. **Upload Images**:

   * Single image: Upload PNG, JPG, or JPEG files
   * Batch processing: Upload ZIP files containing multiple images
3. **View Results**: Get reconstruction error scores and anomaly detection results
4. **Download Results**: Download reconstructed datasets as ZIP files

## 🔧 API Endpoints

### Authentication

* `POST /login` - User login
* `POST /register` - User registration

### Model Processing

* `POST /model` - Process images for anomaly detection

  * Supports single images (PNG, JPG, JPEG)
  * Supports ZIP files for batch processing
  * Returns reconstruction error and anomaly status

## 🧠 Machine Learning Model

The system uses a pre-trained autoencoder model (`test.keras`) that:

* Processes 32x32 grayscale images
* Uses SSIM (Structural Similarity Index) loss function
* Calculates reconstruction error to detect anomalies
* Threshold: Reconstruction error > 0.2 indicates anomaly

### Model Features

* **Input**: 32x32 grayscale images
* **Architecture**: Convolutional Autoencoder
* **Loss Function**: SSIM Loss for better image quality assessment
* **Output**: Reconstructed images and anomaly scores

## 📁 Project Structure

```
├── client/                 # React frontend
│   ├── src/
│   │   ├── pages/         # React components
│   │   ├── App.jsx        # Main app component
│   │   └── main.jsx       # Entry point
│   ├── package.json       # Frontend dependencies
│   └── vite.config.js     # Vite configuration
├── server/                # FastAPI backend
│   ├── main.py           # Main FastAPI application
│   ├── auth.py           # JWT authentication
│   ├── crud.py           # Database operations
│   ├── database.py       # Database connection
│   ├── initDB.py         # Database initialization
│   ├── requirements.txt  # Python dependencies
│   ├── test.keras        # Pre-trained model
│   └── test/             # Test images directory
└── README.md             # This file
```

## 🔒 Security Features

* JWT-based authentication
* CORS middleware for secure cross-origin requests
* Input validation and file type checking
* Secure password handling

## 🎯 Use Cases

* **Cybersecurity**: Detect adversarial attacks on image datasets
* **Quality Assurance**: Identify anomalous images in datasets
* **Research**: Study adversarial perturbations in machine learning
* **Data Validation**: Ensure dataset integrity

---

## ⚠️ Important Note

This project requires **significant computational resources** to run the machine learning model efficiently. Ensure your system has adequate **RAM, GPU (optional but recommended), and processing power** for optimal performance.
