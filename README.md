# Ok Tedi Catchment Hydro Simulator

An interactive, 3D fluid propagation model simulating storm runoff and surface water routing around the Mount Fubilan / Ok Tedi open-pit mine site. 

The simulation utilizes a time-evolution kinematic wave routing matrix to model flash-precipitated fluid dynamics across local topo-morphological features, including the main mine excavation bowl and the downstream river gorge.

## 🚀 Run Directly in Your Browser
This project runs entirely inside Google Colab without needing any local computer installation or configuration.

[![Open In Colab](https://google.com)](https://colab.research.google.com/drive/1rYa6TWg8wNaBSb82uQRl296O3xB4pWIM?authuser=3#scrollTo=WRVvn05-86lY)

### How to use the interactive map:
1. Click the **Open In Colab** badge above.
2. In the Colab menu, click **Runtime > Run all** to execute the code.
3. Scroll down to the generated 3D map output.
4. Click **▶ Play Simulation** to watch the rainwater cascade down the gorge.
5. Click and drag directly on the 3D map to rotate, spin, and zoom into the topography live.

## 📊 Core Simulation Mechanics
- **Topography Generation:** Simulates a digital elevation model (DEM) anchoring the coordinates of the Star Mountains range and Mount Fubilan's engineering slopes.
- **Storm Inflow Processing:** A dynamic storm intensity curve models rainfall volume peaking and subsiding over a 30-step timeline.
- **Kinematic Runoff Wave Engine:** Simulates pooling within the main pit floor and calculates gradient velocity cascades down the Ok Tedi river canyon gorge.
