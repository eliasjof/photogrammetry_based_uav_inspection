# Photogrammetry-Aware Aerial Vehicle Inspection Using Non-Uniform Rational B-Spline Curves and Differential Evolution

## Abstract
Commercial aerial vehicle–based inspections face several challenges, including hardware and software limitations, short flight durations, obstacles, and strict photogrammetric quality requirements. When these requirements are met, photogrammetry enables the generation of accurate three-dimensional models from overlapping two-dimensional images, which are essential for hazard detection and structural assessments. This paper presents a novel motion planner for autonomous aerial inspection of large-scale structures. The path-planning problem is formulated as a constrained optimization task that incorporates three-dimensional photogrammetric constraints, vehicle curvature limitations, obstacle avoidance, resolution control, and a control-aware constraint to handle bounded velocity disturbances from the low-level controller. We solve this problem using a differential evolution algorithm to optimize a non-uniform rational B-spline curve representation. The evolutionary strategy incorporates the constraints directly into the mutation and selection operators to prioritize feasible solutions throughout the optimization process. A vector-field-based curve-tracking controller ensures the aerial vehicle remains within a bounded invariant set around the reference path, even under actuation disturbances. Experimental validation in two real-world scenarios—a tailings dam and a water dam—demonstrates improvements over baseline methods, resulting in enhanced inspection paths. The proposed approach also prioritizes high-importance zones, leading to improved mapping resolution in critical areas. 

![abstract](figures/graphical_abstractv.jpg)

## Methods

![](figures/method_inspection.png)

## Results

[Video of the experiment](videos/real_experiment_waterdam.mp4)

[UAV’s executed path near zone-of-importance](videos/real_experiment_mission_waterdam.mp4)![](figures/zone_importance_mission1.png)

[Images](figures/)

