# MONGO! 

### What is mongo? 
- It's an open-source, NoSQL document-oriented database that's scalable and flexible. It's ideal for managing large volumes of unconstructed data. It's used in modern web applications, where data is constantly being generated and needs to be quickly access and analyzed. It's available on a variety of different platforms like Windows, Linux, and macOS. 

### Pre-reqs:
Docker-compose installed

[Click here to install](https://github.com/FatimaOmerovic/SYS-265/wiki/Docker-Lab)


***


### docker-compose.yml:

You want to go ahead and create a new text file by typing the command: "sudo nano docker-compose.yml" and insert what the image has below. Make sure you indent correctly, or else it will not work.
![](https://i.gyazo.com/324c2dd0025c221837cde53e94cfa0fe.png)

After saving that, the next command you want to run is "docker compose up -d" and what this does is start the defined containers in a docker compose file. 

Then to make sure the state of your containers are 'Up', run "docker-compose ps". If your containers aren't up, research the code or status and figure out why. 

Then open a web browser and navigate over to 'yourip:port' and complete set up.  

Source: https://hub.docker.com/_/mongo
