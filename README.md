#  Image Denoising with Convolutional Autoencoder

##  Description

Ce projet implémente un **auto-encodeur convolutionnel** pour le débruitage d’images sur le dataset **Fashion-MNIST**.

Le modèle apprend à reconstruire des images propres à partir d’images bruitées (bruit gaussien, sel-poivre, combiné).

---

##  Objectifs

* Implémenter un denoising autoencoder
* Comparer différents types de bruit
* Évaluer les performances avec MSE, PSNR, SSIM
* Analyser la robustesse du modèle
* Visualiser l’espace latent avec t-SNE

---

##  Dataset

* Fashion-MNIST (images 28x28 en niveaux de gris)

---

##  Architecture

* Encodeur convolutionnel
* Bottleneck (compression)
* Décodeur avec skip connections (type U-Net)

---

##  Résultats

###  Exemple de débruitage

![Denoising](outputs/denoising_results.png)

###  Courbes d’entraînement

![Training](outputs/training_curves.png)

###  Robustesse

![Robustness](outputs/robustness_analysis.png)

---

##  Métriques utilisées

* MSE (Mean Squared Error)
* PSNR (Peak Signal-to-Noise Ratio)
* SSIM (Structural Similarity Index)

---

##  Analyse

* Bonne reconstruction pour bruit modéré
* Dégradation des performances avec bruit élevé
* Représentations latentes structurées (t-SNE)

---

##  Installation

```bash
pip install -r requirements.txt
```

---

##  Exécution

```bash
jupyter notebook main.ipynb
```

---

##  Améliorations possibles

* Variational Autoencoder (VAE)
* Loss perceptuelle
* Dataset plus complexe (CIFAR-10)
