# vm-docker

An image for [wheels](https://github.com/wheels-labs/wheels): Ubuntu 26.04 with Docker, its
buildx and Compose, all from Ubuntu's packages as they were at one moment.

Starting from `v0.0.2`, it is prebuilt and downloaded automatically from `ghcr.io/wheels-labs/vm-docker`
when a spot needs it, without logging in. To build it yourself instead:

```bash
wheels vm build ubuntu-26.04@v0.1.1   # what it's built on
wheels vm build builder@v0.0.2        # what runs the playbook
wheels vm build docker@v0.0.2
```

In a VM of it, `sudo docker run hello-world` works.
