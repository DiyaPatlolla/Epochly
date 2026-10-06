# Quickstart User Guide: How to Use NeuroEpoch 🧠💤
### *A 1-Page Field Manual for First-Time Scorers & Students*

Welcome to **NeuroEpoch**! This web platform simulates the diagnostic workstation used by clinical sleep technologists and neurologists to analyze overnight sleep studies (Polysomnography).

Whether you have never seen a brain wave before or are studying for clinical board exams, follow this quick guide to start scoring within 60 seconds.

---

## 1. What You Are Looking At (The Screen Layout)

When you open the app, you see a **30-second continuous recording** (an **epoch**) divided by vertical dashed gridlines (every 1 second):

* **Top 3 Channels (Blue - EEG)**: Brain waves from Frontal ($F_4$), Central ($C_4$), and Occipital ($O_2$) scalp electrodes.
* **Middle 2 Channels (Green - EOG)**: Eye movements ($E_1$ and $E_2$) tracking slow rolling or rapid eye saccades.
* **Lower Channel (Pink - EMG)**: Submental chin muscle tightness (high when awake, flatlined when dreaming in REM).
* **Bottom Channel (Orange - ECG)**: Heart rhythm (Lead II).

---

## 2. The 3-Step Scoring Workflow

### Step 1: Scan for Key Visual Signatures
Look at the channels and ask:
1. *Is the chin muscle line (pink) thick and noisy (awake), or almost completely flat (REM)?*
2. *Do the occipital brain waves (O2-M1) look like a steady, rhythmic ripple (Alpha / Wake)?*
3. *Do you see tight "football-shaped" bursts or giant sharp deflections (Spindles / K-Complexes in N2)?*
4. *Are there massive, tall rolling waves taking up over a fifth of the page (Slow Waves in N3)?*

### Step 2: Use the Digital Caliper (The Pro Diagnostic Ruler)
Human eyes can be deceived. When you see a wave:
1. Click **`[ 📐 Digital Caliper: OFF ]`** at the top right to turn it **ON**.
2. **Click and drag** a box across any suspicious wave.
3. Check the real-time readout in the top-right card:
   * **Duration ($\Delta t$)**: Confirms if the wave lasts **$\ge 0.50\text{ seconds}$** (required for Sleep Spindles and K-complexes).
   * **Amplitude ($\Delta V$)**: Confirms if the wave is taller than **$> 75\ \mu\text{V}$** (required for Stage N3 Slow Wave Sleep).

> 💡 **Tip**: If you are stuck, click **`[ Show Waveform Markers ]`** to overlay golden clinical highlight boxes directly onto the target waves!

### Step 3: Assign a Stage
Click one of the 5 stage buttons or press keys **`1`** through **`5`** on your keyboard:

| Key | Stage | What to Look For |
| :---: | :--- | :--- |
| **`[1]`** | **Stage W (Wake)** | Steady 8–13 Hz ripples (Alpha) on $O_2\text{-}M_1$, blinking eyes, high pink muscle tone. |
| **`[2]`** | **Stage N1 (Light Sleep)** | Alpha disappears into gentle drifting waves (theta), slow rolling eyes on green traces. |
| **`[3]`** | **Stage N2 (Core Sleep)** | Spot at least one tight 12–14 Hz **Sleep Spindle** or sharp **K-Complex** ($\ge 0.5\text{ s}$). |
| **`[4]`** | **Stage N3 (Deep Sleep)** | Giant, slow Delta waves ($> 75\ \mu\text{V}$) covering at least $20\%$ of the screen ($\ge 6\text{ s}$). |
| **`[5]`** | **Stage REM (Dreaming)** | Flatlined chin EMG line (atonia) + sharp rapid eye blinks on green traces + sawtooth waves. |

---

## 3. Instant Feedback & Building Your Hypnogram

* **Diagnostic Feedback**: Immediately after scoring, a green/red box will appear explaining why your diagnosis was correct or incorrect, citing official **AASM Clinical Rules**.
* **Live Hypnogram**: Look at the bottom card! As you score each epoch, a blue staircase line will assemble, showing the patient's full sleep architecture cycle. Watch your **Sleep Efficiency %** and **Total Sleep Time (TST)** update in real time.
* **Navigate**: Press the **Left/Right Arrow keys** (`◀` / `▶`) or click **Next Epoch** to advance through the patient's study.

---

## 4. Explore Other Tabs

* **Lab QA & Inter-Scorer (ISR) Tab**: Discover how hospital sleep center directors run monthly quality assurance audits. Click **"Run Simulated Laboratory Audit"** to view Cohen's Kappa ($\kappa$) and the $5 \times 5$ diagnostic confusion matrix.
* **10-20 Scalp & Montages Tab**: Click on any of the 10-20 electrode dots on the 2D head model to see what lobe of the brain it measures and learn how neurologists pinpoint seizure origins using **Phase Reversals**.
* **AASM Manual Button**: Click anytime in the top bar for a handy digital pocket manual of all scoring criteria.
