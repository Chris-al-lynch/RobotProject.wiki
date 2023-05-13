# Intro to Docker  

When I started this project, I really had no idea what Docker was.  All I knew is that companies were looking for people that knew how to use Docker.  So, I jumped on the web and started learning.  I prefer to learn from documentation.  I went to the Docker website and read the documentation and went through the tutorials.  Docker has a lot of documentation which was quite helpful.  I recommend everyone start there when learning Docker.  Follow their tutorials all the way through.  They are quite helpful as well.  That is where I learned 80% to 90% of the information to setup my containers.

I want to state here at the beginning that I am a Linux guy.  I did all of my work on Linux.  I do not know how any of this will work in a Windows environment.

**What is Docker?**
Docker is a way to build and run your code in an isolated environment.  I like to describe it as a "dumbed down" virtual machine.  The cool thing is the speed at which you can set up an container is much faster than a virtual machine.  You can reload everything from scratch in seconds to minutes depending on what needs to be done.  That is much faster than a virtual machine.  My Docker usage, knowledge and experience is isolated to Linux images running on a Linux OS.  One negative I found is that loading images was slower than just running different processes in my native Linux environment.  If it wasn't for the fact that I needed to learn Docker, I would not have used it.  I would have just developed 4 different processes (webapp server, backend server, robot interface server, and the robot simulator) with the MySQL server running on my Linux machine.  This would have cut out the load time and testing would have been much faster.  However with Docker, I am able to simulate all of my processes as well as the MySQL service are all running on different hardware using the network to communicate.

## My Usage of Docker

As I mentioned above, I have 5 different Docker containers.  I tied all of the containers together so that when you look at them, they are labeled "robot/<container name>".  This lets me know that the containers at which I am looking are for my robot project.  I will describe each container below.  I used docker compose to bring up all of my containers together.  This requires a docker-compose.yml file.  You can take a look at mine <[docker-compose.yml](https://github.com/Chris-al-lynch/RobotProject/blob/main/docker-compose.yml)>.  In the .yml file, they use indentions similar to Python.  Each sub-piece must be indented.  So, there are 2 main components to my docker-compose.yml file.  The services and the volumes.  You could also add networks at this level if you want to define your own networks.  Docker adds networks automatically using your container names as the network address.  For example, I have a container named "mysql".  Any of my other containers can access the mysql container using the address "mysql".  The backend address is "backend".  When the webapp needs to send a message to the backend, it uses: "http://backend:8888" as the address.

### Dockerfile and docker-compose.yml
If you want to automate everything, then learning how to write a Dockerfile will be useful.  This page: [Dockerfile](https://docs.docker.com/engine/reference/builder) will be quite useful when learning how to write your own Dockerfile.  Take what you have from the tutorial and read through the documentation for the Dockerfile.

If you have a complicated environment with multiple containers that you want to start all at once, you may want to use docker compose.  I have a really good [docker-compose.yml](https://github.com/Chris-al-lynch/RobotProject/blob/main/docker-compose.yml) file. I decided to use a combination of Dockerfiles and docker-compose.yml. Using the docker-compose.yml file, I can type 'docker compose up', and all my containers are started automatically.  No further intervention is required.  Also, I was able to add the health check with the dependencies in the .yml file which allows me to start everything in a specific order.  I will try to explain how everything works below.

Here are the different components of the docker-compose.yml files and why they are there.

### Volumes  
Defining a volume is not always necessary.  You can use the default location for the volumes without defining any.  However, every time you reload the image, the data in the database will be deleted.  If you want the data to be persistent, you need to define a volume and point it somewhere on your computer.

### Services

The services describes each of the containers for your project.  For the most part, the services all look the same.  There are some minor differences which I will explain.

**image**  
Each service has an image.  This will be the name of the image you want to use for the container.  You will see that I start all of my image names with 'robot/'.  I do this to show they are all tied together.  If you have multiple Docker environments running on the same server, tying them together with this naming convention will make things easier for you.  I believe I learned how to do this towards the end of the Docker getting started tutorial.

**build**  
The build element specifies the build configuration for creating the container image from source.  You can find everything you want to know about the build element [here](https://github.com/compose-spec/compose-spec/blob/master/build.md#build-definition).  For my usage, I am using a Dockerfile to build each image.  My context is the current directory which is why you see "." for each context.  I then specify the path to the Dockerfile using the dockerfile element.  If there are any arguments you want to pass to the Dockerfile, you can use the 'args' element as I did with the mysql service.  The format of an argument is ' - \<VARIABLE USED IN DOCKERFILE\>=\<value of variable used in dockerfile\>'.

**ports**  
By default, the network address is the name of the service.  So, the network address for the simulator container is "simulator".  The network address for the mysql container is "mysql".  For simplicity, I like to use the default addresses.  I specify the ports I want to use for these addresses with the ports element.  You can look [here](https://github.com/compose-spec/compose-spec/blob/master/spec.md#ports) for a long description of everything you can configure with the ports element.  I like to keep networks simple if I can, so I won't use most of the functionality of the ports element.  You will notice that I use \<portNumber:portNumber\>.  The first number is the one seen from your computer system, also known as the host.  The second number is the port number seen in the container.  If you just add one port, then you are just identifying the port for used in the container and won't be able to access the container from your computer.  I like to keep them both the same, but it is not necessary.

**healthcheck**  
The healthcheck element is used to monitor the health of the container.  You define what "healthy" means.  For the mysql service, I defined "healthy" to be a successful ping of the mysql server.  You can add a timeout and some number of retries.  You will see an extra long time in the mysql service that I defined.  When you first create the database, it can take up to 6 minutes to start.  However when yo restart after already creating the database, it takes much longer.  I increased my retries 3 times to get this to finally work without failure.  I have my analysis of this problem in the [MySQL section](https://github.com/Chris-al-lynch/RobotProject/wiki/MySQL).

**simulator**  
This container runs the simulator.  The IP address for the simulator is "simulator" and the port is "6666".  The build section shows that I am using a dockerfile in the simulator directory.  When I use "docker compose up", Docker will use simulator/Dockerfile.simulator to build the image.  The args: field tells Docker to use those values for those variables in Dockerfile.simulator.  The healthcheck: field is an interesting one.  You don't see this in most examples.  It allows you to verify that the container is in the state you want it in before it says everything is good.  This should be common practice for all containers.  I didn't find out about healthcheck until I was lear

