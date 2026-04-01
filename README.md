# 🧠 Meta-Learning Few-Shot Image Classifier

> Final Year B.E./B.Tech Project — Artificial Intelligence & Machine Learning

A web-based interactive demo of **Meta-Learning for Few-Shot Image Classification** using Prototypical Networks and Claude Vision AI. Classify images from just a few examples per class — no retraining required.

---

## 🚀 Live Demo

Deploy to GitHub Pages in 2 minutes — see [Deployment](#deployment) below.

---

## ✨ Features

- 🖼️ **Pre-loaded dataset** — 10 categories (Cat, Dog, Car, Flower, Bird, Food, Mountain, Ocean, House, Airplane) with 20 images each via Unsplash
- 🔬 **N-way K-shot classification** — select any subset of classes to form your episode
- 🤖 **Real AI inference** — powered by Claude Vision (Prototypical Network simulation)
- 📊 **Class probability bars** — softmax scores for all classes
- 🧠 **AI reasoning** — natural language explanation of the prediction
- 📁 **Custom classes** — upload your own images and class names
- 📈 **Metrics tab** — benchmark comparisons (miniImageNet)
- 🕑 **History** — logs all inferences in the session
- 📖 **About tab** — explains meta-learning, prototypical networks, key papers

---

## 🧠 How It Works

```
Support Set (N classes × K images)
         ↓
   Feature Encoder f_θ (ResNet-12)
         ↓
   Class Prototypes  cₖ = mean(embeddings)
         ↓
   Query Image → Embedding
         ↓
   Cosine Distance to each prototype
         ↓
   Softmax → Class Probabilities
```

**Algorithm**: Prototypical Networks (Snell et al., NeurIPS 2017)  
**Backbone**: ResNet-12 / Conv-4 / ViT-Small (selectable)  
**Distance**: Cosine / Euclidean / Manhattan (selectable)  
**AI Engine**: Claude Vision API (claude-sonnet-4-20250514)

---

## 📁 Project Structure

```
fewshot-classifier/
├── index.html          ← Complete single-file app (open this!)
└── README.md           ← This file
```

Everything is in `index.html` — no build step, no npm, no server needed.

---

## 🖥️ Running Locally

Just open `index.html` in any modern browser:

```bash
# Option 1: Double-click index.html

# Option 2: Use VS Code Live Server extension

# Option 3: Python HTTP server
python -m http.server 8000
# Then open http://localhost:8000
```

---

## 🌐 Deployment

### GitHub Pages (Recommended — Free Hosting)

1. **Create a new GitHub repository** (e.g., `few-shot-classifier`)

2. **Upload files**:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Few-Shot Classifier"
   git remote add origin https://github.com/YOUR_USERNAME/few-shot-classifier.git
   git push -u origin main
   ```

3. **Enable GitHub Pages**:
   - Go to your repo → **Settings** → **Pages**
   - Source: **Deploy from a branch**
   - Branch: `main` / `(root)`
   - Click **Save**

4. **Your live URL**: `https://YOUR_USERNAME.github.io/few-shot-classifier/`

> ⏱️ Takes ~2 minutes to go live after saving.

### Netlify (Alternative — Even Easier)

1. Go to [netlify.com](https://netlify.com) → Sign up free
2. Drag and drop the `fewshot-classifier/` folder onto the Netlify dashboard
3. Get instant live URL like `https://random-name.netlify.app`

---

## 📖 How to Demo (For Professor Presentation)

### Step 1 — Select Support Classes
- Click on 3–5 class names (e.g., Cat, Dog, Bird)
- The selected classes glow blue — these form your **N-way support set**
- Browse the 20 pre-loaded images per class in the grid

### Step 2 — Upload Query Image
- Drag any image into the **Query Image** panel
- You can use Google Images to save a cat/dog/car photo
- Or test with a pre-loaded Unsplash URL

### Step 3 — Run Classification
- Click **🔬 Run Classification**
- Watch the probability bars animate
- See the predicted class + confidence + AI reasoning

### Tabs to Walk Through
| Tab | What to Show |
|-----|-------------|
| 🔬 Classify | Live demo — the main event |
| 📊 Metrics | Benchmark accuracy comparisons |
| 🕑 History | Log of all your inferences |
| 📖 About | Explain the algorithm to professors |

---

## 📚 Key References

| Paper | Venue | Link |
|-------|-------|------|
| Prototypical Networks for Few-shot Learning | NeurIPS 2017 | [arxiv](https://arxiv.org/abs/1703.05175) |
| Model-Agnostic Meta-Learning (MAML) | ICML 2017 | [arxiv](https://arxiv.org/abs/1703.03400) |
| Matching Networks for One Shot Learning | NeurIPS 2016 | [arxiv](https://arxiv.org/abs/1606.04080) |
| FEAT: Few-Shot Embedding Adaptation | CVPR 2020 | [arxiv](https://arxiv.org/abs/1812.03664) |

---

## 🎓 Project Details

- **Topic**: Meta-Learning for Few-Shot Image Classification
- **Algorithm**: Prototypical Networks
- **Dataset**: miniImageNet-style (10 classes, 20 images/class via Unsplash)
- **Backend**: Claude Vision API (no local GPU required)
- **Frontend**: Vanilla HTML/CSS/JS (no frameworks)
- **Deployment**: GitHub Pages / Netlify

---

## 🙏 Credits

- [Unsplash](https://unsplash.com) — free high-quality images
- [Anthropic Claude](https://anthropic.com) — vision AI inference
- Snell et al. (2017) — Prototypical Networks paper
