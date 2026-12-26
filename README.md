# husky

Mesh files used by [arena_robots](https://github.com/arena-robots/arena_robots). None of them is our own work.

| Source | Commit | License | Files |
| --- | --- | --- | --- |
| [husky/husky](https://github.com/husky/husky/tree/41e15d283a8d955938204e79554a875264417bb9) (noetic-devel) | `41e15d283a8d` | [BSD-3-Clause](LICENSES/husky.txt) | 36 |
| [cpr-application/cpr_onav_description](https://github.com/cpr-application/cpr_onav_description/tree/9e499a9e64a8118b1488d83dd29c1edc5e1a65f5) (main) | `9e499a9e64a8` | [BSD-3-Clause](LICENSES/cpr_onav_description.txt) | 11 |
| [clearpathrobotics/velodyne_simulator](https://github.com/clearpathrobotics/velodyne_simulator/tree/9ab05d74438b693b8aad3c3c87ca438e68844409) (master) | `9ab05d74438b` | [BSD-3-Clause](LICENSES/velodyne_simulator.txt) | 10 |
| [clearpathrobotics/clearpath_common](https://github.com/clearpathrobotics/clearpath_common/tree/4fd8748f1ebf871c58ad32fe7a70bf8c32e12b61) (humble) | `4fd8748f1ebf` | [BSD-3-Clause](LICENSES/clearpath_common.txt) | 3 |
| [clearpathrobotics/LMS1xx](https://github.com/clearpathrobotics/LMS1xx/tree/d80907e539d72a373002e9d68e4b982eb4b6d7ce) (noetic-devel) | `d80907e539d7` | [LGPL-2.1-or-later](LICENSES/LMS1xx.txt) | 2 |
| [wilselby/ouster_example](https://github.com/wilselby/ouster_example/tree/e9f0b74a536a747826fe14ba60db29696a82cb06) (master) | `e9f0b74a536a` | [BSD-3-Clause](LICENSES/ouster_example.txt) | 1 |
| [IntelRealSense/realsense-ros](https://github.com/IntelRealSense/realsense-ros/tree/debadfaaa4a21c667c076ad2abacf69f9427c825) (ros1-legacy) | `debadfaaa4a2` | [Apache-2.0](LICENSES/realsense-ros.txt), [NOTICE](LICENSES/realsense-ros.NOTICE.txt) | 1 |
| [pal-robotics/pal_urdf_utils](https://github.com/pal-robotics/pal_urdf_utils/tree/f5871001173e140b48d7a41debf04cc76babf1d2) (humble-devel) | `f5871001173e` | [Apache-2.0](LICENSES/pal_urdf_utils.txt) | 1 |

The files are byte-identical to the source at that commit. Only their folders may differ.

LMS1xx has no license file. Its `package.xml` says LGPL and its source headers say version 2.1 or later, so the standard text of version 2.1 is included.

pal_urdf_utils has no `NOTICE` file. IntelRealSense/realsense-ros has one, included above.

## Files

From husky/husky:

- `.`: `base_link.dae`, `base_link.stl`, `bracket_extension_20.stl`, `bracket_extension_40.stl`, `bracket_extension_60.stl`, `bracket_extension_80.stl`, `bracket_horizontal.stl`, `bracket_horizontal_large.stl`, `bracket_vertical.stl`, `bumper.dae`, `bumper_extension.dae`, `hokuyo_ust10.stl`, `large_top_plate.dae`, `large_top_plate_collision.stl`, `lms1xx_mount.dae`, `lms1xx_mount.stl`, `pacs_full_riser.stl`, `pacs_partial_riser.stl`, `pacs_top_plate.stl`, `top_chassis.dae`, `top_chassis.stl`, `top_plate.dae`, `top_plate.stl`, `user_rail.dae`, `user_rail.stl`, `wheel.dae`, `wheel.stl`
- `accessories`: `300_mm_sensor_arch.dae`, `300_mm_sensor_arch.stl`, `510_mm_sensor_arch.dae`, `510_mm_sensor_arch.stl`, `hokuyo_ust10.stl`, `lidar_mount.stl`, `lms1xx_mount.dae`, `lms1xx_mount.stl`, `wibotic_bumper.stl`

From cpr-application/cpr_onav_description:

- `.`: `axis_q62_base.stl`, `axis_q62_top.stl`, `duro_receiver.stl`, `gnss_antenna.stl`, `gx5_mesh.stl`, `observer_backpack_masts.stl`, `observer_backpack_shell.stl`, `starter_kit.stl`, `starter_kit_with_antenna.stl`, `wibotic.stl`, `xvn.stl`

From clearpathrobotics/velodyne_simulator:

- `.`: `HDL32E_base.dae`, `HDL32E_base.stl`, `HDL32E_scan.dae`, `HDL32E_scan.stl`, `VLP16_base_1.dae`, `VLP16_base_1.stl`, `VLP16_base_2.dae`, `VLP16_base_2.stl`, `VLP16_scan.dae`, `VLP16_scan.stl`

From clearpathrobotics/clearpath_common:

- `.`: `fath_pivot_mount.dae`, `fath_pivot_mount_base.dae`, `flir_blackfly_s.stl`

From clearpathrobotics/LMS1xx:

- `.`: `sick-lms1xx.dae`, `sick-lms1xx.stl`

From wilselby/ouster_example:

- `.`: `os1_64.dae`

From IntelRealSense/realsense-ros:

- `.`: `d415.stl`

From pal-robotics/pal_urdf_utils:

- `.`: `t265.stl`
