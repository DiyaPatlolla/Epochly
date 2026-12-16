# Quickstart & AASM ISR Exam Study Guide — NeuroEpoch

Welcome to **NeuroEpoch**! This open-source clinical study simulator is built to prepare pre-med students, Neurodiagnostics and Sleep Science (NDSS) learners, and sleep technologists for the **American Academy of Sleep Medicine (AASM) Inter-Scorer Reliability (ISR)** exam across all **4 scored ISR categories**: **Sleep Stage (S)**, **Arousals (A)**, **Periodic Limb Movements / PLMs (L)**, and **Respiratory Events (R)**.

*(Note: Every tracing in NeuroEpoch is algorithmically synthesized from AASM waveform morphology — zero real patient data or PHI.)*

---

## 1. Screen Layout & Two-Pass ISR Montage

Click **`Pass 1: Staging (7 Ch)` ↔ `Pass 2: Full ISR (11 Ch)`** to switch between the two clinical review passes taught in AASM ISR prep:

* **Pass 1 (Staging Focus — 7 Channels)**:
  * **Blue (EEG)**: Frontal `F4-M1`, Central `C4-M1`, Occipital `O2-M1`.
  * **Green (EOG)**: `L-EOG (E1-M2)` and `R-EOG (E2-M2)` (conjugate movements deflect in opposite directions).
  * **Pink (EMG)**: `Chin1-Chin2` submental muscle tone (highest in Wake, baseline atonia in REM).
  * **Orange (ECG)**: `ECG Lead II`.
* **Pass 2 (Full ISR Events — 11 Channels)** adds:
  * **Purple (`LAT/RAT EMG`)**: Anterior tibialis leg EMG (`±8 μV` threshold).
  * **Sky Blue (`Thermal / Nasal`)**: Oronasal airflow (`≥ 90%` drop = apnea; `≥ 30%` drop = hypopnea).
  * **Teal (`Thoracic Effort`)**: Respiratory effort belt distinguishing Obstructive, Central, and Mixed apneas.
  * **Rose (`SpO2 (%)`)**: Pulse oximetry to confirm `≥ 3%` desaturation for hypopneas.

---

## 2. Essential ISR Controls & Keyboard Shortcuts

| Shortcut / Button | Purpose | AASM ISR Convention |
| :--- | :--- | :--- |
| **`Space`** (`View: 30s / 120s Context`) | Switches between 1 epoch (`0–30s`) and 4 epochs (`-30s` to `+90s` with `Epoch N` boxed) | Required for **N2/REM Look-Back & Continuity**, **4-event PLM trains**, and **cross-epoch respiratory events**. |
| **`F`** (`Zero-Line (F)`) | Draws horizontal baseline + `±37.5 μV` (`75 μV` p-p) EEG & `±8 μV` Leg EMG bands | ISR convention: stop measuring an N3 slow wave as soon as it recrosses the **isoelectric zero line**. |
| **`📐 Digital Caliper`** | Click & drag on any trace to measure duration ($\Delta t$), amplitude ($\Delta V$), and frequency | Channel-aware grading for Spindles/K-complexes (`≥ 0.50 s`), REMs (`< 0.5 s`) vs SEMs (`> 0.5 s`), Arousals (`≥ 3 s`), LMs (`0.5–10 s`, `≥ 8 μV`), & Apneas (`≥ 10 s`). |
| **`1` – `5`** | Assign Sleep Stage (`W`, `N1`, `N2`, `N3`, `R`) | Majority rule (`> 50%` of the 30s epoch). |
| **`R`** (`↻ Regenerate`) | Synthesize a fresh randomized 120s multi-channel ISR scenario | Unlimited blinded practice across Stage Transitions, PLMs, & Respiratory events. |

---

## 3. High-Yield AASM ISR Scoring Rules Checklist

1. **Sleep Staging (`S`) & Frequency Bands**:
   * **EEG Bands**: SWA (`0.5–2.0 Hz`, `> 75 μV`), Delta (`0–3.99 Hz`), Theta (`4–7.99 Hz`), Alpha (`8–13 Hz`), Beta (`> 13 Hz`).
   * **Stage W → N1**: Alpha attenuates (`< 50%` in `O2-M1`) to LAMF theta (or `≥ 1 Hz` slower than Wake), with **SEMs (`> 0.5 s`)** and central **Vertex Sharp Waves (`< 0.5 s`)**.
   * **Stage N2**: Spindle (`11–16 Hz`) or K-complex **`≥ 0.50 s`** in first half of Epoch N **or last half of Epoch N-1** (no intervening arousal).
   * **Stage N3**: `≥ 20%` (`≥ 6.0 s`) frontal slow waves `> 75 μV` using zero-line termination. Persisting spindles/K-complexes stay **N3**.
   * **Stage R Continuity**: Continue **R** into epochs *without* REMs while LAMF + low Chin EMG persist. An arousal (+ EMG `≥ 1 s`) without SEMs or N2 features stays **R**.
2. **Arousals (`A`)**:
   * Abrupt EEG shift (not spindles) lasting **`≥ 3.0 s`** after **`≥ 10.0 s`** of stable sleep (`≥ 10 s` apart between arousals).
   * In **Stage R**, must also include a concurrent **Chin EMG increase `≥ 1.0 s`**.
3. **PLMs (`L`) — Strict ISR Rule**:
   * Leg burst `0.5–10.0 s` and `≥ 8 μV` above resting baseline (`16 μV` full band), **ONLY scored if part of a series of `≥ 4` consecutive LMs spaced `5–90 s` onset-to-onset**.
   * **Exclusions**: Never score during Stage W, or within **`0.5 s` before, during, or after** any respiratory event.
4. **Respiratory Events (`R`)**:
   * Duration **`≥ 10.0 s`** measured **nadir-to-baseline recovery**, scored in **every epoch the event touches**.
   * **Apnea (`≥ 90%` drop)**: *Obstructive* (effort), *Central* (no effort), *Mixed* (absent → resumed effort).
   * **Hypopnea (`≥ 30%` drop)**: Paired with `≥ 3% SpO2` desaturation or arousal.

---

## 4. Built-In 8-Step Gated Study Tutorial & Lab QA (`ISR`)

* Click **`🎓 Study Tutorial`** (auto-launches on visit) to walk hands-on through all 8 interactive ISR drills before advancing (`Lab QA (ISR)` tab included).
* Click **`Lab QA (ISR)`** to inspect monthly facility Quality Assurance metrics: **Cohen's Kappa ($\kappa = 0.884$)** and the **$5 \times 5$ Confusion Matrix** against Medical Director Gold Standard consensus.
* Click **`📖 AASM Manual`** anytime for the quick-reference ISR board table.
