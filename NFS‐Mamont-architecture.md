## Modules

### Allocator

TODO!

### Parser

TODO!

### Serializer

TODO!

### Task

TODO!

## Pipiline

Pipeline idea, no channel for NULL yet
```mermaid
graph TB
    subgraph "Connection"
        direction LR
        RT[ReadTask]
        VFS[VfsTask]
        WT[WriteTask]
    end

    subgraph "Global Tasks"
        MT[MountTask]
    end



    RT -->|Mount Operations  - ch 4| MT
    RT -->|NFS Operations - ch 1| VFS

    MT -->|Mount Responses - ch 2 | WT
    VFS -->|NFS Responses - ch 2| WT

    RT -->|NULL - ch 2| WT
    
    linkStyle 0 stroke:red,stroke-width:2px;
    linkStyle 1 stroke:blue,stroke-width:2px;
    linkStyle 2 stroke:green,stroke-width:2px;
    linkStyle 3 stroke:green,stroke-width:2px;
    linkStyle 4 stroke:green,stroke-width:2px;
 ```

new pipiline, wil be added soon

```mermaid
graph LR
    subgraph Connection_1
        ReadTask_1(ReadTask)
        WriteTask_1(WriteTask)
    end

    %% subgraph Connection_2
    %%     ReadTask_2(ReadTask)
    %%     WriteTask_2(WriteTask)
    %% end

    subgraph Connection_n
        ReadTask_n(ReadTask)
        WriteTask_n(WriteTask)
    end

    subgraph VfsPool
        VfsTask_1(VfsTask_1)
        VfsTask_2(VfsTask_2)
        %% VfsTask_3(VfsTask_3)
        VfsTask_n(VfsTask_n)
    end

    subgraph MountService
        MountTask(MountTask)
    end

    AsyncChannel(AsyncChannel)

    ReadTask_1 --> |"(cmd, tx)"| AsyncChannel
    %% ReadTask_2 --> |"(cmd, tx)"| AsyncChannel
    ReadTask_n --> |"(cmd, tx)"| AsyncChannel

    ReadTask_1 --> |"NULL"| WriteTask_1
    %% AsyncChannel --> |"NULL"| WriteTask_2
    ReadTask_n --> |"NULL"| WriteTask_n

    MountTask --> |"MntRes"| WriteTask_1
    %% MountTask --> |"MntRes"| WriteTask_2
    MountTask --> |"MntRes"| WriteTask_n

    ReadTask_1 --> |"(mnt_cmd, tx)"| MountTask
    ReadTask_n --> |"(mnt_cmd, tx)"| MountTask

    AsyncChannel --> |"(nfs_3_cmd, tx)"| VfsPool
    

    VfsPool --> |"ProcRes"| WriteTask_1
    %% VfsPool --> |"ProcRes"| WriteTask_2
    VfsPool --> |"ProcRes"| WriteTask_n

    linkStyle 0 stroke:red,stroke-width:2px;
    linkStyle 1 stroke:red,stroke-width:2px;
    linkStyle 2 stroke:blue,stroke-width:2px;
    linkStyle 3 stroke:green,stroke-width:2px;
    linkStyle 4 stroke:blue,stroke-width:2px;
    linkStyle 5 stroke:green,stroke-width:2px;
    linkStyle 6 stroke:brown,stroke-width:2px;
    linkStyle 7 stroke:brown,stroke-width:2px;
    linkStyle 8 stroke:red,stroke-width:2px;
    linkStyle 9 stroke:blue,stroke-width:2px;
    linkStyle 10 stroke:green,stroke-width:2px;
```

### ReadTask

TODO!

### VfsTask

TODO!

### WriteTask

TODO!

### MountTask

TODO!