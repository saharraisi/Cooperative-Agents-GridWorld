# Cooperative Agents GridWorld

This project is an implementation of a **cooperative multi-agent system** in a grid-based environment.
## Project Description

The environment is a **7×7 GridWorld** containing randomly placed **balls** and **holes**. Two intelligent agents operate collaboratively with **no prior knowledge** of the environment. Their objective is to explore the grid, discover balls and holes, and transport each ball into a hole.

The agents have **partial observability** and limited movement resources, making coordination and decision-making essential. 

The **console-based** version provides a textual visualization of the environment. It displays the grid, agents, balls, and holes using symbolic representations, making it suitable for debugging and performance evaluation and **GUI version** offers a graphical representation of the environment using tkinter.


<img width="602" height="614" alt="Screenshot 2026-02-15 at 14 49 27" src="https://github.com/user-attachments/assets/1bc5a3c5-04e8-4676-a4eb-11bd993b1147" />

<img width="458" height="472" alt="Screenshot 2026-02-15 at 14 42 21" src="https://github.com/user-attachments/assets/b65dbd58-02a4-4d1a-b7a5-50bd44df4202" />

## Key Features

- 7×7 grid-based environment  
- Random placement of:
  - Balls
  - Holes
  - Agents and their initial directions
- Two cooperative intelligent agents
- Each agent can observe only its **8 neighboring cells**
- Direction-based movement (agents must rotate before moving)
- Each agent:
  - Can carry only **one ball at a time**
  - Has a limited number of allowed moves
- Each hole accepts **only one ball**
- **Stochastic environment**:
  - When a ball is placed into a hole, there is a **10% chance** that remaining balls move randomly by one cell
- Game ends when:
  - All balls are placed into holes, or
  - Agents exhaust their allowed number of moves

## Application Modes

The project is implemented in two modes:

1. **Console Application**
   - Text-based visualization of the grid
   - Used for stable execution and evaluation

2. **Graphical User Interface (GUI)**
   - Built using `tkinter` and `Pillow`
   - Visual representation of agents, balls, and holes
   - Can be enabled by switching the field implementation in `game.py`

## Technologies Used

- Python 3
- Standard Python libraries
- `tkinter` (GUI)
- `Pillow` (image handling for GUI)

## How to Run

Clone the repository and run the main game file:

```bash
python game.py
