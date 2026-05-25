# Quadruped-Multi-Storey-dataset(QuadrupedMS Dataset)

A quadruped SLAM dataset containing leg kinematics (including joint encoders and contact sensors), IMU, and LiDAR, collected during stair-climbing and corridor traversal in a multi-storey indoor building, supporting research on legged locomotion, multi-floor mapping, and SLAM in structurally constrained indoor environments.

## Data Collection Platform

Data collection was performed using a Unitree Go2 quadruped robot equipped with a 16-channel Hesai XT-16 LiDAR. The robot was deployed in a multi-storey building and tasked with climbing staircases and traversing narrow corridor environments while recording:

- Joint motor signals (hip, thigh, and calf joint encoders)
- Foot contact information
- IMU measurements
- LiDAR scans

The stairwell in this building is relatively narrow, with many shallow steps. A real-world view of the data collection platform and representative scenes is shown below.

![Data collection platform and representative scenes](Figures/fig_data_collection_platform.png)

## Ground-Truth Model

A Trimble X7 terrestrial laser scanner (TLS) was used to acquire a ground-truth model with millimeter-level accuracy. Due to occlusions within each floor, three to five scanning stations were arranged per level to obtain ground-truth point clouds for each floor. The point clouds were then merged and registered using overlapping regions between floors.

The final ground-truth model has an average registration error of 1.6 mm. Panoramic views of the first, second, and third floors are included alongside the registered point cloud map.

![TLS ground-truth point cloud and floor panoramas](Figures/fig_tls_groundtruth.png)

## Citation

If you use this dataset in your research, please cite our associated publication (to be updated).

## License

Please refer to the license file included in this repository (to be updated).
