# Reverse Logistics & Circular Supply Chain Design for Reworked Automotive Components

![Domain](https://img.shields.io/badge/Domain-Industrial%20Engineering%20%26%20CLSC-1B365D)
![Focus](https://img.shields.io/badge/Focus-Kreislaufwirtschaft%20%2F%20Circular%20Economy-1F6F5B)
![Tools](https://img.shields.io/badge/Tools-Excel%20Dynamic%20Modeling%20%7C%20VSM%20%7C%20LCA-475569)

An end-to-end industrial engineering case study designing a **Closed-Loop Supply Chain (CLSC)** for automotive **Bottom Case** components rejected at OEM incoming quality inspection and returned to a Tier-2 powder coating facility for chemical stripping and recoating.

---

## Executive Highlights

In thin-margin automotive job-work coating (₹1.50/part forward margin vs. ₹800.00/part OEM bare-metal substrate value), a 4.0% rejection rate creates a sharp structural asymmetry: reworking 432 parts/month saves the supply chain **₹41.26 Lakhs/year** and recovers **3.63 tonnes/year of virgin steel**, yet absorbs **54.0%** of the coating plant's gross margin.

| KPI Category | Metric | Result | Impact |
| :--- | :--- | :--- | :--- |
| **Reverse Logistics** | Daily Backhaul Freight | **₹0 / trip** | Eliminates ₹1,500/mo dedicated LCV cost & 48 km/mo empty runs |
| **Production Scheduling** | Mixed-Batch PT Gap-Filling | **~1 working day** | **−93.6% turnaround time** (15.6 days → 1 day); **0 extra PT batches** |
| **Working Capital** | OEM Bare-Metal WIP Tied Up | **₹12,800** | **₹87,200 freed** compared to dedicated 250-part rework batching |
| **Supply Chain Value** | Annual Value Preserved | **₹41,26,464 / yr** | **36.4 : 1** Scrap-to-Rework cost ratio (₹818.50 vs. ₹22.50) |
| **Plant Profitability** | Break-Even Rejection Rate | **7.4%** | Halving rejections (4.0% → 2.0%) lifts net profit by **+58.7%** |
| **Kreislaufwirtschaft** | Net Circular $\text{CO}_2\text{e}$ Saved | **6.68 tonnes / yr** | **90.0% Material Recovery Rate**; **78.3% lower carbon/part** |

---

## Repository Structure

```text
├── Reverse_Logistics_Case_Study_BottomCase.pdf      # Complete Executive Case Study Report
├── Reverse_Logistics_BottomCase_Phase1_to_4.xlsx    # Dynamic 4-Tab Excel Financial & Scheduling Model
└── README.md                                        # Project overview & methodology
```

---

## Methodology (5-Phase Industrial Engineering Workflow)

1. **Phase 1 — System Boundary & Operational Baseline (`01_Baseline`):**
   * Modeled a 12,000 parts/month Tier-2 coating line (27 working days/month, 250-part pretreatment batches, 8-hour forward lead time, 6-part chemical stripping tank).
   * Quantified the **15-to-1 Margin Multiplier**: each reworked part (₹22.50) wipes out the forward gross margin of 15 good parts (₹1.50/part).
2. **Phase 2 — Reverse Logistics Network Mapping (`02_Reverse_Flow`):**
   * Mapped physical and RMA information flows across the 8 km OEM corridor.
   * Evaluated **Daily Backhaul** integration on returning forward trucks and modeled the **1.0% Contractual Scrap Acceptance Cliff** (120 parts/month cap; ₹800/part penalty beyond cap).
3. **Phase 3 — Mixed-Batch Production Scheduling (`03_Scheduling`):**
   * Identified **55.6 parts/day of unused slack** in daily Pretreatment Batch 2 (444.4 daily virgin parts ÷ 250-part batch size).
   * Proved that running 3 daily stripping dips (18 min/day) and injecting tagged stripped parts into PT Batch 2 alongside virgin parts boosts PT line utilization from **88.9% to 92.1%** with zero added batches.
4. **Phase 4 — Financial Sensitivity & *Kreislaufwirtschaft* Scorecard (`04_Financial_Circularity`):**
   * Built a 10-scenario rejection sensitivity model (1.0%–11.0%) pinpointing the **7.4% break-even threshold** and **10.0% scrap cliff**.
   * Quantified Material Recovery Rate (90.0%), virgin steel saved (3.63 tonnes/year), and net LCA $\text{CO}_2\text{e}$ abatement (6.68 tonnes/year).
5. **Phase 5 — Executive Synthesis:**
   * Packaged all operational maps, scheduling SOPs, financial sensitivity tables, and circularity metrics into a structured case study report aligned with German *Wirtschaftsingenieurwesen* standards.

---

## How to Reuse the Excel Model for Other Components

The workbook is fully formula-linked. To evaluate a different automotive component:
1. Open `Reverse_Logistics_BottomCase_Phase1_to_4.xlsx` and edit only the **blue input cells** in Tab `01_Baseline`.
2. If switching substrate material (e.g., from steel to die-cast aluminum), update the LCA emission factor in `04_Financial_Circularity` (cell `B31`).
3. Verify PT slack feasibility in `03_Scheduling` (cell `B16`).

---
