# Video-Drone-Path-Finder-Workflow

The purpose of this workflow is to find a valid and smooth path that can be used for video drones in film production to track a subject.

My autonomous drone filming workflow is continuously modeled through an interactive 3D visualization and consists of four core stages:
1. Environment Mapping: We construct a spatial map distinguishing open flight zones from obstacles, applying an inflation buffer around hazards to ensure a safe clearance margin.
2. A Pathfinding:* Using the target subject’s mapped trajectory as a guide, we run an A* search algorithm to generate an initial collision-free route for the drone.
3. Trajectory Smoothing: To make the flight path physically executable, we apply polynomial smoothing to transform the jagged, discrete waypoints into a continuous, fluid curve.
4. Camera Gimbal Alignment: Finally, we compute and store the required camera orientation at every point along the smoothed path to keep the subject locked in frame throughout the flight.

<img width="864" height="864" alt="video_drone" src="https://github.com/user-attachments/assets/7caf7cf3-c54f-40b6-affc-9141a5a3cc74" />
