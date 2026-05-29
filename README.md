# gym_sepsis

A lightweight OpenAI Gym environment for simulating sepsis treatment in ICU patients using pretrained clinical models.

## Overview

This repository provides a Gym-compatible environment built from trained models on top of the MIMIC dataset. It simulates patient trajectories and clinical outcomes for sepsis treatment decisions.

## Features

- Gym environment: `sepsis-v0`
- Custom `SepsisEnv` class in `gym_sepsis.envs.sepsis_env`
- Pretrained models for state transitions, termination, and outcomes
- Example usage in `gym_sepsis/test.py`

## Installation

1. Clone the repository and change into the project folder:

   ```bash
   git clone <repo-url>
   cd Gym_Sepsis
   ```

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Install the package in editable mode:

   ```bash
   pip install -e .
   ```

## Usage

Use the environment directly or through Gym:

```python
import gym
import gym_sepsis

env = gym.make('sepsis-v0')
obs = env.reset()
action = env.action_space.sample()
next_obs, reward, done, info = env.step(action)
env.render()
```

Or import the environment class directly:

```python
from gym_sepsis.envs.sepsis_env import SepsisEnv

env = SepsisEnv()
obs = env.reset()
```

## Testing

Run the example test script:

```bash
python gym_sepsis/test.py
```

If it succeeds, the environment is initialized, one action is taken, and the environment renders the current state.

## Model development

This environment is based on pretrained sepsis models. For more background, see the original project resources:

- Poster: https://github.com/akiani/rlsepsis234/blob/master/poster.pdf
- Writeup: https://github.com/akiani/rlsepsis234/blob/master/writeup.pdf
