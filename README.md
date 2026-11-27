
# Docker Volumes Persistence

## Project Overview
This project demonstrates how Docker Volumes provide persistent storage for container data.

## Objectives
- Understand Docker Volumes.
- Create a Docker Volume.
- Mount a volume to a container.
- Store files inside a volume.
- Verify data persistence after container removal.

## 1. Creating a Docker Volume

```bash
docker volume create my-data-volume
```

Created a volume named `my-data-volume`.

## 2. Listing Docker Volumes

```bash
docker volume ls
```

Verified that the volume was successfully created.

## 3. Mounting a Volume to a Container

```bash
docker run -it --name volume-test -v my-data-volume:/data busybox
```

Mounted `my-data-volume` at `/data` inside the BusyBox container.

## 4. Creating a File Inside the Volume

```bash
echo "Docker Volume Test" > /data/hello.txt
```

## 5. Reading the File

```bash
cat /data/hello.txt
```

Output:
Docker Volume Test

## 6. Removing the Container

```bash
exit
docker rm volume-test
```

Removed the container while keeping the Docker volume.

## 7. Testing Data Persistence

```bash
docker run --rm -v my-data-volume:/data busybox cat /data/hello.txt
```

Output:
Docker Volume Test

Successfully retrieved the original file using a new container.

## Key Learnings
- Docker Volumes provide persistent storage.
- Volumes exist independently of containers.
- Data in a volume remains available after its container is removed.
- The same volume can be mounted by multiple containers.

## Technologies Used
- Docker
- BusyBox
- Ubuntu on WSL

## Project Status
Completed

## Author
Sanchita Ravi

