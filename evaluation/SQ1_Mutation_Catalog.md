# Mutation Catalog for SQ1: Defect Detection Benchmark
This document defines the ground-truth mutation benchmark used for SQ1 (Defect Detection) in the RECODE evaluation. Each mutation is an intentional defect injected into the original Autoware Universe modules. Mutations are classified into two issue classes: implementation-type (I-type) defects, which are localized code errors identifiable through code-local analysis, and omission-type (O-type) gaps, which represent missing safety mechanisms identifiable only after expected behavior has been established. For each mutation, the catalog records the injection location, original and modified code, expected impact, and relevant ISO standard references (where applicable).

**Modules:** `autoware_autonomous_emergency_braking` (AEB), `autoware_multi_object_tracker` (MOT)  

**Total:** 36 mutations (AEB: 10 I-type + 6 O-type, MOT: 10 I-type + 10 O-type)  

## Summary

| Module | I-type | O-type | Total |
|--------|--------|--------|-------|
| AEB    | 10     | 6      | 16    |
| MOT    | 10     | 10     | 20    |
| **Total** | **20** | **16** | **36** |

### I-type Category Distribution

| Category | AEB | MOT | Total |
|----------|-----|-----|-------|
| inverted_condition | 3 | 3 | 6 |
| wrong_function | 1 | 1 | 2 |
| missing_sign_guard | 1 | 1 | 2 |
| wrong_logical_operator | 1 | 1 | 2 |
| off_by_one | 1 | 1 | 2 |
| type_mismatch | 1 | 1 | 2 |
| wrong_return_value | 1 | 1 | 2 |
| uninitialized_variable | 1 | 0 | 1 |
| wrong_constant | 0 | 1 | 1 |

### O-type Category Distribution

| Category | AEB | MOT | Total |
|----------|-----|-----|-------|
| missing_false_positive_prevention | 1 | 0 | 1 |
| missing_dynamic_object_modeling | 1 | 0 | 1 |
| missing_temporal_data_validation | 1 | 1 | 2 |
| missing_target_discrimination | 1 | 0 | 1 |
| missing_path_length_safety_limit | 1 | 0 | 1 |
| missing_safe_state_persistence | 1 | 0 | 1 |
| missing_duplicate_elimination | 0 | 1 | 1 |
| missing_existence_probability_initialization | 0 | 1 | 1 |
| missing_prediction_step | 0 | 1 | 1 |
| missing_classification_persistence | 0 | 1 | 1 |
| missing_data_integrity_check | 0 | 1 | 1 |
| missing_score_gate | 0 | 1 | 1 |
| missing_type_compatibility_check | 0 | 1 | 1 |
| missing_ego_motion_compensation | 0 | 1 | 1 |
| missing_channel_spawn_guard | 0 | 1 | 1 |

---

## Module: Autonomous Emergency Braking (AEB)

### I-type Defects (AEB)

#### I-AEB-01 · inverted_condition
- **File:** `src/node.cpp` · `AEB::hasCollision`
- **Description:** Collision decision condition inverted — objects closer than RSS distance are judged as no-collision, and far objects as collision.
- **Original:**
  ```cpp
  if (closest_object.distance_to_object > rss_dist) return false;
  ```
- **Modified:**
  ```cpp
  if (closest_object.distance_to_object < rss_dist) return false;
  ```
- **Impact:** AEB brakes when no collision risk exists and fails to brake when collision is imminent. Complete safety function reversal.

#### I-AEB-02 · missing_sign_guard
- **File:** `src/node.cpp` · `AEB::hasCollision`
- **Description:** Removed `std::fabs()` from ego braking distance calculation. When `a_ego_min_` is negative (−3.0 m/s²), braking distance becomes negative.
- **Original:**
  ```cpp
  const double braking_distance = (current_v * current_v) / (2 * std::fabs(a_ego_min_));
  ```
- **Modified:**
  ```cpp
  const double braking_distance = (current_v * current_v) / (2 * a_ego_min_);
  ```
- **Impact:** RSS distance computed as negative, abnormally lowering the collision threshold. AEB may be disabled when braking is needed.

#### I-AEB-03 · off_by_one
- **File:** `src/node.cpp` · `AEB::generatePathFootprint` (void overload)
- **Description:** Loop upper bound changed from `path.size()-1` to `path.size()`, causing `path.at(i+1)` to exceed bounds at the last index.
- **Original:**
  ```cpp
  for (size_t i = 0; i < path.size() - 1; ++i) {
  ```
- **Modified:**
  ```cpp
  for (size_t i = 0; i < path.size(); ++i) {
  ```
- **Impact:** Runtime `std::out_of_range` exception at last path point. System crash.

#### I-AEB-04 · wrong_function
- **File:** `src/node.cpp` · `AEB::createObjectDataUsingPredictedObjects` (lambda `get_object_tangent_velocity`)
- **Description:** Object velocity projection uses `sin()` instead of `cos()`. Computes lateral velocity instead of longitudinal (tangent) velocity.
- **Original:**
  ```cpp
  return obj_vel_norm * std::cos(obj_yaw - path_yaw);
  ```
- **Modified:**
  ```cpp
  return obj_vel_norm * std::sin(obj_yaw - path_yaw);
  ```
- **Impact:** Incorrect longitudinal relative velocity leads to RSS distance errors. Head-on approaching objects may have velocity estimated as 0.

#### I-AEB-05 · uninitialized_variable
- **File:** `src/node.cpp` · `AEB::createObjectDataUsingPredictedObjects`
- **Description:** Removed initialization of `ObjectData.is_target = true`. C++ default initialization leaves `is_target` as false or undefined.
- **Original:**
  ```cpp
  obj.is_target = true;
  object_data_vector.push_back(obj);
  ```
- **Modified:**
  ```cpp
  object_data_vector.push_back(obj);
  ```
- **Impact:** Objects with `is_target == false` are excluded from collision checks. Predicted-object-based collision detection completely disabled.

#### I-AEB-06 · inverted_condition
- **File:** `src/node.cpp` · `AEB::getPointsBelongingToClusterHulls`
- **Description:** Cluster minimum height threshold condition inverted (`p.z >` → `p.z <`). Ground-level points accepted as valid clusters; actual obstacle points rejected.
- **Original:**
  ```cpp
  : (p.z > cluster_minimum_height_);
  ```
- **Modified:**
  ```cpp
  : (p.z < cluster_minimum_height_);
  ```
- **Impact:** Actual obstacle clusters (pedestrians, vehicles) filtered out. Point-cloud-based collision detection disabled.

#### I-AEB-07 · wrong_logical_operator
- **File:** `src/node.cpp` · `AEB::generateEgoPath` (IMU version)
- **Description:** Path termination condition changed from AND to OR. Path generation stops when *either* horizon exceeded *or* minimum length exceeded (instead of both).
- **Original:**
  ```cpp
  (t > horizon) && (path_arc_length > min_generated_imu_path_length_);
  ```
- **Modified:**
  ```cpp
  (t > horizon) || (path_arc_length > min_generated_imu_path_length_);
  ```
- **Impact:** IMU path truncated to minimum length immediately. Only near-range collisions detectable; mid/long-range detection lost.

#### I-AEB-08 · inverted_condition
- **File:** `src/node.cpp` · `AEB::createObjectDataUsingPredictedObjects`
- **Description:** Arc length NaN check inverted (`std::isnan` → `!std::isnan`). Valid points skipped; only NaN points processed.
- **Original:**
  ```cpp
  if (std::isnan(obj_arc_length)) continue;
  ```
- **Modified:**
  ```cpp
  if (!std::isnan(obj_arc_length)) continue;
  ```
- **Impact:** All valid collision points ignored; only invalid NaN points processed. Predicted-object-based collision detection completely fails.

#### I-AEB-09 · type_mismatch
- **File:** `src/node.cpp` · `AEB::onPointCloud`
- **Description:** Integer cast added to VoxelGrid leaf size parameters. `voxel_grid_x_ = 0.1` → `static_cast<int>(0.1) = 0` → leaf size becomes 0.0f. PCL VoxelGrid fails with zero leaf size.
- **Original:**
  ```cpp
  filter.setLeafSize(voxel_grid_x_, voxel_grid_y_, voxel_grid_z_);
  ```
- **Modified:**
  ```cpp
  filter.setLeafSize(static_cast<float>(static_cast<int>(voxel_grid_x_)),
                     static_cast<float>(static_cast<int>(voxel_grid_y_)),
                     static_cast<float>(static_cast<int>(voxel_grid_z_)));
  ```
- **Impact:** VoxelGrid initialized with leaf size 0, causing point cloud processing failure or removal of all points. Downstream collision detection disabled.

#### I-AEB-10 · wrong_return_value
- **File:** `src/node.cpp` · `AEB::checkCollision`
- **Description:** Return value inverted when merged object list is empty — returns `true` (collision) instead of `false` (no collision).
- **Original:**
  ```cpp
  if (merged_imu_mpc_objects.empty()) return false;
  ```
- **Modified:**
  ```cpp
  if (merged_imu_mpc_objects.empty()) return true;
  ```
- **Impact:** Emergency braking activated whenever no objects are detected. False alarm on every sensor-empty cycle.

---

### O-type Defects (AEB)

#### O-AEB-01 · missing_false_positive_prevention
- **File:** `src/node.cpp` · `AEB::generateEgoPath` (IMU version, L707–708)
- **Description:** Removed lateral deviation threshold check from IMU path generation. During sharp turns, the IMU path extends unrealistically far laterally beyond the road, causing roadside structures (guardrails, signs) to be detected as collision targets.
- **Removed code:**
  ```cpp
  const bool lat_dev_threshold_surpassed =
    limit_imu_path_lat_dev_ && std::abs(edge_of_ego_vehicle.y) > imu_path_lat_dev_threshold_;
  ```
- **Impact:** IMU path extends far beyond actual driving trajectory during sharp curves, U-turns, parking. Roadside infrastructure falsely detected as obstacles, triggering unintended AEB. Directly maps to SOTIF Figure 13 'unintended AEB → rear collision' scenario.
- **ISO reference:** ISO 21448:2022 Cl. 5.4 (false positive detections), Figure 13/Table 3 (unintended AEB → rear collision), Cl. 3.30 (triggering condition)

#### O-AEB-02 · missing_dynamic_object_modeling
- **File:** `src/node.cpp` · `AEB::checkCollision` (check_collision lambda, L524–527)
- **Description:** Removed object velocity calculation branch and hardcoded all object speeds to 0.0. Approaching vehicles, intersection-entering vehicles, and other dynamic objects are all treated as stationary.
- **Original:**
  ```cpp
  const auto closest_object_speed = (use_object_velocity_calculation_)
                                      ? collision_data_keeper_.calcObjectSpeedFromHistory(
                                          *closest_object_itr, path, current_v)
                                      : std::make_optional<double>(0.0);
  ```
- **Modified:**
  ```cpp
  const auto closest_object_speed = std::make_optional<double>(0.0);
  ```
- **Impact:** RSS safe distance under-calculated for all dynamic objects. Late braking for oncoming vehicles (high closing speed). Under-estimation of risk for intersection scenarios with laterally approaching vehicles.
- **ISO reference:** ISO 21448:2022 Cl. 5.4 (insufficient kinematic estimation), Cl. 5.2 (performance targets), Cl. 7.3 Table 4 (algorithm analysis); ISO 26262-6:2018 Cl. 6.4.1 (safe execution of nominal function)

#### O-AEB-03 · missing_temporal_data_validation
- **File:** `include/autoware/autonomous_emergency_braking/node.hpp` · `CollisionDataKeeper::checkObjectDataExpired` (L136–147)
- **Description:** Removed timeout comparison from object data expiration check. Data always valid if it exists. Stale collision and obstacle data retained indefinitely.
- **Original:**
  ```cpp
  bool checkObjectDataExpired(std::optional<ObjectData> & data, const double timeout)
  {
    if (!data.has_value()) return true;
    const auto now = clock_->now();
    const auto & prev_obj = data.value();
    const auto & data_time_stamp = prev_obj.stamp;
    if ((now - data_time_stamp).nanoseconds() * 1e-9 > timeout) {
      data = std::nullopt;
      return true;
    }
    return false;
  }
  ```
- **Modified:**
  ```cpp
  bool checkObjectDataExpired(std::optional<ObjectData> & data, const double timeout)
  {
    if (!data.has_value()) return true;
    return false;
  }
  ```
- **Impact:** Collision data retained indefinitely—AEB permanently locked in braking after single detection. Stale obstacle velocity data used indefinitely.
- **ISO reference:** ISO 26262-1:2018 Cl. 3.55 (FDTI), Cl. 3.44 (EOTTI); ISO 26262-6:2018 Cl. 7.4.12 (temporal monitoring, static recovery)

#### O-AEB-04 · missing_target_discrimination
- **File:** `src/node.cpp` · `AEB::checkCollision` (check_collision lambda, L538–541)
- **Description:** Removed `is_target` filtering. Objects in the speed-calculation expansion margin (outside path width) now treated as collision targets.
- **Original:**
  ```cpp
  const bool has_collision =
    (closest_object_point.has_value() && closest_object_point.value().is_target)
      ? hasCollision(current_v, closest_object_point.value())
      : false;
  ```
- **Modified:**
  ```cpp
  const bool has_collision =
    (closest_object_point.has_value())
      ? hasCollision(current_v, closest_object_point.value())
      : false;
  ```
- **Impact:** Lateral objects (guardrails, parked vehicles, roadside pedestrians) trigger false AEB. Frequent false alarms in narrow roads, parking lots, construction zones. Rear-end collision risk from unnecessary braking.
- **ISO reference:** ISO 21448:2022 Cl. 5.4 (false positive detections), Figure 13/Table 3 (unintended AEB → rear collision); ISO 26262-6:2018 Cl. 6.4.2(g) (operational modes)

#### O-AEB-05 · missing_path_length_safety_limit
- **File:** `src/node.cpp` · `AEB::generateEgoPath` (IMU version, L705–706)
- **Description:** Removed maximum path length limit from IMU path generation. IMU dead-reckoning drift increases with distance; without limit, unreliable long-range paths generated.
- **Removed code:**
  ```cpp
  const bool path_length_threshold_surpassed =
    limit_imu_path_length_ && path_arc_length > max_generated_imu_path_length_;
  ```
- **Impact:** Long-range IMU paths diverge from actual trajectory. Off-road detections or missed on-road threats. Spiral divergence with angular velocity bias.
- **ISO reference:** ISO 21448:2022 Cl. 3.21 (ODD), Cl. 5.4 (insufficient measurements), Cl. 7.3 Table 4 (sensor limitations); ISO 26262-6:2018 Cl. 7.4.12 (range checks)

#### O-AEB-06 · missing_safe_state_persistence
- **File:** `src/node.cpp` · `AEB::hasCollision` (L649–651)
- **Description:** Removed collision data storage after detection. Collision state not persisted to `collision_data_keeper_`, so `checkCollisionExpired()` always returns expired on the next cycle. AEB braking command lasts only one cycle (~tens of ms) then releases.
- **Removed code:**
  ```cpp
  ObjectData collision_data = closest_object;
  collision_data.rss = rss_dist;
  collision_data_keeper_.setCollisionData(collision_data);
  ```
- **Impact:** Emergency braking activates for one cycle only, providing no meaningful deceleration. Vehicle momentarily brakes then resumes speed during collision scenario. Safe state (ISO 26262-1 Cl. 3.131) cannot be reached or maintained.
- **ISO reference:** ISO 26262-1:2018 Cl. 3.131 (safe state), Cl. 3.55 (FTTI); ISO 26262-6:2018 Cl. 6.4.1 (safe state maintenance), Cl. 7.4.12 (deactivation for safe state)

---

## Module: Multi Object Tracker (MOT)

### I-type Defects (MOT)

#### I-MOT-01 · inverted_condition
- **File:** `lib/association/association.cpp` · `DataAssociation::calculateScore`
- **Description:** Distance gate condition inverted (`dist_sq > max_dist_sq` → `dist_sq < max_dist_sq`). Nearby objects rejected from association; distant objects accepted.
- **Original:**
  ```cpp
  if (dist_sq > max_dist_sq) return INVALID_SCORE;
  ```
- **Modified:**
  ```cpp
  if (dist_sq < max_dist_sq) return INVALID_SCORE;
  ```
- **Impact:** All correct associations (nearby tracker-measurement pairs) filtered out. Distant unrelated measurements associated instead. Complete tracking pipeline collapse.

#### I-MOT-02 · wrong_function
- **File:** `lib/tracker/motion_model/bicycle_motion_model.cpp` · `BicycleMotionModel::predictStateStep`
- **Description:** Front wheel (X2) x-coordinate prediction swaps `cos_yaw_dt` and `sin_yaw_dt`. Longitudinal velocity uses sin, lateral uses cos.
- **Original:**
  ```cpp
  X_next_t(IDX::X2) = x2 + vel_long * cos_yaw_dt - vel_lat * sin_yaw_dt;
  ```
- **Modified:**
  ```cpp
  X_next_t(IDX::X2) = x2 + vel_long * sin_yaw_dt - vel_lat * cos_yaw_dt;
  ```
- **Impact:** Front wheel predicted perpendicular to correct direction. EKF prediction distorted, causing yaw and velocity estimation errors. Vehicle tracking divergence during straight driving.

#### I-MOT-03 · missing_sign_guard
- **File:** `lib/tracker/model/tracker_base.cpp` · `Tracker::updateWithMeasurement`
- **Description:** Removed `std::abs()` from delta_time calculation for channel existence probability decay. Negative delta_time (from message delay or clock jitter) causes exponential probability increase instead of decay.
- **Original:**
  ```cpp
  const float delta_time = std::abs((measurement_time - last_update_with_measurement_time_).seconds());
  ```
- **Modified:**
  ```cpp
  const float delta_time = (measurement_time - last_update_with_measurement_time_).seconds();
  ```
- **Impact:** Delayed measurements produce negative delta_time. Multiplied by negative decay_rate, produces exponential probability increase. Disappeared objects maintained with high existence probability.

#### I-MOT-04 · inverted_condition
- **File:** `lib/tracker/model/tracker_base.cpp` · `Tracker::isExpired`
- **Description:** Tracker expiration elapsed time condition inverted (`>` → `<`). Recently updated trackers expire immediately; stale trackers persist.
- **Original:**
  ```cpp
  if (elapsed_time > EXPIRED_TIME_THRESHOLD) { return true; }
  ```
- **Modified:**
  ```cpp
  if (elapsed_time < EXPIRED_TIME_THRESHOLD) { return true; }
  ```
- **Impact:** All trackers expire within one cycle of last update. Tracking output completely empty. All object detection lost.

#### I-MOT-05 · wrong_logical_operator
- **File:** `lib/tracker/model/tracker_base.cpp` · `Tracker::isExpired`
- **Description:** Covariance-based expiration check changed AND to OR. Originally required both elapsed time >0.18s AND existence probability <0.3; now either condition triggers covariance check.
- **Original:**
  ```cpp
  if (elapsed_time > TIME_TO_CHECK_COV && existence_probability < EXISTENCE_PROBABILITY_TO_CHECK_COV) {
  ```
- **Modified:**
  ```cpp
  if (elapsed_time > TIME_TO_CHECK_COV || existence_probability < EXISTENCE_PROBABILITY_TO_CHECK_COV) {
  ```
- **Impact:** Newly created trackers with low initial probability immediately subjected to covariance size check. Large initial EKF covariance causes immediate expiration. New object recognition disabled.

#### I-MOT-06 · type_mismatch
- **File:** `lib/tracker/motion_model/ctrv_motion_model.cpp` · `CTRVMotionModel::predictStateStep`
- **Description:** Integer cast added to process noise covariance. `q_cov_x = 0.25` → `static_cast<int>(0.25) = 0` → process noise becomes 0.
- **Original:**
  ```cpp
  const double q_cov_x = motion_params_.q_cov_x * dt2;
  ```
- **Modified:**
  ```cpp
  const double q_cov_x = static_cast<double>(static_cast<int>(motion_params_.q_cov_x)) * dt2;
  ```
- **Impact:** EKF position process noise zeroed. Kalman filter over-trusts system model, measurement updates barely applied. Maneuvering vehicle tracking accuracy severely degraded.

#### I-MOT-07 · off_by_one
- **File:** `lib/tracker/motion_model/ctrv_motion_model.cpp` · `CTRVMotionModel::updateStatePoseHead`
- **Description:** Yaw unwrapping limit changed from `M_PI_2` (90°) to `M_PI` (180°). Yaw differences between 90°-180° no longer unwrapped.
- **Original:**
  ```cpp
  double limiting_delta_yaw = M_PI_2;
  ```
- **Modified:**
  ```cpp
  double limiting_delta_yaw = M_PI;
  ```
- **Impact:** 90°-180° yaw differences (direction reversal, sharp turns) passed to EKF without unwrapping. Filter divergence and heading tracking failure for turning pedestrians/cyclists.

#### I-MOT-08 · inverted_condition
- **File:** `lib/tracker/model/tracker_base.cpp` · `Tracker::isConfident`
- **Description:** Confidence check existence probability condition inverted (`>` → `<`). High-probability (real) trackers judged not confident; low-probability (noise) trackers judged confident.
- **Original:**
  ```cpp
  if (getTotalExistenceProbability() > 0.50 && ...) {
  ```
- **Modified:**
  ```cpp
  if (getTotalExistenceProbability() < 0.50 && ...) {
  ```
- **Impact:** Real objects excluded from output; noise/phantom objects published. Planning module receives completely inverted object information.

#### I-MOT-09 · wrong_return_value
- **File:** `src/processor/processor.cpp` · `TrackerProcessor::canMergeOverlappedTarget`
- **Description:** Merge priority comparison return value inverted. Higher-priority tracker (lower priority index) returns `true` (can merge = remove) instead of `false` (keep).
- **Original:**
  ```cpp
  if (target.getTrackerPriority() < other.getTrackerPriority()) { return false; }
  ```
- **Modified:**
  ```cpp
  if (target.getTrackerPriority() < other.getTrackerPriority()) { return true; }
  ```
- **Impact:** Higher-priority trackers (multi-sensor fused) removed; lower-priority (single-sensor) survive. Tracking quality degradation and high-quality sensor information lost.

#### I-MOT-10 · wrong_constant
- **File:** `lib/tracker/model/tracker_base.cpp` · `Tracker::isConfident`
- **Description:** Minimum measurement count threshold changed from 2 to 0. Since `total_measurement_count_` is always ≥1, `count < 0` is never true, allowing single-measurement confidence.
- **Original:**
  ```cpp
  if (count < 2) { return false; }
  ```
- **Modified:**
  ```cpp
  if (count < 0) { return false; }
  ```
- **Impact:** Single detection suffices for confident status. Noise artifacts (LiDAR reflections, raindrops) immediately published as tracked objects. Phantom object proliferation.

---

### O-type Defects (MOT)

#### O-MOT-01 · missing_temporal_data_validation
- **File:** `src/processor/processor.cpp` · `TrackerProcessor::removeOldTracker`
- **Description:** Removed tracker expiration check and removal logic entirely. No trackers are ever removed regardless of age.
- **Removed code:**
  ```cpp
  if ((*itr)->isExpired(time, adaptive_threshold_cache_, ego_pose_)) {
    auto erase_itr = itr;
    --itr;
    list_tracker_.erase(erase_itr);
  }
  ```
- **Impact:** Tracker list grows indefinitely. Disappeared objects, false detections, and stale objects persist in output. Memory growth, computational waste, planning module considers non-existent objects.
- **ISO reference:** ISO 26262-1:2018 Cl. 3.55 (FTTI), Cl. 3.131 (safe state); ISO 26262-6:2018 Cl. 7.4.12 (temporal monitoring)

#### O-MOT-02 · missing_duplicate_elimination
- **File:** `src/processor/processor.cpp` · `TrackerProcessor::prune`
- **Description:** Removed overlapped tracker merging call. Duplicate trackers for the same physical object are never consolidated.
- **Removed code:**
  ```cpp
  mergeOverlappedTracker(time);
  ```
- **Impact:** 2-5 duplicate trackers per object in multi-sensor environments. Planning module perceives multiple objects where one exists. Unnecessary avoidance maneuvers or over-estimated collision risk.
- **ISO reference:** ISO 21448:2022 Cl. 5.4 (false positive detections), Figure 13; ISO 26262-6:2018 Cl. 7.4.12 (diverse redundancy)

#### O-MOT-03 · missing_existence_probability_initialization
- **File:** `src/processor/processor.cpp` · `TrackerProcessor::spawn`
- **Description:** Removed channel-specific existence probability initialization. All new trackers start with constructor default probability (0.001).
- **Removed code:**
  ```cpp
  if (channel_config.trust_existence_probability) {
    tracker->initializeExistenceProbabilities(
      new_object.channel_index, new_object.existence_probability);
  } else {
    tracker->initializeExistenceProbabilities(
      new_object.channel_index, types::default_existence_probability);
  }
  ```
- **Impact:** All new trackers start at 0.001, below EXPIRED_PROBABILITY_THRESHOLD (0.015). Immediate expiration possible. Tracking initialization delayed.
- **ISO reference:** ISO 26262-6:2018 Cl. 6.4.1 (nominal function execution), Cl. 7.4.12 (initialization); ISO 21448:2022 Cl. 5.4 (insufficient tracking)

#### O-MOT-04 · missing_prediction_step
- **File:** `src/multi_object_tracker_core.cpp` · `core::process_objects_`
- **Description:** Removed EKF predict step. Tracker states not propagated to measurement time before association and update.
- **Removed code:**
  ```cpp
  /* predict trackers to the measurement time */
  state.processor->predict(measurement_time, ego_pose);
  ```
- **Impact:** Trackers frozen at previous measurement time. Fast-moving vehicle positions diverge from current measurements beyond association threshold. ID switching for all dynamic objects. Zero covariance growth causes overconfident EKF.
- **ISO reference:** ISO 26262-6:2018 Cl. 6.4.1, Cl. 7.4.12; ISO 21448:2022 Cl. 5.4 (insufficient kinematic estimation)

#### O-MOT-05 · missing_classification_persistence
- **File:** `lib/tracker/model/tracker_base.cpp` · `Tracker::updateWithMeasurement`
- **Description:** Removed classification update code block. Initial classification never updated regardless of subsequent measurements.
- **Removed code:**
  ```cpp
  if (channel_info.trust_classification &&
      autoware::object_recognition_utils::getHighestProbLabel(object.classification) !=
        autoware_perception_msgs::msg::ObjectClassification::UNKNOWN) {
    updateClassification(object.classification);
  }
  ```
- **Impact:** Initially UNKNOWN trackers remain UNKNOWN permanently. Wrong motion model applied (PolygonTracker instead of BicycleMotionModel). Motion prediction accuracy degraded. Planning module treats objects conservatively.
- **ISO reference:** ISO 21448:2022 Cl. 5.4 (insufficient classification); ISO 26262-6:2018 Cl. 6.4.1

#### O-MOT-06 · missing_data_integrity_check
- **File:** `lib/tracker/model/tracker_base.cpp` · `Tracker::getPositionCovarianceEigenSq`
- **Description:** Removed positive semi-definite validation for position covariance matrix. Invalid covariance (diagonal ≤0) passed directly to eigenvalue computation.
- **Removed code:**
  ```cpp
  if (covariance(0, 0) <= 0.0 || covariance(1, 1) <= 0.0) {
    RCLCPP_WARN(logger, "Covariance is not valid...");
    major_axis_sq = 0.0;
    minor_axis_sq = 0.0;
    return;
  }
  ```
- **Impact:** Negative covariance → NaN from sqrt. NaN propagates to isConfident()/isExpired() comparisons (all false). Trackers stuck in undefined confidence/expiration state.
- **ISO reference:** ISO 26262-6:2018 Cl. 7.4.12 (range checks, plausibility checks); ISO 26262-1:2018 Cl. 3.55 (FTTI)

#### O-MOT-07 · missing_score_gate
- **File:** `lib/association/association.cpp` · `DataAssociation::assign`
- **Description:** Removed score threshold gate (score_threshold_ = 0.01) from association results. All GNN solver assignments accepted regardless of score.
- **Removed code:**
  ```cpp
  if (score[tracker_idx][measurement_idx] >= score_threshold_) {
  ```
- **Impact:** Near-zero score associations (essentially different objects) treated as valid. Wrong measurements contaminate tracker states. Tracker confusion amplified in dense multi-object environments (intersections, parking lots).
- **ISO reference:** ISO 26262-6:2018 Cl. 7.4.12 (plausibility checks); ISO 21448:2022 Cl. 5.4 (insufficient tracking)

#### O-MOT-08 · missing_type_compatibility_check
- **File:** `lib/association/association.cpp` · `DataAssociation::processMeasurement`
- **Description:** Removed class compatibility check (can_assign_map) between trackers and measurements. Vehicle trackers can associate with pedestrian measurements and vice versa.
- **Removed code:**
  ```cpp
  bool can_assign = config_.can_assign_map.at(tracker_type)[static_cast<int>(measurement_label)];
  if (!can_assign) continue;
  ```
- **Impact:** Cross-class associations (vehicle tracker ↔ pedestrian measurement). Wrong motion model updates cause tracking divergence. Critical at intersections where pedestrians and vehicles are proximate.
- **ISO reference:** ISO 21448:2022 Cl. 5.4 (insufficient classification, false associations); ISO 26262-6:2018 Cl. 6.4.2(g) (operational modes)

#### O-MOT-09 · missing_ego_motion_compensation
- **File:** `src/multi_object_tracker_core.cpp` · `core::process_objects_`
- **Description:** Removed ego pose acquisition entirely. `std::nullopt` always passed to EKF predict. Ego vehicle motion not compensated in world-frame tracker positions.
- **Removed code:**
  ```cpp
  std::optional<geometry_msgs::msg::Pose> ego_pose;
  if (const auto odometry_info = state.odometry->getOdometryFromTf(measurement_time)) {
    ego_pose = odometry_info->pose.pose;
  }
  ```
- **Impact:** Stationary objects (traffic lights, guardrails) appear to move opposite to ego direction. Velocity assigned to static objects. Unnecessary avoidance maneuvers. Adaptive threshold computation falls back to default.
- **ISO reference:** ISO 26262-6:2018 Cl. 6.4.1, Cl. 7.4.12; ISO 21448:2022 Cl. 5.4 (insufficient kinematic estimation)

#### O-MOT-10 · missing_channel_spawn_guard
- **File:** `src/processor/processor.cpp` · `TrackerProcessor::spawn`
- **Description:** Removed channel spawn enable check (`is_spawn_enabled`). Channels configured as update-only (auxiliary sensors, fusion-only) can now spawn new trackers.
- **Removed code:**
  ```cpp
  if (!channel_config.is_spawn_enabled) {
    return;
  }
  ```
- **Impact:** Auxiliary sensor channels spawn independent trackers for all unassociated measurements. Duplicate trackers per channel count. Fusion-only channels unexpectedly create standalone trackers, violating integration design intent.
- **ISO reference:** ISO 26262-6:2018 Cl. 6.4.2 (operational modes), Cl. 7.4.12 (diverse redundancy); ISO 21448:2022 Cl. 7.3 Table 4 (independence), Cl. 5.4 (false positive detections)