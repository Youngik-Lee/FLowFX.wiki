You're looking for the full, corrected README file. I apologize for the previous confusion with the unintended Ruby format.
Here is the entire content of the optimized README file in a single, standard Markdown block:
# FLowFX: Network-Based Currency Flow Prediction

FLowFX is a network dynamics project that models currency movements as flows, constructs a currency network, applies a **Navier–Stokes-inspired network dynamics** engine to predict 1-day flow changes, and visualizes the results.

The core approach is to model the change in currency rates (relative to USD) as a fluid velocity vector $\mathbf{u}$, subject to momentum transfer, diffusion, and external market forces.

---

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

The Combined External Forcing (\mathbf{f}) is a weighted average of the auxiliary models, injected into the NS simulation:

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


