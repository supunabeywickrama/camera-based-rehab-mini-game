# 🖐️ FingerFlex Runner  
*A lightweight, camera-based rehab mini-game that turns finger movement into real-time gameplay.*

---
<img width="1377" height="822" alt="image" src="https://github.com/user-attachments/assets/32f99938-28b6-40d0-81e8-407e72eda0bb" />

---
<img width="1378" height="813" alt="image" src="https://github.com/user-attachments/assets/939352ff-6af4-417d-9cce-ef214599a041" />

---

## 🧠 What It Is

**FingerFlex Runner** is a fun and adaptive **rehabilitation mini-game** that converts **individual finger control** into simple, motivating actions in a running game.  
It uses **MediaPipe** for hand tracking, calibrates each finger’s range (0% → 100%), and maps them to in-game controls.

---

## ⚙️ How It Works (Flow)

1. **Show your hand** to the webcam (mirrored like a selfie).  
2. **Calibrate** (once per hand, or anytime you press `C`):  

   For each finger in order (**Thumb → Index → Middle → Ring → Pinky**):
   - Hold **0% pose** (relaxed/straight) → press `SPACE` to capture  
   - Hold **100% pose** (fully flexed/closed) → press `SPACE` to capture  

3. Calibration is saved automatically to:
calibration_profiles/calibration_Left.json
calibration_profiles/calibration_Right.json

yaml
Copy code
4. After all five fingers are calibrated, the **game starts automatically**.

---

## 🎮 Controls (By Finger)

| Finger | Action | Notes |
|--------|---------|-------|
| **Thumb** | Jump | More flex = higher jump |
| **Index** | Move Right | Smooth lateral movement |
| **Middle** | Move Left | Smooth lateral movement |
| **Ring** | Shield | Hold high to block an obstacle |
| **Pinky** | Brake | Reduce speed for control |

---

## 🏁 Game Goals

- Avoid obstacles by **jumping**, **shielding**, or **changing lanes**.  
- Earn points for **distance**, **smooth control**, and **precision**.  
- Bonus: keep your **thumb** in the “control zone” (≈55–80%) for a few seconds to earn **“Great Control”** points.

---

## 📊 Scoring System

| Metric | Description |
|--------|-------------|
| **Distance** | Steady points over time |
| **Smoothness Bonus** | Reward for stable finger motion |
| **Great Control** | +25 for holding target range |
| **Passing Obstacles** | Extra points |
| **Combo Multiplier** | Increases when you play smoothly |

---

## ⌨️ Keys & Shortcuts

| Key | Action |
|-----|--------|
| `SPACE` | Capture calibration pose / Restart after crash |
| `R` | Redo current finger (during calibration) |
| `C` | Re-enter full calibration (ignores saved profile) |

---

## 📁 Files Created

calibration_profiles/calibration_Left.json
calibration_profiles/calibration_Right.json
game_logs/sessions.csv

yaml
Copy code

**`sessions.csv`** contains:  
`timestamp, score, session duration, control smoothness`

---

## ♿ Accessibility & Rehab-Friendly Features

- ✅ **Per-hand, per-finger calibration** – adapts to each patient’s range  
- ✅ **Curved jump power** – even modest flexes produce meaningful jumps  
- ✅ **Mirrored UI** – left hand on screen truly means your left hand  
- ✅ **Recalibration mode** – re-fit anytime patient’s movement range changes  

---

## 💡 Tips for Best Results

- Sit in **good lighting**, hand clearly visible in the camera box  
- Keep **only one hand** visible during play  
- If jumps feel off, press `C` and **recalibrate the thumb** carefully  
- Watch the on-screen **Thumb% debug indicator** while tuning  

---

## 🧩 Troubleshooting

| Issue | Fix |
|--------|-----|
| Says "Right" when I show Left | Handedness mirroring is handled automatically |
| Calibration skips when pressing `C` | Full recalibration flow will now restart properly |
| `SPACE` doesn’t restart | Fixed – works after the game-over screen |
| No hand detected | Improve lighting, move closer, avoid occlusion |
