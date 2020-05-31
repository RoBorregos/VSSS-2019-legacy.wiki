# A* For Path Planning

We decided to use A* algorithm for path planning because is a fast algorithm; even if it doesn't find the shortest path every time it runs that's perfectly fine in this case because most of the time the objective where we wanna move to is in a straight line or have very few obstacles to avoid.

If you wanna know more about the A* algorithm, the advantages, and disadvantages, how to implement it, and more you can read [this](https://www.geeksforgeeks.org/a-search-algorithm/) or check out this [video](https://www.youtube.com/watch?v=-L-WgKMFuhE).

From this point, we assume you already know how the algorithm works and how to calculate som basics values for it.

## a_star library

Inside the libraries folder, you can find the header and source file for our a* algorithm library. Most of the attributes and methods are very self-explanatory but here you can read a brief explanation for each one of them.

### Robot

Useful struct to define a unique ID to each of the robots on the field.

    enum Robot {
        GOALIE,
        DEFENDER,
        MID_FIELDER,
        UNDEFINED
    };

### Struct Cell

This is the main struct for our library, each cell represents one node of our map, in it, we save its and the parent coordinate, as well as the cost to the origin and objective node and the heuristic, these costs take into consideration how war we are from the cells and the orientation of the robot as well.


### CreateMap

Create the rectangular map where we are gonna search for the closest paths, this should be the first function we call, no other function will execute otherwise.

    void CreateMap(
      const std::vector<std::tuple<Robot, int, int>> &blocked_coordinates, 
      const std::vector<std::pair<int, int>> &corners, int safe_zone);

**blocked_coordinate:** coordinates of the enemy robots or places we want to avoid.

**corners:** coordinates positions of the corners of the map.

**safe_zone:** This represents the number of cells we have to be away from one _blocked_coordinate_ to be able to use it as a path.

**map_resize:** Optional parameter, this can be used ONLY TO REDUCE the size of the map. it receives a pair (amount of cells on x, amount of cells on y). It will resize all the previous data given to create the map, but it will keep the designed _safe_zone_. This is useful in case the algorithm is taking a lot of time searching for the path. There's no need to manually resize further information, the library will make that work, treat the map as if it wasn't resized.

    a_star::AStar a_star_map;
    // This will create the map and resize it by half
    a_star_map.CreateMap(enemy_coordinates, corners, 
          SAFE_ZONE, std::make_pair(
          (TOP_RIGHT_CORNER.first - TOP_LEFT_CORNER.first) / 2, 
          (BOTTOM_LEFT_CORNER.second - TOP_LEFT_CORNER.second) / 2));

### AStarSearch

AFTER creating the map we can call this function to search for the closest path from one coordinate to another.

Returns true if a path is found, false otherwise.

    bool AStarSearch(const Robot &robot, 
      const std::pair<int, int> &source_coordinate, 
      const std::pair<int, int> &target_coordinate);

**robot:** Robot that we are searching a path for, this is needed because if the _source_coordinate_ is inside the robot we will not find a path to the outside cause all the cells will be blocked so we have to ignore the cells corresponding to this Robot

**source_coordinate:** Starting coordinate (x, y)

**target_coordinate:** Final coordinate (x, y)

    bool founded_path = a_star_map.AStarSearch(a_star::Robot::GOALIE,
          std::make_pair(std::get<1>(goalie_coordinate), 
          std::get<2>(goalie_coordinate)), ball_coordinate);

### GetPath 

AFTER receiving a true from a call to AStarSearch we can get the coordinates path with this function

Returns a stack of coordinates that we can follow to reach our target, on the top we have the origin coordinate and at the bottom the target coordinate.

    std::stack<std::pair<int, int>> GetPath(
      const std::pair<int, int> &source_coordinate, 
      const std::pair<int, int> &target_coordinate);

**source_coordinate:** Starting coordinate (x, y)

**target_coordinate:** Final coordinate (x, y)

    if (founded_path) {
        auto path = a_star_map.GetPath(std::make_pair(
          std::get<1>(goalie_coordinate), std::get<2>(goalie_coordinate)), 
          ball_coordinate);
    }

**PrintCell**

Mainly for debugging purposes, print the information of a cell with the given coordinate

    void PrintCell(const std::pair<int, int> &coordinate);

**coordinate:** Coordinate of the cell we want to print information of.

    PrintCell(ball_coordinate);

**PrintMap**

Only useful on small maps in case we want to corroborate the map creation.

It will print a "+" on free coordinates and the number of the robot occupying the blocked coordinates.

    void PrintMap();

## TO-DO's

1. Find a way to don't re-calculate all the path on each AStarSearch call:

In some cases, we don't need to recalculate all the path if the map just changes a little bit, or if there is no new obstacles on the previously calculated road, this will save us a lot of time. There's a lot of information about the topic, as well as some approaches that could be implemented, some of it can be found [here](http://theory.stanford.edu/~amitp/GameProgramming/MovingObstacles.html).

2. Thread programming:

Using threads when filling the map or maybe even when calculating the shortest path would be very useful as these are very expensive functions. Cuda would be optimal but for a start, a simple std thread work would do the job. Right now if we wanted to use the same map for several concurrent searches it wouldn't be possible cause we can only save one parent coordinate on each cell so to start working on this we would need to add more parent coordinates to each cell or creating one map for each search.