# Welcome to the RobotProject wiki!

## Introduction
This project is educational for me.  I have never written a web application before.  I have never used Docker, React, Javascript, or Django before.  This project will help me learn all of these frameworks and tools.  The best way to learn something is to teach it.  So, I will document how everything works in this Wiki.  I will be demonstrating some advanced concepts in C++ and Java.  I will describe these concepts and point to the examples in the code.  Hopefully, I can help one or more people understand these concepts better and use them in their code.  

Normally, I would follow a plan to complete components in a specific order before moving to the next.  However, I am interviewing for jobs.  I am jumping around between components to keep up my skills for different languages.

### What is this project?

I like robotics.  I wanted to do something with a robot.  I also wanted to learn to develop web apps.  So, what better than a web app that controls a robot.  The initial step will be the basic motor controls.  I will add on from there.  I currently do not have a robot.  So, I will develop a robot simulator that will eventually become a robot.  My goal is to have this be an ongoing evolving project.  I will start with the simulator.  Eventually, I want to move the simulator from a Docker container to a Raspberry Pi.  Then, I will eventually (hopefully) build a robot around the Raspberry Pi.  

### High Level Component Description

**Docker**  
Each component will be built and ran in a Docker container.  I chose this because many companies are looking for people who know Docker.  So, I thought it a good idea to learn Docker.  It is quite the interesting tool.  There are five main components.  Each of these components has its own Docker container.  I did a few interesting things with Docker.  This is described in detail on the [Docker page](https://github.com/Chris-al-lynch/RobotProject/wiki/Docker). 

**Robot Simulator**  
This component is the robot simulator.  It will simulate the robot.  This component will be written in C++, and it will be built using CMake to show that I know CMake.  To start, the simulator will be implemented in a docker container.  Once I'm happy with the progress of everything else, this component will be moved to a Raspberry Pi where it will write to real registers and LEDs will be used to simulate motors being on and off.  Finally, I will build a real robot using the Raspberry Pi.  On the [Robot page](https://github.com/Chris-al-lynch/RobotProject/wiki/Robot), you will find detailed information about the implementation of the CMake files and C++ code.

**Robot Interface**  
This component is the interface between the web application and the robot.  It will receive instructions from the web application, build a message and send it to the robot using TCP/IP communication with proper error handling and implementation.  I wanted to have both Java and C++ in this project so that I can show off my skills in the major languages that I know, so this component will be implemented in Java. You can find detailed descriptions of the implementation of the Robot Interface on the [Robot Interface page](https://github.com/Chris-al-lynch/RobotProject/wiki/Robot-Interface).  

**Mysql**  
This component is the storage for the web application.  The Backend component will retrieve and store configuration information in MySQL.  The Robot Interface component will retrieve configuration information from MySQL.  I know that using MySQL is an overkill for the little bit of information being stored.  However, I wanted to show people that I know MySQL.  Most of the interesting stuff being done with this component is being done in Docker.  However, I want to make it more secure.  I will eventually put an encrypted password into the database.  I will explain how this works along with any other interesting things I do on the [MySQL page](https://github.com/Chris-al-lynch/RobotProject/wiki/MySQL).

**Backend**  
This is the server the web application uses to store data in the database.  This component is written in Python using the Django framework for communicating with the web application.  I thought this would be a great opportunity to incorporate Python into the project since I know Python quite well.  Unfortunately, Django does most of the work, so there was not much Python to be written.  Either way, I will describe how Django works and any interesting things I discovered on the [Backend page](https://github.com/Chris-al-lynch/RobotProject/wiki/Backend).

**Web Application**  
This component is the front-end of the entire project.  This is the user interface.  I have never developed a web application before.  I had a lot of learning to do.  I was told that React was a popular framework used by many companies, so I chose React as the framework.  This is all new stuff to me, so I will describe in detail how I implemented the front-end using React on the [Web Application page](https://github.com/Chris-al-lynch/RobotProject/wiki/Web-Application).

**A Note about the source code:**  
When/if you get around to looking at the source code, you will notice that the formatting may not be what you are used to seeing.  At my previous job, I developed in C/C++, Java, and Python on a daily basis.  Sometimes even in same task.  My coding style originated in C, since that was the original language I learned.  I incorporated that style into Java and a little into Python so that I didn't have to try to remember what style was "standard" for each language.  So, feel free to have opinions about the formatting, but there is no reason to share those opinions with me.  I have been a professional software developer since June of 2000.  If I am working for somebody else, I will use the standards they want me to use.  If I am developing code for myself, I will use the style I prefer.