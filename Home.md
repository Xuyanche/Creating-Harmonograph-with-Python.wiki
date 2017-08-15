Welcome to the Creating-Homonograph-with-Python wiki!  
# Creating-Homonograph-with-Python

## About This Project
This is a project to create harmonograph with python3. We can  caculate the coordinates of all the points on a homonograph with its equqtions. And with the pygame library, it's easy to draw all the points on the screen, and link them one by one with straight lines. The library of serial can also transform all the information to your arduino or other things like that, so that you can draw out the harmonograph on a actual paper.

## What Is A Harmonograph
wiki of harmonograph: https://en.wikipedia.org/wiki/Harmonograph  
A harmonograph is a mechanical apparatus that employs pendulums to create a geometric image.A typical harmonograph has two pendulums that move in such a fashion, and a pen that is moved by two perpendicular rods connected to these pendulums. Therefore, the path of the harmonograph figure is described by the parametric equations:  
x(t)=A_{1}\sin(tf_{1}+p_{1})e^{-d_{1}t}+A_{2}\sin(tf_{2}+p_{2})e^{-d_{2}t}  
y(t)=A_{3}\sin(tf_{3}+p_{3})e^{-d_{3}t}+A_{4}\sin(tf_{4}+p_{4})e^{-d_{4}t}  

## Parts
Most of our hardware are made accroding to this project on insturctables: http://www.instructables.com/id/Polargraph-Drawing-Machine/  
Many parts are used in this project. The parts list down below are those who require special attention.  
- Surface  
Any big and flat things will do. We use a wood board from a broken table.
- Pen Holder  
We laser cut the pen holder's parts out.
- Microcontroller
We used arduino. Other microcontroller will also do, as long as they can receive serial signals.