# Supported Platforms

## Storage Client+Server

The following platforms are supported to run EOS client & server:
* CentOS 7
* CentOS 8
* CentOS 8 Stream
* CentOS 9 Stream
* Fedora 35,36,37

## Storage Client
The EOS client (shell+FUSE filesystem) is additionally available on:

* Mac OSX
* Ubuntu

# Hardware Requirements

## MGM Node
MGM run heavily multithreaded code. It can be run on a single CPU core, we recommend at least 6-8 CPU cores for a production system. The memory consumption is tunable via thread pool settings and the number of cached namespace entries. The absolute minimum is 8 GB, we recommend at least 32 GB. The disk requirements for an MGM node are to store log files and file access reports. The required size depends essentially on the usage pattern of your EOS instance. HDDs are ok, however we experienced in production systems, that it is better to use SSDs since they don't lead to hick-ups and D state processes during log-rotation.

|             | CPU      | MEMORY | DISK       |
|-------------|----------|--------|------------|
| Minimum     | 1 core   | 8 GB   | 8 GB HDD   |
| Recommended | 6-8 core | 32 GB  | 128 GB HDD |
| Performance | 32 core  | 128 GB | 512 GB SSD |

Example configurations from large CERN deployments:

`Intel(R) Xeon(R) Silver 4216 CPU @ 2.10GHz (32 core), 386 GB RAM (2933 MHz DDR4), 1 TB /var partition`

## QDB Node

QDB nodes run RocksDB as a KV store. A QDB node requires IOPS for a cold start, so it should be deployed using SSDs/NVMEs. A rule of thumb is to calculate 0.1-0.2 GB of space per 1M namespace entries e.g. a namespace with up to 1 Billion entries should have 100-200GB of disk space.
To run backups and keep journals ideally plan 1GB per 1M entries. The memory footprint of the QDB daemon is tiny. RAM on a QDB node is useful to cache RocksDB files (RAFT journals) in the buffer cache. Ideally you have as much memory as the maximum expected volume of QDB. 

|             | CPU      | MEMORY | DISK       |
|-------------|----------|--------|------------|
| Minimum     | 1 core   | 8 GB   | 0.1-0.2  GB/Million  |
| Performance | 4 core  | DB size | 1 GB/Million |

To save resources you can run MGM and QDB nodes co-located (both daemons on one node) taking into account the disk and memory requirements of both daemons.

Example configurations from large CERN deployments:


`Intel(R) Xeon(R) Silver 4216 CPU @ 2.10GHz (32 core), 386 GB RAM (2933 MHz DDR4), 2x 1.8 TB /var partition (INTEL SSDSC2KB01)`


## FST Node
Diskspace in EOS is provided via mounted filesystems on FST nodes. The requirements to the mounted filesystem is to have **extended attribute support**! **atime** can be disabled.

### Supported Back-end Filesystems
Examples of filesystems suitable as storage volumes:

* **XFS** on **JBOD** HDD (physical drive)
* **XFS** on **RAID** array (hardware or software RAID)
* **XFS** on **RBD** (virtual drive)
* **CephFS**, **Lustre**, **GPFS**

**ZFS** is possible, but **not recommended **due to worse random IO performance.

For installations with very few physical nodes, we recommend to use a conventional **RAID6** configuration. 

If there is a sufficient number of nodes available (8), we recommend to use **EOS erasure coding** to provide high-availability and durability of data. 

If you run EOS in an **OpenStack** environment, you might use virtual drives or a distributed filesystem underneath. Be aware, that virtualized setups might show unexpected intrinsic IO bottlenecks (IOPS,Bandwidth).

### Hardware
For JBOD storage we recommend  1GB of RAM per disk. The memory serves mainly to improve performance using the LINUX buffer cache.

The CPU usage on FST nodes is low, if replication is used. For erasure coding a modern CPU with SIMD extension should be available.

Example configuration of a **small FST** with replication and JBODs:

``Intel(R) Xeon(R) CPU E5-2630 v4 @ 2.20GHz, 128 GB RAM (2400 MHz, DDR4), 48x TOSHIBA MG04ACA6(6TB)``

Example configuration of a **large FST** for erasure-coding and JBODs:

``2x AMD EPYC 7302 16-Core Processor, 128 GB RAM (3200 MHz, DDR4), 96x TOSHIBA MG07ACA1 (14TB)``

# Client Installation

# Server Installation