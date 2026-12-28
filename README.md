# Ant Simulation

**Course work project** where we had to simulate an ant colony in order to find the shortest closed circuit between points.
The simulation should in theory provide a close approximation of the shortest path, which was corroborated in practice.

<p align="center">
  <img src="docs/(SimPath%20-%20OptimalPath)%20in%20function%20of%20Time%20-%20mapa10.png" width="50%"/>
</p>

# Code Structure
  - main.py: contains **Simulacao** class and the function to calla the simulation called sim
  - path_finder.py: contains functions needed to find the optimal path by brute force
  - tests.py: contains functions that test different parameters of the system and draw graphs (examples of those graphs can be seen in docs/)
  - formigas.py, feromona.py, event.py, cap.py, modes.py, mapa.py, and ponto.py all serve for simulation in main.py

# Outcomes and Limitations

The simulation produces optimal paths in smaller amount of time then a brute force solution and the complexity of the simulation grows much slower than factorial time complexity of the brute force solution.

We were able to corroborate the correctness of the solution on maps up to 10 points, since further increase in the size of the map would lead to too long of a run for a brute force solution. The mapa10 (map of 10 points) 
takes 1s to run the optimal circuit, while a map of 11 points would take 11s on average. A map of 20 points seems unfeasible to compute using our personal computers.

