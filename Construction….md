# over Jenkins

`docker run --rm --privileged --name jenkins -p 8080:8080 -u `id -u $USER` -v /Users/sylvek/Documents/docker-folder/jenkins:/var/jenkins_home sylvek/jenkins`