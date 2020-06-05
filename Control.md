# Control
The control library works with the current position and angle, in addition with the goal position and angle for each robot to calculate the velocities that each motor of the two-wheeled-robot needs to have to move from point A to point B. This is done considering some physical aspects of the robot as well, such as the radius, weight, diameter of the wheels, etc.

The fundamentals of the formulas and calculations were taken from George Holmes, PhD student in Mechanical Engineering, MATLAB implementation of a robot simulator. You can see more detailed explanation of his work [here](https://www.youtube.com/watch?v=FOYbfM5smLc&t=621s).

![Visual representation of the formulas. Vc(1) = v and Vc(2) = w](https://github.com/RoBorregos/VSSS_2019/blob/master/images/getspeeds.png)

## Control(allies)

For the constructor its important to notice that we need to send as an argument the ally team `allies` because all the information of each robot will be revelant for the calculations.

## Move(id, rightVelocity, leftVelocity)

This is the function which is going to be called in the main application and the most important of this section. It recieves as an argument the id of the robot and returns the right and left velocities as **reference**.

It consists of 4 main parts:

### 1.- Calculating the goal angle

With this type of formula, to get to B position we must input a certain angle that can be translated as the _way _or _direction _you want to get to B. So the strategy part could take care of this but in case it doesn't we have a segment where we calculate the shortest path from A - B and create and angle using math tangent.

NOTE:
`wrapMinMax(-pi,pi)`
Helps us to keep all angles between negative and positive pi to mantain a format and make it easier to test/change other constant values for our benefit.

### 2.- Calculations of Linear and Angular Speeds (P)

The next step would be to use the some formulas considering the difference between the current and goal values and the physical constants of each robot to get **v** and **w**. This part is kind of using a P of Proportional of the well-known PID control algorithm.

If you haven't hear from it here is a quick [introduction](http://ctms.engin.umich.edu/CTMS/index.php?example=Introduction&section=ControlPID) to it.

![PID Fundamentals](https://github.com/RoBorregos/VSSS_2019/blob/master/images/PID_en.svg.png)
### 3.- Get RIGHT and LEFT Velocities

With **v** and **w** we now can calculate the speed desired for each motor. Due to the nature of the formulas and the management of values, both results can be negative or positive. Meaning one direction or another.

### 4.- ID and mapping
This is the part which needs more testing. Since the values of rightV and leftV could vary a lot we are trying an Integrative-Derivative control for this two velocites. Both Integrative and Derivate were tested taking into consideration the distance between the current and the goal position. Also for arduino the only "speed" available is an analog value from 0-255 we need to do mapping of the values.

# Considerations

All stated at this point in time was only tested on the simulator and would need to be checked with the real robots. Also coordination with pathplanning hasn't been done. Changes should then be made accordingly.