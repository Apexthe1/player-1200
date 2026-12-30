# Player 1200

A 3D-printed FPV plane with 1.2 m wingspan, plus the Player 360 mini plane for testing.

![Player 1200 in flight, computer picture](pictures/plane_flying.jpg)

## [Open the guide](https://apexthe1.github.io/player-1200/)

The guide has everything: 58 building steps in 3D, every part on its own, the [shopping list](https://apexthe1.github.io/player-1200/#shopping), the [wiring](https://apexthe1.github.io/player-1200/#wiring), the tests and [how to fly and land](https://apexthe1.github.io/player-1200/#info).

> **Untested:** this design was only calculated and checked on the computer. Nobody has printed or flown it yet. Print beds 01 to 06 first and do every test in the guide.

## Download

| What | File |
|---|---|
| All 35 beds, ready to print | [player_beds.zip](https://github.com/Apexthe1/player-1200/raw/main/player_beds.zip) |
| All single parts, for reprints | [player_single_parts.zip](https://github.com/Apexthe1/player-1200/raw/main/player_single_parts.zip) |
| Paper template for the lettering on the nose, 1 sheet of A4 | [nose_lettering.pdf](https://github.com/Apexthe1/player-1200/raw/main/nose_lettering.pdf) |
| Everything, including the guide for offline use | [player-1200-main.zip](https://github.com/Apexthe1/player-1200/archive/refs/heads/main.zip) |

For the offline guide, unpack the last zip and open `index.html`.

Everything is made for a bed of 220 x 220 mm and a height of 250 mm, for example the Ender 3 V2 and the Ender 3 V2 Neo.

## Wiring

[![Wiring diagram](wiring.png)](wiring.png)

Click the diagram to see it large. For printing on paper or zooming without limit, use [wiring.svg](wiring.svg).

## Print settings

| Set | Layer | Wall loops | Top / bottom layers | Infill |
|---|---|---|---|---|
| **A** | 0.24 mm | 1 | 3 / 3 | 4% gyroid |
| **B** | 0.20 mm | 2 | 3 / 2 | 6% gyroid |
| **C** | 0.20 mm | 3 | 4 / 4 | 15% gyroid |
| **D** | 0.20 mm | 4 | 4 / 4 | 100% rectilinear |
| **E** | 0.20 mm | 4 | 5 / 5 | 40% gyroid |
| **F** | 0.24 mm | 2 | 3 / 3 | 100% rectilinear |

Temperatures, speeds and more: [Printing](https://apexthe1.github.io/player-1200/#info-print).

## Beds

Print them in number order. Sorted into three folders:

| Folder | What is in it | Beds |
|---|---|---|
| [T_PLA-1200](plates/T_PLA-1200) | Test beds. Print these first. **They also contain real parts of the big plane**, such as the hinges and control horns | 01 to 06 |
| [PLA-360](plates/PLA-360) | The mini plane | 07 |
| [PLA-1200](plates/PLA-1200) | The rest of the big plane | 08 to 35 |

### T_PLA-1200: beds 01 to 06

| Bed | Material | Set | Supports | Time | Weight | Parts |
|---|---|---|---|---|---|---|
| [01_TEST_PLA_fit](plates/T_PLA-1200/01_TEST_PLA_fit.stl) | PLA | C | off | 1 h 57 | 24 g | test_fuselage_fit, joint_ring_1, servo_plate, align_pin, align_pin_short, camera_washer |
| [02_TEST_PLA_spar](plates/T_PLA-1200/02_TEST_PLA_spar.stl) | PLA | D | off | 2 h 02 | 30 g | test_spar |
| [03_TEST_PETG_small](plates/T_PLA-1200/03_TEST_PETG_small.stl) | PETG | E | off | 3 h 37 | 44 g | camera_pod, pod_nut_plate, control_horn, hatch_latch, wing_nut_plate_front, wing_nut_plate_rear |
| [04_TEST_TPU_hinges](plates/T_PLA-1200/04_TEST_TPU_hinges.stl) | TPU | C | off | 0 h 44 | 7 g | hinge |
| [05_TEST_LW_wing](plates/T_PLA-1200/05_TEST_LW_wing.stl) | LW-PLA | A | off | 1 h 00 | 10 g | test_wing_fit |
| [06_TEST_LW_aileron](plates/T_PLA-1200/06_TEST_LW_aileron.stl) | LW-PLA | B | off | 0 h 23 | 4 g | test_aileron_fit |

### PLA-360: bed 07

| Bed | Material | Set | Supports | Time | Weight | Parts |
|---|---|---|---|---|---|---|
| [07_LW_mini_plane](plates/PLA-360/07_LW_mini_plane.stl) | LW-PLA | F | off | 4 h 43 | 42 g | mini_plane_all_in_one |

### PLA-1200: beds 08 to 35

| Bed | Material | Set | Supports | Time | Weight | Parts |
|---|---|---|---|---|---|---|
| [08_PETG_motor_mount](plates/PLA-1200/08_PETG_motor_mount.stl) | PETG | E | **on** | 2 h 23 | 33 g | firewall_motor_mount |
| [09_TPU_skid](plates/PLA-1200/09_TPU_skid.stl) | TPU | D | off | 2 h 53 | 23 g | belly_skid |
| [10_PLA_nose](plates/PLA-1200/10_PLA_nose.stl) | PLA | C | off | 7 h 12 | 87 g | F1_nose |
| [11_PLA_wing_bay](plates/PLA-1200/11_PLA_wing_bay.stl) | PLA | C | off | 4 h 55 | 62 g | F2_wing_bay |
| [12_PLA_rings_frame](plates/PLA-1200/12_PLA_rings_frame.stl) | PLA | C | off | 2 h 18 | 30 g | joint_ring_2, joint_ring_3, wing_bush_front, wing_bush_rear, hatch_frame |
| [13_PLA_tray_gauge](plates/PLA-1200/13_PLA_tray_gauge.stl) | PLA | C | off | 4 h 18 | 52 g | battery_tray, cg_gauge, servo_cover_R, servo_cover_L |
| [14_PLA_hatch](plates/PLA-1200/14_PLA_hatch.stl) | PLA | C | **on** | 0 h 42 | 10 g | hatch |
| [15_PLA_spars](plates/PLA-1200/15_PLA_spars.stl) | PLA | D | off | 2 h 02 | 31 g | spar_A2, spar_A1, tail_joiner_elevator |
| [16_PLA_spars](plates/PLA-1200/16_PLA_spars.stl) | PLA | D | off | 2 h 11 | 33 g | spar_A3, spar_A4, tail_joiner_stab |
| [17_PLA_spars](plates/PLA-1200/17_PLA_spars.stl) | PLA | D | off | 1 h 05 | 16 g | spar_B1 |
| [18_PLA_spars](plates/PLA-1200/18_PLA_spars.stl) | PLA | D | off | 1 h 10 | 18 g | spar_B2 |
| [19_PLA_spars](plates/PLA-1200/19_PLA_spars.stl) | PLA | D | off | 1 h 10 | 18 g | spar_B3 |
| [20_PLA_spars](plates/PLA-1200/20_PLA_spars.stl) | PLA | D | off | 1 h 10 | 18 g | spar_C1 |
| [21_PLA_spars](plates/PLA-1200/21_PLA_spars.stl) | PLA | D | off | 1 h 10 | 18 g | spar_C2 |
| [22_PLA_spars](plates/PLA-1200/22_PLA_spars.stl) | PLA | D | off | 1 h 05 | 16 g | spar_C3 |
| [23_LW_mid_boom](plates/PLA-1200/23_LW_mid_boom.stl) | LW-PLA | C | off | 4 h 17 | 38 g | F3_mid_boom |
| [24_LW_tail_boom](plates/PLA-1200/24_LW_tail_boom.stl) | LW-PLA | C | off | 3 h 45 | 31 g | F4_tail |
| [25_LW_stabilisers](plates/PLA-1200/25_LW_stabilisers.stl) | LW-PLA | B | off | 3 h 56 | 44 g | stab_R, stab_L |
| [26_LW_elevators_rudder](plates/PLA-1200/26_LW_elevators_rudder.stl) | LW-PLA | B | off | 3 h 28 | 37 g | elevator_R, elevator_L, rudder |
| [27_LW_aileron_R](plates/PLA-1200/27_LW_aileron_R.stl) | LW-PLA | B | off | 2 h 00 | 20 g | aileron_R |
| [28_LW_aileron_L](plates/PLA-1200/28_LW_aileron_L.stl) | LW-PLA | B | off | 2 h 00 | 20 g | aileron_L |
| [29_LW_fin](plates/PLA-1200/29_LW_fin.stl) | LW-PLA | B | off | 1 h 31 | 17 g | fin |
| [30_LW_wing_center](plates/PLA-1200/30_LW_wing_center.stl) | LW-PLA | A | off | 7 h 09 | 64 g | wing_center |
| [31_LW_wing_inner_R](plates/PLA-1200/31_LW_wing_inner_R.stl) | LW-PLA | A | off | 8 h 26 | 76 g | wing_inner_R |
| [32_LW_wing_inner_L](plates/PLA-1200/32_LW_wing_inner_L.stl) | LW-PLA | A | off | 8 h 28 | 76 g | wing_inner_L |
| [33_LW_wing_outer_R](plates/PLA-1200/33_LW_wing_outer_R.stl) | LW-PLA | A | off | 6 h 14 | 60 g | wing_outer_R |
| [34_LW_wing_outer_L](plates/PLA-1200/34_LW_wing_outer_L.stl) | LW-PLA | A | off | 6 h 13 | 60 g | wing_outer_L |
| [35_LW_wing_tips](plates/PLA-1200/35_LW_wing_tips.stl) | LW-PLA | A | off | 1 h 31 | 15 g | wing_tip_R, wing_tip_L |

## Single parts

Sorted into three folders:

| Folder | What is in it | Files |
|---|---|---|
| [PLA-1200](stl/PLA-1200) | All parts of the big plane, the Player 1200 | 55 |
| [PLA-360](stl/PLA-360) | The mini plane, the Player 360. It prints in one piece | 1 |
| [T_PLA-1200](stl/T_PLA-1200) | Test pieces for the Player 1200. Print these first | 4 |

### PLA-1200

| Part | Pieces | Material | Set | On bed |
|---|---|---|---|---|
| [F1_nose](stl/PLA-1200/F1_nose.stl) | 1 | PLA | C | 10 |
| [F2_wing_bay](stl/PLA-1200/F2_wing_bay.stl) | 1 | PLA | C | 11 |
| [F3_mid_boom](stl/PLA-1200/F3_mid_boom.stl) | 1 | LW-PLA | C | 23 |
| [F4_tail](stl/PLA-1200/F4_tail.stl) | 1 | LW-PLA | C | 24 |
| [joint_ring_1](stl/PLA-1200/joint_ring_1.stl) | 1 | PLA | C | 01 |
| [joint_ring_2](stl/PLA-1200/joint_ring_2.stl) | 1 | PLA | C | 12 |
| [joint_ring_3](stl/PLA-1200/joint_ring_3.stl) | 1 | PLA | C | 12 |
| [firewall_motor_mount](stl/PLA-1200/firewall_motor_mount.stl) | 1 | PETG | E | 08 |
| [hatch_frame](stl/PLA-1200/hatch_frame.stl) | 1 | PLA | C | 12 |
| [hatch](stl/PLA-1200/hatch.stl) | 1 | PLA | C | 14 |
| [hatch_latch](stl/PLA-1200/hatch_latch.stl) | 1 | PETG | E | 03 |
| [battery_tray](stl/PLA-1200/battery_tray.stl) | 1 | PLA | C | 13 |
| [wing_nut_plate_front](stl/PLA-1200/wing_nut_plate_front.stl) | 1 | PETG | E | 03 |
| [wing_nut_plate_rear](stl/PLA-1200/wing_nut_plate_rear.stl) | 1 | PETG | E | 03 |
| [pod_nut_plate](stl/PLA-1200/pod_nut_plate.stl) | 1 | PETG | E | 03 |
| [servo_plate](stl/PLA-1200/servo_plate.stl) | 2 | PLA | C | 01 |
| [camera_pod](stl/PLA-1200/camera_pod.stl) | 1 | PETG | E | 03 |
| [camera_washer](stl/PLA-1200/camera_washer.stl) | 4 | PLA | C | 01 |
| [belly_skid](stl/PLA-1200/belly_skid.stl) | 1 | TPU | D | 09 |
| [wing_center](stl/PLA-1200/wing_center.stl) | 1 | LW-PLA | A | 30 |
| [wing_inner_R](stl/PLA-1200/wing_inner_R.stl) | 1 | LW-PLA | A | 31 |
| [wing_outer_R](stl/PLA-1200/wing_outer_R.stl) | 1 | LW-PLA | A | 33 |
| [wing_tip_R](stl/PLA-1200/wing_tip_R.stl) | 1 | LW-PLA | A | 35 |
| [aileron_R](stl/PLA-1200/aileron_R.stl) | 1 | LW-PLA | B | 27 |
| [servo_cover_R](stl/PLA-1200/servo_cover_R.stl) | 1 | PLA | C | 13 |
| [stab_R](stl/PLA-1200/stab_R.stl) | 1 | LW-PLA | B | 25 |
| [elevator_R](stl/PLA-1200/elevator_R.stl) | 1 | LW-PLA | B | 26 |
| [wing_inner_L](stl/PLA-1200/wing_inner_L.stl) | 1 | LW-PLA | A | 32 |
| [wing_outer_L](stl/PLA-1200/wing_outer_L.stl) | 1 | LW-PLA | A | 34 |
| [wing_tip_L](stl/PLA-1200/wing_tip_L.stl) | 1 | LW-PLA | A | 35 |
| [aileron_L](stl/PLA-1200/aileron_L.stl) | 1 | LW-PLA | B | 28 |
| [servo_cover_L](stl/PLA-1200/servo_cover_L.stl) | 1 | PLA | C | 13 |
| [stab_L](stl/PLA-1200/stab_L.stl) | 1 | LW-PLA | B | 25 |
| [elevator_L](stl/PLA-1200/elevator_L.stl) | 1 | LW-PLA | B | 26 |
| [fin](stl/PLA-1200/fin.stl) | 1 | LW-PLA | B | 29 |
| [rudder](stl/PLA-1200/rudder.stl) | 1 | LW-PLA | B | 26 |
| [tail_joiner_stab](stl/PLA-1200/tail_joiner_stab.stl) | 1 | PLA | D | 16 |
| [tail_joiner_elevator](stl/PLA-1200/tail_joiner_elevator.stl) | 1 | PLA | D | 15 |
| [spar_A1](stl/PLA-1200/spar_A1.stl) | 1 | PLA | D | 15 |
| [spar_A2](stl/PLA-1200/spar_A2.stl) | 1 | PLA | D | 15 |
| [spar_A3](stl/PLA-1200/spar_A3.stl) | 1 | PLA | D | 16 |
| [spar_A4](stl/PLA-1200/spar_A4.stl) | 1 | PLA | D | 16 |
| [spar_B1](stl/PLA-1200/spar_B1.stl) | 1 | PLA | D | 17 |
| [spar_B2](stl/PLA-1200/spar_B2.stl) | 1 | PLA | D | 18 |
| [spar_B3](stl/PLA-1200/spar_B3.stl) | 1 | PLA | D | 19 |
| [spar_C1](stl/PLA-1200/spar_C1.stl) | 1 | PLA | D | 20 |
| [spar_C2](stl/PLA-1200/spar_C2.stl) | 1 | PLA | D | 21 |
| [spar_C3](stl/PLA-1200/spar_C3.stl) | 1 | PLA | D | 22 |
| [control_horn](stl/PLA-1200/control_horn.stl) | 4 | PETG | E | 03 |
| [wing_bush_front](stl/PLA-1200/wing_bush_front.stl) | 2 | PLA | C | 12 |
| [wing_bush_rear](stl/PLA-1200/wing_bush_rear.stl) | 2 | PLA | C | 12 |
| [align_pin](stl/PLA-1200/align_pin.stl) | 2 | PLA | C | 01 |
| [align_pin_short](stl/PLA-1200/align_pin_short.stl) | 2 | PLA | C | 01 |
| [hinge](stl/PLA-1200/hinge.stl) | 12 | TPU | C | 04 |
| [cg_gauge](stl/PLA-1200/cg_gauge.stl) | 2 | PLA | C | 13 |

### PLA-360

| Part | Pieces | Material | Set | On bed |
|---|---|---|---|---|
| [mini_plane_all_in_one](stl/PLA-360/mini_plane_all_in_one.stl) | 1 | LW-PLA | F | 07 |

### T_PLA-1200

| Part | Pieces | Material | Set | On bed |
|---|---|---|---|---|
| [test_wing_fit](stl/T_PLA-1200/test_wing_fit.stl) | 1 | LW-PLA | A | 05 |
| [test_aileron_fit](stl/T_PLA-1200/test_aileron_fit.stl) | 1 | LW-PLA | B | 06 |
| [test_fuselage_fit](stl/T_PLA-1200/test_fuselage_fit.stl) | 1 | PLA | C | 01 |
| [test_spar](stl/T_PLA-1200/test_spar.stl) | 3 | PLA | D | 02 |

![View from the FPV camera, computer picture](pictures/plane_fpv_view.jpg)
