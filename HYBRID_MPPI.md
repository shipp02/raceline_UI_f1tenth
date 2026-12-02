# Hybrid MPPI racelines

The hybrid MPPI CSV format is a single `x,y,yaw,speed_ratio` header followed by
four comma-separated numeric columns. The ratio is in [0, 1]. Studio's Hybrid
MPPI save buttons write this format; friction is not exported.

The controller converts ratios to m/s as `raceline_v_min + ratio *
(raceline_v_max - raceline_v_min)`, then applies `speed_scale` and `max_speed`.
The defaults are 1.5 and 7.6 m/s. Set the two controller ROS parameters to
match Studio's v_min and v_max when profiling or estimating speeds. For car
launch, pass e.g. `raceline_v_min:=1.5 raceline_v_max:=7.6`.
The CSV does not store these bounds. The controller recomputes waypoint yaw.

Existing m/s waypoint files must be converted before using this controller.
`houston2.csv` was converted with bounds 1.5 and 7.6; the original is saved as
`houston2.csv.bak`. Other tracks have not been converted. Both the controller
and Studio reject headers other than `x,y,yaw,speed_ratio` to prevent silent
misinterpretation of legacy files. Rebuild the hybrid_mppi package after
changing waypoint files if its install is not symlinked, and restart the node.
