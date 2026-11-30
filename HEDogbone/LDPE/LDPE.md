# LDPE Plastic Sample

## 1. General Information
  |Parameter      | Description           |
  |---------------|-----------------------|
  |Specimen ID    | LDPE                  |
  |Test date      | 19 November 2026      |
  |Performed by   | Gerhard Venter        |
  |Test location  | Hochschule Esslingen  |

This file records specimen-specific information and the tests performed on the LDPE plastic sample. The common equipment and stereo calibration setup are described in `GeneralDescription.md`. In the `HEDogbone` directory.

## 2. Specimen Details
-   **Material:** LDPE
-   **Thickness:** 4 mm
-   **Test-section width:** 10 mm
-   **Test-section length:** 80 mm
-   **Overall specimen length:** 170 mm
-   **Grip tabs:** 20 mm wide and 30 mm long

The specimen has a dogbone geometry. Only part of the 80 mm long test section is visible in the DIC images. The field of view captures a portion of the test section because approximately uniform strain is expected in this region.

## 3. Surface Preparation
The speckle pattern was applied manually using spray cans:

1.  A white matte basecoat was applied
2.  Black matte speckles were applied over the white background

## 5. Tests Performed

### 5.1. Noise Floor
The noise-floor test was performed to assess apparent DIC measurement variation under nominally stationary conditions.

-   **Number of images:** 11
-   **Applied load/displacement:** None intentionally applied during image acquisition
-   **Specimen restraint:** Clamped only at the upper edge
-   **Image acquisition:** Images acquired manually

### 5.2. Rigid Body Motion (RBM)
The rigid body motion test was performed to assess the DIC displacement response to a prescribed translation.

-   **Number of images:** 11
-   **Displacement direction:** Vertical, in the positive x-direction
-   **Displacement increment:** 0.1 mm
-   **Displacement range:** 0--1.0 mm
-   **Specimen restraint:** Clamped only at the upper edge
-   **Motion:** The specimen was translated upwards
-   **Image acquisition:** Images acquired manually at each displacement increment

### 5.3. Test -- Large Deformation Tensile Test
Only a single tensile test was performed on this sample.  The specimen was loaded to cause large deformations.  The test was performed with 100 N intervals and the sample failed after a load of 500 N was applied.  

**Note:** For this specimen the speckle pattern started to crack and separate from the sample after 100 N was applied.  DIC may thus struggle with the correlation after this point.

The prescribed load steps were:

| Step  |     Load [N] |
|-------|--------------|
|  1    |           10 |
|  2    |          100 |
|  3    |          200 |
|  4    |          300 |
|  5    |          400 |
|  6    |          500 |

**Note:** In this Due to the large deformations, a relative correlation strategy may be required when performing the DIC analysis.

At each loading step, the UTM was stopped under load control and an image was acquired manually. 