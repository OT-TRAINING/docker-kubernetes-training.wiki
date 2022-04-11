## **Docker Lab 02**
***

### **In this lab, we will try to understand the concepts and working of Docker Volumes:-**

## Note
### In this lab, we are going to explore the concept of Docker Volumes:-

## Steps
```
How to create efs type volume?
How to change default path of Docker Volumes?
Why to use –volumes-from flag?
```

### Create Volume by using below command:
```
docker volume create
```
#### Example:
```
docker volume create --driver local --opt type=nfs --opt o=addr=10.0.0.50,rw,nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2  --opt device=:/ efs
```
### Output
```
[
    {
        "CreatedAt": "2022-04-11T15:58:23+05:30",
        "Driver": "local",
        "Labels": {},
        "Mountpoint": "/var/lib/docker/volumes/efs/_data",
        "Name": "efs",
        "Options": {
            "device": ":/",
            "o": "addr=10.0.0.50,rw,nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2",
            "type": "nfs"
        },
        "Scope": "local"
    }
]

```

### Use case for --volume-from tag in docker volumes:
```
--volumes-from="": Mount all volumes from the given container(s)
```
### Example
```

```