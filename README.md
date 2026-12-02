[mechanismcalc_readme.md](https://github.com/user-attachments/files/35750648/mechanismcalc_readme.md)
# ⚙️ MechanismCalc

> **Browser-based mechanical transmission calculator, goBILDA parts matcher, and watertight 3D ISO 10303-21 (`.step`) CAD generator for Spur, Helical, and Herringbone gears, timing pulleys, and closed-loop timing belts.**

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Zero Dependencies](https://img.shields.io/badge/build-zero--dependencies-emerald.svg)
![CAD Export](https://img.shields.io/badge/CAD%20Export-ISO%2010303--21%20(.step)-38bdf8.svg)
![HTML5](https://img.shields.io/badge/HTML5-Single%20File%20App-orange.svg)

---

## 📖 Table of Contents

1. [Overview](#-overview)
2. [Key Features](#-key-features)
3. [Dual Ecosystem Modes (`goBILDA` vs. `Custom`)](#-dual-ecosystem-modes-gobilda-vs-custom)
4. [Tool-by-Tool Breakdown](#-tool-by-tool-breakdown)
   - [1. Belt Calculator](#1-belt-calculator)
   - [2. Gear Calculator & Tooth Offset Analyzer](#2-gear-calculator--tooth-offset-analyzer)
   - [3. Gear Generator (Spur, Helical & Herringbone)](#3-gear-generator-spur-helical--herringbone)
   - [4. Belt Generator (HTD 5mm, GT2 2mm & Custom)](#4-belt-generator-htd-5mm-gt2-2mm--custom)
   - [5. Project Cost & BOM Manager](#5-project-cost--bom-manager)
5. [Engineering Formulas & Math Reference](#-engineering-formulas--math-reference)
6. [How the Pure-JS `.STEP` CAD Engine Works](#-how-the-pure-js-step-cad-engine-works)
7. [goBILDA Catalog Coverage](#-gobilda-catalog-coverage)
8. [Quick Start & Deployment](#-quick-start--deployment)
9. [Project Structure](#-project-structure)
10. [Contributing & Roadmap](#-contributing--roadmap)
11. [Disclaimer & License](#-disclaimer--license)

---

## 🚀 Overview

**MechanismCalc** is an all-in-one, single-file mechanical engineering workstation built specifically for robotics teams (FTC, FRC, VEX, combat robotics), custom machine builders, and rapid prototypers.

Instead of juggling separate spreadsheets for center-to-center spacing, vendor catalogs for part numbers, and heavy desktop CAD plugins just to generate basic gears or timing belts, MechanismCalc unifies the entire workflow into one fast, dark-mode web application—complete with **client-side 3D `.step` file generation** that opens natively in **SolidWorks, Autodesk Fusion, Onshape, FreeCAD, Inventor, and Creo**.

---

## ✨ Key Features

- **Zero-Backend, Single-File Architecture:** Runs completely in the browser with zero build steps, zero servers, and instant offline capability once loaded.
- **Dual Ecosystem Toggle:** Switch instantaneously between **goBILDA** (real SKUs, bore types, materials, and pricing) and **Custom** (unrestricted modules, pitches, integer tooth counts, and direct CAD export).
- **Exact Tooth Spacing Offset Analyzer:** Input exact driver ($T_1$) and driven ($T_2$) tooth counts alongside your target center distance to see the signed spacing error (`+` interference/binding vs. `-` loose mesh/backlash) down to `0.001 mm`.
- **Watertight 3D `.STEP` (AP214) CAD Exporter:** Generate true `MANIFOLD_SOLID_BREP` 3D solids directly in JavaScript—no STL triangle soup, no server round-trips.
- **3D Gear Styles:** Export **Spur** (straight), **Helical** (angled left- or right-hand), and **Herringbone** (double-helical V-tooth) gears with customizable module, tooth count, thickness, bore diameter, and helix angle.
- **3D Closed-Loop Timing Belts:** Generate closed-loop 3D `.step` timing belts for **HTD 5mm**, **GT2 2mm**, or any **Custom Pitch (mm)** with configurable tooth count and belt width.
- **Live 2D Vector Schematics:** Real-time SVG previews dynamically scale pulley diameters, belt tangent spans, gear mesh pitch circles, tooth profiles, and helix/herringbone indicators as you type.
- **Integrated Project BOM & Cost Tracker:** Add matched catalog parts, gear pairs, or custom line items to a running Bill of Materials with live quantity editing and total cost calculation.

---

## 🔄 Dual Ecosystem Modes (`goBILDA` vs. `Custom`)

At the top right of the navigation bar, a segmented toggle switches the entire app between two modes:

| Capability | `goBILDA` Mode | `Custom` Mode |
| :--- | :--- | :--- |
| **Belt Profiles** | 5mm HTD & 2mm GT2 | 5mm HTD, 2mm GT2, or **Custom Pitch (mm)** |
| **Pulley Tooth Counts** | Restricted to catalog pulley SKUs | Any integer tooth count ($4 \text{ to } 400\text{T}$) |
| **Gear Module** | Locked to `MOD 0.8` | Any positive metric module (`0.1` – `25+ mm`) |
| **Gear Filtering** | Filter by Pinion, Hub-Mount, or Servo (25T spline) | Searches all integer tooth combinations |
| **Tooth Offset Checker** | Hidden (uses catalog search) | **Active** — check exact $T_1$ & $T_2$ spacing error |
| **Direct `.STEP` Export** | Available in Generator tabs | **Active everywhere** (Calculators + Generator tabs) |
| **Pricing & SKUs** | Displays real part numbers & USD prices | Allows custom price entry when adding to BOM |

---

## 🛠 Tool-by-Tool Breakdown

### 1. Belt Calculator
Calculates the required belt pitch length and tooth count for two pulleys separated by a known center-to-center distance.
- **Inputs:** Belt profile (`HTD 5mm`, `GT2 2mm`, or `Custom Pitch`), center distance (`mm` or `in`), Pulley 1 teeth, and Pulley 2 teeth.
- **Outputs:**
  - Ideal pitch length ($\text{mm}$) and exact fractional tooth count.
  - Nearest catalog belt (in `goBILDA` HTD 5mm mode) or rounded-up integer tooth count.
  - Extra slack (`+mm`) between the ideal pitch length and the selected belt so you know how much tensioning take-up your mount needs.
  - Live 2D open-belt tangent geometry preview with speed/torque ratio readout.
  - **Custom Mode CAD Export:** Set your belt width ($\text{mm}$) and export the **Belt `.STEP`**, **Pulley 1 `.STEP`**, or **Pulley 2 `.STEP`** with a single click.

### 2. Gear Calculator & Tooth Offset Analyzer
Helps you find meshing gear pairs for `1:1`, `1:2`, `1:3`, and `1:4` reductions within a specified center-distance tolerance (`±0.25 mm`, `±0.50 mm`, `±1.00 mm`, `±2.00 mm`, or closest match).
- **Check Exact Tooth Counts (`Custom` Mode):**
  - Enter any Driver ($T_1$) and Driven ($T_2$) tooth count, Module ($m$), and Target Spacing ($C_{\text{target}}$).
  - Instantly computes the **Signed Spacing Offset** ($\Delta C = C_{\text{actual}} - C_{\text{target}}$):
    - `0.000 mm` (**Exact Match** — Green): Meshes cleanly at target spacing.
    - `+X.XXX mm` (**Too Large** — Red): Gears require more distance than available and will bind.
    - `-X.XXX mm` (**Too Small** — Amber): Gears sit closer than ideal pitch circles, introducing backlash.
  - Click **Inspect** on any search result row to load that pair directly into the analyzer, or download **Gear 1 `.STEP`** and **Gear 2 `.STEP`** immediately.

### 3. Gear Generator (Spur, Helical & Herringbone)
A dedicated parametric 3D CAD generator for custom metric gears:
- **Spur Gear:** Classic straight-cut teeth extruded along the Z-axis.
- **Helical Gear:** Smoothly twisted involute-style tooth profile along the face width with configurable **Helix Angle** ($5^\circ\text{–}45^\circ$) and **Helix Direction** (`Right-Hand` or `Left-Hand`).
- **Herringbone Gear:** Double-helical V-shaped teeth that twist to the mid-plane and reverse back to the top face, canceling axial thrust loads while providing smooth continuous engagement.
- **Live Dimension Readout:** Automatically displays Pitch Diameter, Outer (Addendum) Diameter, and Root (Dedendum) Diameter alongside a real-time 2D gear profile preview.

### 4. Belt Generator (HTD 5mm, GT2 2mm & Custom)
Generates closed-loop 3D `.step` timing belt models ready for CAD assemblies and clearance checks:
- Supports **HTD 5mm** (`5.0 mm` pitch), **GT2 2mm** (`2.0 mm` pitch), and **Custom Pitch (`mm`)**.
- Configure exact **Belt Tooth Count** ($12\text{–}500\text{T}$) and **Belt Width (`mm`)**.
- Outputs total pitch length, circular loop pitch diameter, and belt backing thickness, plus a 1-click `.step` file download.

### 5. Project Cost & BOM Manager
Keep track of every component needed for your mechanism:
- Add matched belts, pulley SKUs, gear pairs, or custom manual parts (shafts, bearings, spacers).
- Adjust quantities inline and view total line items, total part count, and estimated USD subtotal.

---

## 📐 Engineering Formulas & Math Reference

MechanismCalc uses standard mechanical engineering equations for all calculations:

### Open-Belt Pitch Length
Given center-to-center distance $C$, belt pitch $p$, and pulley tooth counts $T_1$ and $T_2$:

$$D_1 = \frac{p \cdot T_1}{\pi}, \qquad D_2 = \frac{p \cdot T_2}{\pi}$$

$$L_{\text{pitch}} = 2C + \frac{\pi}{2}(D_1 + D_2) + \frac{(D_1 - D_2)^2}{4C}$$

$$\text{Ideal Teeth} = \frac{L_{\text{pitch}}}{p}$$

### Spur, Helical & Herringbone Gear Geometry
Given metric module $m$, tooth count $T$, face width $b$, and helix angle $\beta$:

$$D_{\text{pitch}} = m \cdot T$$

$$D_{\text{outer}} = m \cdot (T + 2)$$

$$D_{\text{root}} = m \cdot (T - 2.5)$$

$$C_{\text{actual}} = \frac{m \cdot (T_1 + T_2)}{2}$$

$$\Delta C = C_{\text{actual}} - C_{\text{target}}$$

$$\theta_{\text{twist}} = \frac{b \cdot \tan(\beta)}{D_{\text{pitch}} / 2}$$

---

## 🧊 How the Pure-JS `.STEP` CAD Engine Works

Unlike browser tools that only export triangle-mesh `.stl` files (which are difficult to mate, constrain, or edit in parametric CAD), MechanismCalc includes a custom **ISO 10303-21 (AP214 `AUTOMOTIVE_DESIGN`)** B-Rep solid generator written in vanilla JavaScript:

1. **Watertight `MANIFOLD_SOLID_BREP` Topology:** Every exported part is constructed from a closed shell (`CLOSED_SHELL`) of `ADVANCED_FACE` entities bounded by oriented `EDGE_LOOP` and `EDGE_CURVE` topology.
2. **True Cylindrical Bores & Outer Walls:** Center bores and timing belt outer jackets use exact analytical `CYLINDRICAL_SURFACE` and `CIRCLE` entities so CAD assembly mates (concentricity, axis alignment) snap cleanly without faceting artifacts.
3. **Planar Triangulation for Twisted Helical/Herringbone Flanks:** When generating helical or herringbone gears, each twisted quadrilateral tooth flank is subdivided across Z-slices and split diagonally into two strictly planar `PLANE` triangles so every CAD kernel imports the solid with zero self-intersection or non-planar face errors.

---

## 📦 goBILDA Catalog Coverage

The built-in catalog dataset includes:
- **MOD 0.8 Gears (65+ variants):**
  - *Hub-Mount Aluminum (`14mm` & `32mm` bore):* `48T` to `108T`
  - *Hub-Mount Acetal (`14mm` bore):* `45T` to `100T`
  - *Pinion Steel (`8mm REX`, `8mm REX slip-fit`, `6mm D-bore`, `1/8"` bore):* `9T` to `40T`
  - *Pinion Brass (`6mm` round bore):* `15T`, `20T`, `24T`
  - *Servo Gears (`25T` spline, Brass):* `12T` to `48T`
- **HTD 5mm Belts (32 lengths):** `43T` (`215 mm`) through `178T` (`890 mm`) with part numbers (`3412-0009-XXXX`) and prices.
- **HTD 5mm & GT2 2mm Pulleys (12 variants):** `8T` to `60T` across `6mm`, `8mm REX`, `1/8"`, and `14mm` hub-mount bores.

---

## 💻 Quick Start & Deployment

### Run Locally
No installation, `npm install`, or build tools are required:
1. Clone or download this repository.
2. Double-click **`index.html`** to open it in any modern web browser (Chrome, Firefox, Edge, Safari).

### Deploy to GitHub Pages
1. Push `index.html` and `README.md` to the `main` branch of your GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select **`main`** and **`/ (root)`**, and click **Save**.
4. Your live app will be published at `https://<your-username>.github.io/<repo-name>/`.

---

## 📂 Project Structure

```text
MechanismCalc/
├── index.html   # Complete self-contained UI, math engines, SVG renderers, and STEP CAD exporter
└── README.md    # Project documentation, engineering formulas, and usage guide
```

---

## 🗺 Roadmap & Ideas

- [ ] **Involute Tooth Profile Refinement:** Upgrade trapezoidal tooth approximation to true multi-point involute curves with configurable pressure angle ($14.5^\circ$, $20^\circ$, $25^\circ$).
- [ ] **REX & Hex Bore Profiles in `.STEP`:** Add optional `8mm REX` and `1/2" Hex` bore cutouts alongside round bores in the Gear Generator.
- [ ] **JSON / CSV BOM Export:** One-click export of the Project Cost table for team purchasing spreadsheets.
- [ ] **GT2 Belt SKU Database:** Expand catalog matching to include standard closed-loop GT2 belt lengths.

---

## ⚠️ Disclaimer & License

- **Engineering Disclaimer:** Calculations and generated `.step` models are provided as design and prototyping aids. Always verify tooth profiles, shaft clearances, hub mounting patterns, and manufacturer datasheets before CNC machining or ordering hardware.
- **License:** Distributed under the **MIT License**. Free for personal, educational, robotics team, and commercial use.
