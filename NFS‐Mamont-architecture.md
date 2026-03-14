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

### ReadTask

TODO!

### VfsTask

TODO!

### WriteTask

TODO!

### MountTask

TODO!