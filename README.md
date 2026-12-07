# Hovering Drone

A quadcopter that learns to hover using reinforcement learning. The drone is simulated in [PyBullet](https://pybullet.org), wrapped in a custom [Gymnasium](https://gymnasium.farama.org) environment, and controlled by a PPO agent from [Stable-Baselines3](https://stable-baselines3.readthedocs.io).

The agent sets the thrust of each of the four motors directly. There is no PID controller underneath. Its goal is to stay at the target position `(0, 0, 1)`, one metre above the ground.

A trained model is included, so you can watch it fly without training first.

## Setup

The included model was trained with Python 3.10, Stable-Baselines3 2.8.0 and Gymnasium 1.2.3.

1. Clone this repository and install the dependencies:

   ```bash
   git clone https://github.com/anantlahamge07/Hovering-Drone-.git
   cd Hovering-Drone-
   pip install pybullet stable-baselines3 gymnasium numpy
   ```

2. Get the drone model. The environment uses the Crazyflie 2.x model (`cf2x.urdf`) from [gym-pybullet-drones](https://github.com/utiasDSL/gym-pybullet-drones), which is not part of this repository. You only need its files, so there is no need to install it:

   ```bash
   git clone https://github.com/utiasDSL/gym-pybullet-drones.git ../gym-pybullet-drones
   ```

3. Set the path to the drone model. `self.drone_path` in `envs/drone_hover_env.py` is an absolute path, so change it to match your machine:

   ```python
   self.drone_path = "/path/to/gym-pybullet-drones/gym_pybullet_drones/assets/cf2x.urdf"
   ```

## Usage

Run both scripts from the root of the repository. They open the PyBullet window, so you need a display.

**Watch the trained agent** (stop with `Ctrl+C`):

```bash
python test.py
```

**Train a new agent:**

```bash
python train.py
```

This trains PPO for 300,000 timesteps and overwrites `models/trained_hovering_agent.zip`. To train faster or without a display, change `p.GUI` to `p.DIRECT` in `envs/drone_hover_env.py`.

## Environment

| | |
|---|---|
| **Observation** (12 values) | Position `x, y, z`, linear velocity `vx, vy, vz`, orientation `roll, pitch, yaw`, angular velocity `wx, wy, wz` |
| **Action** (4 values) | One value from 0 to 1 per motor, multiplied by a maximum thrust of 0.4 N |
| **Start** | At the target position `(0, 0, 1)` |
| **Terminated** | The drone drops to a height of 0.5 m or lower |
| **Truncated** | After 100 steps, about 2 seconds of simulated time |

Each environment step runs 5 physics steps at 240 Hz. The motor thrust is applied during the first of them only, because PyBullet clears external forces after every physics step.

### Reward

For every step in the air:

```
reward = 2.0 - 3.0 * distance_to_target - 0.2 * |vertical_speed|
```

If the drone drops to 0.5 m or lower, the reward for that step is -100 and the episode ends.

## Training

PPO uses the `MlpPolicy` with the Stable-Baselines3 default hyperparameters:

| Hyperparameter | Value |
|---|---|
| Learning rate | 0.0003 |
| Steps per rollout | 2048 |
| Batch size | 64 |
| Epochs per update | 10 |
| Discount factor (gamma) | 0.99 |
| GAE lambda | 0.95 |
| Clip range | 0.2 |

The included model was trained for about 200,000 timesteps.

## Results

| Agent | Mean episode reward | Mean episode length |
|---|---|---|
| Random actions (20 episodes) | -68 | 26 of 100 steps |
| Trained agent, deterministic | **167** | **100 of 100 steps** |

The maximum possible reward is 200. The trained agent stays in the air for the whole episode, on average 0.11 m from the target.

## Limitations

- The trained agent slowly drifts upwards and is about 0.2 m above the target when the episode ends. In a longer run of 1,000 steps it stayed stable but ended up at about 2.5 m.
- Every episode starts at the target with no disturbance, so the agent has not been trained to recover from other positions or from wind.
- Only the thrust of the motors is simulated. Propeller drag torque, which would turn the drone around its vertical axis, is not.

## Project structure

```
├── envs/
│   └── drone_hover_env.py          # Gymnasium environment
├── models/
│   └── trained_hovering_agent.zip  # Trained PPO model
├── agents/ppo_agent.py             # Empty placeholder
├── utils/
│   ├── drone_physics.py            # Empty placeholder
│   └── rewards.py                  # Empty placeholder
├── train.py                        # Trains and saves the agent
└── test.py                         # Runs the trained agent
```

## License

[MIT](LICENSE)
