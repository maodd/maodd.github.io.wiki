```
$ docker volume create <myVolume>  # or volume might have been created by docker-compose yml file.
$ docker volume inspect <myVolume> 
[
    {
        "CreatedAt": "0001-01-01T00:00:00Z",
        "Driver": "local",
        "Labels": {},
        "Mountpoint": "/var/lib/docker/volumes/<myVolume>/_data",
        "Name": "<myVolume>",
        "Options": {},
        "Scope": "local"
    }
]
$ mkdir /mnt/<myVolume>
# if you already have data in your volume, you should copy it to `/mnt/<myVolume>` now
# If this is in windows version virtual box guest OS, ensure to run virtual box as administrator, 
# otherwise some file cp might fail with protocol error
$ sudo rm -rf /var/lib/docker/volumes/<myVolume>/_data
$ sudo ln -s /mnt/<myVolume> /var/lib/docker/volumes/<myVolume>/_data

# restart container
```
A more elegant way should be using [local persist plugin](https://github.com/MatchbookLab/local-persist)

Both solutions will end up with the volume folder shows `999` as group owner. Some application might have issue with this still.
