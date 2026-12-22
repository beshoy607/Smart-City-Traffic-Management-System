# Smart City Traffic Management System

A console simulation of traffic at city intersections, written in C++ as a team project for a data structures course. The linked list, queue and priority queue are written from scratch.

## How it works

The program reads a city and a list of timed events from a text file, then advances one time step at a time:

- Each intersection has five lanes, and one lane has the green light at a time.
- A lane chooses its next vehicle by priority: emergency, then public transport, freight, and normal cars.
- Vehicles that wait too long are promoted (public transport) or cancelled (normal cars).
- Lanes can be blocked. A vehicle arriving at a blocked lane is sent to the neighbouring intersection with the fewest emergency vehicles waiting.
- Vehicles can break down at random.

At the end, it writes each vehicle's times and a summary to an output file.

## Run it

1. Clone the repository: `git clone https://github.com/beshoy607/Smart-City-Traffic-Management-System.git`
2. Open `SmartCity_TrafficSim.sln` in Visual Studio with the C++ desktop workload. If Visual Studio offers to retarget the project, accept.
3. Build and run, then enter an input file, such as `Input6.txt`, and a mode: interactive, step-by-step or silent.

It runs on Windows only.

## Input format

```text
3                      number of intersections
1 20 30                intersection, maximum wait, cancel time (one line each)
2 15 25
3 25 35
4                      number of roads
1 2                    from, to (one line each)
...
15                     number of events
A NC 1 601 1 1 20      arrival: type, time, ID, intersection, lane, crossing time
A EV 4 606 3 2 10 50   an emergency vehicle also has a priority
X 5 602                cancel: time, vehicle ID
P 8 607                promote: time, vehicle ID
B 1 1 2 100            block: time, intersection, lane, duration
```

Types: `EV` emergency, `PT` public transport, `FV` freight, `NC` normal car.

## Project structure

| Folder | Contents |
|---|---|
| `DS/` | Linked list, queue and priority queue |
| `Entities/` | Vehicles, lanes, traffic lights, intersections and the city map |
| `Events/` | Arrival, cancel, promote and traffic events |
| `Lists/` | Active, completed, cancelled and blocked lists |
| `System/` | The simulation loop and the console interface |

## Known issues

- Only emergency vehicles currently enter the simulation. The input reader and `ArrivalEvent` use different codes for the vehicle types, so the other types are skipped.
- A run stops after 50 time steps, and can stop earlier while vehicles are still waiting at the first intersection.

## Team

| Member | Main files |
|---|---|
| **Beshoy Nader** | `CityMap`, `Vehicle`, `EV`, `FV`, `NC`, `PT`, `TrafficLight` |
| Omar Amgad | `LinkedList`, `Node`, `Queue`, `PriorityQueue`, `Intersection`, `Lane` |
| Abdulrahman Qenawi | `Organizer`, the event classes, `ActiveList`, `BlockedIntersections` |
| Karim Mohamed Alamir | `UI`, `main`, `CancelledList`, `CompletedList` |
