## Modules

```mermaid
flowchart TD

subgraph group_server["Server runtime"]
  node_server_loop["Server loop<br/>[lib.rs]"]
  node_connection["Connection tasks<br/>[mod.rs]"]
  node_limits["Admission and limits"]
end

subgraph group_protocol["Protocol handling"]
  node_parser["RPC request parser<br/>[parser_struct.rs]"]
  node_rpc_auth["RPC authentication<br/>[auth.rs]"]
  node_xdr["RPC and XDR codecs"]
  node_protocol_constants["Protocol constants"]
  node_mount_handlers["MOUNT procedures"]
  node_nlm_handlers["NLM procedures"]
end

subgraph group_filesystem["Filesystem services"]
  node_vfs_dispatch["VFS worker dispatch<br/>[mod.rs]"]
  node_vfs_traits["VFS operation traits<br/>[mod.rs]"]
  node_vfs_file["File operations<br/>[file.rs]"]
  node_vfs_read_dir["Directory reads<br/>[read_dir.rs]"]
  node_vfs_set_attr["Attribute updates<br/>[set_attr.rs]"]
  node_backend_registry[("Backend registry<br/>[mod.rs]")]
end

subgraph group_support["Runtime support"]
  node_context["Server context<br/>[context.rs]"]
  node_allocator_api["Allocator interface<br/>[mod.rs]"]
  node_resource_budget["Resource budgeting<br/>[budget.rs]"]
  node_rpcbind["rpcbind client<br/>[mod.rs]"]
  node_drr_channel["Fair async channel<br/>[lib.rs]"]
end

subgraph group_utilities["Ready-made utilities"]
  node_pool_allocator["Pool allocator<br/>[mod.rs]"]
  node_mount_service[("Mount service<br/>[mod.rs]")]
  node_nlm_lock_state[("NLM lock state<br/>[lock_types.rs]")]
  node_lock_ranges["Lock range operations<br/>[range_ops.rs]"]
end

node_client(("NFS client"))
node_rpcbind_service(("rpcbind service"))

node_client -->|"sends requests"| node_server_loop
node_server_loop -->|"accepts connections"| node_connection
node_server_loop -->|"registers services"| node_rpcbind
node_server_loop -->|"admits connections"| node_limits
node_connection -->|"parses calls"| node_parser
node_parser -->|"validates identity"| node_rpc_auth
node_parser -->|"decodes protocol"| node_protocol_constants
node_connection -->|"dispatches requests"| node_vfs_dispatch
node_vfs_dispatch -->|"executes operations"| node_vfs_traits
node_vfs_dispatch -->|"resolves backend"| node_backend_registry
node_backend_registry -->|"stores implementations"| node_vfs_traits
node_vfs_traits -->|"defines file API"| node_vfs_file
node_vfs_traits -->|"defines directory API"| node_vfs_read_dir
node_vfs_traits -->|"defines attribute API"| node_vfs_set_attr
node_connection -->|"routes MOUNT calls"| node_mount_handlers
node_connection -->|"routes NLM calls"| node_nlm_handlers
node_connection -.->|"encodes responses"| node_xdr
node_context -->|"exposes backends"| node_backend_registry
node_context -->|"configures allocator"| node_allocator_api
node_context -->|"configures limits"| node_limits
node_limits -->|"bounds workload"| node_resource_budget
node_pool_allocator -.->|"implements allocator"| node_allocator_api
node_mount_service -.->|"implements service"| node_mount_handlers
node_nlm_lock_state -->|"uses range operations"| node_lock_ranges
node_drr_channel -.->|"shares worker pool"| node_vfs_dispatch
node_rpcbind -->|"registers mappings"| node_rpcbind_service

click node_server_loop "https://github.com/rmamonts/nfs-mamont/blob/main/nfs-mamont/src/lib.rs"
click node_connection "https://github.com/rmamonts/nfs-mamont/blob/main/nfs-mamont/src/task/connection/mod.rs"
click node_limits "https://github.com/rmamonts/nfs-mamont/tree/main/nfs-mamont/src/limits"
click node_parser "https://github.com/rmamonts/nfs-mamont/blob/main/nfs-mamont/src/parser/parser_struct.rs"
click node_rpc_auth "https://github.com/rmamonts/nfs-mamont/blob/main/nfs-mamont/src/rpc/auth.rs"
click node_xdr "https://github.com/rmamonts/nfs-mamont/tree/main/nfs-mamont/src/serializer"
click node_protocol_constants "https://github.com/rmamonts/nfs-mamont/tree/main/nfs-mamont/src/consts"
click node_mount_handlers "https://github.com/rmamonts/nfs-mamont/tree/main/nfs-mamont/src/mount"
click node_nlm_handlers "https://github.com/rmamonts/nfs-mamont/tree/main/nfs-mamont/src/nlm"
click node_vfs_dispatch "https://github.com/rmamonts/nfs-mamont/blob/main/nfs-mamont/src/task/global/vfs/mod.rs"
click node_vfs_traits "https://github.com/rmamonts/nfs-mamont/blob/main/nfs-mamont/src/vfs/mod.rs"
click node_vfs_file "https://github.com/rmamonts/nfs-mamont/blob/main/nfs-mamont/src/vfs/file.rs"
click node_vfs_read_dir "https://github.com/rmamonts/nfs-mamont/blob/main/nfs-mamont/src/vfs/read_dir.rs"
click node_vfs_set_attr "https://github.com/rmamonts/nfs-mamont/blob/main/nfs-mamont/src/vfs/set_attr.rs"
click node_backend_registry "https://github.com/rmamonts/nfs-mamont/blob/main/nfs-mamont/src/backend/mod.rs"
click node_context "https://github.com/rmamonts/nfs-mamont/blob/main/nfs-mamont/src/context.rs"
click node_allocator_api "https://github.com/rmamonts/nfs-mamont/blob/main/nfs-mamont/src/allocator/mod.rs"
click node_resource_budget "https://github.com/rmamonts/nfs-mamont/blob/main/nfs-mamont/src/limits/budget.rs"
click node_rpcbind "https://github.com/rmamonts/nfs-mamont/blob/main/nfs-mamont/src/rpcbind/mod.rs"
click node_pool_allocator "https://github.com/rmamonts/nfs-mamont/blob/main/nfs-mamont-util/src/allocator/mod.rs"
click node_mount_service "https://github.com/rmamonts/nfs-mamont/blob/main/nfs-mamont-util/src/mount/mod.rs"
click node_nlm_lock_state "https://github.com/rmamonts/nfs-mamont/blob/main/nfs-mamont-util/src/nlm/lock_types.rs"
click node_lock_ranges "https://github.com/rmamonts/nfs-mamont/blob/main/nfs-mamont-util/src/nlm/range_ops.rs"
click node_drr_channel "https://github.com/rmamonts/nfs-mamont/blob/main/drr-channel/src/lib.rs"

classDef toneNeutral fill:#f8fafc,stroke:#334155,stroke-width:1.5px,color:#0f172a
classDef toneBlue fill:#dbeafe,stroke:#2563eb,stroke-width:1.5px,color:#172554
classDef toneAmber fill:#fef3c7,stroke:#d97706,stroke-width:1.5px,color:#78350f
classDef toneMint fill:#dcfce7,stroke:#16a34a,stroke-width:1.5px,color:#14532d
classDef toneRose fill:#ffe4e6,stroke:#e11d48,stroke-width:1.5px,color:#881337
classDef toneIndigo fill:#e0e7ff,stroke:#4f46e5,stroke-width:1.5px,color:#312e81
classDef toneTeal fill:#ccfbf1,stroke:#0f766e,stroke-width:1.5px,color:#134e4a
class node_server_loop,node_connection,node_limits,node_client toneBlue
class node_parser,node_rpc_auth,node_xdr,node_protocol_constants,node_mount_handlers,node_nlm_handlers toneAmber
class node_vfs_dispatch,node_vfs_traits,node_vfs_file,node_vfs_read_dir,node_vfs_set_attr,node_backend_registry toneMint
class node_context,node_allocator_api,node_resource_budget,node_rpcbind,node_drr_channel toneRose
class node_pool_allocator,node_mount_service,node_nlm_lock_state,node_lock_ranges,node_rpcbind_service toneIndigo
```
### Allocator

TODO!

### Parser

TODO!

### Serializer

TODO!

### Task

TODO!

## Pipiline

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

### NlmTask

TODO!