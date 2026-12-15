# 02 – Trụ sở: switch truy cập
> Bộ hướng dẫn gồm 8 file, làm **đúng thứ tự 00 → 07**. Thông tin chung (IP, VLAN, mật khẩu, khối cấu hình chung) nằm ở file `00`.

- **Thiết bị:** ASW-A2, ASW-B1, ASW-B7, ASW-B10, DC-SW, DMZ-SW (xem các tiêu đề con bên dưới).
- **Cần có trước:** file `00` (mục 5 và khối chung 7.0).
- 💾 **Lưu cấu hình:** mỗi khối lệnh đã có `write memory` ở cuối. Nếu phải sửa hoặc dán thêm lệnh sau đó, **tự gõ lại `end` rồi `write memory` (hoặc `wr`)** trên thiết bị đó, nếu không cấu hình sẽ mất khi reload hoặc mở lại file.
- **Mục tiêu:** tạo VLAN, gán cổng, trunk lên core/dist, port-security, DHCP snooping.
- Trunk chỉ lên được khi phía core/dist (file `03`) cấu hình xong; lúc này cổng uplink có thể còn đèn cam/đỏ.


## Danh sách việc trong file này (đánh dấu khi xong)

| ☐ | Bước | Thiết bị | Vị trí trên sơ đồ | Cách mở |
|---|---|---|---|---|
| ☐ | 1 | **ASW-A2** | Vùng **xanh lá** (ACCESS A/B + WI-FI), switch **ngoài cùng bên trái** | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |
| ☐ | 2 | **ASW-B1** | Vùng **xanh lá**, switch **thứ hai từ trái** | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |
| ☐ | 3 | **ASW-B7** | Vùng **xanh lá**, switch **thứ ba từ trái** (giữa) | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |
| ☐ | 4 | **ASW-B10** | Vùng **xanh lá**, switch **ngoài cùng bên phải** | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |
| ☐ | 5 | **DC-SW** | Vùng **tím** (DATA CENTER), switch **trên cùng** của vùng | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |
| ☐ | 6 | **DMZ-SW** | Vùng **vàng** (DMZ), switch **bên dưới** WEB-DMZ | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |

---

### 7.3 Switch truy cập trụ sở

#### Bước 1 – ASW-A2

| | |
|---|---|
| **Vị trí trên sơ đồ** | Vùng **xanh lá** (ACCESS A/B + WI-FI), switch **ngoài cùng bên trái** |
| **Loại thiết bị** | Switch 2960-24TT |
| **Cách mở** | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |
| **Dây đang nối** | G0/1 → CORE-HQ-01 G1/0/3 · G0/2 → CORE-HQ-02 G1/0/3 · Fa0/1 PC-STAFF-A1 · Fa0/2 PRINTER-A2 · Fa0/5 PC-ADMIN · Fa0/10 LAP-A2 |
| **Việc cần làm** | Tạo VLAN, trunk lên 2 core, gán cổng người dùng/AP vào VLAN, port-security, DHCP snooping. |
| **Kiểm tra sau khi dán** | `show vlan brief` → Fa0/1, Fa0/2 ở VLAN 20; Fa0/5 ở VLAN 10; Fa0/10 ở VLAN 11; cổng thừa ở VLAN 999. Trunk (`show interfaces trunk`) chỉ lên sau khi làm file 03. |

```
enable
configure terminal
hostname ASW-A2
! --- Khoi cau hinh chung 7.0 ---
no ip domain-lookup
enable secret Yd@2026
username admin privilege 15 secret Admin@2026
ip domain-name yd.edu.vn
service password-encryption
banner motd # Thiet bi Truong Dai hoc Y - Chi nguoi duoc phep truy cap #
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
ip access-list standard MGMT-ONLY
 permit 10.10.10.0 0.0.0.255
 permit 10.10.13.0 0.0.0.255
 permit 10.20.10.0 0.0.0.255
line console 0
 login local
 logging synchronous
 exec-timeout 15 0
line vty 0 15
 login local
 transport input ssh
 access-class MGMT-ONLY in
 exec-timeout 15 0
logging host 10.10.100.11
ntp server 10.10.100.11
! --- het khoi chung ---
vlan 10
 name MGMT-NET
vlan 11
 name AP-MGMT-A
vlan 20
 name STAFF-A
vlan 998
 name NATIVE
vlan 999
 name BLACKHOLE
spanning-tree mode rapid-pvst
ip dhcp snooping
ip dhcp snooping vlan 11,20
no ip dhcp snooping information option
!
interface range g0/1-2
 description Uplink toi CORE-HQ-01/02
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,11,20
 ip dhcp snooping trust
 no shutdown
!
interface range fa0/1-2
 description PC/May in VLAN 20
 switchport mode access
 switchport access vlan 20
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation restrict
 switchport port-security mac-address sticky
 spanning-tree portfast
 spanning-tree bpduguard enable
 ip dhcp snooping limit rate 15
!
interface fa0/5
 description PC-ADMIN VLAN 10
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface fa0/10
 description LAP-A2 VLAN 11
 switchport mode access
 switchport access vlan 11
 spanning-tree portfast
!
interface range fa0/3-4, fa0/6-9, fa0/11-24
 switchport mode access
 switchport access vlan 999
 shutdown
!
interface vlan 10
 ip address 10.10.10.21 255.255.255.0
 no shutdown
ip default-gateway 10.10.10.1
end
write memory
```

#### Bước 2 – ASW-B1

| | |
|---|---|
| **Vị trí trên sơ đồ** | Vùng **xanh lá**, switch **thứ hai từ trái** |
| **Loại thiết bị** | Switch 2960-24TT |
| **Cách mở** | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |
| **Dây đang nối** | G0/1 → DIST-B-01 G1/0/3 · G0/2 → DIST-B-02 G1/0/3 · Fa0/1 PC-GV-B1 · Fa0/10 LAP-B1 |
| **Việc cần làm** | Tạo VLAN, trunk lên 2 DIST, gán cổng. |
| **Kiểm tra sau khi dán** | `show vlan brief` → Fa0/1 ở VLAN 21; Fa0/10 ở VLAN 12. |

```
enable
configure terminal
hostname ASW-B1
! --- Khoi cau hinh chung 7.0 ---
no ip domain-lookup
enable secret Yd@2026
username admin privilege 15 secret Admin@2026
ip domain-name yd.edu.vn
service password-encryption
banner motd # Thiet bi Truong Dai hoc Y - Chi nguoi duoc phep truy cap #
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
ip access-list standard MGMT-ONLY
 permit 10.10.10.0 0.0.0.255
 permit 10.10.13.0 0.0.0.255
 permit 10.20.10.0 0.0.0.255
line console 0
 login local
 logging synchronous
 exec-timeout 15 0
line vty 0 15
 login local
 transport input ssh
 access-class MGMT-ONLY in
 exec-timeout 15 0
logging host 10.10.100.11
ntp server 10.10.100.11
! --- het khoi chung ---
vlan 12
 name AP-MGMT-B
vlan 13
 name MGMT-B
vlan 21
 name STAFF-B
vlan 998
 name NATIVE
vlan 999
 name BLACKHOLE
spanning-tree mode rapid-pvst
ip dhcp snooping
ip dhcp snooping vlan 12,21
no ip dhcp snooping information option
!
interface range g0/1-2
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 12,13,21
 ip dhcp snooping trust
 no shutdown
!
interface fa0/1
 description PC giang vien VLAN 21
 switchport mode access
 switchport access vlan 21
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation restrict
 switchport port-security mac-address sticky
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface fa0/10
 description LAP-B1 VLAN 12
 switchport mode access
 switchport access vlan 12
 spanning-tree portfast
!
interface range fa0/2-9, fa0/11-24
 switchport mode access
 switchport access vlan 999
 shutdown
!
interface vlan 13
 ip address 10.10.13.21 255.255.255.0
 no shutdown
ip default-gateway 10.10.13.1
end
write memory
```

#### Bước 3 – ASW-B7

| | |
|---|---|
| **Vị trí trên sơ đồ** | Vùng **xanh lá**, switch **thứ ba từ trái** (giữa) |
| **Loại thiết bị** | Switch 2960-24TT |
| **Cách mở** | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |
| **Dây đang nối** | G0/1 → DIST-B-01 G1/0/4 · G0/2 → DIST-B-02 G1/0/4 · Fa0/1 PC-LAB-1 · Fa0/2 PC-LAB-2 |
| **Việc cần làm** | Tạo VLAN, trunk lên 2 DIST, gán cổng. |
| **Kiểm tra sau khi dán** | `show vlan brief` → Fa0/1, Fa0/2 ở VLAN 31. |

```
enable
configure terminal
hostname ASW-B7
! --- Khoi cau hinh chung 7.0 ---
no ip domain-lookup
enable secret Yd@2026
username admin privilege 15 secret Admin@2026
ip domain-name yd.edu.vn
service password-encryption
banner motd # Thiet bi Truong Dai hoc Y - Chi nguoi duoc phep truy cap #
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
ip access-list standard MGMT-ONLY
 permit 10.10.10.0 0.0.0.255
 permit 10.10.13.0 0.0.0.255
 permit 10.20.10.0 0.0.0.255
line console 0
 login local
 logging synchronous
 exec-timeout 15 0
line vty 0 15
 login local
 transport input ssh
 access-class MGMT-ONLY in
 exec-timeout 15 0
logging host 10.10.100.11
ntp server 10.10.100.11
! --- het khoi chung ---
vlan 13
 name MGMT-B
vlan 31
 name LAB-F7
vlan 998
 name NATIVE
vlan 999
 name BLACKHOLE
spanning-tree mode rapid-pvst
ip dhcp snooping
ip dhcp snooping vlan 31
no ip dhcp snooping information option
!
interface range g0/1-2
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 13,31
 ip dhcp snooping trust
 no shutdown
!
interface range fa0/1-2
 description PC phong thuc hanh VLAN 31
 switchport mode access
 switchport access vlan 31
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation restrict
 switchport port-security mac-address sticky
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface range fa0/3-24
 switchport mode access
 switchport access vlan 999
 shutdown
!
interface vlan 13
 ip address 10.10.13.22 255.255.255.0
 no shutdown
ip default-gateway 10.10.13.1
end
write memory
```

#### Bước 4 – ASW-B10

| | |
|---|---|
| **Vị trí trên sơ đồ** | Vùng **xanh lá**, switch **ngoài cùng bên phải** |
| **Loại thiết bị** | Switch 2960-24TT |
| **Cách mở** | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |
| **Dây đang nối** | G0/1 → DIST-B-01 G1/0/5 · G0/2 → DIST-B-02 G1/0/5 · Fa0/1 PC-LIB |
| **Việc cần làm** | Tạo VLAN, trunk lên 2 DIST, gán cổng. |
| **Kiểm tra sau khi dán** | `show vlan brief` → Fa0/1 ở VLAN 40. |

```
enable
configure terminal
hostname ASW-B10
! --- Khoi cau hinh chung 7.0 ---
no ip domain-lookup
enable secret Yd@2026
username admin privilege 15 secret Admin@2026
ip domain-name yd.edu.vn
service password-encryption
banner motd # Thiet bi Truong Dai hoc Y - Chi nguoi duoc phep truy cap #
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
ip access-list standard MGMT-ONLY
 permit 10.10.10.0 0.0.0.255
 permit 10.10.13.0 0.0.0.255
 permit 10.20.10.0 0.0.0.255
line console 0
 login local
 logging synchronous
 exec-timeout 15 0
line vty 0 15
 login local
 transport input ssh
 access-class MGMT-ONLY in
 exec-timeout 15 0
logging host 10.10.100.11
ntp server 10.10.100.11
! --- het khoi chung ---
vlan 13
 name MGMT-B
vlan 40
 name LIBRARY
vlan 998
 name NATIVE
vlan 999
 name BLACKHOLE
spanning-tree mode rapid-pvst
ip dhcp snooping
ip dhcp snooping vlan 40
no ip dhcp snooping information option
!
interface range g0/1-2
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 13,40
 ip dhcp snooping trust
 no shutdown
!
interface fa0/1
 description PC tra cuu thu vien VLAN 40
 switchport mode access
 switchport access vlan 40
 switchport port-security
 switchport port-security violation restrict
 switchport port-security mac-address sticky
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface range fa0/2-24
 switchport mode access
 switchport access vlan 999
 shutdown
!
interface vlan 13
 ip address 10.10.13.23 255.255.255.0
 no shutdown
ip default-gateway 10.10.13.1
end
write memory
```

#### Bước 5 – DC-SW

| | |
|---|---|
| **Vị trí trên sơ đồ** | Vùng **tím** (DATA CENTER), switch **trên cùng** của vùng |
| **Loại thiết bị** | Switch 2960-24TT |
| **Cách mở** | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |
| **Dây đang nối** | G0/1 → ASA G1/4 · G0/2 → ASA G1/5 · Fa0/24 → ASA G1/7 · Fa0/1 SRV-CORE · Fa0/11 SRV-LMS · Fa0/12 SRV-QL · Fa0/21 PC-RESEARCH |
| **Việc cần làm** | Tạo VLAN theo từng máy chủ, gán cổng, đặt IP quản lý (SVI VLAN 100). |
| **Kiểm tra sau khi dán** | `show vlan brief` → mỗi cổng máy chủ đúng VLAN theo khối lệnh. |

```
enable
configure terminal
hostname DC-SW
! --- Khoi cau hinh chung 7.0 ---
no ip domain-lookup
enable secret Yd@2026
username admin privilege 15 secret Admin@2026
ip domain-name yd.edu.vn
service password-encryption
banner motd # Thiet bi Truong Dai hoc Y - Chi nguoi duoc phep truy cap #
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
ip access-list standard MGMT-ONLY
 permit 10.10.10.0 0.0.0.255
 permit 10.10.13.0 0.0.0.255
 permit 10.20.10.0 0.0.0.255
line console 0
 login local
 logging synchronous
 exec-timeout 15 0
line vty 0 15
 login local
 transport input ssh
 access-class MGMT-ONLY in
 exec-timeout 15 0
logging host 10.10.100.11
ntp server 10.10.100.11
! --- het khoi chung ---
vlan 100
 name SRV-CORE
vlan 110
 name SRV-APP
vlan 120
 name RESEARCH
vlan 999
 name BLACKHOLE
interface g0/1
 description Toi ASA G1/4 (srv-core)
 switchport mode access
 switchport access vlan 100
interface g0/2
 description Toi ASA G1/5 (srv-app)
 switchport mode access
 switchport access vlan 110
interface fa0/24
 description Toi ASA G1/7 (research)
 switchport mode access
 switchport access vlan 120
interface fa0/1
 description SRV-CORE
 switchport mode access
 switchport access vlan 100
 spanning-tree portfast
interface range fa0/11-12
 description SRV-LMS, SRV-QL
 switchport mode access
 switchport access vlan 110
 spanning-tree portfast
interface fa0/21
 description PC-RESEARCH
 switchport mode access
 switchport access vlan 120
 spanning-tree portfast
interface range fa0/2-10, fa0/13-20, fa0/22-23
 switchport mode access
 switchport access vlan 999
 shutdown
interface vlan 100
 ip address 10.10.100.5 255.255.255.0
 no shutdown
ip default-gateway 10.10.100.1
end
write memory
```

> Lưu ý: SSH tới DC-SW từ PC-ADMIN phải đi qua ASA (inside → srv-core, được phép theo security level).

#### Bước 6 – DMZ-SW

| | |
|---|---|
| **Vị trí trên sơ đồ** | Vùng **vàng** (DMZ), switch **bên dưới** WEB-DMZ |
| **Loại thiết bị** | Switch 2960-24TT |
| **Cách mở** | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |
| **Dây đang nối** | Fa0/24 → ASA G1/6 · Fa0/1 WEB-DMZ |
| **Việc cần làm** | Chỉ đặt tên và dán khối chung (mọi cổng để VLAN 1, không tạo VLAN). |
| **Kiểm tra sau khi dán** | `show running-config | include hostname` → `hostname DMZ-SW`. |

```
enable
configure terminal
hostname DMZ-SW
! --- Khoi cau hinh chung 7.0 ---
no ip domain-lookup
enable secret Yd@2026
username admin privilege 15 secret Admin@2026
ip domain-name yd.edu.vn
service password-encryption
banner motd # Thiet bi Truong Dai hoc Y - Chi nguoi duoc phep truy cap #
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
ip access-list standard MGMT-ONLY
 permit 10.10.10.0 0.0.0.255
 permit 10.10.13.0 0.0.0.255
 permit 10.20.10.0 0.0.0.255
line console 0
 login local
 logging synchronous
 exec-timeout 15 0
line vty 0 15
 login local
 transport input ssh
 access-class MGMT-ONLY in
 exec-timeout 15 0
logging host 10.10.100.11
ntp server 10.10.100.11
! --- het khoi chung ---
end
write memory
```

---

## Kiểm tra nhanh trước khi sang bước tiếp

- `show vlan brief` trên ASW-A2, ASW-B7: cổng đúng VLAN (Fa0/1 → 20, …), cổng thừa ở VLAN 999.
- `show running-config | include hostname` đúng tên từng switch.
- `show port-security` có cổng được bật.

**Bước tiếp theo:** `03_TruSo_Core_Dist.md`.
