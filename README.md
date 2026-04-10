# Détection d'Objets avec YOLOv5 et OpenCV (C++)

Ce projet implémente une application de détection d'objets en temps réel utilisant le langage **C++**, le module **DNN (Deep Neural Network)** d'OpenCV et le modèle pré-entraîné **YOLOv5**.

## 🚀 Présentation du Projet
Réalisé dans le cadre d'un projet académique, ce dépôt démontre l'intégration d'un réseau de neurones profonds pour identifier les objets du dataset **COCO 2017**.

### 🏗️ Architecture du Modèle
Le réseau YOLOv5 est structuré en trois segments :
* **Backbone :** Extraction des caractéristiques de l'image.
* **Neck :** Fusion des attributs à différentes échelles.
* **Dense Prediction :** Génération des détections finales.

## 🛠️ Détails Techniques
Le pipeline suit ces étapes clés :

1. **Prétraitement :** Conversion de l'image en un **blob de 640x640**.
2. **Inférence :** Propagation via la fonction `forward()`.
3. **Filtrage (Post-traitement) :** * Analyse de **25 200 boîtes** potentielles.
    * **Seuillage de confiance** pour éliminer le bruit.
    * **NMS (Non-Maximum Suppression)** pour éviter les doublons sur un même objet.

## 📦 Environnement
* **Langage :** C++ / Visual Studio 2022
* **Bibliothèque :** OpenCV 4.9.0
* **Modèle :** YOLOv5n (ONNX)
