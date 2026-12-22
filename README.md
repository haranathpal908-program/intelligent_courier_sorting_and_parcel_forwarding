# intelligent_courier_sorting_and_parcel_forwarding
A Python-based Distribution Centre and Parcel Management System that uses BFS for route calculation, manages parcel queues, tracks deliveries, and handles transportation link failures, centre capacity, cart limits, and automatic rerouting for efficient parcel transportation.

## Table of Contents

1.  [Project Overview](#project-overview)
2.  [Objectives](#objectives)
3.  [Features](#features)
4.  [Technology and Requirements](#technology-and-requirements)
5.  [How the System Works](#how-the-system-works)
6.  [Main Menu](#main-menu)
7.  [Additional Options](#additional-options)
8.  [Administrator Options](#administrator-options)
9.  [Data Structures](#data-structures)
10. [Algorithms and Processing Logic](#algorithms-and-processing-logic)
11. [How to Run](#how-to-run)
12. [How to Use the Program](#how-to-use-the-program)
13. [Example Scenario](#example-scenario)
14. [Input Validation and
    Restrictions](#input-validation-and-restrictions)
15. [Current Limitations](#current-limitations)
16. [Possible Future Improvements](#possible-future-improvements)
17. [Project File](#project-file)

------------------------------------------------------------------------

## Project Overview

The **Distribution Centre and Parcel Management System** is a
console-based project written in Python. It models multiple distribution
centres connected by transportation links. Users can add centres, create
connections, register parcels, view parcel routes, manage unavailable
links, and run transportation cycles.

Each parcel has a source, destination, weight, category, current
location, delivery status, and route history. During a transportation
cycle, parcels can move from their current centre to the next centre on
a calculated route, subject to cart, centre-capacity, and link-weight
limits.

The project is designed to demonstrate the use of graph structures,
queues, lists, dictionaries, functions, input validation, and graph
traversal algorithms in a practical parcel-routing example.

## Objectives

-   Create and maintain a network of distribution centres.
-   Connect centres using two-way transportation links.
-   Register parcels with unique IDs and required delivery details.
-   Separate parcels into EXPRESS and NORMAL queues.
-   Calculate routes between source and destination centres.
-   Handle unavailable transportation links and centres at capacity.
-   Transport parcels while applying cart and link-weight restrictions.
-   Track parcel locations, delivery status, and route changes.
-   Display operational information through a menu-driven interface.

## Features

### 1. Distribution-centre network

-   Add one or more distribution centres.
-   Centre names are converted to uppercase.
-   Duplicate centre names are rejected.
-   Connect centres using bidirectional links.
-   A centre cannot connect to itself or be connected to the same centre
    more than once.
-   Each connection is assigned a maximum weight limit per
    transportation cycle.

### 2. Parcel registration

A parcel is registered with the following information:

  Field            Description
  ---------------- ----------------------------------------------
  Parcel ID        Unique identifier for the parcel
  Source           Centre where the parcel enters the network
  Destination      Final delivery centre
  Weight           Parcel weight in kilograms
  Category         `EXPRESS` or `NORMAL`
  Current centre   Centre where the parcel is currently located
  Status           Initially `UNDELIVERED`
  Route            Current calculated route to the destination

The source and destination must exist and must be different. A parcel
cannot be added when its source centre is unavailable or has reached its
configured capacity.

### 3. Priority queues

Every distribution centre has two queues:

-   **EXPRESS** --- checked before the NORMAL queue during transport
    selection.
-   **NORMAL** --- checked after EXPRESS parcels.

The queues are maintained separately for each centre. The program
displays the parcels in each queue.

### 4. Route calculation

The system uses **Breadth-First Search (BFS)** to find a route with the
fewest links in the current unweighted graph. BFS ignores unavailable
transportation links and unavailable intermediate centres. The
destination centre is allowed as the final centre even if it is marked
unavailable.

If no valid route exists, the route is an empty list and the parcel
remains at its current centre until a route becomes available.

### 5. Route updates and history

When network availability changes, the program recalculates routes for
parcels that have not been delivered. If a route changes, the previous
route, new route, and reason are stored in the parcel's rerouting
history.

The program can display affected parcels and their rerouting
information.

### 6. Transportation management

During a transportation cycle, the system considers:

-   Maximum carts allowed per source centre in one cycle.
-   Maximum parcels allowed in one cart trip.
-   Available space at the next centre.
-   Maximum weight allowed on a transportation link per cycle.
-   EXPRESS-before-NORMAL selection.
-   The route's next centre.

A parcel moves at most **one centre per call** to the transport
function. If it reaches its destination, its status becomes `DELIVERED`.
Otherwise, it is placed in the appropriate queue at the next centre.

### 7. Link availability management

A user can mark an existing link as unavailable or restore it. Routes
are recalculated after a link's availability changes.

### 8. Network and parcel reports

The program can display:

-   Distribution network and centre status.
-   Current centre load and maximum centre capacity.
-   Link availability and weight limits.
-   Current route for a parcel.
-   EXPRESS and NORMAL queues.
-   Delivered parcels by destination.
-   Undelivered parcels at a centre.
-   Parcels affected by a centre or link.
-   Full rerouting history.

------------------------------------------------------------------------

## Technology and Requirements

  Item                   Requirement
  ---------------------- ----------------------------
  Programming language   Python
  Python version         Python 3.10 or later
  Interface              Command-line / terminal
  External libraries     None required
  Main algorithm         Breadth-First Search (BFS)

**Why Python 3.10 or later?** The program uses `match` / `case` syntax
in its menu handling, which is supported from Python 3.10.

## How the System Works

### Network representation

The distribution network is stored as an adjacency list in a Python
dictionary. Each centre is a key, and its connected centres are stored
in a list.

For example, a network might look like this:

``` text
A ---- B
|      |
C ---- D
```

A corresponding simplified adjacency-list representation could be:

``` python
graph = {
    "A": ["B", "C"],
    "B": ["A", "D"],
    "C": ["A", "D"],
    "D": ["B", "C"]
}
```

Connections are bidirectional: when a link is created from one centre to
another, the program also adds the reverse connection.

### Parcel movement

1.  A parcel is added at its source centre.
2.  The parcel is placed in the EXPRESS or NORMAL queue.
3.  BFS calculates a route to the destination.
4.  The transport function checks the next centre and the relevant
    restrictions.
5.  If the parcel is selected, it moves one link to the next centre.
6.  If that centre is the destination, the parcel is marked DELIVERED.
7.  Otherwise, the parcel joins the corresponding queue at the new
    centre.
8.  The user can run another transportation cycle to move it further.

## Main Menu

The main menu provides the following options:

  ------------------------------------------------------------------------
                        Option Menu item             Purpose
  ---------------------------- --------------------- ---------------------
                             1 Add distribution      Create centres and
                               centres               connect them

                             2 Add a parcel          Register a parcel in
                                                     the network

                             3 Display distribution  View centres, links,
                               network               loads, capacities,
                                                     and statuses

                             4 Display parcel route  View the current
                                                     route of a parcel

                             5 Display centre queues View EXPRESS and
                                                     NORMAL queues at a
                                                     centre

                             6 Display delivered     View delivered
                               parcels               parcels for a
                                                     destination centre

                             7 Display undelivered   View parcels
                               parcels               currently waiting at
                                                     a centre

                             8 Display affected      Search rerouted
                               parcels               parcels by centre or
                                                     link

                             9 Display rerouting     View recorded route
                               information           changes and reasons

                            10 Transport parcels     Run a parcel
                                                     transportation cycle

                            11 Additional options    Open configuration
                                                     and management
                                                     options

                            12 Exit                  Close the program
  ------------------------------------------------------------------------

## Additional Options

Option 11 opens a submenu:

  ------------------------------------------------------------------------
                        Option Function              Purpose
  ---------------------------- --------------------- ---------------------
                             1 Display parcel        Show undelivered
                               information           parcel details
                                                     currently at a
                                                     selected centre

                             2 Configure cart        Set the maximum
                               capacity              number of parcels
                                                     allowed per cart trip

                             3 Administrator option  Configure cart and
                                                     link limits

                             4 Manage transportation Make a link
                               links                 unavailable or
                                                     restore it

                             5 Return to main menu   Close the submenu
  ------------------------------------------------------------------------

## Administrator Options

The administrator submenu contains:

1.  **Set maximum carts per centre at a time** --- sets how many carts a
    centre may use during one transportation cycle. The initial value is
    1.
2.  **Set maximum links per centre** --- sets the maximum number of
    connections allowed for each centre. The limit can only be set to a
    value that is not lower than any centre's current number of
    connections.
3.  **Return to main menu** --- exits the administrator submenu.

## Data Structures

The program uses the following global data structures and settings:

  -----------------------------------------------------------------------
  Name                    Type                    Purpose
  ----------------------- ----------------------- -----------------------
  `graph`                 Dictionary              Stores centres and
                                                  their connected
                                                  neighbours

  `parcels`               List of dictionaries    Stores all registered
                                                  parcel records

  `centreQueues`          Nested dictionary of    Stores EXPRESS and
                          lists                   NORMAL queues for each
                                                  centre

  `centreCapacity`        Dictionary              Stores the maximum
                                                  parcel load for each
                                                  centre

  `currentLoad`           Dictionary              Stores the current
                                                  number of parcels at
                                                  each centre

  `unavailableCentres`    List                    Stores centres that
                                                  have reached capacity

  `unavailableLinks`      List                    Stores links
                                                  temporarily marked
                                                  unavailable

  `routeWeightLimits`     Dictionary              Stores maximum weight
                                                  per link per transport
                                                  cycle

  `maxParcels`            Integer                 Maximum parcels per
                                                  cart trip; initially 0

  `maxCartsPerCentre`     Integer                 Maximum carts per
                                                  centre per cycle;
                                                  initially 1

  `maxLinksPerCentre`     Integer                 Administrator-defined
                                                  maximum links;
                                                  initially 0 (no
                                                  configured limit)
  -----------------------------------------------------------------------

Each parcel is stored as a dictionary with keys such as `id`, `source`,
`destination`, `weight`, `category`, `currentCentre`, `status`, `route`,
`rerouteHistory`, and `affected`.

## Algorithms and Processing Logic

### Breadth-First Search (BFS)

The `bfs(source, destination)` function finds a route through the
network.

**Basic process:**

1.  Start with the source centre in a queue.
2.  Store the source in a parent dictionary.
3.  Remove the first centre from the queue.
4.  Examine its connected neighbours.
5.  Skip unavailable links.
6.  Skip unavailable centres unless the neighbour is the destination.
7.  Add each unvisited valid neighbour to the queue and record its
    parent.
8.  When the destination is reached, reconstruct the route using the
    parent dictionary.
9.  Return the route. If the destination cannot be reached, return an
    empty list.

BFS is suitable here because the program treats every link as one step
and aims to find a route with the minimum number of links. Link weight
limits are checked separately during transportation; they are not used
by BFS to choose the route.

### Link key

The `linkkey(a, b)` function sorts two centre names and joins them with
a hyphen. This gives the same key for a connection regardless of the
direction in which it is referenced. For example, the link between A and
B is represented consistently as `A-B`.

### Route updating

The `updateroutes()` function checks each undelivered parcel, calculates
a new route from its current centre, and compares it with the stored
route. If the routes differ, it records the old route, new route, and
reason in `rerouteHistory`, and marks the parcel as affected.

### Transportation cycle

The `transportparcel()` function:

1.  Recalculates current routes.
2.  Creates per-centre cart counters and per-link weight usage counters
    for the cycle.
3.  Takes a snapshot of each centre's queues at the start of the cycle.
4.  Checks centres in the order stored in the graph.
5.  Considers EXPRESS parcels before NORMAL parcels.
6.  Checks route availability, next-centre capacity, cart parcel limit,
    and link weight limit.
7.  Starts a cart for selected parcels and moves them one centre.
8.  Updates queues, centre loads, parcel status, and route.
9.  Checks centre capacity and updates routes after processing.
10. Prints a processing summary and current parcel locations.

The queue snapshot and moved-parcel tracking help prevent a parcel from
moving more than one centre during the same call.

## How to Run

### Step 1: Install Python

Install Python 3.10 or a newer version from the official Python website:

https://www.python.org/downloads/

During installation on Windows, enable the option to add Python to PATH
if it is offered.

### Step 2: Save the project file

Save the Python source file as:

``` text
PROJECT_FINAL.py
```

### Step 3: Open a terminal

Open Command Prompt, PowerShell, or a terminal and move to the directory
containing the file.

Example:

``` bash
cd path/to/project-folder
```

### Step 4: Run the program

``` bash
python PROJECT_FINAL.py
```

If the `python` command is not recognized on Windows, try:

``` bash
py PROJECT_FINAL.py
```

The main menu will appear in the terminal.

## How to Use the Program

For a new session, a practical order is:

1.  Select **1 --- Add distribution centres**.
2.  Enter the centre names and create the required connections. Enter a
    maximum weight per cycle for each link.
3.  Select **11 → 2 --- Configure cart capacity** and enter the maximum
    parcels per cart trip.
4.  If required, select **11 → 3 --- Administrator option** to set cart
    and link limits.
5.  Select **2 --- Add a parcel** and enter its ID, source, destination,
    weight, and category.
6.  Use options **3**, **4**, and **5** to inspect the network, route,
    and queues.
7.  Select **10 --- Transport parcels** to run a transportation cycle.
8.  Run another transport cycle if parcels still need to travel through
    additional centres.
9.  Use options **6--9** to inspect delivered parcels, undelivered
    parcels, affected parcels, and rerouting history.
10. Use **11 → 4** to manage transportation-link availability when
    needed.

## Example Scenario

The following is an illustrative example of how the program can be used.
It is not a captured program output.

Suppose the network contains four centres:

``` text
A ---- B ---- D
 \           /
  \---- C ---/
```

A parcel is registered with:

  Field         Example value
  ------------- ---------------
  Parcel ID     P101
  Source        A
  Destination   D
  Weight        2 kg
  Category      EXPRESS

If BFS finds `A -> B -> D` as the current route, the parcel starts in
centre A's EXPRESS queue.

-   In the first transportation cycle, it may move from A to B if the
    cart, centre-capacity, and link-weight conditions allow it.
-   In a later cycle, it may move from B to D.
-   When it reaches D, its status changes to `DELIVERED`.

If the A--B link becomes unavailable before the parcel is delivered, the
system recalculates the route. If another valid path exists, the new
route is stored and the parcel is marked as affected.

## Input Validation and Restrictions

The program includes checks for common invalid inputs:

-   Text fields cannot be empty.
-   Integer and float inputs are checked before being accepted.
-   Positive values are required for parcel weight, cart capacity, and
    administrator limits where specified.
-   Centre names must be unique.
-   A centre cannot connect to itself.
-   Duplicate connections are rejected.
-   Parcel IDs must be unique.
-   Source and destination centres must already exist.
-   A parcel's source and destination cannot be the same.
-   Parcel category must be EXPRESS or NORMAL.
-   A parcel cannot be added at a source centre that is unavailable or
    full.
-   A transportation link must already exist before it can be disabled
    or restored.

## Current Limitations

The following points describe the behaviour of the current source code:

-   Data is stored in memory. The program does not save centres,
    parcels, queues, or history to a file or database. Data is lost when
    the program exits.
-   Each centre's default capacity is set to 5 in `createqueues()`;
    there is no menu option to change this capacity.
-   BFS minimizes the number of links, not total distance, time, or
    weight.
-   The maximum link weight is enforced during each transportation
    cycle, and the usage counter is reset when a new cycle starts.
-   The route calculation does not search for a different route based on
    parcel weight. It calculates a BFS route first, then checks the next
    link during transportation.
-   The source code's input helpers accept non-negative digit-only
    integers and simple non-negative decimal values. They do not accept
    negative numbers.
-   The program is a terminal-based application and does not provide a
    graphical interface or network access.
-   The system models parcels moving one centre per transportation-cycle
    invocation, rather than completing an entire route in a single
    operation.

## Possible Future Improvements

These are suggestions for future versions and are not features currently
implemented:

-   Save and load project data using JSON, CSV, or a database.
-   Allow administrators to configure the capacity of each distribution
    centre.
-   Add parcel search by ID and more detailed parcel tracking.
-   Add timestamps for parcel registration, movement, and delivery.
-   Add route selection based on distance, time, or transportation cost.
-   Improve transport selection so that a parcel that cannot use one
    route can be considered for another valid route.
-   Add automated test cases for BFS, rerouting, capacity checks, and
    transportation.
-   Add clearer reports and export options.
-   Add a graphical user interface.

## Project File

-   `PROJECT_FINAL.py` --- main Python source code containing the
    complete menu-driven distribution-centre and parcel-management
    system.

## Conclusion

The Distribution Centre and Parcel Management System demonstrates how
graph theory and BFS can be applied to a parcel-routing problem. It
combines centre management, parcel queues, route calculation,
transportation restrictions, link availability, and rerouting history in
one Python console application.
