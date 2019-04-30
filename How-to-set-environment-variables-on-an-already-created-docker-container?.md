Before you are trying to do this, keep in mind that docker container [reference](https://developers.redhat.com/blog/2016/02/24/10-things-to-avoid-in-docker-containers/), you should always try to avoid to do this kind of modifying existing/running docker container trick.

Anyway, there is some exception you do have a reason to do this, like what I did, at least 2 reasons I feel pretty solid for doing this:

1. Rebuilding this docker image takes too long.
1. Some docker containers are dependencies for others. (most commonly this is on dev machine for investigation purpose, like building multiple containers for load balancing testing)

OK, how to do this?

1. sudo service docker stop #### **VERY IMPORTANT!!!**
1. docker container ls # find container id, say test1
1. docker inspect test1 # find path for container
1. vi /var/lib/docker/containers/{{container-id}}/config.json # or config.v2.json
1. sudo service docker start #start docker

 