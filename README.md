<div align="center">

<img src="assets/deu_logo.png" alt="Dong-Eui University" width="110">

# LUMI: A Privacy-First AI Companion and Smart-Home System for Elderly Independent Living

**Integrating Machine Learning and Arduino-Based Embedded Systems**
*Your Intelligent Companion at Home.*

DEU Global Learning Showcase 2026 · *My Favorite Course, My Learning, My Growth*
**Beyond the Syllabus:** From Curiosity to a Journey of Learning, and Growth to Change the World Meaningfully

[![Live circuit simulation](https://img.shields.io/badge/▶%20Try%20the%20live%20circuit-Cirkit%20Designer-23573A?style=for-the-badge)](https://app.cirkitdesigner.com/project/5982eb75-69e9-4654-a371-f9c19e68cb41)
[![Poster PDF](https://img.shields.io/badge/Poster-original-C25400?style=for-the-badge)](docs/LUMI_Poster_A0.pdf)
[![Poster PDF](https://img.shields.io/badge/Poster-900×1200%20mm%20PDF-C25400?style=for-the-badge)](docs/LUMI_Poster_900x1200.pdf)

</div>

| | |
|---|---|
| **Students** | Hosen Md Anwar (Team Leader), Islam Taohidul |
| **Major** | Intelligent Computing, Dong-Eui University |
| **Advisor** | Prof. Hamdi Ahmed |
| **Key words** | AI companion, smart home, Arduino Mega 2560, Machine Learning, privacy-first, elderly independent living |

> 📱 **Scanned the QR code on our poster?** Welcome! The printed poster has room for only a short summary. This page holds the full story of LUMI: why we built it, how it works, what makes it different, the demo video and our live smart-home circuit.

---

## 🎬 Demo Video

<p align="center">
  <a href="LUMI_Video.mp4"><img src="lumi_preview.gif" width="90%" alt="LUMI demo preview: a day with LUMI and the smart-home simulation"></a>
</p>

**Full video (6:22):** press ▶ below to watch the whole LUMI story, from the problem and how LUMI works, through a day with LUMI, to the Arduino smart-home simulation.

<!-- VIDEO PLAYER: in the GitHub editor, drag LUMI_Video_10MB.mp4 onto the empty line below this comment. GitHub uploads it and inserts the link, which shows as a play-able video. -->


▶️ **[Watch the full video (6:33) on Google Drive](https://drive.google.com/file/d/1LErmxXZLA98LwvCxo0HY7EDAK2jtRT1N/view?usp=sharing)**
---

## Contents

0. [Demo Video](#-demo-video)
1. [Project Overview](#1-project-overview)
2. [System Configuration and Design](#2-system-configuration-and-design)
3. [Development and Implementation Results](#3-development-and-implementation-results)
4. [Expected Effect and Applications](#4-expected-effect-and-applications)
5. [Live Demonstration](#5-live-demonstration)
6. [Learning and Growth](#6-learning-and-growth)
7. [References](#references)

---

## 1. Project Overview

### Growing older should not mean growing lonely.

In **South Korea, Japan** and many **Western countries**, more and more older adults now live alone. Their children have moved to other cities, friends visit less often, and whole days can pass without a real conversation. **This is loneliness, which is not simply being alone but missing meaningful connection.**

Everyday life becomes harder, too. They **forget whether they took their morning medicine**, skip a meal or miss a clinic appointment, and some struggle to reach a light switch or adjust the heater. Their families worry, but they cannot always be there.

**LUMI was created for these moments.** It is a friendly companion at home that talks, reminds and helps, while keeping personal data inside the home and letting older adults stay independent.

| **1 in 6** | **24%** | **8.4%** |
|:---:|:---:|:---:|
| people worldwide experience loneliness | of Koreans aged 60+ reported loneliness | aged 65+ in 23 European OECD countries are lonely most or all of the time |
| WHO, 2025 [1] | OECD, 2025 [2] | OECD, 2025 [3] |

<p align="center">
  <img src="assets/loneliness.jpg" width="48%" alt="An older woman alone at a window">
  <img src="assets/medication.jpg" width="48%" alt="An older man looking at his medicine">
</p>
<p align="center"><i>Whole days can pass without a real conversation. · "Did I take my morning medicine?"</i></p>

### Meet LUMI

<img src="assets/lumi_robot.jpg" align="right" width="230" alt="LUMI companion robot (illustrative render)">

- Voice interaction and simple conversations
- Medication, meal and appointment reminders
- Personalized daily routine assistance
- Smart lighting and temperature control
- Unusual activity-pattern detection
- Optional, consent-based family notifications

<br clear="right">

### What makes LUMI different

> **Privacy first:** voice, reminders and routine data are processed on a local AI unit **inside the home**. Nothing leaves the house without the user's consent.
>
> **Not watched, but looked after:** every action is explainable and can be switched off. The user always stays in control.
>
> **Safety never waits for the cloud:** gas and flame alarms run on the Arduino, even if the AI unit or internet is offline.
>
> **Support, not replacement:** LUMI never replaces family, caregivers or medical professionals.

**Takeaway:** Loneliness and forgotten routines are everyday problems; LUMI meets them with care that stays private.

---

## 2. System Configuration and Design

<p align="center"><img src="assets/architecture.jpg" width="80%" alt="LUMI system architecture"></p>

```mermaid
flowchart TD
    U["Older adult / user<br/>voice commands · reminders · everyday interaction"] --> I["LUMI interface<br/>microphone · speaker · display · user feedback"]
    I --> A["Local AI processing unit (inside the home)<br/>speech recognition · conversation · ML inference · routine analysis"]
    A -- "local serial link · validated commands" --> M["Arduino Mega 2560<br/>sensor acquisition · command validation · real-time control · safety logic"]
    M --> S["Sensors and actuators<br/>DHT22 · PIR · gas · flame · LEDs · buzzer · relay · servo · LCD"]
```

- The **local AI unit** handles voice, conversation and Machine Learning **inside the home**.
- The **Arduino Mega 2560** runs sensors, actuators and safety logic in real time.
- Every command is **validated** before a physical action happens.

### Machine Learning design

| Model | What it does | Method |
|---|---|---|
| **Routine learning** | Learns recurring daily patterns | Classification / clustering |
| **Unusual-pattern detection** | Triggers a gentle check-in | Isolation Forest |
| **Preference prediction** | Suggests comfortable settings | Regression / decision tree |

<p align="center"><img src="assets/ml_design.jpg" width="85%" alt="Machine Learning design"></p>

An anomaly leads to a check-in or an authorized notification, never a medical diagnosis.

**Takeaway:** Intelligence stays inside the home, and safety never depends on the cloud.

---

## 3. Development and Implementation Results

### Before a home can care, it must sense and act.

In our Embedded Systems course we designed, wired and simulated a complete **smart-home controller** on one **Arduino Mega 2560** in Cirkit Designer. **LUMI adds the care:** voice, reminders and learning on top of this reliable base.

<p align="center"><img src="assets/smart_home_circuit.jpg" width="85%" alt="Full wiring of our smart-home controller in Cirkit Designer"></p>
<p align="center"><i>Full wiring of our smart-home controller (Cirkit Designer).</i>
<br><a href="https://app.cirkitdesigner.com/project/5982eb75-69e9-4654-a371-f9c19e68cb41"><b>▶ Open the live, interactive circuit</b></a></p>

| **8** subsystems | **30+** components | **14** menu functions | **2** roles: ADMIN / USER |
|:---:|:---:|:---:|:---:|

| Subsystem | Hardware |
|---|---|
| **Safety** | Flame sensor + MQ-2 gas sensor, buzzer alarm |
| **Climate** | DHT22, AC, heater |
| **Weather** | Rain sensor |
| **Door lock** | Keypad + servo |
| **Garage gate** | AUTO / MANUAL modes |
| **Garden** | Soil-moisture sensor + pump |
| **Solar tracker** | 4 light sensors |
| **Live dashboard** | 4 LCDs |

<p align="center"><img src="assets/system_at_a_glance.jpg" width="85%" alt="Smart-home system at a glance"></p>

### Evaluation results

> ⚠️ **Illustrative synthetic data, not measured.** These values show how LUMI will be evaluated. Real-user evaluation is future work.

| Test | Result |
|---|---|
| Voice commands understood | **93.75%** (75 / 80) |
| Average response time | **0.73 s** |
| Unusual-pattern detection | **F1 84.5%** (precision 87.2%, recall 82.0%) |
| Automatic fan | Turns on above **27 °C** |
| Reminders delivered | 20 / 20 |
| Sensor alerts triggered | 19 / 20 |
| Functions that work offline | 5 / 6 |

<p align="center">
  <img src="assets/result_voice_commands.jpg" width="48%" alt="Voice command accuracy">
  <img src="assets/result_response_time.jpg" width="48%" alt="Average response time">
  <img src="assets/result_pattern_detection.jpg" width="48%" alt="Pattern detection scores">
  <img src="assets/result_auto_fan.jpg" width="48%" alt="Automatic fan above 27 °C">
</p>

**Takeaway:** A tested smart-home controller is the reliable base LUMI is built on.

---

## 4. Expected Effect and Applications

### A day with LUMI
*Illustrative scenario: "Mrs. Kim", 78, lives alone.*

| Time | Moment | What happens |
|---|---|---|
| 07:30 | **Good morning** | LUMI greets her by name and turns on the morning lights. |
| 08:00 | **Medication** | A gentle reminder. She says "done", and it is logged. |
| 12:30 | **Lunch and a chat** | A meal reminder becomes a chat about her garden. |
| 15:00 | **Hot afternoon** | 28 °C, so the fan turns on. She can always say "fan off". |
| 17:45 | **Tomorrow** | "Your clinic appointment is at 10:00," set by her daughter. |
| 21:30 | **Good night** | Lights dim; the door lock is confirmed. |
| 02:10 | **Unusual pattern** | No movement for 40 minutes. LUMI asks: "Are you okay?" |
| 02:12 | **Family informed** | No reply, so her daughter is notified, only as agreed. |

<p align="center"><img src="assets/day_with_lumi.jpg" width="90%" alt="A day with LUMI timeline"></p>

**The feeling we design for:** not being watched, but being looked after.

- **Older adults:** fewer missed medicines and meals, and safer, more confident independent living.
- **Families:** peace of mind through consent-based updates, not surveillance.
- **Society:** affordable, privacy-respecting care technology for ageing countries like Korea and Japan.
- **Applications:** homes of older adults living alone, senior housing, care centres and smart-home products.

### From a smart home to a caring home.
> *"Technology should not only make homes smarter. It should make everyday life more supportive, comfortable and connected."*

---

## 5. Live Demonstration

The complete smart-home controller from our Embedded Systems course is available as a live, interactive project in Cirkit Designer:

**👉 [Open the live circuit simulation](https://app.cirkitdesigner.com/project/5982eb75-69e9-4654-a371-f9c19e68cb41)**

**What you can explore there:**
1. The full wiring of the Arduino Mega 2560 with all 8 subsystems and 30+ components.
2. How each sensor (flame, MQ-2 gas, DHT22, rain, soil moisture, light sensors) connects to the controller.
3. The actuators LUMI builds on: servo door lock, garage gate, pump, fan, buzzer and the 4 LCD dashboards.
4. Zoom into any part of the board to follow each connection, from sensor to controller to actuator.

**Demo video:** see [Demo Video](#-demo-video) at the top, or [download the 1080p video](LUMI_Video.mp4).

**Poster (competition, 900 × 1200 mm):** [LUMI_Poster_900x1200.pdf](docs/LUMI_Poster_900x1200.pdf) · **Selection-round design (A0):** [LUMI_Poster_A0_selection_round.pdf](docs/LUMI_Poster_A0_selection_round.pdf)

<p align="center"><img src="assets/poster_preview.png" width="60%" alt="LUMI poster preview"></p>

---

## 6. Learning and Growth

**My learning and growth:** Machine Learning taught us to extract patterns from data; Embedded Systems taught us to act on the physical world. Building the smart-home controller taught us to make hardware reliable, and LUMI showed us who that reliability is for.

**Next steps**
- Connect the local AI unit to the Arduino controller over the serial link.
- Train the routine and anomaly models on real, consented daily-routine data.
- Run a small real-user evaluation with older adults and their families.

---

## References

1. World Health Organization (2025). *Social connection and loneliness: global overview and evidence.*
2. OECD (2025). *Inclusive and Sustainable Well-being in Korea.*
3. OECD (2025). *Loneliness indicators among older adults in European OECD countries.*
4. Arduino. *Mega 2560 Rev3: Official Documentation.*
5. ETSI. *EN 303 645: Cyber Security for Consumer IoT.*

*Photographs and the LUMI render are illustrative; the circuit is our own Cirkit Designer project. Evaluation values are illustrative synthetic data, not measured.*

---

<div align="center">

**Hosen Md Anwar** (Team Leader) · **Islam Taohidul**
Department of Intelligent Computing, Dong-Eui University
Advisor: Prof. Hamdi Ahmed

</div>
