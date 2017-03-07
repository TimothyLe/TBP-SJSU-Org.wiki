# What you'll need
* Cmder(*Mini* or *Git-for-windows*)  
* Docker(*Windows*,*Mac*,*Linux*)  
* Docker Toolbox(*Windows*,*Mac*,*Linux*)  
   
## Purpose
Let's say you have your website formatted in HTML already and it also has multiple webpages. You probably reuse code by copy/pasting onto multiple files over and over like the header or footer. PHP has wonderful documentation to solve this issue called `include`.   
  
Great! The code is significantly shorter and more agile. However, how do you deploy your code? PHP cannot be simply clicked and dragged onto a client like HTML files because it needs to run through a web server before anything can be displayed. That's where Docker comes in. Docker is a container that is smaller and faster than a virtual machine and deploys application for more efficient software testing and other related tasks.    

As for cmder, it is the command line but so much more. It integrates git, docker, and various other bashes all onto one simple window and has shortcuts like command history where users can scroll through their previous commands for more productivity and faster calls. It is also 100x easier to just copy and paste onto cmder compared to command prompt.  
  
## How to
1. Open up the cmder prompt  
2. Check your docker machine with `docker-machine ls`  
3. Depending on its state, you can start, stop, status  
4. Lets say you want to create the docker machine, simply type `docker-machine start default`  
5. Your machine will start running, it may ask you to re-run `docker-machine env`  
6. Okay, so your machine is now running which means its time to deploy! Just type ``