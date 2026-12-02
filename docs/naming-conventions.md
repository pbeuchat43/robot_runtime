# Lucid Conduct naming conventions

Use this guide when introducing or reviewing names in the Lucid Conduct repositories in `robot_workspace`. Use one term for the same concept across the owning component, its consumers, configuration and operator documentation.

## What a name needs to convey

Callers must be able to interpret a public value from its name, enclosing type and contract. This applies to APIs, the ROS graph, CLI options, configuration and fields consumed from recordings or reports.

| When the distinction matters | Convention and example |
| --- | --- |
| Physical quantity | Give a dimensional scalar a unit suffix, as in `steering_rad` or `max_frame_age_ms`, unless its type already defines the unit. Write division as `_per_` and powers with digits, as in `speed_m_per_s`, `acceleration_m_per_s2` and `angular_velocity_rad_per_s`. |
| Time | Name the event and document its clock. In the policy API, `acquisition_ns` uses the session clock for freshness checks. `exposure_ns` uses the sensor clock for alignment with IMU samples. |
| Geometry | Name ambiguous frames and document axis order and positive direction. Use `destination_from_source` for transforms. For example, `base_from_camera` maps camera coordinates into the base frame. |
| Intent and observation | Distinguish requested, resolved, commanded, estimated and measured values when they coexist. The policy’s `pan_command` is a normalized demand (−1 right, 0 center, +1 left). Its adapter uses issued commands to estimate `pan_rad`, the shaft angle at exposure. |
| Collections and identity | Use a plural noun for a collection, `_count` for how many, `_index` for a position and `_id` for an identity. A capture’s `sequence` can have gaps and is unique only within its source, generation and stream. [Capture reference][capture] |
| Booleans | Make the meaning of true clear. `enable_imu` requests a configuration. `first_gravity_capture_known` reports whether an associated capture identity is available. |

Use American spelling in new public identifiers, as in `center`. Keep abbreviations familiar to users of the interface, such as `imu`.

## How to spell the name

| Surface | Convention |
| --- | --- |
| Python and C++ | Use `PascalCase` nouns for types such as `PolicySession`. Use `snake_case` for functions, methods, arguments and ordinary variables. Python module constants use `UPPER_SNAKE_CASE`. Pick verbs that reveal effects. For example, `compute` derives a value, `update` changes state and `publish` sends a message. |
| ROS nodes and namespaces | Use `snake_case` segments. Name the node for its role and let launch supply its namespace. In the perception example, node `camera` under `perception` publishes `~/frames` at `/perception/camera/frames`. |
| ROS topics, services and actions | Use `snake_case` endpoint names. Topics name data (`~/capture_detections`). Services and actions name operations (`set_runtime_mode` and the runtime demo’s `count`). [Action example](ros-actions.md) |
| ROS interface definitions | Use `PascalCase` for message, service and action types, `snake_case` for fields and `UPPER_SNAKE_CASE` for constants. The detector uses `CaptureDetections`, `~/capture_detections` and `make_capture_detections` for the type, topic and C++ function. |
| ROS parameters, launch arguments and serialized keys | Use `snake_case`. When a launch argument directly forwards a parameter, keep the name across both layers, as with `enable_imu`. |
| CLI | The vehicle-level operator command is `lucid_conduct`. Use hyphenated long options such as `--show-call`. Standalone components use their own names, as in `robot_runtime`. |
| Browser JavaScript | Use `PascalCase` for classes and `camelCase` for functions and locals. A client reading a field such as `run_id` keeps its serialized spelling. |

## Inside a function

Match the name to its scope. Coordinates `x` and `y` work in a short projection whose frame is clear. In a loop handling two clocks, `previous_exposure_ns` tells the reader which event and unit `prev` would hide.

Use the interface vocabulary in Python docstrings and C++ declaration comments. Explain facts a caller cannot infer, such as what a reset clears or an absent result means. Inside a block, explain the reason for a non-obvious operation. The cone planner explains that it translates motion to the rear axle because that is where its pursuit calculation is defined.

## When you find a name that breaks the convention

Pause the current task and correct the name, even if the task that revealed it is unrelated.

1. Search every repository in the collection for the name and its forms in other languages or generated bindings. Identify the definition, producers and consumers.
2. Correct the definition and update affected code, configuration, tests and examples together. Preserve original artifacts retained as experimental evidence byte-for-byte. Update maintained replay fixtures and the tests that read them to use the corrected names. For a collection-owned ROS interface, change the source definition and regenerate the bindings. Use the upstream spelling when calling a vendor or framework API.
3. Document the resulting interface and remove obsolete or inaccurate material from the documentation. While these interfaces are pre-1.0 or unversioned, use the corrected name directly. Omit compatibility aliases and migration guides.
4. Verify the affected producers and consumers. Commit the correction in each affected repository, updating and verifying dependent source pins where applicable. Then resume the original task.

The public naming principles draw on the [DREAM Gym charter][gym] and the [DREAM System naming guide][dream].

[capture]: https://github.com/pbeuchat43/rgbd_camera/blob/d56b6aa21d15e1862902e9992f8f298dcf84b982/rgbd_camera_interfaces/msg/CaptureReference.msg
[gym]: https://gitlab.unimelb.edu.au/dream/dream-gym/-/blob/6d017c6d6692d53b9b58e334ba04bbedf260a762/docs/superpowers/specs/2026-08-06-public-environment-v1-configuration-naming-design.md#L72-116
[dream]: https://gitlab.unimelb.edu.au/dream/dream_system/-/blob/60630312ce8eb281306a49a567ea13310920ce41/docs/development-guide/code-level-naming.md#L35-76

<!-- Copyright (c) 2026 Paul N. Beuchat. SPDX-License-Identifier: MIT -->
