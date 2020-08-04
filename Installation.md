## Requierments (Head Node)
1. Docker
2. docker-compose
3. sshfs plugin (https://github.com/vieux/docker-volume-sshfs)

## Requierments (Agent)
1. Docker
2. sshfs plugin (https://github.com/vieux/docker-volume-sshfs)

## Installation
### Docker Swarm
#### Initialize Swarm on Head node
```
docker swarm init --advertise-addr [host]
```
This will initialize a swarm on the Head node. A join-token is printed.

#### Join Swarm with workers (check docker ports and firewall)
```
docker swarm join --token [join-token] [host]
```
#### Verify swarm (on head node)
```
docker node ls
```
This should print all available nodes in the swarm

#### Install docker plugin sshfs on every node
```
docker plugin install vieux/sshfs
```

## Local Docker Registry

