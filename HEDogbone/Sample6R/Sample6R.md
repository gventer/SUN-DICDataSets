# Stainless Steel Sample 6R

## 1. General Information
  |Parameter      | Description           |
  |---------------|-----------------------|
  |Specimen ID    | Sample 6R             |
  |Test date      | 17 November 2026      |
  |Performed by   | Gerhard Venter        |
  |Test location  | Hochschule Esslingen  |

This file records specimen-specific information and the tests performed on Sample 6R. The common equipment and stereo calibration setup are described in `GeneralDescription.md`. In the `HEDogbone` directory.

## 2. Specimen Details
-   **Material:** Stainless steel 1.4307 (Additional detail provided in the `Material` directory)
-   **Orientation:** Loading direction in the rolling direction
-   **Thickness:** 0.95 mm
-   **Test-section width:** 12.5 mm
-   **Test-section length:** 80 mm
-   **Overall specimen length:** 180 mm
-   **Grip tabs:** 20 mm wide and 40 mm long
-   **Geometry and material composition:** Additional details are provided in the `SpecimenDetails` directory.

The specimen has a dogbone geometry. Only part of the 80 mm long test section is visible in the DIC images. The field of view captures a portion of the test section because approximately uniform strain is expected in this region.

## 3. Surface Preparation
The speckle pattern was applied manually using spray cans:

1.  A white matte basecoat was applied
2.  Black matte speckles were applied over the white background

## 5. Tests Performed
**Note:** There are some slip in the one (left) grip as can be seen in the x-displacement results for `Test1`, `Test2`, `Test3` and `TestPlastic`.  This was not the case for the `Sample6` tests.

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

### 5.3. Tests 1, 2 and 3 -- Linear Elastic Loading
Three nominally identical tests were performed to investigate the linear elastic response of the specimen.  The prescribed load steps were:

| Step  |     Load [N] |
|-------|--------------|
| 1     |           20 |
| 2     |          360 |
| 3     |          480 |
| 4     |          600 |
| 5     |          720 |
| 6     |          840 |
| 7     |          960 |
| 8     |         1080 |
| 9     |         1200 |

At each loading step, the UTM was stopped under load control and an image was acquired manually. The loading sequence was repeated three times, producing the following datasets:

-   `Test1`
-   `Test2`
-   `Test3`

No intentional changes were made to the experimental setup between the three tests.

**Purpose:** These tests were intended to investigate the linear elastic response and provide data for estimating Young's modulus (E) and Poisson's ratio (ν).  Three tests were performed to investigate repeatability.

### 5.4. TestPlastic -- Extended Loading into the Plastic Region
The final test in the series investigated the specimen response beyond the linear elastic region.  The prescribed load steps were:

| Step  |     Load [N] |
|-------|--------------|
|  1    |           20 |
|  2    |          500 |
|  3    |         1000 |
|  4    |         1500 |
|  5    |         2000 |
|  6    |         2500 |
|  7    |         3000 |
|  8    |         3500 |
|  9    |         4000 |
| 10    |         4500 |
| 11    |         5000 |
| 12    |         5500 |
| 13    |         6000 |
| 14    |         6500 |
| 15    |         7000 |
| 16    |         7500 |

At each loading step, the UTM was stopped under load control and an image was acquired manually. The specimen was loaded well into the plastic deformation range but did not fracture.

**Important Notes:** 
- From around step 5 or so there was significant slip in the one grip as is evident from the x displacement results
- From around step 9 there was significant separation of the paint from the specimen.  From this point onwards the DIC software cannot correlate the images anymore