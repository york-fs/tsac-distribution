# TSAC Distribution Board

![Revision](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fyork-fs.github.io%2Ftsac-distribution%2Finfo.json&query=%24.revision&label=Revision)
![Pad Count](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fyork-fs.github.io%2Ftsac-distribution%2Finfo.json&query=%24.pad_count&label=Pad%20Count)
![Via Count](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fyork-fs.github.io%2Ftsac-distribution%2Finfo.json&query=%24.via_count&label=Via%20Count)
![ERC Status](https://img.shields.io/endpoint?url=https%3A%2F%2Fyork-fs.github.io%2Ftsac-distribution%2Ferc.json)
![DRC Status](https://img.shields.io/endpoint?url=https%3A%2F%2Fyork-fs.github.io%2Ftsac-distribution%2Fdrc.json)

The TSAC distribution board is the interface between the PCBs inside the TSAC and the rest of the LVS. It connects to
the rear distribution board on the car, or the charger distribution board when charging, via a 35-pin AMPSEAL connector.

[Latest Release](https://github.com/york-fs/tsac-distribution/releases/latest)
[Interactive BOM](https://york-fs.github.io/tsac-distribution/ibom.html)

## Features

* **AMS, IMD, Precharge, and HV Detection Connections**
* **Three Fan Power Outputs**
* **High Voltage Interlock Loop (HVIL) in the Shutdown Circuit**
* **Separate Shutdown Circuit Paths for the AMS Board and Precharge**
* **AMS and IMD Reset and Warning Light Connections**
* **Split Termination for the CAN Bus**

![Render Preview](docs/render.jpg)

## Cloning

A recursive clone must be used to download the `kicad-library` repository:

    git clone --recursive https://github.com/york-fs/tsac-distribution.git
