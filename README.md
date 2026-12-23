<p align="center"><img src="assets/header.svg" width="100%" alt="Abdallah Elshenawy, transportation safety and traffic operations research. Animated time-space diagram of vehicles queuing and discharging at a traffic signal."></p>

<p align="center"><a href="assets/Abdallah_Elshenawy_CV.pdf"><img src="assets/btn-cv.svg" height="42" alt="Curriculum vitae (PDF)"></a>
<a href="https://www.linkedin.com/in/abdallah-elshenawy-m-sc-9475a6201/"><img src="assets/btn-linkedin.svg" height="42" alt="LinkedIn"></a>
<a href="https://orcid.org/0009-0005-9501-7052"><img src="assets/btn-orcid.svg" height="42" alt="ORCID"></a>
<a href="mailto:shenawyyy@vt.edu"><img src="assets/btn-email.svg" height="42" alt="Email"></a></p>

## About

I am an M.S. student in civil engineering (transportation) at Virginia Tech and a graduate research assistant at the Virginia Tech Transportation Institute. I use vehicle trajectories, crash records and simulation to study how signalized intersections and freeways perform and where they put road users at risk.

## Research workflow

<p align="center"><img src="assets/workflow.svg" width="100%" alt="Data (trajectories, crash records, signal timing), then processing, then modeling, then decisions on site screening and signal timing."></p>

## M.S. thesis

*Extracting Intersection Measures of Effectiveness from Vehicle Trajectory Data for Traffic Model Calibration and Traffic Signal Timing Evaluation and Optimization.* Virginia Tech, defended November 2026. Chair: Hesham A. Rakha. Committee: Mohamed Farag and Md Sami Hasnine.

The thesis develops a pipeline that computes intersection measures of effectiveness from vehicle trajectory data and checks each one before use. The VTechWorks link will be added when the repository releases it.

## Thesis papers

### 1. Assessing the reliability of camera-derived vehicle trajectory data for performance measures and microsimulation calibration

Accepted for presentation at TRB 2027; under review at *Transportation Research Record*. [Code](https://github.com/AbdallahHElshenawy/intersection-trajectory-moes)

The pipeline is applied to two hours of camera-derived trajectories at an actuated intersection in Blacksburg, Virginia. Counts, peak hour factor, free-flow speed and standstill spacing passed independent checks. Saturation flow rate did not, because only one of eight lanes had enough accepted headways. Noise in the GPS-derived speed inflated stops per vehicle.

### 2. Comparison of LDR and Webster-Cobb signal timing optimization for actuated and fixed-time control using modeling and empirical data

Accepted for presentation at TRB 2027; under review at *Transportation Research Record*.

VISSIM and INTEGRATION models are calibrated with the measures that passed, then used to compare the Laguna-Du-Rakha (LDR) and Webster-Cobb methods at 18 demand levels. The two gave similar delay below a critical flow ratio of about 0.5. At 0.97, Webster-Cobb delay was 69% higher than LDR delay under actuated control and more than twice as high under fixed-time control.

### 3. An end-to-end pipeline for extracting intersection measures of effectiveness from vehicle trajectory data: application to the NGSIM Peachtree Street corridor

Submitted to *Sensors*, 2026. [Code](https://github.com/AbdallahHElshenawy/ngsim-peachtree-moes)

The pipeline is extended to five intersections in Atlanta, Georgia, with a corridor partition that gives each approach its own spillback and discharge lengths. Control delay ranged from 3.7 to 33.0 s and saturation flow rate from 1329 to 1863 veh/h/ln.

## Other research code

| Project | Data | Methods |
|---|---|---|
| [Intersection safety screening](https://github.com/AbdallahHElshenawy/intersection-safety-screening) | California HSIS | Negative binomial safety performance functions |
| [US-101 trajectory processing](https://github.com/AbdallahHElshenawy/ngsim-us101-trajectory-processing) | NGSIM | Kernel smoothing and physical consistency checks |

## Published work

- Crumb rubber and low-density polyethylene modified asphalt pavement assessment: a mechanical, environmental, and life cycle cost analysis study. [*Sustainability*, 2025](https://doi.org/10.3390/su17135785).
- Examining the viability of sustainable concrete reconstruction in post-conflict areas. CSCE, 2025.
- Evaluating the fatigue resistance of sustainable modified binder blends. CSCE, NCUR and EURECA, 2025.

## Research interests

- Road safety and crash modeling
- Traffic flow, operations and signal control
- Vehicle trajectory data, connected and automated vehicles
- Traffic simulation and machine learning for transportation

## Education

- **Virginia Tech**, M.S. in civil engineering, transportation focus, 2025 to 2026
- **The American University in Cairo**, B.S. in construction engineering, summa cum laude, 2020 to 2024

## Tools

Python, R, C/C++, VISSIM, INTEGRATION, QUEENSOD, AutoCAD, Civil 3D
