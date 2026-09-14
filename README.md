# Shared Electric Mobility Manager

A console application in C that models a shared electric-vehicle rental system (e-scooters/e-bikes) — users, managers, a fleet of vehicles, and a location graph used to find nearby vehicles — built to practice core data structures: linked lists, and a graph of stops connected by weighted distances.

## Domain model

- **User** — id, NIF, balance, address
- **Meio** (vehicle) — code, type, battery level, range, address
- **Gestor** (manager) — fleet administrator
- **Node / Ligação** — a graph of locations connected by distance, used to search for vehicles within a given radius

## Features

- Register/remove users, vehicles and managers
- Rent a vehicle as a user
- List vehicles, users and managers
- Find vehicles within a radius of a location (graph traversal over weighted distances)
- Persist users, vehicles and managers to text files (`meios.txt`, `gestor.txt`) and reload on startup
- Edit user records

## Tech stack

C · Visual Studio

## Running

Open `TP/tpratico/tpratico.sln` in Visual Studio and run the `tpratico` project.

## Author

Guilherme Azeredo — [GitHub](https://github.com/azeredo-99) · [LinkedIn](https://www.linkedin.com/in/guilherme-azeredo-a11bb0254/)
