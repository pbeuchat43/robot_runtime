# Lucid Conduct code structure and control flow

Write a function so a reader can trace an ordinary input to its result, see why another input takes a different path, and identify what changes outside the function. These conventions apply across the collection. The [naming guide](naming-conventions.md) covers how to name those operations.

## Let the order of the code explain the decision

Put a check near the work it governs. An early return helps when one case settles the question and the remaining code has a single job. An `if`/`else` reads well when both branches are equally important and seeing them together explains the choice. Give a condition or an intermediate result a name when the reader would otherwise have to decode it twice.

For example, the runtime identifies which RealSense interfaces provide color images. It first checks for a supported pixel format. A D455 infrared interface can pass that check, so the RealSense branch uses the USB interface name when available. It falls back to the advertised formats when the name is absent. Here is that branch with line breaks added. [Python source](https://github.com/pbeuchat43/robot_runtime/blob/cd60293b6576709a68dee984a189f482e69b7d25/src/robot_runtime/av/cameras.py#L16-L26)

```python
return (
    'rgb' in interface.lower()
    if interface
    else bool(formats & {'YUYV', 'RGB3', 'BGR3', 'MJPG'})
    and not formats & {'GREY', 'Y8I ', 'Y12I'}
)
```

The same branch can show when each piece of evidence matters. With an interface name present, the reader can stop at the first return.

```python
if interface:
    return 'rgb' in interface.lower()

has_color_format = bool(formats & {'YUYV', 'RGB3', 'BGR3', 'MJPG'})
has_infrared_format = bool(formats & {'GREY', 'Y8I ', 'Y12I'})
return has_color_format and not has_infrared_format
```

## Give helpers a job a caller can recognize

Extract a function when it gives a decision one definition or lets a caller understand a step without reading its mechanics. Keep a short sequence together when moving each step behind a separate call would make the reader reconstruct the order across several definitions. In a class or module, group the decisions and state that change for the same reason.

In the C++ camera adapter, four optional outputs each check for subscribers. Writing the condition at every call site would repeat both ROS subscription-count queries. The adapter defines the decision once as `demanded`. This excerpt from `publish_frame` shows two of the optional outputs and the combined frame bundle.

```cpp
if (rgb_) {
  const auto demanded = [](const auto& publisher) {
    return publisher->get_subscription_count() +
           publisher->get_intra_process_subscription_count() > 0;
  };
  if (demanded(rgb_)) {
    rgb_->publish(output->rgb);
  }
  if (demanded(depth_)) {
    depth_->publish(output->depth);
  }
  // The two camera-info outputs follow the same check.
}
frames_->publish(std::move(output));
```

The helper answers a question. Each call to `publish` shows its effect. An early return from `publish_frame` when the optional outputs have no subscribers would also skip the combined frame bundle. Keeping that final call outside the guard makes the distinction visible. [C++ source](https://github.com/pbeuchat43/rgbd_camera/blob/30d581468a547d3702d734b591d8e0af016ada6a/rgbd_camera/src/camera_node.cpp#L144-L153)

## Make changes of state visible

When order matters, let the caller see which step calculates a value, which updates shared state, and which writes or publishes it. Keep related writes together when they must commit in one transaction. When moving a guard or extracting a helper, check what happens on an early exit. A rejected input may still need to increment a counter or release a resource.

In review, pick an ordinary input and one input that takes another path. Can you follow both, point to the decision that separates them, and tell what each path leaves changed?

<!-- Copyright (c) 2026 Paul N. Beuchat. SPDX-License-Identifier: MIT -->
