# FLowFX: Network-Based Currency Flow Prediction

FLowFX is a network dynamics project that models currency movements as flows, constructs a currency network, applies a **Navier–Stokes-inspired network dynamics** engine to predict 1-day flow changes, and visualizes the results.

The core approach is to model the change in currency rates (relative to USD) as a fluid velocity vector **u**, subject to momentum transfer, diffusion, and external market forces.

---

## 🧠 Architecture

The prediction system is a hybrid model where **Machine Learning (ML)** provides the external force input to the **Navier-Stokes (NS) primary engine**.

**Data Flow**
* **FX Data (Yahoo Finance)** -> **Time Series Features/Stats**
* **Time Series Features** feeds:
    * **Covariance Matrix**
    * **Alpha Factors**
    * **Regression Model**
    * **ML Model**
* **Alpha, Regression, and ML Models** combine into the **Combined External Forcing (f)**
* **Combined External Forcing (f)** -> **Navier-Stokes Network Engine** (Primary Model)
* **Navier-Stokes Network Engine** -> **Slippage Model**
* **Slippage Model** -> **Final 1-Day Flow Prediction**
* **Final Prediction** -> **Flow Visualization**

The **Combined External Forcing** (f) is a **weighted average** of the auxiliary models, injected into the NS simulation:

**f = 0.5 * ML_pred + 0.3 * Reg_pred + 0.2 * alpha_pred**

---

## ✨ Features

* **Data Source:** Fetches live FX rates (e.g., USD/EUR, USD/JPY) from **Yahoo Finance**.
* **Network Dynamics:** Models currency flows using a **Navier–Stokes (NS) equation analogy** on a country/currency network.
* **NS Calibration:** Calibrates two key parameters: **Viscosity (nu)** and **Friction (gamma)** using optimization (scipy.optimize.minimize).
* **Hybrid Prediction:** Uses **Random Forest (ML)**, **Linear Regression**, and proprietary **Alpha Signals** to compute the external forcing term for the NS model.
* **Output:** Provides 1-day flow prediction for each currency pair.
* **Visualization:** Generates static and animated visualizations of the flow network (arrow thickness = flow magnitude).

---

## 🚀 How It Works

### 1) Compute Flow Velocity (u)
The currency flow velocity u[c] is the relative change in the FX rate for currency c (relative to the base currency, USD):

**u[c] = (rate_today[c] / rate_yesterday[c]) - 1**

### 2) Network and Dynamics

The network adjacency matrix is constructed based on the **currency correlation matrix**. The next-day flow velocity (u_next) is calculated by solving the discretized NS-like equation:

**u_next = u - (u * (A_norm @ u)) + nu * L @ u - gamma * u + f**

* **u * (A_norm @ u)**: Convection (momentum transfer)
* **nu * L @ u**: Diffusion/Viscosity (nu is viscosity, L is the Laplacian)
* **gamma * u**: Friction/Damping (gamma is friction coefficient)
* **f**: External Forcing (input from the hybrid ML/Alpha model)

---

## 📁 Repository Structure




# FLowFX: Network-Based Currency Flow Prediction

FLowFX is a network dynamics project that models currency movements as flows, constructs a currency network, applies a **Navier–Stokes-inspired network dynamics** engine to predict 1-day flow changes, and visualizes the results.

The core approach is to model the change in currency rates (relative to USD) as a fluid velocity vector $\mathbf{u}$, subject to momentum transfer, diffusion, and external market forces.

## 🧠 Architecture

The prediction system is a hybrid model where **Machine Learning (ML)** provides the external force input to the **Navier-Stokes (NS) primary engine**.

```mermaid
graph TD
    A[FX Data (Yahoo Finance)] --> B(Time Series Features/Stats);
    B --> C(Covariance Matrix);
    C --> D{Navier-Stokes Network Engine};
    B --> E(Alpha Factors);
    B --> F(Regression Model);
    B --> G(ML Model);
    E & F & G --> H(Combined External Forcing);
    H --> D;
    D --> I(Slippage Model);
    I --> J(Final 1-Day Flow Prediction);
    J --> K(Flow Visualization);
```
The Combined External Forcing (\mathbf{f}) is a weighted average of the auxiliary models, injected into the NS simulation:

\mathbf{f} = 0.5 \cdot ML_{\text{pred}} + 0.3 \cdot Reg_{\text{pred}} + 0.2 \cdot \alpha_{\text{pred}}

✨ Features
 * Data Source: Fetches live FX rates (e.g., USD/EUR, USD/JPY) from Yahoo Finance.
 * Network Dynamics: Models currency flows using a Navier–Stokes (NS) equation analogy on a country/currency network.
 * NS Calibration: Calibrates two key parameters: Viscosity (\nu) and Friction (\gamma) using optimization (scipy.optimize.minimize).
 * Hybrid Prediction: Uses Random Forest (ML), Linear Regression, and proprietary Alpha Signals to compute the external forcing term for the NS model.
 * Output: Provides 1-day flow prediction for each currency pair.
 * Visualization: Generates static and animated visualizations of the flow network (arrow thickness = flow magnitude).
🚀 How It Works
1) Compute Flow Velocity (\mathbf{u})
The currency flow velocity \mathbf{u}[c] is the relative change in the FX rate for currency c (relative to the base currency, USD):

2) Network and Dynamics
The network adjacency matrix is constructed based on the currency correlation matrix. The next-day flow velocity (\mathbf{u}_{\text{next}}) is calculated by solving the discretized NS-like equation:
 * A_{\text{norm}}: Normalized Adjacency Matrix (defines momentum transfer).
 * L: Graph Laplacian Matrix (defines diffusion paths).
 * \nu: Kinematic Viscosity (rate of flow smoothing).
 * \gamma: Damping Coefficient (rate of energy loss).
 * \mathbf{f}: External Forcing (input from the hybrid ML/Alpha model).
📁 Repository Structure
FlowFX/
│── README.md
│── requirements.txt
│── Dockerfile
│── src/
│    ├── fx_flow_model.py         # Main execution script
│    ├── fx_flow_animation.py     # Animation script
│    ├── fx_utils.py              # CORE: Contains build_country_graph, calibrate, simulate_step
│    ├── alpha_model.py
│    ├── covariance_model.py
│    ├── timeseries_tools.py
│    ├── ... (other model files)
│── data/
│    ├── sample_fx_data.csv      
│── output/
│── figures/

📦 Installation & Run
Installation
pip install -r requirements.txt

Run Model (Prediction)
python3 src/fx_flow_model.py

Run Animation
python3 src/fx_flow_animation.py


