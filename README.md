# EMT 5203: 2D Stress & Strain Rosette Analyzer

An interactive, single-file web application developed for **EMT 5203 Experimental Stress Analysis** (BSc Mechatronic Engineering, Dedan Kimathi University of Technology — Academic Year 2026/2027).

The application provides real-time **2D stress transformation** (with an interactive Mohr's Circle and rotated stress element) and **strain rosette analysis** for both rectangular ($0^\circ, 45^\circ, 90^\circ$) and delta ($0^\circ, 60^\circ, 120^\circ$) configurations.

## Features

* **2D Stress Analysis:**

  * Inputs for normal stresses ($\sigma_x, \sigma_y$), shear stress ($\tau_{xy}$), and an arbitrary plane angle ($\theta$).

  * Computes average stress ($\sigma_{\text{avg}}$), circle radius / max in-plane shear stress ($R = \tau_{\max}$), principal stresses ($\sigma_1, \sigma_2$), principal angles ($\theta_{p1}, \theta_{p2}$), max shear angle ($\theta_s$), and transformed stresses ($\sigma_{x'}, \sigma_{y'}, \tau_{x'y'}$).

  * Live interactive **Mohr's Circle** and **Rotated Stress Element** SVG visualizations with labeled axes, units, and sign conventions.

* **Strain Rosette Analysis:**

  * Supports **Rectangular** ($0^\circ, 45^\circ, 90^\circ$) and **Delta** ($0^\circ, 60^\circ, 120^\circ$) rosettes.

  * Accepts three measured strains ($\varepsilon_a, \varepsilon_b, \varepsilon_c$ in $\mu\varepsilon$), Young's modulus ($E$ in GPa), and Poisson's ratio ($\nu$).

  * Computes Cartesian strain components ($\varepsilon_x, \varepsilon_y, \gamma_{xy}$), principal strains and direction ($\varepsilon_1, \varepsilon_2, \theta_{p1}$), and principal stresses ($\sigma_1, \sigma_2$).

  * Live SVG diagram of the selected rosette geometry showing gauge orientations and strains.

* **Validation Presets & Reference:**

  * Built-in preset buttons for all four validation scenarios (2D stress cases + both rosette types).

  * Collapsible *Validation & Equations Reference* table comparing hand-calculated values with live computed outputs.

* **UI & Deployment:**

  * Zero build step required (`index.html` runs directly in any modern browser or on GitHub Pages).

  * Responsive layout with Light/Dark mode toggle.

## Sign Conventions & Assumptions

### Assumptions

* Homogeneous, isotropic, linear elastic material (Hooke's Law applies).

* Plane stress condition ($\sigma_z = \tau_{xz} = \tau_{yz} = 0$).

* Small deformations and strains.

### Sign Conventions

* **Normal stress ($\sigma$) and normal strain ($\varepsilon$):** Tension / elongation is **positive ($+$)**; compression / contraction is **negative ($-$)**.

* **Shear stress ($\tau_{xy}$):** **Positive ($+$)** on the $+x$ face pointing in the $+y$ direction (forms a counter-clockwise couple on the $x$-faces).

* **Angle ($\theta$):** Measured **counter-clockwise (CCW)** from the $+x$ axis.

* **Mohr's Circle axes:** $\sigma$ plotted to the right ($+$), and $\tau$ plotted **downward ($+$)** so that a CCW rotation of angle $\theta$ on the physical element corresponds to a CCW rotation of $2\theta$ on Mohr's Circle.

## Governing Equations

### 1. 2D Stress Transformation

$$
\sigma_{\text{avg}} = \frac{\sigma_x + \sigma_y}{2}, \qquad R = \tau_{\max,\text{in-plane}} = \sqrt{\left(\frac{\sigma_x - \sigma_y}{2}\right)^2 + \tau_{xy}^2}
$$

$$
\sigma_{1,2} = \sigma_{\text{avg}} \pm R, \qquad \theta_{p1} = \frac{1}{2}\text{atan2}(2\tau_{xy},\, \sigma_x - \sigma_y)
$$

$$
\sigma_{x'} = \sigma_{\text{avg}} + \frac{\sigma_x - \sigma_y}{2}\cos(2\theta) + \tau_{xy}\sin(2\theta)
$$

$$
\sigma_{y'} = \sigma_{\text{avg}} - \frac{\sigma_x - \sigma_y}{2}\cos(2\theta) - \tau_{xy}\sin(2\theta)
$$

$$
\tau_{x'y'} = -\frac{\sigma_x - \sigma_y}{2}\sin(2\theta) + \tau_{xy}\cos(2\theta)
$$

### 2. Strain Rosette Transformation

**Rectangular Rosette ($0^\circ, 45^\circ, 90^\circ$):**

$$
\varepsilon_x = \varepsilon_a, \qquad \varepsilon_y = \varepsilon_c, \qquad \gamma_{xy} = 2\varepsilon_b - (\varepsilon_a + \varepsilon_c)
$$

**Delta Rosette ($0^\circ, 60^\circ, 120^\circ$):**

$$
\varepsilon_x = \varepsilon_a, \qquad \varepsilon_y = \frac{2\varepsilon_b + 2\varepsilon_c - \varepsilon_a}{3}, \qquad \gamma_{xy} = \frac{2}{\sqrt{3}}(\varepsilon_b - \varepsilon_c)
$$

**Principal Strains & Direction:**

$$
\varepsilon_{1,2} = \frac{\varepsilon_x + \varepsilon_y}{2} \pm \sqrt{\left(\frac{\varepsilon_x - \varepsilon_y}{2}\right)^2 + \left(\frac{\gamma_{xy}}{2}\right)^2}, \qquad \theta_{p1} = \frac{1}{2}\text{atan2}(\gamma_{xy},\, \varepsilon_x - \varepsilon_y)
$$

**Principal Stresses (Plane Stress, Isotropic Linear Elastic):**

$$
\sigma_1 = \frac{E}{1 - \nu^2}(\varepsilon_1 + \nu\varepsilon_2), \qquad \sigma_2 = \frac{E}{1 - \nu^2}(\varepsilon_2 + \nu\varepsilon_1)
$$

*Note: With $E$ in GPa and $\varepsilon$ in $\mu\varepsilon$, multiplying by $10^{-3}$ yields stresses directly in MPa.*

## Validation Scenarios

Independent hand calculations were compared against the application outputs:

| Case | Inputs | Expected (Hand Calculation) | Computed (App) | Status | 
| ----- | ----- | ----- | ----- | ----- | 
| **2D Stress Case 1** (General Biaxial + Shear) | $\sigma_x = 80\text{ MPa}$, $\sigma_y = -40\text{ MPa}$, $\tau_{xy} = 30\text{ MPa}$, $\theta = 30^\circ$ | $\sigma_1 = 87.08$, $\sigma_2 = -47.08$, $R = 67.08\text{ MPa}$, $\theta_{p1} = 13.28^\circ$, $\sigma_{x'} = 75.98$, $\tau_{x'y'} = -36.96\text{ MPa}$ | $\sigma_1 = 87.08$, $\sigma_2 = -47.08$, $R = 67.08\text{ MPa}$, $\theta_{p1} = 13.28^\circ$, $\sigma_{x'} = 75.98$, $\tau_{x'y'} = -36.96\text{ MPa}$ | MATCH | 
| **2D Stress Case 2** (Pure Shear) | $\sigma_x = 0$, $\sigma_y = 0$, $\tau_{xy} = 50\text{ MPa}$, $\theta = 45^\circ$ | $\sigma_1 = 50.00$, $\sigma_2 = -50.00$, $R = 50.00\text{ MPa}$, $\theta_{p1} = 45.00^\circ$, $\sigma_{x'} = 50.00$, $\tau_{x'y'} = 0.00\text{ MPa}$ | $\sigma_1 = 50.00$, $\sigma_2 = -50.00$, $R = 50.00\text{ MPa}$, $\theta_{p1} = 45.00^\circ$, $\sigma_{x'} = 50.00$, $\tau_{x'y'} = 0.00\text{ MPa}$ | MATCH | 
| **Rectangular Rosette** ($0^\circ, 45^\circ, 90^\circ$) | $\varepsilon_a = 400$, $\varepsilon_b = 200$, $\varepsilon_c = -100\,\mu\varepsilon$; $E = 200\text{ GPa}$, $\nu = 0.3$ | $\varepsilon_x = 400$, $\varepsilon_y = -100$, $\gamma_{xy} = 100\,\mu\varepsilon$, $\varepsilon_1 = 404.95\,\mu\varepsilon$, $\sigma_1 = 82.08$, $\sigma_2 = 3.63\text{ MPa}$ | $\varepsilon_x = 400$, $\varepsilon_y = -100$, $\gamma_{xy} = 100\,\mu\varepsilon$, $\varepsilon_1 = 404.95\,\mu\varepsilon$, $\sigma_1 = 82.08$, $\sigma_2 = 3.63\text{ MPa}$ | MATCH | 
| **Delta Rosette** ($0^\circ, 60^\circ, 120^\circ$) | $\varepsilon_a = 300$, $\varepsilon_b = 150$, $\varepsilon_c = -200\,\mu\varepsilon$; $E = 70\text{ GPa}$, $\nu = 0.33$ | $\varepsilon_x = 300$, $\varepsilon_y = -133.33$, $\gamma_{xy} = 404.15\,\mu\varepsilon$, $\varepsilon_1 = 380.23\,\mu\varepsilon$, $\sigma_1 = 24.39$, $\sigma_2 = -6.95\text{ MPa}$ | $\varepsilon_x = 300$, $\varepsilon_y = -133.33$, $\gamma_{xy} = 404.15\,\mu\varepsilon$, $\varepsilon_1 = 380.23\,\mu\varepsilon$, $\sigma_1 = 24.39$, $\sigma_2 = -6.95\text{ MPa}$ | MATCH | 

## How to Run & Deploy

### Run Locally

1. Clone or download this repository.

2. Open `index.html` directly in any web browser.

### Deploy on GitHub Pages

1. Push `index.html` and `README.md` to a public GitHub repository.

2. Go to **Settings → Pages**.

3. Under **Build and deployment**, set **Source** to `Deploy from a branch`, select `main` and `/ (root)`, then click **Save**.

4. Your live app will be available at `https://<your-username>.github.io/<repo-name>/`.

## Notes

* No personal data, API keys, or credentials are stored in this repository.

* AI-assisted development tools were used during implementation; all equations, sign conventions, and validation cases have been independently verified by hand calculation.