# Cluster & Servers: Tutorials for Users

# Cluster & Servers: Maintainance Guide for Admin

## Common References

- Lambda Labs GPU Benchmark 
- Lambda Echelon Reference Design Whitepaper
- Linus Tech Tips
- ServeTheHome
- 无情开评

## Mission Submittion

- Slurm
- Determined AI
- Microsoft OpenPAI
- ETH Leonhard
- UMich Autograder

## Choosing the Main Components

### GPUs First
> TL;DR: Check Lambda Labs benchmarks for performance and Taobao for price

### CPUs and Memory
> Core/Mem per GPU, PCIe lanes, Memory channels

## Storage

> SSDs & HDDs, Interfaces, Capacity vs Price, Endurance (TBW, DWPD, MTBF, Backblaze stats), Seqential vs IOPS read/write

### Hot data
#### /etc/fstab noatime

### Cold data
#### NAS: Synology, QNAP, TrueNAS
#### HDDs: Failure & Backup, RAIDs, Hot-spare, Data scrubbing 
> Ref: [[LTT/bilibili]](https://www.bilibili.com/video/BV1844y1W74r) [[LTT/Youtube]](https://www.youtube.com/watch?v=Npu7jkJk5nM), 4:20-7:20

## Building the Cluster