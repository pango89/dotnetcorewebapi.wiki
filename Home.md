Welcome to the dotnetcorewebapi wiki!


Step-1 : Clone the respository
`git clone https://github.com/pango89/dotnetcorewebapi.git`

Step-2 : Go to the dotnetcorewebapi folder
`cd dotnetcorewebapi`

Step-3 : Build a docker image
`docker build -t mywebapiimage .`

Step-4 : Run the docker container using docker image
`docker run -d -p 8080:80 mywebapiimage`

Step-5 : Check in a browser or Postman tool
`http://localhost:8080/api/values`

To create a swarm cluster

Step - 1 : Initialize the swarm mode
`docker init swarm`

Step - 2 : Run the swarm cluster
`docker stack deploy --compose-file docker-stack.yml testapp`