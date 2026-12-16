# Cliff Climbing with Reinforcement Learning

This project compares two tabular reinforcement-learning algorithms—**Q-learning** and **SARSA**—on Gymnasium's `CliffWalking-v1` environment. Each notebook trains an agent with an epsilon-greedy policy, then runs the learned greedy policy so you can observe the route it chooses.

## What's included

| Notebook | Algorithm | Description |
| --- | --- | --- |
| [`Q learning_algorithm.ipynb`](./Q%20learning_algorithm.ipynb) | Q-learning | Off-policy learning that updates a state-action value from the best estimated action in the next state. |
| [`SARSA_algoritm.ipynb`](./SARSA_algoritm.ipynb) | SARSA | On-policy learning that updates from the next action selected by the current epsilon-greedy policy. |

## The environment

`CliffWalking-v1` is a grid-world task. The agent must travel from its start position to the goal while avoiding the cliff along the lower edge of the grid. It is a compact example of the trade-off between finding the shortest path and learning a safer path.

Both notebooks use a Q-table with one row per environment state and one column per action:

```python
Q = np.zeros((48, 4))
```

## Requirements

- A recent Python 3 installation
- Jupyter Notebook or JupyterLab
- `gymnasium` with the `toy-text` extra
- `numpy`

## Getting started

1. Clone the repository and enter it.

   ```bash
   git clone https://github.com/ashwith213/Cliff_climbing.git
   cd Cliff_climbing
   ```

2. Create and activate a virtual environment (recommended).

   ```bash
   python -m venv .venv
   ```

   On macOS or Linux:

   ```bash
   source .venv/bin/activate
   ```

   On Windows PowerShell:

   ```powershell
   .\.venv\Scripts\Activate.ps1
   ```

3. Install the dependencies.

   ```bash
   python -m pip install --upgrade pip
   python -m pip install "gymnasium[toy-text]" numpy jupyter
   ```

4. Start Jupyter and open either notebook.

   ```bash
   jupyter notebook
   ```

5. Run the cells in order. Each notebook trains for 500 episodes, printing the total reward and episode length for every episode. The final cell opens a human-rendered run of the learned greedy policy.

## Training configuration

Both implementations currently use the following hyperparameters:

| Parameter | Value | Purpose |
| --- | ---: | --- |
| Learning rate (`alpha`) | `0.5` | Controls how strongly new experience changes the Q-table. |
| Discount factor (`gamma`) | `0.99` | Weighs future rewards. |
| Exploration rate (`epsilon`) | `0.1` | Gives the agent a 10% chance to select a random action during training. |
| Episodes | `500` | Number of training runs. |

## How the algorithms differ

**Q-learning** is off-policy. Its update uses the highest estimated value available at the next state:

```text
Q(s, a) ← Q(s, a) + α [r + γ max_a' Q(s', a') − Q(s, a)]
```

**SARSA** is on-policy. Its update uses the value of the next action actually selected by the policy:

```text
Q(s, a) ← Q(s, a) + α [r + γ Q(s', a') − Q(s, a)]
```

Because SARSA accounts for exploratory actions in its update, it can learn a different route from Q-learning in environments where a risky shortcut is available.

## Visualizing training

The training loops contain commented code for rendering every fiftieth episode. Uncomment those lines in the notebook if you want to watch intermediate behavior. The final evaluation cells already create the environment with `render_mode="human"`.

## Project structure

```text
.
├── Q learning_algorithm.ipynb  # Q-learning implementation
├── SARSA_algoritm.ipynb        # SARSA implementation
└── README.md
```

## Author

Pesarakayala Ashwith Reddy

