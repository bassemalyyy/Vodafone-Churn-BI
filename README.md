# Vodafone Customer Churn Intelligence

An interactive Power BI dashboard that analyses customer churn for a telecom subscriber base. Every page is built from DAX measures that generate HTML, CSS and SVG, which gives full control over the Vodafone branding, animations and light/dark theme.

## Video Demo
https://github.com/user-attachments/assets/6094e327-6c1d-446c-96ba-ce1b81a5045e

## Highlights
- Video intro page with an "Enter dashboard" button
- Landing page with KPIs, navigation tiles and the biggest churn risks
- Overview page with KPI cards, churn by internet service and payment method, and a customer mix donut
- Customer Profile page with churn by contract, subscription time, gender and age group, and a service x contract heat-map
- Light/dark theme toggle on every page, in Vodafone colours
- Animated bars, donut, glowing cards and hover tooltips

## Key findings
- Overall churn rate: **26.5%** (1,869 of 7,043 customers)
- Highest-risk segments: **Fiber optic** (41.9%), **Electronic check** (45.3%), **Month-to-month** contracts (42.7%)
- The Fiber optic and Month-to-month combination reaches **54.6%** churn
- Seniors churn more (41.7%) than non-seniors (23.6%)
- Most churn happens in the first year of subscription (55.5%)

## Tech stack
- Power BI Desktop
- DAX (HTML/CSS/SVG generated through measures)
- HTML Content visual
- CSS animations (no JavaScript)

## Repository structure
```
Vodafone-Churn-BI/
├── Intro-Video.mp4        # intro background video
├── dax/
│   ├── HTML Intro Video.dax
│   ├── HTML Intro Page.dax
│   ├── HTML Landing Page.dax
│   ├── HTML Page 1 Overview.dax
│   ├── HTML Page 2 Profile.dax
│   └── Vf CSS / Vf Net / Vf Tog.dax   # shared helper measures
└── README.md
```

## Setup
1. Open the `.pbix` file in Power BI Desktop and install the **HTML Content** visual from AppSource if prompted.
2. Create the helper measures `Vf CSS`, `Vf Net` and `Vf Tog` first, then the page measures.
3. Add each measure to an HTML Content visual on its own page.
4. On the Intro page, stack `HTML Intro Page` over `HTML Intro Video` and place a transparent page-navigation button over the "Enter dashboard" pill.

## Notes
- Power BI HTML visuals cannot run JavaScript, so the theme toggle uses a pure CSS checkbox.
- Hover effects are CSS only. Click-to-filter requires native Power BI visuals or slicers.

## Author
**Bassem Aly**
