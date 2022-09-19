Welcome to the edgex-go wiki!
Build docker images for different architectures:

```
make TARGET_ARCH=amd64 DOCKER_TAG=jakarta DOCKER_REPOSITORY=howlabdev DOCKER_PUSH=1 docker
make TARGET_ARCH=arm32v7 DOCKER_TAG=jakarta DOCKER_REPOSITORY=howlabdev DOCKER_PUSH=1 docker
```