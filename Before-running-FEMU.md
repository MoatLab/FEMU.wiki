You need to provision resources on your host machine properly to avoid performance slowdown:

## CPUs: How many cores does FEMU need?

FEMU by default will use up to 8 cores for polling the NVMe Queue, and the FEMU FTL (blackbox mode) will consume another CPU core. 

The FEMU VM will use a few cores as vCPUs (see '-cpu 4' in the run-xxx.sh script).

And your host OS will need at least 1 core. 

To sum up, make sure you have enough cores on your physical machine to satisfy the above requirements to avoid CPU contention.

## DRAM: How much DRAM will FEMU consume?

Each FEMU NVMe SSD is entire backed by DRAM for accurate emulation. Suppose you want to emulate a 16GB SSD, then you need to make sure you have at least 16GB free DRAM for FEMU to run. Remember to reserve enough DRAM for your host OS as well, which usually needs at least 2-4GB.


