# ML-Training-Data-for-Junction-Detection-in-LFR

Sensor time-series dataset collected from a **10-sensor IR array** on a Line Follower Robot (LFR) for two supervised learning tasks:

1. **Junction Detection** (`Junction Detection/`) — classifying the junction geometry encountered (`3_Line_Junction`, `4_Line_Junction`, `Sharp_Turn`).
2. **Finding Directions Available** (`Finding Directions Available/`) — identifying the outgoing turn/path options available at the junction (`Forward_Left`, `Forward_Right`, `Left_Right`, `Left`, `Right`).

> **Orientation convention:** In every diagram below, the robot enters the junction **from the bottom**, traveling **upward**.

---

## Dataset Format & Structure

Each `.csv` sample captures a single pass over a junction as **30 readings** sampled every **15 ms** (`0` to `435` ms) across 10 binary IR sensors (`ir1`–`ir10`):

```csv
timestamp,ir1,ir2,ir3,ir4,ir5,ir6,ir7,ir8,ir9,ir10
0,0,0,0,0,0,1,0,0,0,0
15,0,0,0,0,0,1,0,0,0,0
...
```

### Repository Layout

```text
ML-Training-Data-for-Junction-Detection-in-LFR/
├── README.md
├── images/                             # Junction & direction reference diagrams
├── Junction Detection/                 # 869 CSV files (3 junction classes)
│   ├── 3_Line_Junction-1 ... -12       #   357 files
│   ├── 4_Line_Junction-1 ... -5        #   140 files
│   └── Sharp_Turn-1 ... -10            #   372 files
└── Finding Directions Available/       # 729 CSV files (5 direction classes)
    ├── Forward_Left-1 ... -3           #    99 files
    ├── Forward_Right-1 ... -3          #    80 files
    ├── Left_Right-1 ... -6             #   178 files
    ├── Left-1 ... -5                   #   190 files
    └── Right-1 ... -5                  #   182 files
```

---

## Dataset-to-Diagram Mapping

### 1. Four-Line Junctions (`4_Line_Junction`)

Located in `Junction Detection/4_Line_Junction-*` (**140 samples total**).

| Diagram | Image File | Junction Detection Dataset | Geometry Description | Samples |
| :---: | --- | --- | --- | :---: |
| <img src="images/quad-1.png" width="130" alt="quad-1"> | `quad-1.png` | `4_Line_Junction-1` | 4-way orthogonal cross (`+`): straight ahead, 90° left, and 90° right | 37 |
| <img src="images/quad-2.png" width="130" alt="quad-2"> | `quad-2.png` | `4_Line_Junction-2` | 4-way junction with forward-angled left & right branches | 35 |
| <img src="images/quad-3.png" width="130" alt="quad-3"> | `quad-3.png` | `4_Line_Junction-3` | 4-way junction with backward-angled left & right branches | 20 |

> **Note:** `4_Line_Junction-4` (29 samples) and `4_Line_Junction-5` (19 samples) contain asymmetric 4-line junction variations without separate diagram files.

---

### 2. Three-Line Junctions (`3_Line_Junction`) & Available Directions

Each 3-line junction subfolder in `Junction Detection/` pairs 1-to-1 with a direction subfolder in `Finding Directions Available/` (**357 samples total** across 12 geometries).

#### Forward + Left (`Forward_Left`)

| Diagram | Image File | Junction Detection Dataset | Finding Directions Dataset | Geometry Description | Samples |
| :---: | --- | --- | --- | --- | :---: |
| <img src="images/tri-1_fL-1.png" width="130" alt="tri-1_fL-1"> | `tri-1_fL-1.png` | `3_Line_Junction-1` | `Forward_Left-1` | Straight ahead + forward-angled left branch | 36 |
| <img src="images/tri-2_fL-2.png" width="130" alt="tri-2_fL-2"> | `tri-2_fL-2.png` | `3_Line_Junction-2` | `Forward_Left-2` | Straight ahead + 90° left branch | 34 |
| <img src="images/tri-3_fL-3.png" width="130" alt="tri-3_fL-3"> | `tri-3_fL-3.png` | `3_Line_Junction-3` | `Forward_Left-3` | Straight ahead + backward-angled left branch | 29 |

#### Forward + Right (`Forward_Right`)

| Diagram | Image File | Junction Detection Dataset | Finding Directions Dataset | Geometry Description | Samples |
| :---: | --- | --- | --- | --- | :---: |
| <img src="images/tri-4_fR-1.png" width="130" alt="tri-4_fR-1"> | `tri-4_fR-1.png` | `3_Line_Junction-4` | `Forward_Right-1` | Straight ahead + forward-angled right branch | 31 |
| <img src="images/tri-5_fR-2.png" width="130" alt="tri-5_fR-2"> | `tri-5_fR-2.png` | `3_Line_Junction-5` | `Forward_Right-2` | Straight ahead + 90° right branch | 32 |
| <img src="images/tri-6_fR-3.png" width="130" alt="tri-6_fR-3"> | `tri-6_fR-3.png` | `3_Line_Junction-6` | `Forward_Right-3` | Straight ahead + backward-angled right branch | 17 |

#### Left + Right (`Left_Right`)

| Diagram | Image File | Junction Detection Dataset | Finding Directions Dataset | Geometry Description | Samples |
| :---: | --- | --- | --- | --- | :---: |
| <img src="images/tri-7_IR-1.png" width="130" alt="tri-7_IR-1"> | `tri-7_IR-1.png` | `3_Line_Junction-7` | `Left_Right-1` | Y-junction: forward-angled left & forward-angled right branches | 35 |
| <img src="images/tri-8_IR-2.png" width="130" alt="tri-8_IR-2"> | `tri-8_IR-2.png` | `3_Line_Junction-8` | `Left_Right-2` | 90° left branch + forward-angled right branch | 26 |
| <img src="images/tri-9_IR-3.png" width="130" alt="tri-9_IR-3"> | `tri-9_IR-3.png` | `3_Line_Junction-9` | `Left_Right-3` | Forward-angled left branch + 90° right branch | 38 |
| <img src="images/tri-10_IR-4.png" width="130" alt="tri-10_IR-4"> | `tri-10_IR-4.png` | `3_Line_Junction-10` | `Left_Right-4` | T-junction: 90° left & 90° right branches | 28 |
| <img src="images/tri-11_IR-5.png" width="130" alt="tri-11_IR-5"> | `tri-11_IR-5.png` | `3_Line_Junction-11` | `Left_Right-5` | Backward-angled left branch + 90° right branch | 26 |
| <img src="images/tri-12_IR-6.png" width="130" alt="tri-12_IR-6"> | `tri-12_IR-6.png` | `3_Line_Junction-12` | `Left_Right-6` | 90° left branch + backward-angled right branch | 25 |

---

### 3. Sharp Turns / Two-Line Junctions (`Sharp_Turn`) & Available Directions

Each sharp turn subfolder in `Junction Detection/` pairs with a `Left-*` or `Right-*` subfolder in `Finding Directions Available/` (**372 samples total** across 10 folders).

#### Left Turns (`Left`)

| Diagram | Image File | Junction Detection Dataset | Finding Directions Dataset | Geometry Description | Samples |
| :---: | --- | --- | --- | --- | :---: |
| <img src="images/sharp-turn_1_5_L-1_L-3.png" width="130" alt="sharp-turn_1_5_L-1_L-3"> | `sharp-turn_1_5_L-1_L-3.png` | `Sharp_Turn-1`<br>`Sharp_Turn-5` | `Left-1`<br>`Left-3` | 90° sharp left turn | 29<br>50 |
| <img src="images/sharp-turn_2_10_L-2_L-5.png" width="130" alt="sharp-turn_2_10_L-2_L-5"> | `sharp-turn_2_10_L-2_L-5.png` | `Sharp_Turn-2`<br>`Sharp_Turn-10` | `Left-2`<br>`Left-5` | Acute (backward-angled) sharp left turn | 29<br>33 |
| <img src="images/sharp-turn_6_L-4.png" width="130" alt="sharp-turn_6_L-4"> | `sharp-turn_6_L-4.png` | `Sharp_Turn-6` | `Left-4` | Obtuse (forward-angled) left turn | 49 |

#### Right Turns (`Right`)

| Diagram | Image File | Junction Detection Dataset | Finding Directions Dataset | Geometry Description | Samples |
| :---: | --- | --- | --- | --- | :---: |
| <img src="images/sharp-turn_3_7_R-1_R-3.png" width="130" alt="sharp-turn_3_7_R-1_R-3"> | `sharp-turn_3_7_R-1_R-3.png` | `Sharp_Turn-3`<br>`Sharp_Turn-7` | `Right-1`<br>`Right-3` | 90° sharp right turn | 32<br>43 |
| <img src="images/sharp-turn_4_9_R-2_R-5.png" width="130" alt="sharp-turn_4_9_R-2_R-5"> | `sharp-turn_4_9_R-2_R-5.png` | `Sharp_Turn-4`<br>`Sharp_Turn-9` | `Right-2`<br>`Right-5` | Acute (backward-angled) sharp right turn | 24<br>35 |
| <img src="images/sharp-turn_8_R-4.png" width="130" alt="sharp-turn_8_R-4"> | `sharp-turn_8_R-4.png` | `Sharp_Turn-8` | `Right-4` | Obtuse (forward-angled) right turn | 48 |
