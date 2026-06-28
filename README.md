# Search Algorithms and Metaheuristics
This notebook introduces the basic concepts of **search algorithms** and **metaheuristics** through the classic **Travelling Salesman Problem (TSP)**.

## Travelling Salesman Problem
Can you design a search algorithm to help solve this problem?

A delivery driver must:
- Visit every city exactly once.
- Return to the starting city.
- Find the shortest possible route. 

## What you will do? 
- Explore the cities on a map.
- Calculate the distance of a route.
- Observe how Brute Force solves the problem.
- Implement Random Search.
- Implement Hill Climbing.
- Compare the performance of the algorithms.

## Exercise 1a – Random Search
Your task is to complete the random_search_solution() function.
### Algorithm
- Generate a random route.
- Calculate its total distance.
- Compare it with the current best route.
- If it is better, keep it.
- Repeat many times.

## Exercise 1b – Hill Climbing
Your task is to complete the hill_climbing_solution() function.
### Algorithm
- Start with one random route.
- Create a neighbouring route by making a small change.
- Compare the two routes.
- Keep the better one.
- Repeat until no further improvement is found.


