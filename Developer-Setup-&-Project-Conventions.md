# Developer Setup & Project Conventions
Last updated: Jan 15, 2026
Owner: Jack Mustonen

## Setup 
1. Clone repo
2. Create venv and install requirements
`pip install -r requirements.txt`
3. Run env test
`python -m env.quick_test`
4. Train defender agent
`python -m training.train_defender`
5. Run evaluation script
`python -m evaluation.run_eval`

## Repo Structure
- /env/: Gym environment and network simulator
- /agents/: Scripted and learned agents
- /training/: RL training scripts
- /evaluation/: metrics
- /docs/: diagrams and notes