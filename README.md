# Single-Site Network: VLSM, VLAN, Trunk, Classic STP, STP Toolkit & Static Routing

Simulasi jaringan satu kantor menggunakan Cisco Packet Tracer. Studi kasus ini mencakup VLSM subnetting, segmentasi VLAN, trunk 802.1Q, inter-VLAN routing dengan router-on-a-stick, Spanning Tree klasik (PVST+) beserta pengaturan jalur per VLAN, STP Toolkit (PortFast, BPDU Guard, Root Guard), serta static routing menuju internet.

## Studi Kasus: CV Tanah Ugi, Soppeng

Kantor memiliki tiga divisi yang harus dipisah secara jaringan, ditambah VLAN khusus untuk manajemen perangkat:

- **ADMIN**: staf administrasi
- **KEUANGAN**: staf keuangan
- **GUDANG**: staf gudang
- **MGMT**: akses manajemen switch

Tiga switch dipasang membentuk segitiga sehingga ada jalur cadangan, dan Spanning Tree mencegah loop.

## Topologi

![Topologi Jaringan](topology/topology.png)

| Perangkat | Model | Peran |
|---|---|---|
| R-ISP | 2911 | Simulasi internet, Loopback0 8.8.8.8/32 |
| R1 | 2911 | Router kantor, router-on-a-stick |
| SW1 | 2960 | Switch inti, root bridge |
| SW2, SW3 | 2960 | Switch akses |
| SW-TAMU | 2960 | Switch tamu untuk uji Root Guard |

## VLAN & IP Addressing Plan

Base network: `192.168.10.0/24`, dibagi menggunakan VLSM dari subnet terbesar.

| VLAN | Nama | Subnet | Mask | Gateway (R1) |
|---|---|---|---|---|
| 10 | ADMIN | 192.168.10.0/26 | 255.255.255.192 | 192.168.10.1 |
| 20 | KEUANGAN | 192.168.10.64/27 | 255.255.255.224 | 192.168.10.65 |
| 30 | GUDANG | 192.168.10.96/28 | 255.255.255.240 | 192.168.10.97 |
| 99 | MGMT | 192.168.10.112/29 | 255.255.255.248 | 192.168.10.113 |
| 999 | NATIVE | - | - | - |

**Link R1 ↔ R-ISP**: `203.0.113.0/30` (R1: .1, R-ISP: .2)

**IP management switch** (VLAN 99): SW1 `.114`, SW2 `.115`, SW3 `.116`

## VLAN & Trunk

- Trunk 802.1Q mode statis dengan `switchport nonegotiate` (DTP mati).
- Native VLAN 999 dan allowed VLAN `10,20,30,99,999` di semua trunk antar-switch.
- Port yang tidak dipakai di-shutdown.
- Inter-VLAN routing di R1 melalui subinterface G0/0.10, .20, .30, .99.
- Setiap switch memiliki SVI VLAN 99 dan `ip default-gateway 192.168.10.113`.

## Spanning Tree (Classic PVST+)

| Switch | Peran | Priority |
|---|---|---|
| SW1 | Root bridge semua VLAN | 4096 |
| SW2 | Secondary root | 8192 |
| SW3 | Default | 32768 |

**Pengaturan jalur VLAN 30:** SW3 diatur agar traffic VLAN 30 menuju root lewat SW2, sedangkan VLAN lain tetap langsung ke SW1. Caranya dengan menaikkan cost port Fa0/1 di SW3 khusus VLAN 30 (`spanning-tree vlan 30 cost`), sehingga jalur lewat SW2 menjadi lebih murah.

| VLAN 30 di SW3 | VLAN 10 di SW3 |
|---|---|
| Root port Fa0/2 (lewat SW2), Fa0/1 blocking | Root port Fa0/1 (langsung ke SW1), Fa0/2 blocking |
| ![STP VLAN 30](screnshoot/sw3-stp-vlan30.png) | ![STP VLAN 10](screnshoot/sw3-stp-vlan10.png) |

## STP Toolkit

| Switch | Fitur | Cara konfigurasi |
|---|---|---|
| SW2 | PortFast + BPDU Guard | Global: `spanning-tree portfast default` dan `spanning-tree portfast bpduguard default` |
| SW3 | PortFast + BPDU Guard | Per interface pada port end host |
| SW3 Fa0/20 | Root Guard | `spanning-tree guard root` ke SW-TAMU |
| SW1 G0/1 | PortFast trunk | `spanning-tree portfast trunk` ke router |

## Static Routing

```
R1(config)#    ip route 0.0.0.0 0.0.0.0 203.0.113.2
R-ISP(config)# ip route 192.168.10.0 255.255.255.128 203.0.113.1
```

R-ISP cukup satu route: `192.168.10.0/25` mencakup seluruh subnet kantor (192.168.10.0 sampai .127).

![Routing table R-ISP](screnshoot/r-isp-routing-table.png)

## Pengujian

| Uji | Hasil |
|---|---|
| PC ke gateway sendiri dan antar-VLAN | Berhasil |
| PC ke 8.8.8.8 | Berhasil |
| R1 ke IP management SW1, SW2, SW3 | Berhasil |
| R1 ke 8.8.8.8 | Berhasil |
| Switch ke VLAN lain (uji `ip default-gateway`) | Berhasil |

![Ping R1 ke switch dan internet](screnshoot/r1-ping-switch-dan-internet.png)

### Uji Kegagalan & STP Toolkit

| Uji | Hasil |
|---|---|
| Shutdown SW1 Fa0/1 (link SW1 ke SW2) | SW2 memakai Fa0/2 (lewat SW3) sebagai root port baru. Konvergensi sekitar 50 detik: Max Age 20 detik + Listening 15 detik + Learning 15 detik |
| Switch liar dicolok ke port PC di SW3 | BPDU Guard membuat port **err-disabled**. Dipulihkan dengan mencabut switch, memasang kembali PC, lalu `shutdown` dan `no shutdown` |
| SW-TAMU diubah ke priority 0 | Root Guard membuat SW3 Fa0/20 **BKN (root inconsistent)**. Port kembali normal secara otomatis setelah priority SW-TAMU dikembalikan |

## Pelajaran dari Troubleshooting

- **STP berjalan per VLAN.** Switch yang tidak memiliki VLAN 30 tidak ikut topologi STP VLAN 30, sehingga jalur lewat switch tersebut tidak terlihat.
- **Root path cost seri** dimenangkan oleh bridge ID tetangga yang lebih kecil, jadi cost harus dibuat melebihi nilai seri.
- **BPDU Filter per interface membuat BPDU Guard tidak berfungsi**, karena BPDU dibuang sebelum sempat diperiksa.
- **Static route dengan next-hop yang tidak terjangkau** tidak masuk routing table, tanpa pesan error.
- **Switch layer 2 butuh `ip default-gateway`** agar bisa membalas host di luar VLAN management.

## Struktur Folder

```
├── config/          # running-config tiap perangkat
├── screnshoot/      # hasil pengujian
├── topology/        # gambar topologi
├── mini_lab.pkt     # file Cisco Packet Tracer
└── README.md
```

## Tools

- Cisco Packet Tracer 9.0
