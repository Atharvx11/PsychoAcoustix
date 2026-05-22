# PsychoAcoustix: Music Feature Analytics & Psychological Profiling Engine 🎵🧠

PsychoAcoustix is a data science and predictive analytics system that maps physical audio features from Spotify track data into psychological profiles, cognitive arousal spectrums, and emotional vectors. 

By evaluating properties like valence, tempo, and danceability, this project bridges the gap between raw musical signals and human behavioral responses.

## 🚀 Core Research & Methodologies

*   **Arousal-Valence Psychological Modeling:** Segmenting tracks into emotional quadrants (*Angry/Tense*, *Excited/Euphoric*, *Sad/Calm*, *Peaceful/Happy*).
*   **Unsupervised Profile Clustering:** Employing Scikit-Learn's `KMeans` to discover 4 distinct, latent listening archetypes across 8 behavioral musical features.
*   **Dimensionality Reduction:** Implementing Principal Component Analysis (`PCA`) to map multi-dimensional acoustic traits into visualizable 2D spaces.
*   **Genre Engineering:** Ranking track metadata across custom formulas like the *Adrenaline Score* and *Calmness Affinity Coefficients*.

## 📊 Feature Matrix & Cognitive Mapping

| Feature | Data Context | Psychological Vector |
| :--- | :--- | :--- |
| **Valence** | Continuous (0.0 to 1.0) | Emotional Positivity / Hedonic Tone |
| **Energy** | Continuous (0.0 to 1.0) | Neuro-Psychological Arousal & Intensity |
| **Tempo** | Beats Per Minute (BPM) | Biological Synchronization / Target Heart Rate Match |
| **Danceability** | Structural Regularity | Motor Cortex Activation & Groove Tendency |

---

## 🛠️ Codebase Architecture & Execution Flow

### Prerequisites
Ensure your local Python environment satisfies these dependencies:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy
