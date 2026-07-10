<img width="1277" height="880" alt="green" src="https://github.com/user-attachments/assets/ae28c790-6cce-4726-ae67-ab7a9a13167c" /># Synthetic-Forest-Animal-Detection-YOLO
Developed an AI-based wildlife detection system by generating synthetic forest images using Blender. Trained a YOLO object detection model on the annotated dataset to automatically detect animals in forest environments.
# 🌲 Synthetic Forest Dataset Generation & Animal Detection using YOLO

## 📖 Project Overview

Wildlife monitoring using drones has become an important approach for biodiversity conservation and ecological research. However, collecting real aerial wildlife datasets is expensive, time-consuming, and difficult because animals are often hidden by dense vegetation.

This project presents a synthetic dataset generation pipeline using **Blender** and **YOLO**. A realistic forest environment was designed in Blender by creating terrain, trees, vegetation, and placing multiple 3D animal models such as deer, bears, wolves, foxes, and tigers at different locations.

A virtual drone camera was used to capture aerial images from multiple heights, viewing angles, and lighting conditions. The generated images were then annotated and used to train a **YOLO object detection model** for automatic wildlife detection.

The project provides a scalable and cost-effective alternative to real-world data collection while supporting AI-based wildlife monitoring.

---

## 🎯 Objectives

- Generate a realistic synthetic forest environment using Blender.
- Simulate drone-based aerial image acquisition.
- Create a diverse wildlife dataset.
- Train a YOLO object detection model.
- Improve automated wildlife monitoring.

---

## 🛠️ Technologies Used

- Blender
- Python
- YOLO
- OpenCV
- NumPy

---

# 🏗️ Project Workflow

```
Forest Design
      │
      ▼
Create Terrain & Vegetation
      │
      ▼
Import 3D Animal Models
      │
      ▼
Place Animals at Random Positions
      │
      ▼
Configure Drone Camera
      │
      ▼
Capture Images from Multiple Heights
      │
      ▼
Generate Synthetic Dataset
      │
      ▼
Annotate Images
      │
      ▼
Train YOLO Model
      │
      ▼
Animal Detection
```

---

# ⚙️ Methodology

### 1️⃣ Forest Environment Generation

A realistic virtual forest was created in Blender using terrain models, trees, grass, shrubs, and natural textures to simulate a real forest ecosystem.

---

### 2️⃣ Animal Placement

Multiple 3D animal models were imported into the environment and positioned at different locations throughout the forest. Animals were placed under trees, between vegetation, and in open spaces to create realistic wildlife scenarios.

---

### 3️⃣ Drone Camera Simulation

A virtual camera was configured to behave like a drone flying over the forest.

Images were captured from:

- Different heights
- Multiple viewing angles
- Various camera positions

This produced aerial images similar to those captured by real UAVs.

---

### 4️⃣ Dataset Generation

Python scripting was used inside Blender to automate image generation.

The script automatically changed:

- Camera position
- Camera angle
- Animal locations
- Lighting conditions

This produced a diverse synthetic dataset.

---

### 5️⃣ YOLO Training

The generated images were annotated with bounding boxes and used to train a YOLO object detection model capable of identifying animals in aerial imagery.

---

# ✨ Features

- Realistic synthetic forest generation
- Multiple wildlife species
- Drone-view image simulation
- Automatic dataset generation
- Multiple camera viewpoints
- Different lighting conditions
- YOLO-based animal detection

---

# 📷 Project Images

## Forest Environment Created in Blender

![Forest Environment](images/forest_environment.png)

**Description**

A realistic forest scene designed in Blender containing terrain, trees, vegetation, and multiple wildlife models placed in different locations.

---

## Synthetic Forest Before Image Generation

![Synthetic Scene](images/synthetic_scene.png)

**Description**

Blender scene showing the placement of animals inside the synthetic forest before generating aerial images for the dataset.

---

## Dataset Generation Pipeline

```
Blender Forest
      ↓
Animal Placement
      ↓
Drone Camera
      ↓
Synthetic Images
      ↓
Annotation
      ↓
YOLO Training
      ↓
Animal Detection
```

---

# 📂 Applications

- Wildlife Monitoring
- Biodiversity Conservation
- Forest Surveillance
- Drone-based Inspection
- AI-assisted Environmental Monitoring

---

# 🚀 Future Improvements

- Add more wildlife species
- Simulate different weather conditions
- Improve rendering realism
- Increase dataset size
- Deploy the trained model on real drone imagery

---

# 👩‍💻 Author

**Marripalli Jahnavi**
