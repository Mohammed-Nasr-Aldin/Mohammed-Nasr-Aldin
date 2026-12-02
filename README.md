<div align="center">

# Mohammed Nasr El-Din

### Analog IC Design Engineer · Electronics & Communication Engineering Student

<a href="https://www.linkedin.com/in/mohammed-nasreldin"><img src="https://readme-typing-svg.demolab.com/?lines=Analog+IC+Design+%C2%B7+CMOS+%C2%B7+gm%2FID+methodology;Cadence+Virtuoso+%C2%B7+xschem+%2B+ngspice;1st+Place+%C2%B7+IEEE+SI-Clash+Season+2;Also+exploring+Machine+Learning&font=Fira+Code&center=true&width=560&height=45&color=2A55E5&vCenter=true&size=20"></a>

[![Analog](https://img.shields.io/badge/Focus-Analog%20IC%20Design-2A55E5?style=flat-square)](https://mohammed-nasr-aldin.github.io/ITI-Analog-Design/)
![GF180](https://img.shields.io/badge/Technology-GF180%20%7C%2065nm-0B1F4D?style=flat-square)
![Tools](https://img.shields.io/badge/Tools-Cadence%20Virtuoso%20%7C%20xschem%20%7C%20ngspice-2A55E5?style=flat-square)
![Method](https://img.shields.io/badge/Method-gm%2FID-0B1F4D?style=flat-square)
[![SI-Clash](https://img.shields.io/badge/IEEE%20SI--Clash%20S2-1st%20Place%20%F0%9F%8F%86-C8102E?style=flat-square)](https://mohammed-nasr-aldin.github.io/PMU-IEEE-Competition-/)
![ML](https://img.shields.io/badge/Also-Machine%20Learning-8592A8?style=flat-square)

</div>

<p align="center">
  <img src="signal.svg" alt="Animated signal banner: a scan line sweeps across a noisy raw signal and turns it into a clean output" width="100%">
</p>

<p align="center"><sub><i>Left of the scan line is the cleaned output, right of it is the raw input — the whole job of an analog designer: keep the signal, fight the noise, mismatch, and variation.</i></sub></p>

---

### 👋 About me

Analog IC design engineer with a strong foundation in analog IC design, semiconductor devices, and CMOS circuit design. Skilled in circuit analysis and simulation with **Cadence Virtuoso** and **xschem/ngspice**, using the **gm/ID** design methodology. ECE student at **Ain Shams University**, Cairo, Egypt (expected 2028).

**1st place** in the IEEE SI-Clash Season 2 design competition, as team leader of a three-person team that designed an ultra-low-power PMU.

Alongside analog design, I also build machine learning projects — data analysis, modeling, and deployed dashboards.

---

## 🏆 Achievement

### 🥇 1st Place — IEEE SI-Clash Season 2

**Ultra-Low-Power Power Management Unit (PMU) for a Biomedical Sensor Interface**

Team leader, together with [Ahmed Habbal](https://www.linkedin.com/in/ahmed-habbal) and [Maryam Tamer](https://www.linkedin.com/in/maryam-tamer-03827b331).

🌐 [Interactive website](https://mohammed-nasr-aldin.github.io/PMU-IEEE-Competition-/) · 📁 [Repository](https://github.com/Mohammed-Nasr-Aldin/PMU-IEEE-Competition-)

### What the PMU does

A 3 V battery has to power a biomedical sensor for 90 days. The PMU turns it into stable, low-noise rails while using almost no current itself:

- **Bandgap reference (BGR):** a 1 V reference that stays put over temperature.
- **Bias generator:** a 100 nA current for the other blocks, trimmed with a 6-bit code to cancel process corners.
- **LDO:** a clean 1.2 V supply for the sensor, with a load of 1 µA to 50 µA.
- **Power-on reset (PoR):** keeps everything off until the battery is high enough.
- **DFT:** test switches to sense and force the internal nodes from outside.

<p align="center">
  <img src="https://raw.githubusercontent.com/Mohammed-Nasr-Aldin/PMU-IEEE-Competition-/main/system-arch-beige.png" alt="PMU system architecture" width="90%">
</p>

### Results

<table align="center">
  <thead>
    <tr>
      <th align="center">Metric</th>
      <th align="center">Spec</th>
      <th align="center">Result</th>
    </tr>
  </thead>
  <tbody>
    <tr><td align="center">Total PMU current (max)</td><td align="center">≤ 19.44 µA</td><td align="center">18.76 µA</td></tr>
    <tr><td align="center">Power-down current</td><td align="center">≤ 1 nA</td><td align="center">75 pA</td></tr>
    <tr><td align="center">DFT leakage</td><td align="center">≤ 100 pA</td><td align="center">87 pA</td></tr>
    <tr><td align="center">PMU start-up</td><td align="center">≤ 5 ms</td><td align="center">&lt; 1 ms</td></tr>
    <tr><td align="center">BGR PSRR</td><td align="center">≥ 10 dB</td><td align="center">14.96 dB</td></tr>
    <tr><td align="center">LDO PSRR</td><td align="center">≥ 10 dB</td><td align="center">12.23 dB</td></tr>
    <tr><td align="center">PoR hysteresis</td><td align="center">≤ 200 mV</td><td align="center">28 mV</td></tr>
  </tbody>
</table>

Every simulated metric meets its spec, over process corners, 5 °C to 45 °C and a 2.3 V to 3.2 V battery. The full report, plots and the calibration game are on the website.

---

## 🔬 Analog IC Design — primary focus

### ⚡ Ultra-Low-Power PMU — SI-Clash IEEE, Season 2

**[📁 PMU-IEEE-Competition](https://github.com/Mohammed-Nasr-Aldin/PMU-IEEE-Competition-)** · **[🌐 Interactive website](https://mohammed-nasr-aldin.github.io/PMU-IEEE-Competition-/)**

A battery-powered PMU for a biomedical sensor interface: a bandgap reference, a trimmed 100 nA bias generator, an LDO, a power-on reset and a test (DFT) network. Explore the circuits, the calibration game and the results on the website.

### 📚 CMOS Analog IC Design (ITI)

**[📁 CMOS Analog IC Design (ITI)](https://github.com/Mohammed-Nasr-Aldin/ITI-Analog-Design)** · **[🌐 Live site](https://mohammed-nasr-aldin.github.io/ITI-Analog-Design)**

12 labs, 2 mini projects, and 2 design challenges — from an RC circuit to a fully differential folded-cascode OTA with common-mode feedback, all sized with gm/ID and verified hand-vs-simulation.

<table align="center">
  <thead>
    <tr>
      <th align="center">Project</th>
      <th align="center">Details</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><b>Ultra-low-power PMU (SI-Clash, 1st place)</b></td>
      <td align="center">Bandgap reference, trimmed 100 nA bias generator, LDO, power-on reset and DFT sense/force network, designed as a team of three</td>
    </tr>
    <tr>
      <td align="center"><b>Two-stage rail-to-rail CMOS op-amp</b></td>
      <td align="center">Full-custom 65 nm design, floating class-AB output stage, verified across process corners (DC, AC/stability, noise, transient) in Cadence Virtuoso/Spectre</td>
    </tr>
    <tr>
      <td align="center"><b>Fully differential folded-cascode OTA</b></td>
      <td align="center">GF180 (180 nm), full CMFB, AC/STB/transient verification in Cadence</td>
    </tr>
    <tr>
      <td align="center"><b>Two-stage Miller OTA</b></td>
      <td align="center">180 nm CMOS, gm/ID methodology, open-loop, closed-loop, stability and noise analysis (gain, CMRR, phase margin, slew rate, settling time)</td>
    </tr>
    <tr>
      <td align="center"><b>Bandgap reference (BGR)</b></td>
      <td align="center">Ideal vs actual error amplifier, verified over −40 °C to 125 °C</td>
    </tr>
    <tr>
      <td align="center"><b>Audio amplifier</b></td>
      <td align="center">PCB-based analog signal conditioning circuit, low-noise filtering</td>
    </tr>
    <tr>
      <td align="center"><b>Solar tracker</b></td>
      <td align="center">Analog control system for a variable-speed DC motor, 3D-printed prototype</td>
    </tr>
    <tr>
      <td align="center"><b>Electronic lock</b></td>
      <td align="center">Digital electronic lock using logic circuits and PCB design</td>
    </tr>
  </tbody>
</table>

---

## 🤖 Machine Learning — secondary field

**[📁 ML Portfolio](https://github.com/Mohammed-Nasr-Aldin/ML-Portfolio)** · **[🌐 Live site](https://mohammed-nasr-aldin.github.io/ML-Portfolio)**

<table align="center">
  <thead>
    <tr>
      <th align="center">Project</th>
      <th align="center">Details</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><b>Credit Score Prediction Dashboard</b></td>
      <td align="center">
        End-to-end pipeline (cleaning, feature engineering, EDA, modeling) deployed as a Streamlit app · Random Forest, 76% test accuracy
        <br>
        <a href="https://creditscore-dashboard.streamlit.app/">Live app</a> · <a href="https://github.com/Mohammed-Nasr-Aldin/Credit-Score-Dashboard">Repo</a>
      </td>
    </tr>
    <tr>
      <td align="center"><b>ML with STP</b></td>
      <td align="center">
        Curriculum notebooks: EDA, linear/logistic regression, tree ensembles, SVM
        <br>
        <a href="https://github.com/Mohammed-Nasr-Aldin/ML-with-STP">Repo</a>
      </td>
    </tr>
  </tbody>
</table>

---

## 🎓 Education

**Bachelor of Electronics and Communication Engineering** — Ain Shams University · Expected 2028

**Analog IC Design, ITI summer training** — Summer 2026: feedback, stability, compensation, noise analysis, mismatch, gm/ID methodology, industry-standard EDA/CAD tools

---

## 🧰 Skills

<table align="center">
  <thead>
    <tr>
      <th align="center">Category</th>
      <th align="center">Skills</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><b>Analog & Mixed-Signal Design</b></td>
      <td align="center">Analog IC Design, Power Management (BGR, LDO, bias generation, POR), Design for Test (DFT), CMOS Fundamentals, Circuit Analysis, Logic Design</td>
    </tr>
    <tr>
      <td align="center"><b>EDA & Simulation</b></td>
      <td align="center">Cadence Virtuoso, xschem/ngspice, MATLAB/Simulink, Proteus</td>
    </tr>
    <tr>
      <td align="center"><b>Programming</b></td>
      <td align="center">C++, Python, JavaScript, React, VS Code</td>
    </tr>
    <tr>
      <td align="center"><b>Machine Learning & Data</b></td>
      <td align="center">Pandas, Plotly, scikit-learn, Google Colab, Streamlit</td>
    </tr>
  </tbody>
</table>

---

## 📬 Contact

<table align="center">
  <tr>
    <td align="center" width="120">
      <a href="https://github.com/Mohammed-Nasr-Aldin">
        <img src="https://cdn.simpleicons.org/github/FFFFFF#gh-dark-mode-only" alt="GitHub" width="44" height="44">
        <br><sub><b>GitHub</b></sub>
      </a>
    </td>
    <td align="center" width="120">
      <a href="https://www.linkedin.com/in/mohammed-nasreldin">
        <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/linkedin/linkedin-original.svg" alt="LinkedIn" width="44" height="44">
        <br><sub><b>LinkedIn</b></sub>
      </a>
    </td>
    <td align="center" width="120">
      <a href="https://wa.me/201156108363">
        <img src="https://cdn.simpleicons.org/whatsapp/25D366" alt="WhatsApp" width="44" height="44">
        <br><sub><b>WhatsApp</b></sub>
      </a>
    </td>
    <td align="center" width="120">
      <a href="mailto:mohammednasrsmail@gmail.com">
        <img src="https://cdn.simpleicons.org/gmail/EA4335" alt="Email" width="44" height="44">
        <br><sub><b>Email</b></sub>
      </a>
    </td>
  </tr>
</table>

<p align="center"><sub>© Mohammed Nasr El-Din</sub></p>
