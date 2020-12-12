## Some tips to run FEMU for more stable performance:

### Pinning to avoid performance unpredictability:

- **Set host CPU to "performance" mode**: use the ``set_cpu_perf_mode.sh`` script under ``femu-scripts`` for this purpose. Furthermore, it would be even better to run host CPUs at max/fixed frequency by disabling C/P-states.

- **Pin vCPUs to physical CPUs** (1 vCPU maps to 1 physical CPU). You can do this using the ``pin.sh`` script under ``femu-scripts`` to do this.

- **Pin FEMU polling threads**: TOADD

- **Utilize huge pages as FEMU memory back-end**: ToADD


