# Intro

This page describes how to use `mirrorfs` - implementation of `nfs-mamont` lib crate

# Building

Firstly, you need to build project. That can be done in several ways:
- Debug
```bash
cargo build
```

- Release
```bash
cargo build --release
```

Note, logs are avalizble in **debug** mode only for now


# Starting server

Running mirrorfs server depends on previous step build type:

- Debug
```bash
./target/debug/mirrorfs -c <CONFIG_FILE_NAME>.toml -a <ADDR>:<PORT>
```

- Release
```bash
./target/release/mirrorfs -c <CONFIG_FILE_NAME>.toml -a <ADDR>:<PORT>
```

where `CONFIG_FILE_NAME` is obligatory caonfiguration file, wich consists of next options. `-a` is for IP address and TCP port to listen to [default: 0.0.0.0:2049]

```toml
vfs_pool_size = 10

[allocator]
read_buffer_size = 1048576
read_buffer_count = 2048
write_buffer_size = 1048576
write_buffer_count = 2048

[exports]
root = "/tmp/nfs"
paths = ["fs01", "fs02"]
```

From all otions above there is only one obligatory section - `exports`, that must contains existing pathes with access to them from user who starts the server.

For example, next section values

```toml
[exports]
root = "/tmp/nfs"
paths = ["fs01", "fs02"]
```

expects that there are such pathes as
- /tmp/nfs/fs01
- /tmp/nfs/fs01

# Mounting from client

As precondition - on ubuntu you need to install nfs-common, on other distros something else

Then run mount command

```bash
sudo mount -v -t nfs -o vers=3,tcp,proto=tcp,port=<PORT>,mountport=<PORT>,nolock <ADDR>:<EXPORT> <LOCAL_MOUNTPOINT>
```

also nconnect option can be added

```bash
sudo mount -v -t nfs -o nconnect=N,vers=3,tcp,proto=tcp,port=<PORT>,mountport=<PORT>,nolock <ADDR>:<EXPORT> <LOCAL_MOUNTPOINT>
```

Params:
- EXPORT -entity from toml paths array
- PORT - from starting server param
- LOCAL_MOUNTPOINT - local folder
- ADDR - address of remote machine with running nfs server
- N - number of tcp connections per one user


