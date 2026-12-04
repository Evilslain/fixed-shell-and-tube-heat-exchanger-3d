# TEMA BEM Horizontal Fixed-Tubesheet Shell-and-Tube Heat Exchanger

A 3D mechanical design and thermal-hydraulic engineering project for an industrial **TEMA Type BEM** horizontal fixed-tubesheet shell-and-tube heat exchanger, modeled in **Autodesk Fusion 360** in accordance with **TEMA Class R/B (10th Ed.)**, **ASME BPVC Section VIII Div. 1**, and **ASME B16.5** flange standards.

---

## 1. Project Overview & Design Purpose

This heat exchanger is engineered for **1-pass true counterflow process water cooling**, rated at a thermal duty of **1,261.5 kW**. Its primary purpose is to cool **6.0 kg/s** of hot process water from **110.0 °C down to 60.0 °C** on the shell side using **12.0 kg/s** of cooling water entering the tube side at **28.0 °C** and exiting at **53.16 °C**.

The design focuses on balancing high thermal effectiveness, compact mechanical packaging, and structural reliability under steady-state industrial operating temperatures.

---

## 2. Why TEMA BEM? (Engineering Rationale)

The **TEMA BEM** classification was selected to meet the process and mechanical requirements of a clean-to-moderate fouling liquid-to-liquid cooling service:

- **B — Bonnet (Integral Cover) Front Header:** Unlike a Type A removable channel cover, a bolted bonnet provides a streamlined, pressure-tight end closure with an axial 6" NPS nozzle. It reduces the number of main flange gasketed joints (lower leak risk and lower fabrication cost) while still allowing full bonnet removal for periodic tube inspection.
- **E — One-Pass Shell:** Provides a single straight-through shell-side flow path across the tube bundle. Combined with a **1-pass tube side**, this achieves **pure counterflow (LMTD correction factor Ft = 1.0)**, maximizing the available temperature driving force (LMTD = 43.24 °C) and avoiding temperature cross penalties.
- **M — Fixed Tubesheet (Bonnet Rear Cover):** Both tubesheets (45.0 mm thick) are welded directly to the shell barrel. Because there is no floating-head backing ring or pull-through clearance required, the bundle Outer Tube Limit (OTL = 492.0 mm) sits within 8.0 mm radially of the 508.0 mm shell ID. This tight clearance minimizes shell-side fluid bypass around the bundle and forces more fluid across the tubes.
- **Flanged-and-Flued Shell Expansion Joint:** Because fixed tubesheets lock the SA-213 TP316L tube bundle to the SA-516 Gr. 70 carbon steel shell, any temperature difference between the hot shell and cooler tubes induces high axial compressive/tensile stresses. The integral flanged-and-flued expansion joint (620.2 mm OD × 140.0 mm length) flexes axially to absorb this differential thermal expansion and protect the tube-to-tubesheet joints.

---

## 3. Detailed Mechanical & Thermal Design

### Flow Path & Heat Transfer Mechanics
- **Tube-Side Flow:** Cooling water enters axially through the 6" NPS front bonnet nozzle (154.05 mm ID), distributes evenly across **313 straight tubes** arranged in a **30° triangular pitch (25.4 mm)**, and exits axially through the rear bonnet. Because it is a single-pass bundle, no pass-partition lane is needed, allowing maximum tube packing density inside the shell.
- **Shell-Side Flow & Baffling:** Hot process water enters the top 5" NPS shell nozzle (128.2 mm ID) and is guided back and forth across the tube bundle by **10 segmental baffles** (6.35 mm thick, **25% baffle cut**, **260.0 mm spacing**). This crossflow pattern increases shell-side turbulence while the **6 tie rods (Ø12.0 mm)** and spacers maintain rigid baffle alignment along the 3,048.0 mm (10 ft) tube span.
- **Thermal Margin & Fouling Allowance:** Both sides include a **0.00018 m²·K/W** fouling resistance in the overall heat transfer calculation (U_dirty = 572.5 W/(m²·K)). With 57.10 m² of available tube outer surface area versus 50.96 m² required, the unit carries a **+12.03% overdesign margin**.
- **Structural Support:** Two horizontal saddle supports are positioned at ±620.0 mm from the shell centerline, aligned flat on the ground plane (Z-Up) to carry the static weight of the vessel and operating fluid load without inducing excessive local shell bending.

---

## 4. Dimensions & Thermal-Hydraulic Specifications

### Thermal Performance
| Parameter | Value | Unit |
| :--- | :---: | :---: |
| **Heat Duty (Q)** | 1,261.5 | kW |
| **Shell-Side Flow (Hot Process Water)** | 6.0 (110.0 °C → 60.0 °C) | kg/s |
| **Tube-Side Flow (Cooling Water)** | 12.0 (28.0 °C → 53.16 °C) | kg/s |
| **Log Mean Temp. Difference (LMTD)** | 43.24 (Ft = 1.0) | °C |
| **Overall Heat Transfer Coeff. (U_dirty)** | 572.5 | W/(m²·K) |
| **Required / Available Surface Area** | 50.96 / 57.10 | m² |
| **Design Overdesign Margin** | +12.03 | % |
| **Tube-Side / Shell-Side Velocity** | 0.22 / 0.19 | m/s |

### Mechanical & Geometric Dimensions
| Component | Specification | Dimension |
| :--- | :--- | :--- |
| **Shell Barrel** | 20" NPS Sch 30 (11.1 mm wall) | 508.0 mm ID × 530.2 mm OD × 2,958.0 mm L |
| **Tube Bundle** | 313 tubes, 30° triangular pitch (25.4 mm) | 19.05 mm OD (3/4") × 14.83 mm ID (14 BWG) × 3,048.0 mm L (10 ft) |
| **Bundle Outer Tube Limit (OTL)** | Tight fixed-tubesheet clearance | 492.0 mm |
| **Segmental Baffles** | 10 baffles, 25% cut | 6.35 mm thick, 260.0 mm spacing |
| **Tie Rods** | 6 rods | Ø12.0 mm |
| **Fixed Tubesheets** | Welded to shell, bolted to bonnets | 45.0 mm thick |
| **Bonnets & Flanges** | Bolted end covers | 628.0 mm flange OD × 34.0 mm thick; 220.0 mm bonnet depth |
| **Shell Nozzles** | 5" NPS Sch 40 | 141.3 mm OD / 128.2 mm ID (175.0 mm height) |
| **Tube-Side Axial Nozzles** | 6" NPS Sch 40 | 168.3 mm OD / 154.05 mm ID |
| **Expansion Joint** | Flanged-and-flued shell bellows | 620.2 mm OD × 140.0 mm length |
| **Saddle Supports** | Horizontal ground-aligned | ±620.0 mm center offset |

---

## 5. Materials of Construction

- **Shell, Bonnets, Tubesheets, Baffles & Saddles — SA-516 Gr. 70 (Carbon Steel):** Chosen for its pressure-vessel structural strength, toughness, and weldability across thick plates (45.0 mm tubesheets and 34.0 mm flanges).
- **Heat Transfer Tubes — SA-213 TP316L (Austenitic Stainless Steel):** Chosen for superior corrosion and pitting resistance in continuous water service (k = 16.3 W/(m·K)), protecting the thin 2.11 mm (14 BWG) tube walls over long operating cycles.

---

## 6. Design Process

1. **Thermal-Hydraulic Sizing:** Established process duties, fluid properties, and mass flow rates; calculated LMTD (43.24 °C, Ft = 1.0), tube-side convection (Dittus-Boelter), shell-side crossflow convection (Kern method), fouling allowances, and required surface area (50.96 m²).
2. **Tube Bundle & Baffle Layout:** Laid out 313 tubes on a 25.4 mm (30° triangular) pitch within the 492.0 mm OTL and spaced 10 segmental baffles at 260.0 mm pitch.
3. **3D CAD Modeling (Autodesk Fusion 360):** Built the full horizontal assembly (X-axis shell, Z-Up orientation) with modular subassemblies—shell barrel with flanged-and-flued expansion joint, 313-tube bundle, baffles and tie rods, fixed tubesheets, bolted bonnets, ASME nozzles, and saddle supports—and exported the mesh (`fixed heat exchanger (~recovered).stl`) for 3D visualization.
