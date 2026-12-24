# AddisRoute
<p align="center">
  <img src="logo.png" alt="AddisRoute logo" width="300">
</p>
**Advanced Transport Management System**

AddisRoute is a C++17 console application for managing vehicles, drivers, routes, trips, passenger bookings and transport reports. It uses custom data structures and algorithms to solve management and route-planning problems.

## Objectives

- Manage vehicle, driver and passenger records
- Create stations, routes and scheduled trips
- Search for buses between a source and a destination
- Manage bookings, seat allocation and waiting lists
- Find shortest-distance and fewest-stop routes
- Detect vehicle, driver and booking conflicts
- Save records in an SQLite database and reload them on restart
- Generate operational and financial reports

## Features

### Core

* Module | Functionality
  - Vehicle management : Add, update, delete, view and search vehicles; track capacity, status and mileage
  - Driver management : Add, update, delete, view and search drivers; check availability and trip history
  - Routes and trips : Manage stations and routes; schedule trips with a vehicle and driver
  - Bus search : Find trips by source and destination, with distance, fare and availability
  - Passenger bookings : Book, modify and cancel reservations; allocate seats; maintain waiting lists
  - Reports : Totals, revenue, trip status, frequent routes and vehicle utilization

### Extensions

- Vehicle maintenance history and unavailability
- Scheduling conflict detection
- Priority handling for urgent transport requests
- Undo for selected administrative actions
- Fare and revenue records
- Alternative route suggestions

## Data Structures

* Structure | Use
  - Dynamic array : Vehicle records
  - Singly linked list : Driver records
  - Stack : Undo history
  - Queue : Waiting list
  - Circular queue : Boarding line
  - Binary search tree : Ordered index of vehicle IDs
  - Hash table : Fast lookup by ID
  - Graph (adjacency list) : Station network
  - Min heap / priority queue : Priority requests and trips

## Algorithms

* Algorithm | Use | Time complexity
  - Linear search : Find a driver in an unsorted list | O(n)
  - Binary search : Search a sorted collection | O(log n)
  - Bubble / selection / insertion sort : Sort small record sets | O(n²) average and worst
  - Merge sort : Sort large reports and passenger lists | O(n log n)
  - BFS : Fewest-stop path | O(V + E)
  - DFS : Network reachability | O(V + E)
  - Dijkstra : Shortest-distance path (nonnegative weights) | O((V + E) log V)

*V = stations, E = connections.* Hash table lookup is O(1) on average and O(n) in the worst case. BST operations are O(log n) on average when reasonably balanced and O(n) in the worst case.

## Architecture

* Layer | Responsibility
  - Console UI : Menus, input, validation prompts and output
  - Services : Business rules
  - Data structures : Custom containers and algorithms
  - Storage : SQLite queries, backup and restore

The vehicle array owns the vehicle records. The hash table and BST are only indexes, and are updated whenever a record changes.

## Project Structure

```
AddisRoute/
├── main.cpp
├── include/
│   ├── models/
│   ├── data_structures/
│   ├── algorithms/
│   ├── services/
│   ├── storage/
│   └── ui/
├── src/
├── database/
│   └── schema.sql
├── third_party/
│   └── sqlite/
├── data/
├── backups/
├── tests/
└── README.md
```

## Getting Started

### Requirements

- A C++17 compiler (GCC, Clang or MSVC)
- Git
- SQLite: put `sqlite3.c` and `sqlite3.h` from the amalgamation on sqlite.org in `third_party/sqlite/`

### Build and run

From the project root, using GCC:

```bash
git clone <repository-url>
cd AddisRoute
gcc -c third_party/sqlite/sqlite3.c -o sqlite3.o
g++ -std=c++17 -Iinclude -Ithird_party/sqlite main.cpp src/*.cpp sqlite3.o -o addisroute
./addisroute
```

On Windows, run `.\addisroute.exe`.

## Usage

```
================ ADDISROUTE ================
 1. Vehicle Management      8. Maintenance
 2. Driver Management       9. Fare & Payments
 3. Route Management       10. Priority Requests
 4. Trip Scheduling        11. Reports & Analytics
 5. Bus Search             12. Undo Operations
 6. Passenger Management   13. Data Management
 7. Booking & Seats        14. Exit
=============================================
```

Enter a number to open a module's submenu.

## Data Storage

Records are stored in `data/addisroute.db` (SQLite). The tables are defined in `database/schema.sql`. At startup, records are loaded from the database into the custom data structures, and each successful change is saved back.

## Business Rules

- IDs are unique within each record type.
- Confirmed bookings cannot exceed vehicle capacity.
- A seat cannot be booked twice for the same trip.
- Drivers and vehicles cannot have overlapping trips.
- Vehicles under maintenance cannot be assigned.
- Trips must reference an existing route, vehicle and driver.
- Bookings must reference an existing passenger and trip.
- Cancelled trips do not accept bookings.
- Route distances cannot be negative.
- Cancelling a booking releases the seat and updates the waiting list.

## Testing

* Test case | Expected result
  - Add a duplicate vehicle or driver ID : Rejected
  - Search for a missing record : "Not found" message
  - Assign a vehicle under maintenance : Rejected
  - Assign overlapping trips : Rejected
  - Book an occupied seat : Rejected, or another seat offered
  - Book a full trip : Passenger joins the waiting list
  - Cancel a confirmed booking : Seat released and waiting list processed
  - Search between disconnected stations : "No route exists" message
  - Restart after saving : Records restored

## Team

* Member | Name | Responsibility
  - 1 : _TBD_ | Vehicles and maintenance
  - 2 : _TBD_ | Drivers and passengers
  - 3 : _TBD_ | Stations, routes and trips
  - 4 : _TBD_ | Navigation and shortest paths
  - 5 : _TBD_ | Bookings and seat allocation
  - 6 : _TBD_ | Reports, storage and integration

## Contributing

`main` holds stable releases and `develop` is for integration. Create a feature branch from `develop`, then open a pull request for review.

```bash
git checkout develop
git pull
git checkout -b feature/vehicle-management
git add .
git commit -m "Implement vehicle registration and search"
git push -u origin feature/vehicle-management
```
