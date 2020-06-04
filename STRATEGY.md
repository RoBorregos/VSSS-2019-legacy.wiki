The strategy used by our team is mainly divided in the three following roles:
* Goalkeeper
* Defender
* Attacker

The goalkeeper will always be the same robot as the beginning, but the defender and the attacker switch positions constantly, depending on which is the closest to the ball.

# Positions
---
## Goalkeeper
The goalkeeper is defined from the beginning of the match, and it will always stay on the goal. It will also follow the ball horizontally until the edges of the goal, but will not move forward. Its main function is that the ball does not enter our goal. 

```c++
 void portero(State &state)
  {
    x = state.teamYellow[id].x;
    y = state.teamYellow[id].y;
    x_dest = 160;
    y_dest = (state.ball.y < 46) ? 46 : (state.ball.y > 84) ? 84 : state.ball.y;
  }
```
##  Defender
The defender will stay closer to the goal trying to help the goalkeeper. The defender will follow the ball, but it will stay behind the attacker, in order to be able to defend in case the enemy team has the ball and is attacking.

##  Attacker
The attacker is the robot that is closer to the ball. This robot will always follow the ball, and in the case that it's close to the enemy goal, and its also looking in that direction, it will try to score. If it's not looking that direction it will adjust itself. 

# Future Ball Position
One main function we added is trying to predict where the ball is going to be in the near future. This is important for the attacker, as it is better for the robot to follow not the ball, but the point where it can intercept the ball. We worked with vectors, in order to know the exact point of interception. 

We arrived at a quadratic formula that can be solved, giving us the time that will take for the robot and the ball to intercept giving their current velocities.

We used functions such as the angle between three points, calculating the distance between two points and solving a quadratic formula, in order to solve for the time as it is seen here:
```c++
   a = (this->velocidad * this->velocidad) - (velPelota * velPelota);
    b = 2 * velPelota * calcularDistancia(state.ball.x, this->x, state.ball.y, this->y) * cos(AngleBetweenThreePoints(robotActual, pelotaActual, velocidadActual));
    c = -calcularDistancia(state.ball.x, this->x, state.ball.y, this->y) * calcularDistancia(state.ball.x, this->x, state.ball.y, this->y);

    quadratic(a, b, c, time1, time2, num);
```
---
# To-do
One of the main things that need to be done, is to consider the position of the enemy robots for our strategy as this can benefit us, and make a better strategy to score.

Furthermore, we need to add some corrections to the switch between the attacker and the defender, as if they are both to close, and the ball is moving it can cause constant switching.


