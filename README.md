Détection d'Objets avec YOLOv5 et OpenCV (C++)
Ce projet implémente une application de détection d'objets en temps réel utilisant le langage C++, le module DNN (Deep Neural Network) d'OpenCV et le modèle pré-entraîné YOLOv5.

🚀 Présentation du Projet
Réalisé dans le cadre d'un Travaux Pratique (TP), ce projet démontre la capacité à intégrer un réseau de neurones profond dans une application logicielle pour identifier et localiser des objets issus du dataset COCO 2017.

🏗️ Architecture du Modèle
Le réseau YOLOv5 est structuré en trois segments principaux :


Backbone (Colonne vertébrale) : Extraction des caractéristiques essentielles de l'image.


Neck (Cou) : Création de pyramides de caractéristiques pour fusionner les attributs à différentes échelles.


Dense Prediction (Prédiction) : Couches de sortie générant les détections finales.

🛠️ Détails Techniques
Le pipeline de traitement suit les étapes suivantes :


Prétraitement (Blob Conversion) : Redimensionnement de l'image en un blob de 640x640 pixels pour être compatible avec l'entrée du réseau.


Inférence : Propagation du blob à travers le réseau via la fonction forward().

Filtrage et Post-traitement :

Analyse de 25 200 boîtes englobantes générées par le réseau.


Seuillage de confiance : Élimination des détections ayant un score de probabilité trop faible.


Suppression des Non-Maxima (NMS) : Utilisation de NMSBoxes pour supprimer les rectangles redondants et ne conserver que la détection la plus précise pour chaque objet.

📦 Environnement Technique
Langage : C++


IDE : Visual Studio 2022 


Bibliothèque : OpenCV 4.9.0 (Module DNN) 


Modèle : yolov5n.onnx
