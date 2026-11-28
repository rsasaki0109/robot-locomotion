# robot-locomotion

Backend-neutral legged walking templates. A footstep sequence in, a
physically meaningful centre-of-mass trajectory out, deterministically and
with no physics backend, renderer or ROS 2.

- **LIPM / DCM:** `LimpParams`, `LimpState`, `capture_point`, `dcm_step`,
  `footstep_from_dcm`: the Linear Inverted Pendulum Model and the Divergent
  Component of Motion, including capture-point foot placement for push
  recovery.
- **ZMP preview control:** `ZmpPreviewController` (Kajita-style preview gains)
  turns a ZMP reference into a CoM trajectory.
- **Footstep plans and patterns:** `plan_straight_walk`, `GaitSchedule`,
  `plan_walking_pattern`.
- **Support and stability:** `SupportPolygon`, `StabilityMargin`.
- **Centroidal contact forces:** `CentroidalModel`,
  `distribute_contact_forces`, Raibert foot placement, flight-phase timing and
  swing trajectories, for dynamic maneuvers.

Worlds are Y-up: the vertical axis is `Y` and the walking plane is `X`/`Z`.
Units are metres, seconds and radians.

## Use

```toml
[dependencies]
robot_locomotion = { git = "https://github.com/rsasaki0109/robot-locomotion" }
```

```bash
cargo test
```

Dependencies: `glam`, `serde`, `thiserror`.

## Roadmap

- Forecast-aware footstep planning on
  [robot-foresight](https://github.com/rsasaki0109/robot-foresight): choose
  footholds against predicted people and obstacles, with learned and
  classical footstep proposers behind one certifier.
- The articulated-dynamics layers that use these templates in
  RobotNativeEngine (`rne_dynamics`, `rne_wbc`, `rne_oc`, `rne_locomotion`)
  are tied to its ECS and robot model types and are not part of this crate
  yet.

## History

Split out of [RobotNativeEngine](https://github.com/rsasaki0109/RobotNativeEngine)
(`crates/rne_legged`) with its history, renamed to `robot_locomotion`, with
`rne_math` types replaced by `glam` (`rne_math::Vec3` / `Quat` are
`glam::DVec3` / `DQuat`). RobotNativeEngine keeps `rne_legged` unchanged.

## License

Licensed under either of [Apache License, Version 2.0](LICENSE-APACHE) or
[MIT license](LICENSE-MIT) at your option.
