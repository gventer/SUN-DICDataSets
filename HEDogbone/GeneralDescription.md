# DIC Experimental Test Series -- General Description


## 1. Purpose and Scope
This document describes the common experimental equipment, setup and procedures used for the `HEDogbone` DIC tensile-test series. It is intended to provide information that applies across multiple specimens.

The test series consists of two Stainless Steel and three plastic samples.  Each in the form of a dogbone.  There is a slight difference in geometry between the Stainless Steel and plastic samples.  The series include:

- **Sample6** - Stainless Steel material loaded perpendicular to the rolling direction
- **Sample6R** - Same Stainless Steel material loaded in the rolling direction
- **PP**, **LDPE** and **LA66** - Three plastic samples

## 2. Experimental Equipment
All tests used the same experimental equipment as outlined below.

### 2.1. Universal Testing Machine
  |Parameter                    |Value                       |
  |-----------------------------|----------------------------|
  |Manufacturer and model       | Zwick-Roell Z100           |
  |Load cell                    | Zwick-Roell 100 kN Series K|
  |Grip type and arrangement    | Flat grips                 |
  |Control mode                 | Position control           |
  |Loading rate                 | 2 mm/min                   |
  |Holding mode                 | Load control               |

### 2.2. DIC System
The experiments were performed using a Dantec DIC system at Hochschule Esslingen.  Two cameras were used in a stereo arrangement. Camera 2 is also also available to be used for 2D (planar) DIC because it was positioned approximately perpendicular to the specimen surface.

  |Parameter                 | Value                       |
  |--------------------------|-----------------------------|
  |DIC system                | Dantec                      |
  |Camera interface          | USB 3.0                     |
  |Camera sensor             | CMOS                        |
  |Image resolution          | 4096 × 3000 pixels          |
  |Pixel pitch               | 3.45 µm                     |
  |Sensor width              | 14.13 mm                    |
  |Sensor height             | 10.35 mm                    |
  |Sensor diagonal           | 17.52 mm                    |
  |Image bit depth           | 12-bit (stored in 16-bit)   |
  |Lens                      | VT-Lens macro, C-mount      |
  |Focal length              | 50 mm                       |
  |Lens rated resolution     | 24 Mpx                      |
  |Lens rated sensor format  | 4/3 inch                    |
  |Aperture                  | f/8                         |
  |Lighting                  | Two sets of blue LED lights |
  |Camera Gain               | 1                           |

Images are extracted from the Dantec HD5 files and retained in both the original 12-bit format (right aligned in 16-bit space) and an 8-bit converted format.

### 2.3. Camera Arrangement and DIC Modes
Both cameras can be used together for stereo DIC.

-   **Stereo DIC:** Both cameras are used, with the stereo geometry determined by the calibration procedure described below.  For each experiment, the calibration parameters are provided as a text file as exported from Dantec
-   **2D DIC:** Camera 2 can be used independently. It was positioned approximately perpendicular to the specimen surface

Camera 2 has an estimated downward viewing angle of approximately 10° relative to the specimen plane because the camera mounting height could not be adjusted. This angle should be considered when interpreting 2D DIC measurements.

**Important:** The calibration described below applies to the
stereo DIC arrangement only. No calibration is performed for the 2D DIC measurements using Camera 2. Consequently, 2D DIC displacement results are initially expressed in pixels unless a separate scale conversion is established. Strain can be calculated from image-coordinate displacement gradients, subject to the assumptions and limitations of the 2D
measurement.

### 2.4. Image Acquisition
Image acquisition was performed manually for the quasi-static tests described in the sample-specific records.

At each prescribed load increment:

1.  The UTM is brought to the target value using the specified control mode
2.  The machine is stopped while maintaining the applied load
3.  An image is acquired manually
4.  The next increment is applied

The acquisition rate is therefore determined by the prescribed loading steps and manual image capture, rather than by continuous recording at the camera's maximum frame rate.


## 3. Stereo Calibration
A stereo calibration is performed for stereo DIC using the Dantec calibration procedure.

The calibration files exported from the Dantec software are stored in the `Calibration` directory for each specimen.

  |Parameter                     | Value                     |
  |------------------------------|---------------------------|
  |Calibration target            | Printed checkerboard      |
  |Checkerboard layout           | 9 × 9 squares             |
  |Square dimensions             | 8 × 8 mm                  |
  |Target backing                | Flat plastic plate        |
  |Number of calibration images  | 25                        |

A photograph of the calibration plate is provided in the `Photos` directory.  This calibration is **not** used for 2D DIC with Camera 2. No 2D calibration procedure is performed as part of the setup described here.

## 4. General Test Procedure
Typical tests types in this series include:

-   **Noise floor:** Images acquired without intentionally applied load or displacement, to assess apparent measurement variation
-   **Rigid body motion (RBM):** Images acquired while the specimen is translated by prescribed increments, to assess displacement measurement response.  For these tests the specimen was clamped at the top, free at the bottom and loaded in 0.1 mm increments between 0 and 1 mm using the UTM crosshead displacement
-   **Elastic loading:** Repeated loading steps intended to remain in the linear elastic range for the Stainless Steel samples.  Three test are repeated and labelled as **Test1**, **Test2** and **Test3**
-   **Plastic loading:** Loading beyond the linear elastic range to investigate large deformations.  Only a single test is included and was performed after the elastic loading cases

## 5. DIC Processing and Reporting
The data sets are provided for own use with the DIC software of your choice.  However, a 2D analysis is setup in each case using SUN-DIC for both the 8-bit and 16-bit images.  These are provided as SUN-DIC `.ini` files which can be loaded into the SUN-DIC GUI using the `File->Import Settings File` option.  Once the settings file is loaded into the GUI, an analysis can be started and post-processing can be performed.  The following processing parameters were used for these SUN-DIC setup files:

  |Parameter                                  | Value          |
  |-------------------------------------------|----------------|
  |DIC software and version                   | SUN-DIC        |
  |DIC mode                                   | 2D             |
  |Reference image                            | Image 0        |
  |Subset size                                | 33 px          |
  |Step size                                  | 11 px          |
  |Correlation criterion                      | ZNSSD          |
  |Interpolation method                       | 3rd Order      |
  |Shape function                             | Affine         |

For 2D DIC, the specimen is loaded in the x direction. The load is applied to the RHS of the specimen in the positive direction.  The displacement is retained in pixels and no physical scale is introduced.