# vm-docker

An image for [wheels](https://github.com/wheels-labs/wheels): Ubuntu 26.04 with Docker, its
buildx and Compose, all from Ubuntu's packages as they were at one moment.

```bash
wheels vm build ubuntu-26.04@v0.1.0   # what it's built on
wheels vm build builder@v0.0.1        # what runs the playbook
wheels vm build docker@v0.0.1
```

In a VM of it, `sudo docker run hello-world` works.
