# How much performance to expect from FEMU SSDs ?

## For the ``NoSSD`` mode, it shows the maximum performance that FEMU platform can deliver.

### Host setups: Intel I9-7980XE 36-core (HT enabled) CPU at 3.4GHz (after disabling C-states and running host CPUs in ``performance`` mode). The FEMU VM is allocated 8 vCPUs with a guest Linux 4.14. FEMU SSD is 1GB. 

Here, we use ``FIO v3.3`` for the testing, and the FIO configuration is as below.

```
[global]
ioengine=psync
runtime=60
rw=randread
;threads=128
numjobs=1
bs=4k
size=1G
direct=1
time_based=1
randrepeat=0
norandommap=1
thread
group_reporting
per_job_logs=0

[nvme]
filename=/dev/nvme0n1
```

We show the results under different queue depths: ``numjobs`` set to 1, 4, 16, 64, and 256.

**QD=1**:

```
Jobs: 1 (f=1): [r(1)][100.0%][r=461MiB/s,w=0KiB/s][r=118k,w=0 IOPS][eta 00m:00s]
nvme: (groupid=0, jobs=1): err= 0: pid=2370: Fri Dec 11 23:52:32 2020
   read: IOPS=118k, BW=462MiB/s (484MB/s)(27.0GiB/60001msec)
    clat (nsec): min=6835, max=199466, avg=7672.05, stdev=495.34
     lat (nsec): min=6965, max=199594, avg=7802.99, stdev=498.90
    clat percentiles (nsec):
     |  1.00th=[ 7456],  5.00th=[ 7520], 10.00th=[ 7520], 20.00th=[ 7520],
     | 30.00th=[ 7584], 40.00th=[ 7584], 50.00th=[ 7648], 60.00th=[ 7648],
     | 70.00th=[ 7648], 80.00th=[ 7712], 90.00th=[ 7776], 95.00th=[ 7840],
     | 99.00th=[10688], 99.50th=[11072], 99.90th=[12480], 99.95th=[12736],
     | 99.99th=[14528]
   bw (  KiB/s): min=471080, max=475440, per=100.00%, avg=472590.99, stdev=616.35, samples=119
   iops        : min=117770, max=118860, avg=118147.76, stdev=154.10, samples=119
  lat (usec)   : 10=98.92%, 20=1.08%, 50=0.01%, 100=0.01%, 250=0.01%
  cpu          : usr=7.83%, sys=92.16%, ctx=23, majf=0, minf=1
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwt: total=7089097,0,0, short=0,0,0, dropped=0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=462MiB/s (484MB/s), 462MiB/s-462MiB/s (484MB/s-484MB/s), io=27.0GiB (29.0GB), run=60001-60001msec

Disk stats (read/write):
  nvme0n1: ios=7073522/0, merge=0/0, ticks=2048/0, in_queue=0, util=0.00%
```

**QD=4**:
```
nvme: (groupid=0, jobs=4): err= 0: pid=2425: Fri Dec 11 23:56:07 2020
   read: IOPS=341k, BW=1333MiB/s (1398MB/s)(78.1GiB/60014msec)
    clat (usec): min=6, max=39283, avg=10.65, stdev=210.27
     lat (usec): min=6, max=39284, avg=10.82, stdev=211.76
    clat percentiles (usec):
     |  1.00th=[    8],  5.00th=[    8], 10.00th=[    8], 20.00th=[    8],
     | 30.00th=[    8], 40.00th=[    8], 50.00th=[    8], 60.00th=[    8],
     | 70.00th=[    8], 80.00th=[    8], 90.00th=[    8], 95.00th=[    9],
     | 99.00th=[   12], 99.50th=[   13], 99.90th=[   16], 99.95th=[   19],
     | 99.99th=[16057]
   bw (  KiB/s): min=219768, max=467904, per=24.99%, avg=341061.83, stdev=110144.68, samples=477
   iops        : min=54942, max=116976, avg=85265.43, stdev=27536.16, samples=477
  lat (usec)   : 10=98.49%, 20=1.47%, 50=0.02%, 100=0.01%, 250=0.01%
  lat (usec)   : 500=0.01%, 750=0.01%, 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%, 10=0.01%, 20=0.02%, 50=0.01%
  cpu          : usr=8.09%, sys=91.08%, ctx=11915, majf=0, minf=4
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwt: total=20479728,0,0, short=0,0,0, dropped=0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1333MiB/s (1398MB/s), 1333MiB/s-1333MiB/s (1398MB/s-1398MB/s), io=78.1GiB (83.9GB), run=60014-60014msec

Disk stats (read/write):
  nvme0n1: ios=20435311/0, merge=0/0, ticks=119271/0, in_queue=73143, util=83.08%
nvme: (g=0): rw=randread, bs=(R) 4096B-4096B, (W) 4096B-4096B, (T) 4096B-4096B, ioengine=psync, iodepth=1
```

**QD=16**:

```
nvme: (groupid=0, jobs=16): err= 0: pid=2433: Fri Dec 11 23:57:08 2020
   read: IOPS=459k, BW=1794MiB/s (1881MB/s)(105GiB/60021msec)
    clat (usec): min=6, max=100019, avg=31.49, stdev=759.23
     lat (usec): min=6, max=100019, avg=31.98, stdev=765.78
    clat percentiles (usec):
     |  1.00th=[    8],  5.00th=[    8], 10.00th=[    8], 20.00th=[    8],
     | 30.00th=[    8], 40.00th=[    8], 50.00th=[    8], 60.00th=[    8],
     | 70.00th=[    8], 80.00th=[    8], 90.00th=[    8], 95.00th=[    9],
     | 99.00th=[   12], 99.50th=[   13], 99.90th=[ 8225], 99.95th=[19006],
     | 99.99th=[31851]
   bw (  KiB/s): min=55725, max=228784, per=6.22%, avg=114322.43, stdev=22617.29, samples=1914
   iops        : min=13931, max=57196, avg=28580.33, stdev=5654.32, samples=1914
  lat (usec)   : 10=98.39%, 20=1.41%, 50=0.02%, 100=0.01%, 250=0.01%
  lat (usec)   : 500=0.01%, 750=0.01%, 1000=0.01%
  lat (msec)   : 2=0.02%, 4=0.02%, 10=0.02%, 20=0.05%, 50=0.04%
  lat (msec)   : 100=0.01%, 250=0.01%
  cpu          : usr=4.12%, sys=45.04%, ctx=90614, majf=0, minf=16
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwt: total=27566943,0,0, short=0,0,0, dropped=0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1794MiB/s (1881MB/s), 1794MiB/s-1794MiB/s (1881MB/s-1881MB/s), io=105GiB (113GB), run=60021-60021msec

Disk stats (read/write):
  nvme0n1: ios=27494630/0, merge=0/0, ticks=292528/0, in_queue=227776, util=100.00%
nvme: (g=0): rw=randread, bs=(R) 4096B-4096B, (W) 4096B-4096B, (T) 4096B-4096B, ioengine=psync, iodepth=1
```

**QD=64**:

```
nvme: (groupid=0, jobs=64): err= 0: pid=2453: Fri Dec 11 23:58:08 2020
   read: IOPS=459k, BW=1794MiB/s (1881MB/s)(105GiB/60036msec)
    clat (usec): min=6, max=366444, avg=130.29, stdev=3121.37
     lat (usec): min=6, max=366444, avg=131.84, stdev=3143.38
    clat percentiles (usec):
     |  1.00th=[     8],  5.00th=[     8], 10.00th=[     8], 20.00th=[     8],
     | 30.00th=[     8], 40.00th=[     8], 50.00th=[     8], 60.00th=[     8],
     | 70.00th=[     8], 80.00th=[     8], 90.00th=[     8], 95.00th=[     9],
     | 99.00th=[    13], 99.50th=[    35], 99.90th=[ 31065], 99.95th=[ 61080],
     | 99.99th=[152044]
   bw (  KiB/s): min=    7, max=233675, per=1.47%, avg=27091.49, stdev=11756.55, samples=7665
   iops        : min=    1, max=58418, avg=6772.64, stdev=2939.21, samples=7665
  lat (usec)   : 10=98.07%, 20=1.33%, 50=0.15%, 100=0.03%, 250=0.01%
  lat (usec)   : 500=0.01%, 750=0.01%, 1000=0.01%
  lat (msec)   : 2=0.02%, 4=0.05%, 10=0.05%, 20=0.05%, 50=0.15%
  lat (msec)   : 100=0.03%, 250=0.03%, 500=0.01%
  cpu          : usr=0.98%, sys=11.09%, ctx=224273, majf=0, minf=64
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwt: total=27569099,0,0, short=0,0,0, dropped=0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1794MiB/s (1881MB/s), 1794MiB/s-1794MiB/s (1881MB/s-1881MB/s), io=105GiB (113GB), run=60036-60036msec

Disk stats (read/write):
  nvme0n1: ios=27569099/0, merge=0/0, ticks=391120/0, in_queue=333540, util=100.00%
nvme: (g=0): rw=randread, bs=(R) 4096B-4096B, (W) 4096B-4096B, (T) 4096B-4096B, ioengine=psync, iodepth=1
```

**QD=256**:
```
nvme: (groupid=0, jobs=256): err= 0: pid=2521: Fri Dec 11 23:59:09 2020
   read: IOPS=462k, BW=1805MiB/s (1892MB/s)(107GiB/60464msec)
    clat (usec): min=6, max=1425.7k, avg=507.30, stdev=13303.59
     lat (usec): min=6, max=1425.7k, avg=514.24, stdev=13404.53
    clat percentiles (usec):
     |  1.00th=[     8],  5.00th=[     8], 10.00th=[     8], 20.00th=[     8],
     | 30.00th=[     8], 40.00th=[     8], 50.00th=[     8], 60.00th=[     8],
     | 70.00th=[     8], 80.00th=[     8], 90.00th=[     8], 95.00th=[     9],
     | 99.00th=[    12], 99.50th=[   104], 99.90th=[123208], 99.95th=[204473],
     | 99.99th=[599786]
   bw (  KiB/s): min=    0, max=27181, per=0.06%, avg=1032.55, stdev=1606.67, samples=20737
   iops        : min=    0, max= 6795, avg=257.72, stdev=401.54, samples=20737
  lat (usec)   : 10=98.30%, 20=1.13%, 50=0.03%, 100=0.04%, 250=0.09%
  lat (usec)   : 500=0.05%, 750=0.01%, 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%, 10=0.01%, 20=0.01%, 50=0.04%
  lat (msec)   : 100=0.09%, 250=0.11%, 500=0.01%, 750=0.04%, 1000=0.01%
  lat (msec)   : 2000=0.01%
  cpu          : usr=0.25%, sys=2.88%, ctx=165286, majf=0, minf=255
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwt: total=27936070,0,0, short=0,0,0, dropped=0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1805MiB/s (1892MB/s), 1805MiB/s-1805MiB/s (1892MB/s-1892MB/s), io=107GiB (114GB), run=60464-60464msec

Disk stats (read/write):
  nvme0n1: ios=27936070/0, merge=0/0, ticks=280853/0, in_queue=220591, util=100.00%
```