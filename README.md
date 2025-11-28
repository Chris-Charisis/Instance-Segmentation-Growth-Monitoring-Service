# Instance Segmentation Growth Monitoring Service

An end-to-end Computer Vision pipeline designed for **Precision Agriculture**. This service utilizes state-of-the-art **Instance Segmentation** to detect, segment, and track the growth of oyster mushrooms (*Pleurotus ostreatus*) in real-world farm settings.

The system calculates growth curves based on pixel-wise mask change over times and provides data-driven insights via a RESTful API.

> **Based on the publication:** [A novel Mask R-CNN-based tracking pipeline for oyster mushroom cluster growth monitoring in time-lapse image datasets](https://doi.org/10.1016/j.compag.2025.110590)

## 📋 Table of Contents

1. [Project Overview](#🔭-Project-Overview)
2. [Key Features](#🌟-Key-Features)
3. [System Architecture](#🏗-System-Architecture)
4. [Tech Stack](#🛠-Tech-Stack)
5. [Installation & Local Setup](#💻-Installation-&-Local-Setup)
6. [Configuration & Environment Variables](#⚙-Configuration-&-Environment-Variables)
7. [API Reference & Usage](#📡-API-Reference-&-Usage)
8. [Deployment (CI/CD)](#🚀-Deployment-(CI/CD))
9. [Outputs & Results](#📊-Outputs-&-Results)
10. [Citation](#📝-Citation)

## 🔭 Project Overview

Automating the monitoring of crop growth requires robust vision systems capable of handling complex farm environments (lighting changes, occlusion, and overlapping instances). This project tackles that problem by implementing a Deep Learning pipeline wrapped in a **FastAPI** service.

The application allows users to submit image URLs, processes them to extract instance masks, correlates these instances with previous timestamps (tracking), and returns visual and numerical growth metrics.



![figure_25](/home/christos/OneDrive/Christos OneDrive/PhD/My_PhD_Papers/5_Timelapse_growth_monitoring/paper/3rd_submission/figure_25.png)

## 🌟 Key Features

- **Instance Segmentation:** Precise pixel-level detection of individual mushroom clusters.
- **Temporal Tracking:** IDs are maintained across time steps to generate individual growth curves.
- **Dual Deployment Modes:**
  - **Local Mode:** Returns a ZIP file containing visualizations and CSV data for immediate analysis.
  - **Cloud Mode (Digital Ocean):** Designed for production; saves artifacts to DO Spaces (S3 compatible) and returns JSON download links.
- **Automated CI/CD:** Integrated with GitHub Actions for automatic deployment to Digital Ocean App Platform.
- **RESTful API:** Lightweight, asynchronous endpoints built with FastAPI.

## 🏗 System Architecture

The pipeline follows a micro-service pattern packaged via Docker.

1. **Input:** API receives an image URL.
2. **Preprocessing:** Image normalization and resizing.
3. **Inference:** Deep Learning model generates masks and bounding boxes.
4. **Tracking Logic:** Custom mask-based algorithm associates current detections with previous timesteps.
5. **Analytics:** Calculation of surface area growth over time relative to real size.
6. **Output:** Generation of images with predictions, growth curves and growth CSVs.

## 🛠 Tech Stack

- **ML & Vision:** PyTorch, OpenCV, MMDetection, NumPy.
- **Backend:** FastAPI, Uvicorn.
- **Containerization:** Docker.
- **Cloud & DevOps:** Digital Ocean (App Platform & Spaces), GitHub Actions.
- **Version Control:** Git.

## 💻 Installation & Local Setup

To run the service locally for development or testing:

### Prerequisites

- Docker installed on your machine.
- Git.

### Steps

1. **Clone the repository:**

   ```
   git clone [https://github.com/Chris-Charisis/Instance-Segmentation-Growth-Monitoring-Service.git](https://github.com/Chris-Charisis/Instance-Segmentation-Growth-Monitoring-Service.git)
   cd Instance-Segmentation-Growth-Monitoring-Service
   ```

2. **Create a `.env` file:** Create a file named `.env` in the root directory bases on `example.env` (see [Configuration](https://www.google.com/search?q=%23-configuration--environment-variables) for details).

3. **Build and Run with Docker:**

   ```
   docker build -t mushroom-growth-monitor .
   docker run -p 8080:8080 --env-file .env mushroom-growth-monitor
   ```

The API will be available at `http://localhost:8080`.

## ⚙ Configuration & Environment Variables

The application behavior is controlled via environment variables.

### Common Variables

| Variable                 | Description                                                | Default |
| ------------------------ | ---------------------------------------------------------- | ------- |
| `APP_DIGITAL_OCEAN_MODE` | Set to `false` for local use, `true` for cloud deployment. | `false` |
| `RESET_TOKEN`            | A secret token required to reset the tracking history.     | N/A     |

### Digital Ocean Specific (Required if Mode = `true`)

If deploying to Digital Ocean, you must configure the Object Storage (Spaces) credentials to allow the API to save prediction images.

| Variable         | Description                      |
| ---------------- | -------------------------------- |
| `DO_ACCESS_KEY`  | Access Key for DO Spaces.        |
| `DO_SECRET_KEY`  | Secret Key for DO Spaces.        |
| `DO_REGION`      | Region (e.g., `nyc3`, `fra1`).   |
| `DO_BUCKET_NAME` | The name of your storage bucket. |

## 📡 API Reference & Usage

### 1. Process Image

Analyzes a new image from the farm stream.

- **Endpoint:** `/process_image/`
- **Method:** `POST`
- **Parameters:** `url` (Form data) - Direct URL to the image (supported: .png, .jpg).

**Example:**

```
curl -X POST http://localhost:8080/process_image/ \
     -F url="[https://example.com/farm_camera/snapshot_01.jpg](https://example.com/farm_camera/snapshot_01.jpg)"
```

### 2. Reset Tracking

Clears the current tracking memory. Useful when a harvest occurs or a new growing cycle begins.

- **Endpoint:** `/reset/`
- **Method:** `POST`
- **Parameters:** `token` (Form data) - Must match the `RESET_TOKEN` env var.

**Example:**

```
curl -X POST http://localhost:8080/reset/ \
     -F token="YOUR_SECRET_TOKEN"
```

## 🚀 Deployment (CI/CD)

This repository includes a **GitHub Actions** workflow designed to automate deployment.

1. **Trigger:** Pushing to the `main` branch triggers the action.
2. **Build:** The Docker image is built.
3. **Push:** The image is pushed to the Digital Ocean Container Registry.
4. **Deploy:** The Digital Ocean App Platform pulls the new image and updates the running service.

*Ensure your GitHub Secrets are configured with your Digital Ocean credentials (`DO_ACCESS_TOKEN`, etc.) for this pipeline to function.*

## 📊 Outputs & Results

The output format changes based on the deployment mode to optimize for the environment.

### Local Mode (`APP_DIGITAL_OCEAN_MODE=false`)

**Response:** `application/zip` The API returns a downloadable ZIP file containing:

1. **Prediction Image:** The input image with segmentation masks overlayed.
2. **Growth Curve Plot:** A graph showing the growth trajectory up to the current timestep.
3. **Data CSV:** Raw numerical data of the growth metrics.

### Cloud Mode (`APP_DIGITAL_OCEAN_MODE=true`)

**Response:** `application/json` To keep the API stateless and efficient in the cloud, images are uploaded to Object Storage.

```
{
  "prediction_image_url": "https://your-bucket.region.digitaloceanspaces.com/predictions_123.jpg",
  "growth_curves_url": "https://your-bucket.region.digitaloceanspaces.com/curves_123.jpg",
  "growth_csv_url": "https://your-bucket.region.digitaloceanspaces.com/growth_123.csv"
}
```

## 📝 Citation

If you use this work or the underlying methodology, please cite the following publication:

```
@article{charisis2025instance,
  title={Instance Segmentation Growth Monitoring Service},
  author={Charisis, Chris and [Other Authors]},
  journal={Computers and Electronics in Agriculture},
  year={2025},
  doi={10.1016/j.compag.2025.110590}
}
```
