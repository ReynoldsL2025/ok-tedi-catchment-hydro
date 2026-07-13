# Ok Tedi Catchment Hydro Simulator

An interactive, 3D fluid propagation model simulating real-time storm runoff and surface water routing around the Mount Fubilan / Ok Tedi open-pit mine site. 

The simulation utilizes a time-evolution kinematic wave routing matrix to model flash-precipitated fluid dynamics across local topo-morphological features, including the main mine excavation bowl and the downstream river gorge.

## 🚀 Live Environment
This project is fully optimized to run interactively in the browser without installing local dependencies.

[![Open In Colab](https://google.com)](YOUR_COLAB_NOTEBOOK_LINK_HERE)

## 🛠️ Tech Stack & Architecture
- **Language:** Python 3
- **Graphics Engine:** Plotly (WebGL Powered Surface Meshes)
- **Math & Matrix Processing:** NumPy
- **Framework:** Time-series animation frames with embedded playback controllers

## 📊 Core Simulation Mechanics
1. **Topography Generation:** Simulates a digital elevation model (DEM) anchoring the coordinates of the Star Mountains range and Mount Fubilan's engineering slopes.
2. **Storm Inflow Processing:** A dynamic storm intensity curve models rainfall volume peaking and subsiding over a 30-step timeline.
3. **Kinematic Runoff Wave Engine:** 
   - Simulates pooling and water accumulation within the main pit floor.
   - Calculates gradient velocity cascades down the Ok Tedi river canyon gorge.
   - Models micro-surface film rock-face runoff using localized normal distributions.

## 💻 How to Run Locally
Ensure you have the required packages installed:
```bash
pip install numpy plotly
```
Then, execute the script via your preferred IDE or run the Jupyter notebook inside Google Colab to access the interactive camera zoom, rotation, and playback options.
