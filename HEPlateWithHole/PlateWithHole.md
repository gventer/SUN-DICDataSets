# Plate with Hole

## 1. General Information
  | Parameter       | Description
  | ----------------| ---------------------------------|
  | Specimen ID     | Plate with Hole                  | 
  | Test date       | 20 November 2026                 | 
  | Performed by    | Gerhard Venter                   | 
  | Test location   | Hochschule Esslingen             | 
  | Common setup    | Refer to `GeneralDescription.md` | 

This file records specimen-specific information and the tests performed on the plate with hole example. The common equipment and stereo calibration setup are described in the `GeneralDescription.md` file.

## 2. Specimen Details
-   **Material:** Dual-phase high-ductility steel (CR440Y780T-DH) with a yield strength of 440-550 MPa UTS of 780-900 MPa
-   **Thickness:** 1.5 mm.
-   **Test-section width (without hole):** 60 mm
-   **Overall specimen length:** 180 mm
-   **Hole diameter:** 12 mm

The specimen has a rectangular cross-section with a whole in the middle.

## 3. Surface Preparation
The speckle pattern was applied manually using spray cans:

1.  A white matte basecoat was applied.
2.  Black matte speckles were applied over the white background.

## 4. DIC Configuration for This Specimen
The common camera and lens specifications, camera arrangement and stereo calibration are documented in `GeneralDescription.md`.

For this specimen:
-   Both cameras were available and arranged for stereo DIC.
-   Camera 2, positioned approximately perpendicular to the specimen, was used independently for 2D DIC.
-   The stereo calibration was used for stereo DIC only.
-   No calibration was performed for the 2D DIC measurements using Camera 2.
-   Camera 2 had an estimated downward viewing angle of approximately 10° relative to the specimen plane.

The stereo angle and stand-off distance are provided in the common setup document.

## 5. Tests Performed

### 5.1. Noise Floor
The noise-floor test was performed to assess apparent DIC measurement variation under nominally stationary conditions.

-   **Number of images:** 11.
-   **Applied load/displacement:** None intentionally applied during
    image acquisition.
-   **Specimen restraint:** Clamped only at the upper edge.
-   **Image acquisition:** Images acquired manually.

### 5.2. Rigid Body Motion (RBM)
The rigid body motion test was performed to assess the DIC displacement response to a prescribed translation.

-   **Number of images:** 11.
-   **Displacement direction:** Vertical, in the positive x-direction.
-   **Displacement increment:** 0.1 mm.
-   **Displacement range:** 0--1.0 mm.
-   **Specimen restraint:** Clamped only at the upper edge.
-   **Motion:** The specimen was translated upwards.
-   **Image acquisition:** Images acquired manually at each displacement increment.

### 5.3. Tests 1, 2 and 3 -- Linear Elastic Loading
Three nominally identical tests were performed to investigate the linear elastic response of the specimen.

**Note:** It seems that there may have been some slip in the one grip.

The prescribed load steps were:

|     Step  | Load [N]  |
|-----------|-----------|
|       1   |        20 |
|       2   |       500 |
|       3   |      1000 |
|       4   |      1500 |
|       5   |      2000 |
|       6   |      2500 |
|       7   |      3000 |
|       8   |      3500 |
|       9   |      4000 |
|      10   |      4500 |
|      11   |      5000 |
|      12   |      5500 |
|      13   |      6000 |
|      14   |      6500 |
|      15   |      7000 |     
|      16   |      7500 |   

At each loading step, the UTM was stopped under load control and an image was acquired manually.

The loading sequence was repeated three times, producing the following datasets:

-   `Test1`
-   `Test2`
-   `Test3`

No intentional changes were made to the experimental setup between the
three tests.

**Purpose:** These tests were intended to investigate the linear elastic response and provide data for estimating Young's modulus (E) and Poisson's ratio (ν).  Three tests were performed to investigate repeatability.

### 5.4. TestPlastic -- Extended Loading into the Plastic Region
The final test in the series investigated the specimen response beyond the linear elastic region.

The prescribed load steps were:

|    Step |   Load [N] |
|---------|------------|
|       1 |         20 |
|       2 |       1000 |
|       3 |       2000 |
|       4 |       3000 |
|       5 |       4000 |
|       6 |       5000 |
|       7 |       6000 |
|       8 |       7000 |
|       9 |       8000 |
|      10 |       9000 |
|      11 |      10000 |
|      12 |      11000 |
|      13 |      12000 |       
|      14 |      13000 |       

At each loading step, the UTM was stopped under load control and an image was acquired manually.

The specimen was loaded well into the plastic deformation range but did not fracture.