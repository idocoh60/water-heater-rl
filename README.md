# Controlling a Home Water Heater with Reinforcement Learning

Final project, Introduction to Reinforcement Learning, University of Haifa.

## About the project

Heating a water tank takes time and in winter the electricity is more expensive in the evening. In this project an agent learns when to turn on a home water heater so that the showers are warm and the electricity cost is low.

The project includes:
- a simulation of a home water heater with random showers and Israeli electricity prices
- two learning agents Q-learning and SARSA
- three simple rules for comparison: a timer, a simple thermostat and a price aware thermostat
- an experiment that checks what happens when the routine of the family changes

## How to run

The results are already saved in the notebook so you can read it without running it.

To run it again:
1. Download the repository.
2. Install the libraries: `pip install -r requirements.txt`
3. Open `water_heater_rl.ipynb` in any program that supports Jupyter notebooks.
4. Run all the cells.

A full run takes about 30 minutes.

## Files

- `water_heater_rl.ipynb` - all the code with explanations and results
- `requirements.txt` - the Python libraries
- `figures/` - the figures of the report

## Author

Ido Cohen
