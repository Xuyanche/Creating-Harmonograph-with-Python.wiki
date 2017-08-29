Welcome to the Creating-Harmonograph-with-Python wiki!  
# Creating-Harmonograph-with-Python

This is a project to create harmonograph with python3. We can  caculate the coordinates of all the points on a harmonograph with its equqtions. With the pygame library, it's easy to draw all the points on the screen, and link them one by one with straight lines. The library of serial can also transform all the information to your arduino or other things like that, so that you can  have the harmonograph drawn on a actual paper.

## What Is A Harmonograph
Wiki of harmonograph: https://en.wikipedia.org/wiki/Harmonograph  
The discription of harmonograph on wikipedia is as follow:  
> A harmonograph is a mechanical apparatus that employs pendulums to create a geometric image. A typical harmonograph has two pendulums that move in such a fashion, and a pen that is moved by two perpendicular rods connected to these pendulums. Therefore, the path of the harmonograph figure is described by the parametric equations:  
x(t)=A<sub>1</sub> * sin(tf<sub>1</sub> + p<sub>1</sub>) * e<sup>-d<sub>1</sub>t</sup> + A<sub>2</sub> * sin(tf<sub>2</sub> + p<sub>2</sub>) * e<sup>-d<sub>2</sub>t</sup>    
y(t)=A<sub>3</sub> * sin(tf<sub>3</sub> + p<sub>3</sub>) * e<sup>-d<sub>3</sub>t</sup> + A<sub>4</sub> * sin(tf<sub>4</sub> + p<sub>4</sub>) * e<sup>-d<sub>4</sub>t</sup>    

## Pygame & Serial
Pygame and serial library are used in this project. Pygame can help us construct the picture of harmonographs very easily. And serial can help us command the hardware through USB port.  
You can find all the document you need in the official websites.   

The official site of pygame: http://www.pygame.org/  
The official site of serial: https://pythonhosted.org/pyserial/index.html  

Pip is needed in installing these two library. Pip is already installed if you're using Python 2 >=2.7.9 or Python 3 >=3.4 binaries downloaded from python.org, but you'll need to upgrade pip. If you do not have pip in your computer, you will have to install one. You can refer to its offical website for more details.

The official site of pip: https://pypi.python.org/pypi/pip/9.0.1  

**reminder:** If you are using python 2, it is possible that you already have pygame library in your computer. To find out whether you have pygame or not, you can type `import pygame`, then type `print(pygame.ver)` in python shell. If you do have pygame, you will see response like `1.9.3`, which indicates the vertion of your pygame library. 

## Parts
Most of our hardware are made accroding to this project on insturctables: http://www.instructables.com/id/Polargraph-Drawing-Machine/  
Many parts can be replaced. This project is only a way of reference.