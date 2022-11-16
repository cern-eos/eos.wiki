
## Design
**EOS** was designed as a file storage system with low-latency access for physics analysis (1ms file open time for reading). 

The core file access protocol in EOS is the **XRootD** protocol: it provides additional features when compared to widespread protocols like FTP, NFS or HTTP(S) e.g

* **strong authentication** mechanisms
* a versatile **redirection protocol** used to separate metadata and data access, for storage federations and error recovery
* efficient r**emote file access** in LAN and WAN environ- ments through latency compensation techniques using vector read and write requests
* **third-party copy mechanism** **TPC** including a file integrity check based on file checksums on both ends
* a wait instruction to let a client replay a request after a given time period and a waitresp instruction to let a client wait for an asynchronous callback response from the server

## Architecture
### Schema
![Service Architecture](https://user-images.githubusercontent.com/2655845/202146271-5abfdc68-5508-44cc-abdb-b300bf1843eb.png)

### Service Components
EOS is composed of four core services 
1. **MGM** - providing a hierarchical namespace and meta-ata access
2. **MQ** - providing asynchronous messaging between MGM and FST services
3. **FST** - providing file storage service
4. **QDB** - providing a high-available KV store to persiste meta-data of the MGM 

EOS provides additional native access protocols using a protocol plugin for **HTTP(S)** (XrdHttp) or via gateways for **S3** (MiniO), **CIFS** (Samba) and **SFTP** (sshfs) using a FUSE client implementation (eosxd). FUSE allows to mount EOS as a filesystem preserving the aforementioned feature set of **XRootD**. In particular, all strong authentication protocols and token authorization are supported also by the FUSE implementation. For user and adminstrator interaction EOS provides a command-line interface invoked using the EOS shell
`eos`
Besides the shell the following native XRootD clients are usable:
* **xrdcp** - copy application
* **xrd** - filesystem application (listing, deletion ...)
* **XrdCl** - C++ client library

### EOS5 Namespace

The EOS5 namespace is implemented as an LRU driven in-memory cache with a write-back queue and QuarkDB as external KV store for persistency.  QuarkDB is a high-available transactional KV store using the RAFT consensus algorithm implementing a subset of the REDIS protocol. A default QuarkDB setup consists of three nodes, which elect a leader to serve/store data.
KV data is stored in RocksDB databases on each node. Replication from leader to follower(s) is using RAFT journals. The supported data structures are **hashes, sets, strings, leases, multi** and **pubsub**. 

![QuarkDB](https://user-images.githubusercontent.com/2655845/202149850-804193ff-a86d-4920-9a04-4107fa289898.png)


