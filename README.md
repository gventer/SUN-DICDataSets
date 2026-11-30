# SUN-DICDataSets

---

# Digital Image Correlation (DIC) Data Sets for SUN-DIC

This repository provides experimental image data, specimen information, and example configuration files for use with [SUN-DIC](https://github.com/gventer/SUN-DIC), an open-source Python package for 2D digital image correlation.

The data are arranged by test series and specimen, with SUN-DIC `.ini` configuration files included alongside the image sequences where available.

The repository is intended both for users who want to try SUN-DIC with real experimental data and for researchers who want to inspect or process the image sets with other DIC software. Keep each dataset's directory structure intact when using its configuration files.

# Data Sets

## HEDogbone

[`HEDogbone`](HEDogbone/) contains a tensile-test DIC series of dogbone specimens acquired at Hochschule Esslingen.

The series includes:

- [`Sample6`](HEDogbone/Sample6/) — stainless steel loaded perpendicular to the rolling direction
- [`Sample6R`](HEDogbone/Sample6R/) — the same stainless steel material loaded in the rolling direction
- [`LDPE`](HEDogbone/LDPE/) — low-density polyethylene
- [`PA66`](HEDogbone/PA66/) — polyamide 66
- [`PP`](HEDogbone/PP/) — polypropylene

Start with [`HEDogbone/GeneralDescription.md`](HEDogbone/GeneralDescription.md) for information about the shared experimental equipment, camera arrangement, calibration, procedures, and general DIC processing.

Each specimen directory contains a specimen-specific Markdown description and, where available, test data and SUN-DIC configurations. Additional photographs and stainless-steel material documents are provided in the `Photos` and `SSMaterialData` directories.

The test directories include combinations of:

- **NoiseFloor** — image sequences acquired without intentionally applied load or displacement
- **RBM** — rigid-body-motion sequences
- **Test**, **Test1**, **Test2**, **Test3**, and **TestPlastic** — tensile-test sequences; the exact tests depend on the specimen

Image sequences are provided in `8bit` and `16bit` folders for available tests. The `Camera1` and `Camera2` folders identify the camera used to acquire the images. Calibration project files are provided in calibration directories where available.

## HEPlateWithHole

[`HEPlateWithHole`](HEPlateWithHole/) contains DIC data for tensile tests of plates containing a central hole. The directory-specific documentation provides specimen details, experimental setup, test conditions, and the available image sequences.

The directory may include image sequences, SUN-DIC `.ini` configurations, calibration information, photographs, or supporting material for the plate-with-hole tests. Consult the directory-specific documentation before processing or interpreting the data.

# Using the Data with SUN-DIC

1. Install SUN-DIC using the instructions in the [SUN-DIC repository](https://github.com/gventer/SUN-DIC#installation).

2. Download or clone this repository while retaining its directory structure:

   ```bash
   git clone https://github.com/gventer/SUN-DICDataSets.git
   ```

3. Choose a test series and specimen, then open the corresponding `.ini` file in SUN-DIC.

   The configuration files reference image folders such as:

   ```text
   Camera2/8bit
   Camera2/16bit
   ```

   Keep these folders in their original relative locations.

4. Review the series and specimen documentation before interpreting the results.

The included configuration files are example analysis setups and may need to be adjusted for:

- your SUN-DIC version
- your analysis objectives
- the selected image sequence
- the image bit depth
- the region of interest
- the desired correlation strategy

The Markdown files document the experimental context and specimen-specific test procedures. The `.ini` files provide SUN-DIC analysis settings. The image sequences can also be used with other DIC software, subject to the applicable data-use terms.

# Notes and Limitations

- This repository contains experimental data and example configurations; SUN-DIC itself is maintained separately.
- The included configurations are set up for 2D analysis using the available camera views.
- Series documentation describes the camera arrangement and limitations associated with the available calibration data.
- Image bit depth, test sequence, calibration availability, and configuration files vary by test series and specimen.
- Consult the corresponding Markdown documentation and `.ini` file before processing a dataset.
- DIC results depend on the analysis settings and experimental conditions.
- The included configurations should be considered starting points rather than guarantees of particular results.
- Some tests involve large deformation or plastic deformation and may require a relative correlation strategy.

# Repository Structure

A simplified view of the repository structure is shown below:

```text
SUN-DICDataSets/
├── HEDogbone/
│   ├── GeneralDescription.md
│   ├── LDPE/
│   │   ├── LDPE.md
│   │   ├── Calibration/
│   │   ├── NoiseFloor/
│   │   ├── RBM/
│   │   └── Test/
│   ├── PA66/
│   │   ├── PA66.md
│   │   ├── Calibration/
│   │   ├── NoiseFloor/
│   │   ├── RBM/
│   │   └── Test/
│   ├── PP/
│   │   ├── PP.md
│   │   ├── Calibration/
│   │   ├── NoiseFloor/
│   │   ├── RBM/
│   │   └── Test/
│   ├── Sample6/
│   │   ├── Sample6.md
│   │   ├── Callibration/
│   │   ├── NoiseFloor/
│   │   ├── RBM/
│   │   ├── Test1/
│   │   ├── Test2/
│   │   ├── Test3/
│   │   └── TestPlastic/
│   ├── Sample6R/
│   │   ├── Sample6R.md
│   │   ├── Calibration/
│   │   ├── NoiseFloor/
│   │   ├── RBM/
│   │   ├── Test1/
│   │   ├── Test2/
│   │   ├── Test3/
│   │   └── TestPlastic/
│   ├── Photos/
│   └── SSMaterialData/
└── HEPlateWithHole/
│   │   ├── GeneralDescription.md
│   │   ├── PlateWithHole.md
│   │   ├── Photos/
│   │   ├── Calibration/
│   │   ├── NoiseFloor/
│   │   ├── RBM/
│   │   ├── Test1/
│   │   ├── Test2/
│   │   ├── Test3/
│   │   └── TestPlastic/
```

Where applicable, an image sequence is generally organized by camera and image bit depth:

```text
TestName/
├── Camera1/
│   ├── 8bit/
│   └── 16bit/
├── Camera2/
│   ├── 8bit/
│   └── 16bit/
├── test_cam2_8bit.ini
└── test_cam2_16bit.ini
```

# Support and Feedback

For questions or issues concerning the datasets, open an issue in this repository.

For questions or issues concerning the SUN-DIC software, use the [SUN-DIC repository](https://github.com/gventer/SUN-DIC).

# Related Project

- [SUN-DIC](https://github.com/gventer/SUN-DIC) — open-source Python software for 2D digital image correlation

# Author

Data sets and documentation maintained by [Gerhard Venter](https://github.com/gventer/).
