# 📊 Mobile Price Classification Dataset

🔗 **Kaggle Dataset:**  
https://www.kaggle.com/datasets/iabhishekofficial/mobile-price-classification

---

## 🧠 Overview

The **Mobile Price Classification** dataset is designed for **multi-class machine learning classification**.  
The goal is to predict the **price range category** of a mobile phone based on its hardware specifications and features. :contentReference[oaicite:0]{index=0}

---

## 📦 Dataset Structure

- The dataset is typically provided in **two files**:
  - `train.csv` — includes both features and the target **price_range** label
  - `test.csv` — same features but without the target label (used for evaluation) :contentReference[oaicite:1]{index=1}

- The **train data** contains **about 2000 samples** with 21 columns, while the **test data** has 1000 rows. :contentReference[oaicite:2]{index=2}

---

## 🧾 Feature Description

The dataset includes the following **mobile phone specifications**:

| Feature | Description |
|---------|-------------|
| `battery_power` | Total energy battery can store (mAh) |
| `blue` | Bluetooth support (1 = Yes, 0 = No) |
| `clock_speed` | CPU clock speed |
| `dual_sim` | Dual SIM support (1 = Yes, 0 = No) |
| `fc` | Front camera mega pixels |
| `four_g` | 4G support (1 = Yes, 0 = No) |
| `int_memory` | Internal memory (GB) |
| `m_dep` | Mobile depth (cm) |
| `mobile_wt` | Mobile weight |
| `n_cores` | Number of processor cores |
| `pc` | Primary camera mega pixels |
| `px_height` | Screen pixel resolution height |
| `px_width` | Screen pixel resolution width |
| `ram` | Random Access Memory (MB) |
| `sc_h` | Screen height (cm) |
| `sc_w` | Screen width (cm) |
| `talk_time` | Maximum talk time (hours) |
| `three_g` | 3G support (1 = Yes, 0 = No) |
| `touch_screen` | Touch screen support (1 = Yes, 0 = No) |
| `wifi` | WiFi support (1 = Yes, 0 = No) |
| `price_range` | **Target label** (0–3) indicating price category |  
_(0 = low cost, 1 = medium, 2 = high, 3 = very high)_ :contentReference[oaicite:3]{index=3}

---

## 🎯 Target Variable

- **`price_range`** is the label to be predicted.
  - **0** → Low cost
  - **1** → Medium cost
  - **2** → High cost
  - **3** → Very high cost :contentReference[oaicite:4]{index=4}

