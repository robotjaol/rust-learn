# robotics-lab

Pure Rust exercises for robotics, following the shannon.id books.

**Status:** dependencies build; exercises not written yet.
**Owner:** Jonathan Oktaviano Frizzy. **Updated:** 2027-01-01.

## Requirements
- Ubuntu 22.04
- Rust stable with Cargo

## Quick start
```bash
cd ~/Downloads/robotics-lab
cargo build
cargo run
```
Expected: the build ends with `Finished`. `unused dependency` warnings are normal until the crates are used.

## Learning plan
| # | Exercise | Book | Done when |
|---|---|---|---|
| 1 | Ownership, structs, traits | Rust basics | Code compiles without unnecessary `clone` |
| 2 | 2D pose and transforms | [ROS via Rust](https://ros.books.shannon.id/) | Unit tests pass |
| 3 | Kalman filter and EKF | [Probabilistic Robotics](https://prvr.books.shannon.id/) | EKF error is lower than odometry only |
| 4 | Path planning | [Robot Motion](https://prm.books.shannon.id/) | Path reaches the goal without collision |
| 5 | Tabular RL | [Reinforcement Learning](https://rl4r.books.shannon.id/) | Agent beats a random policy |

## Usage
Put each exercise in `src/bin/<name>.rs`, then run `cargo run --bin <name>`.

## Tests
```bash
cargo test
```

## Limits
No ROS 2 code here. ROS 2 nodes live in `ros2-rust-ws`.