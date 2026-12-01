# Lucid Conduct interface ownership and behavioral contracts

An interface contract is what one component can rely on when it uses another. Document enough for someone writing the caller to use the interface correctly. For a simple function, its signature and a sentence about the result may be sufficient. For a protocol shared by two repositories, the caller may also need to know when a result is valid and what to do after an interruption.

## Identify who decides

At a boundary, identify which component makes the decision, which component reports it, and what the caller is responsible for. A single interface can involve several decisions with different owners. Keep each rule with the component that defines it. A consumer can link to that definition and describe what it does with the result.

For example, the RC firmware decides who has actuator authority. The host driver exposes mode requests and status over ROS. After a USB reconnect, a client that wants to resume autonomous driving must make a new request and wait for fresh status confirming the mode. The driver’s README tells the client how to act on that firmware decision. [Firmware responsibilities](https://github.com/pbeuchat43/rc_car_firmware/blob/2b104d322ebe239f524e36ccf5c2c4d96add92d3/AGENTS.md#L5) · [Host interface](https://github.com/pbeuchat43/rc_car_interface/blob/daa36e86552fb96e9b70d823cd2a833868241409/README.md#L14-L27)

## Describe the outcomes that change a caller’s next step

Start with what the caller supplies and what it can count on in return. Then consider where a reasonable caller could make a wrong decision. For a command, that might be whether acceptance confirms completion or whether a retry repeats an effect. For an observation, it might be whether a missing value, an empty result, or an old sample can be used. Include the distinctions that matter for this interface.

Consider what a display can show from one object detector.

- A successfully processed capture with zero detections replaces the previous detections from that detector.
- A detection with an invalid 3D estimate still supplies a usable 2D detection. Its position in 3D is unknown.
- When there is no recent successful capture, the detector reports that it is unavailable. The display can tell the user that it lacks a current observation.

The detector’s own contract specifies the message fields, reasons and timing behind those outcomes. [Detector output and status](https://github.com/pbeuchat43/rgbd_object_detector/blob/8509421eb7d305a0903cabe0be04d6147231ff77/docs/interface-v1.md#L73-L93)

## Keep the promise and its consumers in agreement

A change in meaning can affect a caller even when every field and type stays the same. When a promise changes, update its definition and trace it to the consumers that depend on it. Check an affected path through both sides. For the detector example, follow a capture containing a detection with a successful empty capture and check that the display clears the earlier detection.

In review, pick one real caller. Could its author use the contract to choose the right next step in both the ordinary case and one plausible alternative?

<!-- Copyright (c) 2026 Paul N. Beuchat. SPDX-License-Identifier: MIT -->
