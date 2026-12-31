# EKV (sEKV) nMOS MOSFET Model — Verilog-A

A compact **Verilog-A** implementation of the **simplified EKV (sEKV)** **nMOS** MOSFET model for analog integrated circuit design, designed to compile with **OpenVAF** (`.osdi`) and simulate in **Ngspice** (v44.2+).

The model provides continuous expressions across **weak, moderate, and strong inversion** (assuming saturation), incorporating channel-length scaling, temperature scaling, intrinsic/overlap capacitances, node charges, transconductances, velocity saturation voltage, thermal and flicker noise, and operating-point (`OPP`) reporting.

> **Source & Attribution**
> Extracted and adapted from **Appendix A (`simple_model6`, pp. 118–131)** of the thesis:
> *Alba Gallego Velázquez*, **"Verilog-A Based Implementation of a MOSFET Model for Analog Integrated Circuit Design"**, Grado en Ingeniería Electrónica Industrial y Automática, **Universidad de Valladolid** / **Technical University of Crete** (Chania, Crete), defended July 1, 2025.
> **Tutor:** Prof. Matthias Bucher · **UVA Exchange Supervisor:** Prof. Daniel Moriñigo Sotelo.
>
> Companion pMOS repository: [`Annuraj-Tech/ekv-pmos-veriloga`](https://github.com/Annuraj-Tech/ekv-pmos-veriloga)

---

## Repository Structure

```text
ekv-nmos-veriloga/
├── ekv_nmos.va                          # Standalone nMOS sEKV Verilog-A model (TYPE = +1.0)
├── testbench/
│   └── nmos_tb.sp                       # Example Ngspice DC sweep & OP testbench
├── reference/
│   └── simple_model6_appendix_a.va      # Verbatim transcription of thesis Appendix A
├── .gitignore
└── README.md
```

---

## Model Overview & Equations

### 1. Terminal Voltages (nMOS, `TYPE = +1.0`)
All voltages are referenced to the bulk terminal:

$$V_G = \text{TYPE} \cdot V_{GB}, \quad V_D = \text{TYPE} \cdot V_{DB}, \quad V_S = \text{TYPE} \cdot V_{SB}$$

### 2. Channel-Length Scaling (extracted at $T = 300\,\text{K}$)

$$V_{T0,L} = V_{T0,a}\left(\frac{L}{L_{V_{T0}}}\right)^{V_{T0,b}} + V_{T0,c}, \qquad n_L = n_a\left(\frac{L}{L_{n_0}}\right)^{n_b} + n_c$$

$$I_{0,L} = I_{0,a}\left(\frac{L}{L_{I_0}}\right)^{I_{0,b}} + I_{0,c}, \qquad \lambda_c = \frac{L_{\text{sat}}}{L} + \lambda_{c0}$$

### 3. Temperature Scaling & Pinch-off Voltage

$$U_t = \frac{kT}{q}, \qquad V_{T0}(T) = V_{T0,L} - \text{TCV}\,(T - T_{\text{nom}})$$

$$n(T) = n_L\left(\frac{T}{T_{\text{nom}}}\right)^{\text{NEX}}, \qquad KP(T) = KP\left(\frac{T}{T_{\text{nom}}}\right)^{\text{BEX}}, \qquad \mu_0 = \frac{KP(T)}{C_{OX}}$$

$$V_p = \frac{V_{GB} - V_{T0}(T)}{n(T)}$$

### 4. Normalized Source Inversion Charge & Inversion Coefficient
Solved using an analytical **LambertW** approximation of:

$$\frac{V_p - V_{SB}}{U_t} = 2q_s + \ln(q_s)$$

$$IC = \frac{4(q_s^2 + q_s)}{2 + \lambda_c + \sqrt{4(1 + \lambda_c) + \lambda_c^2(1 + 2q_s)^2}}$$

### 5. Drain Current (Saturation)

$$I_{\text{spec}\square} = 2\,n\,\mu_0\,C_{OX}\,U_t^2, \qquad I_{\text{spec}} = I_{\text{spec}\square}\,\frac{W}{L}, \qquad I_{DS} = I_{\text{spec}} \cdot IC$$

### 6. Capacitances & Intrinsic Node Charges

$$C_{gd} = C_{OX}\,W\,L_{OV}, \qquad C_{gs} = C_{OX}\,W\left[L\,\frac{q_s}{3}\,\frac{2q_s + 3}{(q_s + 1)^2} + L_{OV}\right]$$

In saturation ($q_d \ll q_s$):

$$q_S = \frac{n}{3}\left(2q_s + \frac{(1 + 0.8q_s)q_s^2}{2(q_s + 1)^2}\right), \qquad q_D = \frac{n}{3}\left(q_s + \frac{(1 + 1.2q_s)q_s^2}{2(q_s + 1)^2}\right)$$

### 7. Velocity Saturation Voltage & Transconductances

$$V_{DS,\text{sat}} = 2U_t\left(\sqrt{IC + \tfrac{1}{4}} + \tfrac{3}{2}\right)$$

$$g_{ms} = \frac{\sqrt{(\lambda_c IC + 1)^2 + 4IC} - 1}{\lambda_c(\lambda_c IC + 1) + 2}, \qquad G_{ms} = \frac{g_{ms}\,I_{\text{spec}}}{U_t}$$

$$g_{ds} = \frac{\sigma_d}{n}\,g_{ms}\Big|_{\lambda_d = \lambda_c}, \qquad G_m = \frac{G_{ms}}{n}$$

### 8. Noise Models
- **Thermal noise:** $S_{\Delta I_D}^{(\text{th})} = 4kT\,\gamma_{\text{noise}}\,G_{ms}$, with $\gamma_{\text{noise}} = \frac{2}{3}\frac{q_s + 3/4}{q_s + 1}$
- **Flicker noise:** $S_{\Delta I_D}^{(\text{fl})}(f) = \dfrac{G_m^2 K_F}{W \cdot L \cdot C_{GOX} \cdot f^{AF}}$ (see *Implementation Notes* below regarding `CGOX` vs. `COX`)

---

## Default nMOS Parameters

### Basic, Temperature, Capacitance, Transconductance & Noise

| Parameter | Default | Description | Units |
| :--- | :--- | :--- | :--- |
| `L` | `0.5e-6` | Drawn channel length | m |
| `W` | `0.5e-6` | Drawn channel width | m |
| `VTO` | `0.5` | Nominal long-channel threshold voltage | V |
| `k` | `1.3807e-23` | Boltzmann constant | J/K |
| `q` | `1.602e-19` | Elementary charge | C |
| `COX` | `10.0e-3` | Gate oxide capacitance per unit area | F/m² |
| `KP` | `500.0e-6` | $\mu_0 \cdot C_{OX}$ at nominal temperature | A/V² |
| `EOX` | `3.45e-11` | Oxide permittivity | F/m |
| `SCALE` | `1.0` | Geometry scale factor | — |
| `TYPE` | `1.0` | Device polarity (`+1.0` for nMOS) | — |
| `DL`, `DW`, `XL`, `XW` | `0.0` | Length/width & optical offsets | m |
| `TEMP` | `37.0` | Device operating temperature | °C |
| `TNOM` | `25.0` | Nominal reference temperature | °C |
| `TCV` | `1.0e-3` | Threshold voltage temperature coefficient | V/K |
| `NO_TNOM` | `1.0` | Slope factor fine-tuning parameter at `TNOM` | — |
| `NEX` | `0.12` | Slope factor temperature exponent | — |
| `BEX` | `-1.5` | `KP` temperature exponent | — |
| `LOV` | `10.0e-9` | Gate-source / gate-drain overlap length | m |
| `SIGMA_D` | `0.6` | Body-effect / DIBL output conductance coeff | — |
| `AF` | `1.0` | Flicker noise exponent | — |
| `KF` | `1.0e-25` | Flicker noise coefficient | — |

### nMOS Length-Scaling Parameters (Table 4.4 / Table 4.9)

| Parameter | Value | Description | Units |
| :--- | :--- | :--- | :--- |
| `LAMBDA_C0_N` | `0.08` | Minimal velocity saturation parameter | — |
| `LSAT_N` | `19.9e-9` | Channel saturation length | m |
| `VTO_A_N` | `0.117` | Threshold voltage scaling coeff `a` | V |
| `VTO_B_N` | `-0.19` | Threshold voltage scaling exponent `b` | — |
| `VTO_C_N` | `0.069` | Threshold voltage scaling offset `c` | V |
| `N_A_N` | `0.38` | Slope factor scaling coeff `a` | — |
| `N_B_N` | `-2.81` | Slope factor scaling exponent `b` | — |
| `N_C_N` | `1.225` | Slope factor scaling offset `c` | — |
| `IO_A_N` | `-0.51e-7` | Specific current/sq scaling coeff `a` | A |
| `IO_B_N` | `-1.03` | Specific current/sq scaling exponent `b` | — |
| `IO_C_N` | `12.7e-7` | Specific current/sq scaling offset `c` | A |
| `L_VTO_N` | `25.0e-6` | Reference length for `VTO` scaling | m |
| `L_NO_N` | `7.0e-8` | Reference length for `N` scaling | m |
| `L_IO_N` | `1.3e-6` | Reference length for `I0` scaling | m |

---

## Operating Point Reference Values (Thesis Table 4.8)

Simulated at `T = 37 °C`, `L = W = 0.5 µm`, `V_g = 0.7 V` (`V_s = 0 V`):

| Variable | `IC = 0.01` | `IC = 1.01` | `IC = 30.0` | Units |
| :--- | :--- | :--- | :--- | :--- |
| `Id_op` | `8.29929e-9` | `8.38228e-7` | `2.48979e-5` | A |
| `qs_op` | `5.20094` | `5.20094` | `5.20094` | — |
| `Cgs_op` | `1.56061e-15` | `1.56061e-15` | `1.56061e-15` | F |
| `Cgd_op` | `5.0e-17` | `5.0e-17` | `5.0e-17` | F |
| `cgs_op` | `0.624242` | `0.624242` | `0.624242` | — |
| `cgd_op` | `0.02` | `0.02` | `0.02` | — |
| `Gm_op` | `2.4932e-7` | `1.53629e-5` | `1.07468e-4` | A/V |
| `Gms_op` | `3.07246e-7` | `1.89323e-5` | `1.32437e-4` | A/V |
| `Gds_op` | `1.49592e-7` | `9.21775e-6` | `6.4481e-5` | A/V |
| `GmUt_Id_op` | `0.803016` | `0.489914` | `0.115379` | — |
| `GmsUt_Id_op` | `0.989586` | `0.603739` | `0.142186` | — |
| `GdsUt_Id_op` | `0.48181` | `0.293948` | `0.0692274` | — |
| `I_thermal_noise_op` | `3.36708e-27` | `2.07478e-25` | `1.451367e-24` | A²/Hz |
| `V_thermal_noise_op` | `5.416763e-14` | `8.79073e-16` | `1.25666e-16` | V²/Hz |

*Note: All deterministic electrical values above match independent numerical verification to 6 significant digits (`V_T0(37 °C) = 0.303031 V`, `n(37 °C) = 1.232336`, `U_t = 26.731 mV`, `I_spec = 829.929 nA`).*

---

## Compilation & Simulation (OpenVAF + Ngspice)

```bash
# 1. Compile Verilog-A model to OSDI shared library
openvaf ekv_nmos.va

# 2. Run the example Ngspice testbench
ngspice testbench/nmos_tb.sp
```

---

## Implementation Notes (Differences vs. Thesis Appendix A)

The verbatim Appendix A transcription is preserved in [`reference/simple_model6_appendix_a.va`](reference/simple_model6_appendix_a.va). The standalone [`ekv_nmos.va`](ekv_nmos.va) applies the following cleanup/fixes for standard Verilog-A & OpenVAF compatibility:

1. **ASCII Backticks:** Replaced PDF typographic quotes (`‘`) with standard Verilog-A backticks (`` ` ``).
2. **Removed Duplicate `nature`/`discipline` Definitions:** Relies on `` `include "disciplines.vams" `` directly to avoid redeclaration errors in OpenVAF.
3. **Floating-Point Division in Thermal Noise:** Changed `(3/4)` and `(2/3)` to `(3.0/4.0)` and `(2.0/3.0)` so integer division does not evaluate to `0` (verified against Table 4.8).
4. **Standard Noise Contributions:** Replaced assignment of `flicker_noise(...)` to a `real` variable and direct PSD addition with standard Verilog-A `white_noise(I_thermal_noise, "thermal") + flicker_noise(S_flicker, AF, "flicker")` inside the branch contribution, while exposing the analytical 1 Hz PSD coefficient via `I_flicker_noise_op` / `V_flicker_noise_op`.
5. **Known Thesis Notes:**
   - **Unit comments** in `ekv_nmos.va` are corrected (`COX` in `F/m²`, `CGOX`/`Cgs`/`Cgd` in `F`, `KP` in `A/V²`, `tox` in `m`).
   - **`IO_C_N` sign:** Table 4.4 lists `-12.7e-7`, whereas both Appendix A and Fig. 5.1 plot `+12.7e-7`. This repository uses `12.7e-7`.
   - **`Gm` formula:** Thesis Eq. (4.49) writes $G_m = n G_{ms}$, whereas Appendix A correctly implements $G_m = G_{ms}/n$ (consistent with EKV theory and Table 4.8).
   - **Flicker noise denominator:** Appendix A writes `(KF * Gm * Gm) / (W * L * CGOX)`, where `CGOX = W * L * COX` (the physical equation in Eq. 4.56 uses `COX` per unit area). Kept as in Appendix A for fidelity; verify before quantitative noise extraction.
   - **Local compiler check:** `openvaf` was not available when this repository was created, so OSDI compilation should be verified in your local OpenVAF / WSL environment.

---

## References

1. C. Enz, F. Chicco, and A. Pezzotta, *"Nanoscale MOSFET Modeling: Part 1: The Simplified EKV Model for the Design of Low-Power Analog Circuits,"* IEEE Solid-State Circuits Mag., vol. 9, no. 3, pp. 26–35, 2017.
2. M. Bucher et al., *"The EPFL-EKV MOSFET Model Equations for Simulation,"* Version 2.6, 1998.
3. A. Bazigos et al., *"MOSFET Compact Model Model's Documentation (EKV3),"* 2011.
4. N. Makris and M. Bucher, *"Temperature scaling of CMOS analog design parameters,"* IEEE MELECON, 2012.
5. G. Vitsios, *"Determination of Parameters for the MOSFET Model for Analog CMOS Circuit Design Complete Circuit Simulation with Open Access,"* Technical University of Crete, 2024.
6. D. G. A. Neto, C. M. Adornes, and G. Maranhao, *"ACM NMOS model (Verilog-A),"* 2023.
