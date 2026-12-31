# nfl-separation-kinematics-10hz

Evaluación de receptores novatos (WR) de la NFL utilizando cinemática de quiebre a **10 Hz** (suavizado Savitzky-Golay), **Autoencoders Convolucionales 1D** y validación predictiva **LOOCV Zero-Leakage** ponderada por volumen de snaps.

---

## Resumen Ejecutivo

Los prospectos de rondas altas frecuentemente omiten pruebas de agilidad en el NFL Combine (como el *3-Cone Drill*), mientras que el *40-Yard Dash* no captura la capacidad real de generar separación en cortes. Este proyecto demuestra que:

1. **Cobertura del 100%:** Los receptores novatos activos (`N = 62`, 251 intentos y 13,891 fotogramas a 10 Hz) cuentan con rastreo óptico en rutas de quiebre, superando el sesgo de omisión del cronómetro tradicional.
2. **El mito del cronómetro (`N = 57`):**
   * **40-Yard Dash (velocidad máxima):** `r = -0.044`, `p = 0.7428` *(sin señal estadística en quiebres `MAN_COVERAGE`)*.
   * **10-Yard Split (arranque 0-10 yd):** `r = -0.386`, `p = 0.0030` *(señal significativa)*.
3. **Valor agregado de la física a 10 Hz:** El modelo híbrido que combina `ten_yd_split` con el índice biomecánico intra-fold `I_Quiebre_10Hz` (derivado del *jerk* de frenado, radio de curvatura mínimo y aceleración de salida) supera al enfoque tradicional en el **78.3%** de las muestras *bootstrap* (1,000 iteraciones).

---

## Resultados de Validación LOOCV Zero-Leakage (`N = 57`)

Todas las transformaciones (estandarización Z-score intra-drill, escalado, entrenamiento del 1D-CAE y regresión Ridge ponderada por snaps) se ejecutaron estrictamente dentro de cada *fold* de `LeaveOneOut`.

| Modelo (LOOCV Ponderado) | MAE (yd) | RMSE (yd) | r_LOOCV | p_valor |
| :--- | :---: | :---: | :---: | :---: |
| 1. Tradicional (40yd + 10yd) | 0.2188 | 0.2995 | +0.252 | 0.0584 |
| **2. Híbrido Física Manual (10 Hz)** | **0.2271** | **0.3032** | **+0.297** | **0.0247** |
| 3. Híbrido Deep Learning 4D (1D-CAE) | 0.2271 | 0.3110 | +0.257 | 0.0534 |
| 4. Híbrido Latente Anidado 1D | 0.2247 | 0.3094 | +0.209 | 0.1186 |

* **Ganancia neta de correlación ($\Delta r$):** `+0.034` | IC 95%: `[-0.077, +0.111]`

---

## Top 6 Receptores Día 3 / UDFA por Eficiencia Biomecánica

| Jugador | Draft Year | Ronda | Snaps MAN | 10-Yard Split (s) | I_Quiebre_10Hz (OOF) | Predicción Física (yd) | Separación Real MAN (yd) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Kayshon Boutte | 2023 | 6 | 9 | 1.58 | +2.891 | 1.993 | 1.703 |
| Derius Davis | 2023 | 4 | 4 | 1.46 | +1.911 | 2.349 | 4.035 |
| Xavier Hutchinson | 2023 | 6 | 32 | 1.55 | +1.527 | 2.031 | 2.567 |
| Arian Smith | 2025 | 4 | 32 | 1.51 | +1.421 | 2.204 | 1.997 |
| Malik Heath | 2023 | UDFA | 21 | 1.53 | +1.187 | 2.110 | 2.465 |
| Tyler Scott | 2023 | 4 | 39 | 1.51 | +1.078 | 2.188 | 2.121 |

---

## Evidencia Visual

1. **Cobertura de Scouting (10 Hz vs. Combine tradicional)**  
   ![Cobertura Scouting WR](docs/images/fig_01_cobertura_scouting_wr.png)

2. **El mito del 40-Yard Dash frente al 10-Yard Split**  
   ![Mito 40yd vs 10yd](docs/images/fig_02_mito_40yd_vs_10yd.png)

3. **Trayectorias calibradas a 10 Hz (Dagger vs. Curl)**  
   ![Trayectorias Calibradas 10 Hz](docs/images/fig_03_trayectorias_calibradas_10hz.png)

4. **Autoencoder Convolucional 1D (Convergencia y reconstrucción)**  
   ![Autoencoder 1D Zero Leakage](docs/images/fig_04_autoencoder_zero_leakage.png)

5. **Validación final y Matriz de Scouting Zero-Leakage**  
   ![Scouting Final Zero Leakage](docs/images/fig_05_scouting_final_zero_leakage.png)

---

## Estructura del Repositorio

```text
nfl-separation-kinematics-10hz/
├── docs/
│   └── images/
│       ├── fig_01_cobertura_scouting_wr.png
│       ├── fig_02_mito_40yd_vs_10yd.png
│       ├── fig_03_trayectorias_calibradas_10hz.png
│       ├── fig_04_autoencoder_zero_leakage.png
│       └── fig_05_scouting_final_zero_leakage.png
├── nfl_separation_kinematics_10hz.ipynb
├── resultados_loocv_zero_leakage_v2.csv
├── predicciones_scouting_wr_10hz_anon_v2.csv
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```
## Reproducibilidad Local

Sigue estos pasos para ejecutar el proyecto y reproducir todos los resultados y figuras en tu máquina local:

### 1. Clonar el repositorio
```bash
git clone [https://github.com/edsondaniel99/nfl-separation-kinematics-10hz.git](https://github.com/edsondaniel99/nfl-separation-kinematics-10hz.git)
cd nfl-separation-kinematics-10hz


### 2. Crear y activar un entorno virtual (`venv`)
* **En Windows (PowerShell):**
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```
* **En macOS / Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Instalar dependencias
```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Preparar los datos crudos
Por motivos de tamaño y licencia, los archivos crudos de la NFL **no están incluidos** en este repositorio. Crea una carpeta llamada `data/` en la raíz del proyecto y coloca ahí estos 5 archivos CSV:

* `players.csv`
* `games.csv`
* `player_play.csv`
* `combine_results.csv`
* `combine_tracking.csv`

*(Opcional: si guardas los CSV en otra ruta, define la variable de entorno `NFL_DATA_DIR` apuntando a esa carpeta).*

### 5. Ejecutar el cuaderno
Abre `nfl_separation_kinematics_10hz.ipynb` en Jupyter o VS Code, selecciona el kernel de tu entorno virtual (`.venv`) y ejecuta todas las celdas en orden. El script detecta automáticamente el entorno local y guarda los resultados y las 5 figuras en `data/`.
