## Plans to improve FEMU
---

(1). **Refactor the code base**: black-box and white-box modes are better designed as children of the base ``FEMUCtrl`` structure

(2). **Add ZNS (Zoned-NameSpace) support**

(3). **Add SmartSSD support:** emulating existing SmartSSDs for in/near-storage computing

(4). **Add KVSSD support:** emulating an SSD with a KV interface

(5). Add more NVMe directives support and the corresponding logics in FTL**
  - multi-stream
  - trim
  - etc.

(6). **Improve the black-box mode FTL with more functionalities**
  - Add internal statistics
  - Add more policies for GC, WL, mapping, etc.

(7). **Base FEMU performance optimization**: VM-exit-less virtual interrupt

(8). **Misc todos**
  - Unify the configuration interface for black-box and white-box modes
  - Persist the data and SSD states to files and restore them upon VM reboot
  - Add a method to quickly warmup the device to steady state 
