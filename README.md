# ⚡ Local-AI-Playground 🎪

*Un laboratoire d'expérimentation 100 % local, hors-ligne et ultra-rapide pour exécuter et hacker des modèles d'IA directement dans le navigateur via WebGPU.*

Créé par **@thestrangemonster** & **Antigravity**, construit sur les fondations exceptionnelles de l'écosystème Hugging Face & Google.

---

## 🙏 Remerciements & Crédits d'origine
Ce projet est une évolution locale et autonome qui s'appuie sur le travail monumental et pionnier des équipes et créateurs suivants :
- **Joshua Lochner (@Xenova)** & l'équipe **Hugging Face / Transformers.js** pour l'implémentation de référence WebGPU dans le navigateur, les shaders mathématiques et l'architecture Fable.
- **L'équipe Google DeepMind & Gemma** pour l'entraînement et la mise à disposition libre du modèle **Gemma-4 E2B QAT Mobile**, taillé sur mesure pour l'inférence sur appareil (*on-device*).
- **La communauté open-source Hugging Face** pour l'inspiration et l'accessibilité des technologies WebGPU.

---

## 🔥 Fonctionnalités & Performances
- **100 % Local & Hors Ligne :** Aucune donnée envoyée sur Internet. Respect absolu de la vie privée et du RGPD.
- **Zéro dépendance lourde :** Un simple serveur Python autonome ([`serve.py`](./serve.py)) utilisant uniquement la bibliothèque standard.
- **Accélération WebGPU native :** 
  - **~136 tokens/seconde** mesurés sur Apple Silicon M2 (grâce à la mémoire unifiée).
  - Compatible universellement sur PC Windows / Linux (Nvidia RTX / AMD via DirectX 12 & Vulkan).
- **Support HTTP Range dédié :** Résolution native des crashs de mémoire V8/Brave (`Array buffer allocation failed`) grâce à la gestion sur-mesure des requêtes `206 Partial Content`.

---

## 🛠️ Installation & Démarrage rapide

### 1. Cloner le projet
```bash
git clone git@github.com:thestrangemonster/Local-AI-Playground.git
cd Local-AI-Playground
```

### 2. Télécharger les poids du modèle (~2.5 Go)
Pour préserver la légèreté du dépôt Git, les gros fichiers du modèle sont protégés par le `.gitignore`. Téléchargez les poids de **Gemma-4 E2B QAT Mobile** directement dans le dossier `models/` :

```bash
mkdir -p models/gemma-4-E2B-it-qat-mobile-transformers
cd models/gemma-4-E2B-it-qat-mobile-transformers

# Téléchargement du modèle (2.46 Go) et du tokenizer (32 Mo) :
curl -L -o model.safetensors https://huggingface.co/google/gemma-4-E2B-it-qat-mobile-transformers/resolve/main/model.safetensors
curl -L -o tokenizer.json https://huggingface.co/google/gemma-4-E2B-it-qat-mobile-transformers/resolve/main/tokenizer.json
curl -L -o config.json https://huggingface.co/google/gemma-4-E2B-it-qat-mobile-transformers/resolve/main/config.json
curl -L -o tokenizer_config.json https://huggingface.co/google/gemma-4-E2B-it-qat-mobile-transformers/resolve/main/tokenizer_config.json
cd ../..
```
*(Alternative : si vous avez `git-lfs` installé, vous pouvez cloner le dépôt d'origine directement dans `models/`).*

### 3. Lancer le serveur local
Notre script `serve.py` inclut le support CORS et les en-têtes `Accept-Ranges: bytes` indispensables au streaming des poids dans WebGPU :

```bash
python3 serve.py
```

### 4. Ouvrir l'application
Rendez-vous sur 👉 **http://localhost:8000** depuis un navigateur compatible WebGPU (**Brave**, **Google Chrome**, **Microsoft Edge**, ou **Safari**). Cliquez sur **"Load model"** et profitez de la vitesse !

---

## 🏎️ Astuces d'optimisation maximale (Brave / Chrome)
Pour débloquer toute la puissance matérielle (shaders accélérés et matrices FP16 sur Apple Silicon ou RTX) :
1. Allez sur `brave://flags` (ou `chrome://flags`).
2. Passez sur **Enabled** les options suivantes :
   - `#enable-experimental-web-platform-features`
   - `#enable-webgpu-developer-features`
   - `#enable-unsafe-webgpu`
3. Relancez le navigateur.

---

## 📜 Licence & Crédits
Code open-source adapté de l'écosystème Transformers.js / WebGPU. Modèle **Gemma-4 E2B** régi par les conditions d'utilisation Google Gemma.
