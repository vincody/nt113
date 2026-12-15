# 03 – Trụ sở: lõi (core) và phân phối (distribution)
> Bộ hướng dẫn gồm 8 file, làm **đúng thứ tự 00 → 07**. Thông tin chung (IP, VLAN, mật khẩu, khối cấu hình chung) nằm ở file `00`.

- **Thiết bị:** CORE-HQ-01, CORE-HQ-02, DIST-B-01, DIST-B-02.
- **Cần có trước:** file `02`.
- 💾 **Lưu cấu hình:** mỗi khối lệnh đã có `write memory` ở cuối. Nếu phải sửa hoặc dán thêm lệnh sau đó, **tự gõ lại `end` rồi `write memory` (hoặc `wr`)** trên thiết bị đó, nếu không cấu hình sẽ mất khi reload hoặc mở lại file.
- **Mục tiêu:** VLAN, trunk, EtherChannel Po1 giữa 2 core và giữa 2 dist; HSRP; OSPF; DHCP relay.
- **Thứ tự trong file:** CORE-HQ-01 → CORE-HQ-02 → DIST-B-01 → DIST-B-02. Khi mới dán xong core, một số liên kết với ASA và dist chưa lên; sau khi làm đủ cả 4 thiết bị mới hội tụ.


## Danh sách việc trong file này (đánh dấu khi xong)

| ☐ | Bước | Thiết bị | Vị trí trên sơ đồ | Cách mở |
|---|---|---|---|---|
| ☐ | 1 | **CORE-HQ-01** | Vùng **xanh dương** (CORE / DISTRIBUTION HQ), switch **trên cùng, bên trái**; WLC-HQ nằm ngay bên trái nó | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |
| ☐ | 2 | **CORE-HQ-02** | Vùng **xanh dương**, switch **trên cùng, bên phải** | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |
| ☐ | 3 | **DIST-B-01** | Vùng **xanh dương**, switch **giữa-trái** (phía dưới hai CORE) | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |
| ☐ | 4 | **DIST-B-02** | Vùng **xanh dương**, switch **giữa-phải** (cạnh DIST-B-01) | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |

---

### Bước 1 – CORE-HQ-01

| | |
|---|---|
| **Vị trí trên sơ đồ** | Vùng **xanh dương** (CORE / DISTRIBUTION HQ), switch **trên cùng, bên trái**; WLC-HQ nằm ngay bên trái nó |
| **Loại thiết bị** | Switch L3 3650-24PS |
| **Cách mở** | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |
| **Dây đang nối** | G1/0/21–22 ⇄ CORE-HQ-02 (Po1) · G1/0/1 → DIST-B-01 · G1/0/2 → DIST-B-02 · G1/0/3 → ASW-A2 · G1/0/4 → WLC-HQ · G1/0/5 → GW-GUEST-HQ · G1/0/24 → ASA G1/2 |
| **Việc cần làm** | VLAN, SVI + HSRP, Po1, trunk, liên kết L3 tới DIST, OSPF, DHCP relay, tracking default route. |
| **Kiểm tra sau khi dán** | Chưa kiểm tra riêng được: cần làm xong cả 4 thiết bị trong file này. Tối thiểu: `show ip interface brief` không báo lỗi cú pháp, `show vlan brief` có VLAN 10, 11, 20, 50, 60, 998, 999. |

```
enable
configure terminal
hostname CORE-HQ-01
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
ip routing
spanning-tree mode rapid-pvst
!
vlan 10
 name MGMT-NET
vlan 11
 name AP-MGMT-A
vlan 20
 name STAFF-A
vlan 50
 name WIFI-STAFF
vlan 60
 name WIFI-STUDENT
vlan 90
 name GUEST
vlan 998
 name NATIVE
vlan 999
 name BLACKHOLE
!
! Root STP trung voi HSRP active
spanning-tree vlan 10,20,50 root primary
spanning-tree vlan 11,60 root secondary
!
! ---- EtherChannel toi CORE-HQ-02 ----
interface range g1/0/21-22
 description Po1 toi CORE-HQ-02
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,11,20,50,60
 channel-group 1 mode active
 no shutdown
interface port-channel 1
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,11,20,50,60
!
! ---- Lien ket L3 toi DIST-B ----
interface g1/0/1
 description L3 toi DIST-B-01 G1/0/1
 no switchport
 ip address 10.255.0.1 255.255.255.252
 no shutdown
interface g1/0/2
 description L3 toi DIST-B-02 G1/0/2
 no switchport
 ip address 10.255.0.5 255.255.255.252
 no shutdown
!
! ---- Truy cap toa A, WLC, guest ----
interface g1/0/3
 description Trunk toi ASW-A2 G0/1
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,11,20
 no shutdown
interface g1/0/4
 description Trunk toi WLC-HQ
 switchport mode trunk
 switchport trunk native vlan 11
 switchport trunk allowed vlan 11,50,60,90
 no shutdown
interface g1/0/5
 description Toi GW-GUEST-HQ (chi L2 VLAN 90)
 switchport mode access
 switchport access vlan 90
 spanning-tree portfast
 no shutdown
!
! ---- Lien ket toi ASA inside1 ----
interface g1/0/24
 description L3 toi ASA-HQ G1/2 inside1
 no switchport
 ip address 10.255.0.18 255.255.255.252
 no shutdown
!
interface range g1/0/6-20, g1/0/23
 switchport mode access
 switchport access vlan 999
 shutdown
!
interface loopback 0
 ip address 10.255.255.1 255.255.255.255
!
track 1 interface g1/0/24 line-protocol
!
! ---- SVI + HSRP ----
interface vlan 10
 description MGMT-NET
 ip address 10.10.10.2 255.255.255.0
 standby version 2
 standby 10 ip 10.10.10.1
 standby 10 priority 110
 standby 10 preempt
 standby 10 track 1 decrement 20
 no shutdown
interface vlan 11
 description AP-MGMT-A
 ip address 10.10.11.2 255.255.255.0
 ip helper-address 10.10.100.11
 standby version 2
 standby 11 ip 10.10.11.1
 standby 11 priority 100
 standby 11 preempt
 no shutdown
interface vlan 20
 description STAFF-A
 ip address 10.10.20.2 255.255.255.0
 ip helper-address 10.10.100.11
 standby version 2
 standby 20 ip 10.10.20.1
 standby 20 priority 110
 standby 20 preempt
 standby 20 track 1 decrement 20
 no shutdown
interface vlan 50
 description WIFI-STAFF
 ip address 10.10.56.2 255.255.252.0
 ip helper-address 10.10.100.11
 standby version 2
 standby 50 ip 10.10.56.1
 standby 50 priority 110
 standby 50 preempt
 standby 50 track 1 decrement 20
 no shutdown
interface vlan 60
 description WIFI-STUDENT
 ip address 10.10.64.2 255.255.240.0
 ip helper-address 10.10.100.11
 standby version 2
 standby 60 ip 10.10.64.1
 standby 60 priority 100
 standby 60 preempt
 no shutdown
!
! ---- Dinh tuyen ----
ip route 0.0.0.0 0.0.0.0 10.255.0.17
router ospf 1
 router-id 10.255.255.1
 passive-interface default
 no passive-interface g1/0/1
 no passive-interface g1/0/2
 no passive-interface vlan 10
 network 10.10.0.0 0.0.255.255 area 0
 network 10.255.0.0 0.0.0.255 area 0
 network 10.255.255.1 0.0.0.0 area 0
 default-information originate metric 10 metric-type 1
end
write memory
```

### Bước 2 – CORE-HQ-02

| | |
|---|---|
| **Vị trí trên sơ đồ** | Vùng **xanh dương**, switch **trên cùng, bên phải** |
| **Loại thiết bị** | Switch L3 3650-24PS |
| **Cách mở** | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |
| **Dây đang nối** | G1/0/21–22 ⇄ CORE-HQ-01 (Po1) · G1/0/1 → DIST-B-02 · G1/0/2 → DIST-B-01 · G1/0/3 → ASW-A2 · G1/0/24 → ASA G1/3 |
| **Việc cần làm** | Giống CORE-HQ-01 nhưng IP/priority khác; có default route AD 250 qua inside2. |
| **Kiểm tra sau khi dán** | `show etherchannel summary` → `Po1(SU)`, 2 cổng cờ `(P)`. |

Giống CORE-HQ-01, chỉ khác các điểm sau (dán toàn bộ khối):

```
enable
configure terminal
hostname CORE-HQ-02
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
ip routing
spanning-tree mode rapid-pvst
vlan 10
 name MGMT-NET
vlan 11
 name AP-MGMT-A
vlan 20
 name STAFF-A
vlan 50
 name WIFI-STAFF
vlan 60
 name WIFI-STUDENT
vlan 998
 name NATIVE
vlan 999
 name BLACKHOLE
spanning-tree vlan 11,60 root primary
spanning-tree vlan 10,20,50 root secondary
!
interface range g1/0/21-22
 description Po1 toi CORE-HQ-01
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,11,20,50,60
 channel-group 1 mode active
 no shutdown
interface port-channel 1
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,11,20,50,60
!
interface g1/0/1
 description L3 toi DIST-B-02 G1/0/1
 no switchport
 ip address 10.255.0.13 255.255.255.252
 no shutdown
interface g1/0/2
 description L3 toi DIST-B-01 G1/0/2
 no switchport
 ip address 10.255.0.9 255.255.255.252
 no shutdown
interface g1/0/3
 description Trunk toi ASW-A2 G0/2
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,11,20
 no shutdown
interface g1/0/24
 description L3 toi ASA-HQ G1/3 inside2
 no switchport
 ip address 10.255.0.22 255.255.255.252
 no shutdown
interface range g1/0/4-20, g1/0/23
 switchport mode access
 switchport access vlan 999
 shutdown
!
interface loopback 0
 ip address 10.255.255.2 255.255.255.255
track 1 interface g1/0/24 line-protocol
!
interface vlan 10
 ip address 10.10.10.3 255.255.255.0
 standby version 2
 standby 10 ip 10.10.10.1
 standby 10 priority 100
 standby 10 preempt
 no shutdown
interface vlan 11
 ip address 10.10.11.3 255.255.255.0
 ip helper-address 10.10.100.11
 standby version 2
 standby 11 ip 10.10.11.1
 standby 11 priority 110
 standby 11 preempt
 standby 11 track 1 decrement 20
 no shutdown
interface vlan 20
 ip address 10.10.20.3 255.255.255.0
 ip helper-address 10.10.100.11
 standby version 2
 standby 20 ip 10.10.20.1
 standby 20 priority 100
 standby 20 preempt
 no shutdown
interface vlan 50
 ip address 10.10.56.3 255.255.252.0
 ip helper-address 10.10.100.11
 standby version 2
 standby 50 ip 10.10.56.1
 standby 50 priority 100
 standby 50 preempt
 no shutdown
interface vlan 60
 ip address 10.10.64.3 255.255.240.0
 ip helper-address 10.10.100.11
 standby version 2
 standby 60 ip 10.10.64.1
 standby 60 priority 110
 standby 60 preempt
 standby 60 track 1 decrement 20
 no shutdown
!
! Default route du phong (AD 250): chi dung khi mat default OSPF tu CORE-HQ-01
ip route 0.0.0.0 0.0.0.0 10.255.0.21 250
router ospf 1
 router-id 10.255.255.2
 passive-interface default
 no passive-interface g1/0/1
 no passive-interface g1/0/2
 no passive-interface vlan 10
 network 10.10.0.0 0.0.255.255 area 0
 network 10.255.0.0 0.0.0.255 area 0
 network 10.255.255.2 0.0.0.0 area 0
 default-information originate metric 50 metric-type 1
end
write memory
```

> **Vì sao dùng AD 250 và metric khác nhau?** ASA là tường lửa có trạng thái (stateful): nếu gói đi vào qua inside2 mà gói trả về đi ra inside1 thì ASA sẽ chặn. Vì vậy chỉ CORE-HQ-01 là đường chính ra ASA; CORE-HQ-02 chỉ quảng bá default route khi CORE-HQ-01 hoặc liên kết inside1 bị lỗi (lúc đó route OSPF từ CORE-01 biến mất, static AD 250 được dùng và được quảng bá).

### Bước 3 – DIST-B-01

| | |
|---|---|
| **Vị trí trên sơ đồ** | Vùng **xanh dương**, switch **giữa-trái** (phía dưới hai CORE) |
| **Loại thiết bị** | Switch L3 3650-24PS |
| **Cách mở** | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |
| **Dây đang nối** | G1/0/1 ← CORE-HQ-01 · G1/0/2 ← CORE-HQ-02 · G1/0/21–22 ⇄ DIST-B-02 (Po1) · G1/0/3 → ASW-B1 · G1/0/4 → ASW-B7 · G1/0/5 → ASW-B10 |
| **Việc cần làm** | VLAN tòa B, SVI + HSRP, Po1, liên kết L3 lên 2 core, OSPF, DHCP relay. |
| **Kiểm tra sau khi dán** | `show ip ospf neighbor` → có neighbor `FULL` (CORE-HQ-01, CORE-HQ-02). |

```
enable
configure terminal
hostname DIST-B-01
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
ip routing
spanning-tree mode rapid-pvst
vlan 12
 name AP-MGMT-B
vlan 13
 name MGMT-B
vlan 21
 name STAFF-B
vlan 31
 name LAB-F7
vlan 40
 name LIBRARY
vlan 998
 name NATIVE
vlan 999
 name BLACKHOLE
spanning-tree vlan 13,21,31 root primary
spanning-tree vlan 12,40 root secondary
!
interface range g1/0/21-22
 description Po1 toi DIST-B-02
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 12,13,21,31,40
 channel-group 1 mode active
 no shutdown
interface port-channel 1
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 12,13,21,31,40
!
interface g1/0/1
 description L3 toi CORE-HQ-01 G1/0/1
 no switchport
 ip address 10.255.0.2 255.255.255.252
 no shutdown
interface g1/0/2
 description L3 toi CORE-HQ-02 G1/0/2
 no switchport
 ip address 10.255.0.10 255.255.255.252
 no shutdown
!
interface g1/0/3
 description Trunk toi ASW-B1
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 12,13,21
 no shutdown
interface g1/0/4
 description Trunk toi ASW-B7
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 13,31
 no shutdown
interface g1/0/5
 description Trunk toi ASW-B10
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 13,40
 no shutdown
interface range g1/0/6-20, g1/0/23-24
 switchport mode access
 switchport access vlan 999
 shutdown
!
interface loopback 0
 ip address 10.255.255.3 255.255.255.255
track 1 interface g1/0/1 line-protocol
!
interface vlan 12
 ip address 10.10.12.2 255.255.255.0
 ip helper-address 10.10.100.11
 standby version 2
 standby 12 ip 10.10.12.1
 standby 12 priority 100
 standby 12 preempt
 no shutdown
interface vlan 13
 ip address 10.10.13.2 255.255.255.0
 standby version 2
 standby 13 ip 10.10.13.1
 standby 13 priority 110
 standby 13 preempt
 standby 13 track 1 decrement 20
 no shutdown
interface vlan 21
 ip address 10.10.21.2 255.255.255.0
 ip helper-address 10.10.100.11
 standby version 2
 standby 21 ip 10.10.21.1
 standby 21 priority 110
 standby 21 preempt
 standby 21 track 1 decrement 20
 no shutdown
interface vlan 31
 ip address 10.10.32.2 255.255.254.0
 ip helper-address 10.10.100.11
 standby version 2
 standby 31 ip 10.10.32.1
 standby 31 priority 110
 standby 31 preempt
 standby 31 track 1 decrement 20
 no shutdown
interface vlan 40
 ip address 10.10.40.2 255.255.255.0
 ip helper-address 10.10.100.11
 standby version 2
 standby 40 ip 10.10.40.1
 standby 40 priority 100
 standby 40 preempt
 no shutdown
!
router ospf 1
 router-id 10.255.255.3
 passive-interface default
 no passive-interface g1/0/1
 no passive-interface g1/0/2
 no passive-interface vlan 13
 network 10.10.0.0 0.0.255.255 area 0
 network 10.255.0.0 0.0.0.255 area 0
 network 10.255.255.3 0.0.0.0 area 0
end
write memory
```

### Bước 4 – DIST-B-02

| | |
|---|---|
| **Vị trí trên sơ đồ** | Vùng **xanh dương**, switch **giữa-phải** (cạnh DIST-B-01) |
| **Loại thiết bị** | Switch L3 3650-24PS |
| **Cách mở** | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |
| **Dây đang nối** | G1/0/1 ← CORE-HQ-02 · G1/0/2 ← CORE-HQ-01 · G1/0/21–22 ⇄ DIST-B-01 (Po1) · G1/0/3 → ASW-B1 · G1/0/4 → ASW-B7 · G1/0/5 → ASW-B10 |
| **Việc cần làm** | Giống DIST-B-01 nhưng IP/priority khác. |
| **Kiểm tra sau khi dán** | Sau khi xong cả 4 switch: `show standby brief` (CORE-01 Active VLAN 10, 20, 50; CORE-02 Active 11, 60; DIST-01 Active 13, 21, 31; DIST-02 Active 12, 40) và `show ip ospf neighbor` trên CORE-HQ-01 → 3 neighbor `FULL`. |

```
enable
configure terminal
hostname DIST-B-02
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
ip routing
spanning-tree mode rapid-pvst
vlan 12
 name AP-MGMT-B
vlan 13
 name MGMT-B
vlan 21
 name STAFF-B
vlan 31
 name LAB-F7
vlan 40
 name LIBRARY
vlan 998
 name NATIVE
vlan 999
 name BLACKHOLE
spanning-tree vlan 12,40 root primary
spanning-tree vlan 13,21,31 root secondary
!
interface range g1/0/21-22
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 12,13,21,31,40
 channel-group 1 mode active
 no shutdown
interface port-channel 1
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 12,13,21,31,40
!
interface g1/0/1
 description L3 toi CORE-HQ-02 G1/0/1
 no switchport
 ip address 10.255.0.14 255.255.255.252
 no shutdown
interface g1/0/2
 description L3 toi CORE-HQ-01 G1/0/2
 no switchport
 ip address 10.255.0.6 255.255.255.252
 no shutdown
interface g1/0/3
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 12,13,21
 no shutdown
interface g1/0/4
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 13,31
 no shutdown
interface g1/0/5
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 13,40
 no shutdown
interface range g1/0/6-20, g1/0/23-24
 switchport mode access
 switchport access vlan 999
 shutdown
!
interface loopback 0
 ip address 10.255.255.4 255.255.255.255
track 1 interface g1/0/1 line-protocol
!
interface vlan 12
 ip address 10.10.12.3 255.255.255.0
 ip helper-address 10.10.100.11
 standby version 2
 standby 12 ip 10.10.12.1
 standby 12 priority 110
 standby 12 preempt
 standby 12 track 1 decrement 20
 no shutdown
interface vlan 13
 ip address 10.10.13.3 255.255.255.0
 standby version 2
 standby 13 ip 10.10.13.1
 standby 13 preempt
 no shutdown
interface vlan 21
 ip address 10.10.21.3 255.255.255.0
 ip helper-address 10.10.100.11
 standby version 2
 standby 21 ip 10.10.21.1
 standby 21 preempt
 no shutdown
interface vlan 31
 ip address 10.10.32.3 255.255.254.0
 ip helper-address 10.10.100.11
 standby version 2
 standby 31 ip 10.10.32.1
 standby 31 preempt
 no shutdown
interface vlan 40
 ip address 10.10.40.3 255.255.255.0
 ip helper-address 10.10.100.11
 standby version 2
 standby 40 ip 10.10.40.1
 standby 40 priority 110
 standby 40 preempt
 standby 40 track 1 decrement 20
 no shutdown
!
router ospf 1
 router-id 10.255.255.4
 passive-interface default
 no passive-interface g1/0/1
 no passive-interface g1/0/2
 no passive-interface vlan 13
 network 10.10.0.0 0.0.255.255 area 0
 network 10.255.0.0 0.0.0.255 area 0
 network 10.255.255.4 0.0.0.0 area 0
end
write memory
```

---

## Kiểm tra nhanh trước khi sang bước tiếp

- `show etherchannel summary` trên CORE-HQ-01, DIST-B-01: `Po1(SU)`, hai cổng cờ `(P)`.
- `show standby brief`: CORE-01 Active cho VLAN 10, 20, 50; CORE-02 Active cho 11, 60; DIST-01 Active cho 13, 21, 31; DIST-02 Active cho 12, 40.
- `show ip ospf neighbor` trên CORE-HQ-01: 3 neighbor `FULL`.
- `show interfaces trunk` trên CORE-HQ-01: Po1, G1/0/3, G1/0/4 trunking.

**Bước tiếp theo:** `04_TruSo_Bien_ASA_EDGE.md`.
