# Wildlife Telemetry Movement Stats

MoveApps Python App  
Github repository: github.com/toshi-taz/moveapps-movement-stats

## Description

Computes basic movement statistics (step length, turning angle, speed) from wildlife telemetry trajectories. Designed for sea turtle monitoring data from FFCM Campamentos Tortugueros, Quintana Roo.

## Documentation

### Application scope

#### Generality of App usability

This App was developed primarily for sea turtle telemetry data collected at FFCM Campamentos Tortugueros (Quintana Roo, Mexico), but is compatible with any GPS tracking data formatted as a `MovingPandas.TrajectoryCollection`.

#### Required data properties

The App requires a minimum of 2 location fixes per individual.

### Input type

`MovingPandas.TrajectoryCollection`

### Output type

`MovingPandas.TrajectoryCollection`

### Artifacts

- `movement_stats.csv` — summary table with records, total distance, and time range per individual
- `distance_plot.png` — bar chart of total distance per individual

### Parameters

None required.

## Author

Alexander Toshiro Bataz López  
Ingeniería en Sistemas Energéticos y Redes Inteligentes — UPIEM–IPN  
Conservation Technology | Wildlife Telemetry | IoT Sensor Networks
