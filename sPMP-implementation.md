

# sPMP Implementation

### Register

- **cpu_bits.h**
  - [x] csr_spmpcfg0~3	 	**0x1a0~0x1a3**
  - [x] csr_spmpaddr0~15    **0x1b0~0x1bf**
  - [x] csr_spmpexcp     **0x145**

![cpu_bits.h-1](uploads/b53447b12a612c4175d1e78f3633e8e6/cpu_bits.h-1.png)
![SPMPEXCP](uploads/9e772611a488c7649cc4b8e7e0b0ee9c/SPMPEXCP.png)

### Data structure

- **cpu.h**
  - [x] MAX_RISCV_SPMPS
  - [x] spmp_state
- **pmp.h**
  - [x] date structures for spmp_table_t

![pmp.h-1](uploads/2571fef571c38cda5aed106a77f1bf2f/pmp.h-1.png)

### Enable sPMP

- **cpu.h**
  - [x] add RISCV_FEATURE_SPMP
  - [x] add cpu->cfg.spmp

- **cpu.c**
  - [x] set_feature(env, RISCV_FEATURE_SPMP)
  - [x] set cpu -> cfg.spmp
  - [x] add riscv_cpu_properties -> spmp

- **cpu_helper.c**
  - [x] check riscv_feature && spmp_hart_has_privs
    - get physical addr
    - tlb fill
  - [x] add spmp_violation

![cpu_helper.c-1](uploads/89332533a704eefef91ce83347b420ed/cpu_helper.c-1.png)
![cpu_helper.c-2](uploads/1b7ed891c61804d2ebd811861a8a0636/cpu_helper.c-2.png)

- **csr.c**
  - [x] csr function table
  - [x] define spmp_csr access priv to spmp

![csr.c-1-1](uploads/7becb187a55d315058bc696ce1a1fdc7/csr.c-1-1.png)
![csr.c-1-2](uploads/e7884b00ac66ad527c78230c8fb04442/csr.c-1-2.png)

### Main logic

- **csr.c**
- [x] read\write_spmp_cfg
- [x] read\write_spmp_addr

- **pmp.c**
  - [x] Everything except pmp_get_a_field and pmp_decode_napot

![7](uploads/acd9472d1c49b1cca8710902175138f7/7.png)

# Test

- sPMP read/write

  - [x] set region0 
    - cfg0 = 0b00001111 -> 0x0f
    - spmpaddr0 = 0x22000000
    - try to read the spmpcfg and spmpaddr

- sPMP L-bit test

  - [x] test write ignore
    - cfg0 = 0b10011101 -> 0x9d
    - spmpaddr = 0x208ccdff
    - re-write spmpcfg and spmpaddr
    - write should be ignored

  - [x] test access without proper permission
    - cfg0 = 0b11011101 -> 0xdd
    - access paddr = 0x82333000
    - kernel should panic

- SMAP

  - [x] access region0 with U-bit set
    - cfg0 = 0b01011111 -> 0x5f
    - spmpaddr0 = 0x208ccdff
    - set SUM in sstatus to 1
    - access 0x82333000 in region0 shall succeed
    - set SUM in sstatus to 0
    - attempt to access 0x82333000 in region0
    - kernel should panic

- SMEP

  - [x] excute code in region0 with U-bit set
    - inject code in paddr 0x82333000
      - 0xe900893 (li a7, 233)
      - little-endian -> 0x9308900e
    - cfg0 = 0b01011111 -> 0x5f
    - spmpaddr0 = 0x208ccdff
    - attempt to execute code at 0x82333000
    - kernel should panic
