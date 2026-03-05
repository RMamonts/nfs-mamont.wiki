# NFS Server Architectures

## Kernel Space vs User Space

**Kernel space** — the privileged memory area where the OS kernel runs. Code here has direct access to hardware, any process memory, and the network stack. A bug in kernel space = kernel panic, system reboot.

**User space** — the unprivileged area where regular processes run. Access to network, disk, or other processes' memory requires **syscalls** (the kernel ↔ user boundary). A bug in user space = crash of a single process, the kernel keeps running.

> The NFS **client** always lives in the kernel (the `nfs` kernel module on Linux), because it must integrate with the kernel VFS for transparent mounts. The **server** side, however, can be implemented in various ways — the four architectures below illustrate the options.

---

## 1. Kernel NFS + Kernel FS

The classic Linux `knfsd`. The entire data path stays inside the kernel: `TCP → knfsd → VFS → ext4 (for example) → disk`. Minimal context switches, maximum throughput. But code runs in kernel mode in C, without userland conveniences (`malloc`, standard libraries, familiar synchronization primitives, stack traces). A bug can cause a kernel panic — unacceptable for many.

```mermaid
graph LR
    subgraph Client["NFS Client (another machine)"]
        CA[Application]
        CVFS[VFS]
        CNFS[NFS Client<br/>kernel module]
        CTCP[TCP/IP Stack]
    end

    subgraph Network
        NET((TCP))
    end

    subgraph Server["NFS Server (this machine)"]
        subgraph KS["Kernel Space"]
            STCP[TCP/IP Stack]
            KNFSD["knfsd<br/>(kernel NFS daemon)"]
            VFS_S[VFS]
            EXT4[ext4 / xfs / btrfs]
        end
        subgraph US["User Space"]
            RPCBIND["rpcbind / mountd<br/>(helpers)"]
        end
        DISK[(Disk)]
    end

    CA --> CVFS --> CNFS --> CTCP --> NET --> STCP --> KNFSD --> VFS_S --> EXT4 --> DISK
    RPCBIND -.->|exports config| KNFSD

    style KS fill:#fce4ec,stroke:#c62828
    style US fill:#e3f2fd,stroke:#1565c0
```

---

## 2. Kernel NFS + Userspace FS (FUSE)

`knfsd` stays in the kernel, but the filesystem is implemented via FUSE. Path: `TCP → knfsd → VFS → FUSE driver → /dev/fuse → userspace FUSE daemon`. Each file operation incurs **two extra context switches** (kernel → user → kernel) and data copying — costly. Useful for custom FS implementations, but the NFS server remains kernel-resident and less flexible.

```mermaid
graph LR
    subgraph Client["NFS Client"]
        CA[Application]
        CVFS[VFS]
        CNFS[NFS Client<br/>kernel module]
        CTCP[TCP/IP Stack]
    end

    subgraph Network
        NET((TCP))
    end

    subgraph Server["NFS Server"]
        subgraph KS["Kernel Space"]
            STCP[TCP/IP Stack]
            KNFSD["knfsd<br/>(kernel NFS daemon)"]
            VFS_K[VFS]
            FUSE_K["FUSE kernel driver<br/>/dev/fuse"]
        end
        subgraph US["User Space"]
            FUSE_D["FUSE daemon<br/>(libfuse)"]
            UFS["Custom FS logic<br/>(S3, DB, in-memory…)" ]
        end
        STORAGE[(Disk)]
    end

    CA --> CVFS --> CNFS --> CTCP --> NET --> STCP --> KNFSD --> VFS_K --> FUSE_K
    FUSE_K <-->|"/dev/fuse<br/>ioctl"| FUSE_D --> UFS --> STORAGE

    style KS fill:#fce4ec,stroke:#c62828
    style US fill:#e3f2fd,stroke:#1565c0
```

---

## 3. Userspace NFS + Userspace FS (with FUSE)

Used by `nfs-ganesha` over a FUSE backend. The NFS daemon receives TCP via `recv()` syscall, parses RPC/XDR itself, and uses a FUSE-mounted FS for storage access. This results in **three kernel ↔ user boundaries** for one operation (TCP recv, FUSE to userspace, FUSE back, TCP send). Flexible, but higher latency.

> My thesis could use this architecture, but the main idea is described in the next section.

```mermaid
graph LR
    subgraph Client["NFS Client"]
        CA[Application]
        CVFS[VFS]
        CNFS[NFS Client<br/>kernel module]
        CTCP_C[TCP/IP Stack]
    end

    subgraph Network
        NET((TCP))
    end

    subgraph Server["NFS Server"]
        subgraph KS["Kernel Space"]
            STCP[TCP/IP Stack]
            FUSE_K["FUSE kernel driver<br/>/dev/fuse"]
        end
        subgraph US["User Space"]
            NFS_D["Userspace NFS daemon<br/>(nfs-ganesha, unfsd…)" ]
            FUSE_D["FUSE daemon<br/>(libfuse)"]
            UFS["Custom FS logic"]
        end
        STORAGE[(Disk)]
    end

    CA --> CVFS --> CNFS --> CTCP_C --> NET --> STCP
    STCP -->|"recv()/send()<br/>syscall"| NFS_D
    NFS_D -->|"FUSE mount<br/>syscalls"| FUSE_K
    FUSE_K <-->|"/dev/fuse"| FUSE_D --> UFS --> STORAGE

    style KS fill:#fce4ec,stroke:#c62828
    style US fill:#e3f2fd,stroke:#1565c0
```

---

## 4. Userspace NFS + Userspace FS — in-process, no FUSE

All logic is concentrated in a **single** user-space process. Kernel ↔ user boundaries are minimized: only the `recv()` and `send()` syscalls for TCP. No FUSE, no `/dev/fuse`, no extra context switches. A filesystem operation becomes a direct method call on a trait/object within the same process.

> High-level overview:

```mermaid
graph LR
    subgraph Client["NFS Client"]
        CA[Application]
        CVFS[VFS]
        CNFS[NFS Client<br/>kernel module]
        CTCP_C[TCP/IP Stack]
    end

    subgraph Network
        NET((TCP))
    end

    subgraph Server["NFS Server"]
        subgraph KS["Kernel Space"]
            STCP[TCP/IP Stack]
        end
        subgraph US["User Space — single process"]
            direction TB
            RT["NFS server"]
            VT["Custom<br/>userspace fs"]
        end
        STORAGE[(Disk)]
    end

    CA --> CVFS --> CNFS --> CTCP_C --> NET --> STCP
    STCP -->|"recv()/send()<br/>syscall"| RT
    RT -->|vtable| VT
    VT --> STORAGE


    style KS fill:#fce4ec,stroke:#c62828
    style US fill:#e8f5e9,stroke:#2e7d32
```

> A more detailed architecture (the diagram above is enough to explain the idea):

```mermaid
graph LR
    subgraph Client["NFS Client"]
        CA[Application]
        CVFS[VFS]
        CNFS[NFS Client<br/>kernel module]
        CTCP_C[TCP/IP Stack]
    end

    subgraph Network
        NET((TCP))
    end

    subgraph Server["NFS Server"]
        subgraph KS["Kernel Space"]
            STCP[TCP/IP Stack]
        end
        subgraph US["User Space — single process"]
            direction TB
            RT["ReadTask<br/>TCP → parse RPC/XDR"]
            VT["VfsTask<br/>dispatch to trait Vfs"]
            WT["WriteTask<br/>XDR encode → TCP"]
            VTABLE["trait Vfs vtable<br/>(get_attr, read,<br/>write, link…)"]
            IMPL["FS Implementation<br/>(in-memory, S3, DB…)" ]
        end
        STORAGE[(Disk)]
    end

    CA --> CVFS --> CNFS --> CTCP_C --> NET --> STCP
    STCP -->|"recv()/send()<br/>syscall"| RT
    RT -->|mpsc channel| VT
    VT --> VTABLE
    VTABLE -->|"direct call<br/>via dyn Vfs"| IMPL --> STORAGE
    VT -->|mpsc channel| WT
    WT -->|"send() syscall"| STCP

    style KS fill:#fce4ec,stroke:#c62828
    style US fill:#e8f5e9,stroke:#2e7d32
```

However, this approach has the downside that if the NFS server process crashes, the application relying on it may be affected (worse than a kernel crash but better than rebooting the whole machine). Therefore the server must be engineered with high reliability.
