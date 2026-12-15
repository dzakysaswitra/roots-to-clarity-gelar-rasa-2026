# Roots to Clarity: National Air Quality & Health Intelligence Dashboard

[![Award](https://img.shields.io/badge/Award-3rd%20Place%20Gelar%20Rasa%202026-F59E0B?style=for-the-badge)](https://roots-to-clarity.vercel.app/)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-roots--to--clarity.vercel.app-10B981?style=for-the-badge&logo=vercel&logoColor=white)](https://roots-to-clarity.vercel.app/)
[![Stack](https://img.shields.io/badge/Stack-React%20%7C%20TypeScript%20%7C%20ECharts%20%7C%20Tailwind-0F172A?style=for-the-badge&logo=react&logoColor=34D399)](https://roots-to-clarity.vercel.app/)

**3rd Place — Dashboard Analysis Competition Gelar Rasa 2026** *(HIMASADA, UPN "Veteran" Jawa Timur)*  
**Team BigDonss** — *Dzaky Saswitra, Satria Musthofa 'Azmi, and Jatnika Tyaga Dharmawan* (Department of Statistics, Universitas Diponegoro)

**Roots to Clarity** is an interactive national air-quality and epidemiological decision-support platform tracking **667,981 hourly AQMS telemetry records** (`594,083` QC-validated hours over `1,018` days, Jan 2024 – Oct 2026) across **27 monitoring stations** and **26 referral hospitals** spanning five major Indonesian islands.

- **Launch Interactive Dashboard:** [**https://roots-to-clarity.vercel.app/**](https://roots-to-clarity.vercel.app/)

![Roots to Clarity Live Dashboard Overview](./assets/roots_dashboard_overview.png)

---

## Analytical Architecture

<picture>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/dzakysaswitra/roots-to-clarity-gelar-rasa-2026/main/assets/roots_architecture_light.svg" />
  <picture>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/dzakysaswitra/roots-to-clarity-gelar-rasa-2026/main/assets/roots_architecture_light.svg" />
  <img src="./assets/roots_architecture.svg" alt="Roots to Clarity Pipeline Architecture" />
</picture>
</picture>

---

## Key Empirical Findings & Decision Impact

- **Large-Scale Telemetry Quality Control:** Audited and sanitized **667,981** raw hourly observations into **594,083** verified clean hours across six regulated pollutants ($\text{PM}_{2.5}, \text{PM}_{10}, \text{SO}_2, \text{CO}, \text{O}_3, \text{NO}_2$) with transparent QC-flag filtering.
- **Dual Regulatory Conversion:** Seamless switching between ambient concentration standards (**PP 22/2021**, $\mu\text{g/m}^3$) and national index classifications (**ISPU Permen LHK 14/2020** & **IKU**).
- **Wildfire Smoke & Urban Pollution Separation:** Identified **98 extreme smoke episodes** and separated episodic peatland wildfire shocks from chronic urban/roadside exposure regimes.
- **Epidemiological Exposure Lag & Epicenter Concentration:** Paired air-pollution spikes with hospital admission lags (`Lag 0–7 days`) and engineered a **4D Sensor Priority Calculator** that pinpointed **6 epicenter stations** linked to **79.3% of preventable respiratory hospitalizations (17,233 cases)**.

---

## Interactive Dashboard Modules

1. **Ringkasan & Peta (*Executive Overview & National Map*)** — National ISPU/PM2.5 monitor, meteorological telemetry, hospital preparedness alerts for vulnerable groups (asthma, COPD, pediatric), and interactive spatial station mapping.
2. **Wilayah & Waktu (*Regional Cycles & Wildfire Crisis*)** — Multi-year seasonal slicers (`2024`, `2025`, `2026`, `Kemarau`, `Hujan`), diurnal patterns, and tracking of all 98 extreme haze episodes.
3. **Faktor Pemicu (*Meteorological vs. Anthropogenic Drivers*)** — Attribution across site typologies (*Peatland Boundary*, *Urban Background*, *Traffic / Roadside*, *Industrial Perimeter*, *Clean Background*) and weather covariates.
4. **Dampak & Aksi (*Health Impact, Lag Effects & Policy Actions*)** — Quantifies 0–7 day respiratory lag risks and links exposure thresholds to hospital readiness recommendations.
5. **Jaringan & Data (*AQMS Network Audit & 2–4 Station Comparator*)** — Side-by-side comparison of 2–4 stations, sensor uptime audit, 4D priority ranking, and built-in **Glosarium** + Light/Dark themes.

---

## Tech Stack

- **Frontend & Visuals:** `React`, `TypeScript`, `Apache ECharts`, `Tailwind CSS`, `Vite`
- **Analytics & Data Processing:** `Python`, `Spatial Analytics`, `Epidemiological Lag Modeling`, `ISPU / IKU Standards`
- **Deployment:** `Vercel` ([roots-to-clarity.vercel.app](https://roots-to-clarity.vercel.app/))

---

> **Repository Scope:** This portfolio showcase documents the analytical architecture, verified findings, live deployment, and visual preview of Team BigDonss's **3rd Place** entry at Gelar Rasa 2026. Raw competition datasets and full private collaboration source code remain in the team's private repository (`JyxLabs/gelar-rasa-2026-dashboard`).
