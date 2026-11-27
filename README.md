# Heart-method
You could do this for your partner or the person you’re seeing; it would at least make them a little happy. D



Coddes by:closry

import math
import turtle

def xt(t):
    return 16*math.sin(t)**3

def yt(t):
    return (13*math.cos(t)
            - 5*math.cos(2*t)
            - 2*math.cos(3*t)
            - math.cos(4*t))

t = turtle.Turtle()
t.speed(0)
turtle.bgcolor('black')
t.pencolor('pink')

for i in range(2550):
    t.goto(xt(i/100)*20, yt(i/100)*20)

turtle.done()

