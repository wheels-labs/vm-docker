# vm-docker

An image for [wheels](https://github.com/wheels-labs/wheels): Ubuntu 26.04 with Docker, its
buildx and Compose, all from Ubuntu's packages as they were at one moment.

Starting from `v0.0.2`, it is prebuilt and downloaded automatically from `ghcr.io/wheels-labs/vm-docker`
when a spot needs it, without logging in. To build it yourself instead:

```bash
wheels vm build wheels-labs/ubuntu-26.04:v0.1.2   # what it's built on
wheels vm build wheels-labs/builder:v0.0.3        # what runs the playbook
wheels vm build wheels-labs/docker:v0.0.3
```

In a VM of it, `sudo docker run hello-world` works.
