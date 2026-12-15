# 06 – Chi nhánh Hà Nội
> Bộ hướng dẫn gồm 8 file, làm **đúng thứ tự 00 → 07**. Thông tin chung (IP, VLAN, mật khẩu, khối cấu hình chung) nằm ở file `00`.

- **Thiết bị:** EDGE-HN, CORE-HN-01, CORE-HN-02, ASW-HN1, ASW-HN2, ASW-HN4, SRV-SW-HN, SRV-HN, EXAM-SRV, AP-HN, PC-HN-STAFF, PC-EXAM-1/2, LAPTOP-HN.
- **Cần có trước:** file `01` (ISP) và `04` (EDGE-HQ, đầu bên kia của IPsec).
- 💾 **Lưu cấu hình:** mỗi khối lệnh đã có `write memory` ở cuối. Nếu phải sửa hoặc dán thêm lệnh sau đó, **tự gõ lại `end` rồi `write memory` (hoặc `wr`)** trên thiết bị đó, nếu không cấu hình sẽ mất khi reload hoặc mở lại file.
- ⚠️ **LAPTOP-HN chưa có card Wi-Fi:** phải lắp WPC300N trước khi làm bước cuối (xem khung cảnh báo ở Bước 8).
- **Thứ tự:** EDGE-HN (7.12) → CORE-HN-01 (7.13) → CORE-HN-02 (7.14) → switch truy cập (7.15) → server/PC/AP (8.6).
- Phần license securityk9 (mục 7.4 ở file `04`) cũng phải làm cho EDGE-HN.


## Danh sách việc trong file này (đánh dấu khi xong)

| ☐ | Bước | Thiết bị | Vị trí trên sơ đồ | Cách mở |
|---|---|---|---|---|
| ☐ | 1 | **EDGE-HN** | Vùng **hồng** (HANOI BRANCH), router **trên cùng** | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |
| ☐ | 2 | **CORE-HN-01** | Vùng **hồng**, switch **trái** ở hàng thứ hai | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |
| ☐ | 3 | **CORE-HN-02** | Vùng **hồng**, switch **phải** ở hàng thứ hai | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |
| ☐ | 4 | **ASW-HN1** | Vùng **hồng**, hàng dưới, switch **ngoài cùng bên trái** | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |
| ☐ | 5 | **ASW-HN2** | Vùng **hồng**, hàng dưới, switch **thứ hai từ trái** | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |
| ☐ | 6 | **ASW-HN4** | Vùng **hồng**, hàng dưới, switch **thứ ba từ trái** (trên AP-HN) | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |
| ☐ | 7 | **SRV-SW-HN** | Vùng **hồng**, hàng dưới, switch **ngoài cùng bên phải** | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |
| ☐ | 8 | **Server, AP và PC chi nhánh** | Vùng **hồng**, hàng dưới cùng: SRV-HN và EXAM-SRV (phải), PC-HN-STAFF (trái), PC-EXAM-1/2 (giữa-trái), AP-HN và LAPTOP-HN (giữa) | Server/PC: click → **Desktop / Services**. AP-HN: click → tab **Config → Port 1** |

---

### Bước 1 – EDGE-HN

| | |
|---|---|
| **Vị trí trên sơ đồ** | Vùng **hồng** (HANOI BRANCH), router **trên cùng** |
| **Loại thiết bị** | Router 2911 |
| **Cách mở** | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |
| **Dây đang nối** | G0/0 ← ISP1 G0/1 · G0/1 ← ISP2 G0/1 · G0/2 → CORE-HN-01 G1/0/24 |
| **Việc cần làm** | Bật license securityk9 (mục 7.4 ở file 04) trước, rồi IP, định tuyến, NAT, IP SLA, IPsec (đầu Hà Nội). |
| **Kiểm tra sau khi dán** | `show ip interface brief` → G0/0, G0/1, G0/2 `up/up`. `ping 192.0.2.1` (ISP1) thành công. |

```
enable
configure terminal
hostname EDGE-HN
! --- Khoi cau hinh chung 7.0 (HN) ---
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
logging host 10.20.100.11
ntp server 10.20.100.11
! --- het khoi chung ---
interface g0/0
 description ISP1 - 500 Mbps
 ip address 192.0.2.2 255.255.255.252
 ip nat outside
 no shutdown
interface g0/1
 description ISP2 - 500 Mbps
 ip address 192.0.2.6 255.255.255.252
 ip nat outside
 no shutdown
interface g0/2
 description Toi CORE-HN-01
 ip address 10.255.2.1 255.255.255.252
 ip nat inside
 no shutdown
interface loopback 0
 ip address 10.255.255.13 255.255.255.255
!
ip sla 1
 icmp-echo 192.0.2.1 source-interface g0/0
 frequency 5
ip sla schedule 1 life forever start-time now
track 1 ip sla 1 reachability
ip route 0.0.0.0 0.0.0.0 192.0.2.1 track 1
ip route 0.0.0.0 0.0.0.0 192.0.2.5 10
!
router ospf 1
 router-id 10.255.255.13
 passive-interface default
 no passive-interface g0/2
 network 10.255.2.0 0.0.0.3 area 0
 network 10.255.255.13 0.0.0.0 area 0
 default-information originate
!
ip access-list extended NAT-HN
 deny ip 10.20.0.0 0.0.255.255 10.10.0.0 0.0.255.255
 permit ip 10.20.0.0 0.0.255.255 any
route-map RM-NAT-ISP1 permit 10
 match ip address NAT-HN
 match interface GigabitEthernet0/0
route-map RM-NAT-ISP2 permit 10
 match ip address NAT-HN
 match interface GigabitEthernet0/1
ip nat inside source route-map RM-NAT-ISP1 interface g0/0 overload
ip nat inside source route-map RM-NAT-ISP2 interface g0/1 overload
!
crypto isakmp policy 10
 encryption aes 256
 hash sha
 authentication pre-share
 group 5
 lifetime 86400
crypto isakmp key YdS2S@2026 address 203.0.113.2
crypto ipsec transform-set TS-AES256 esp-aes 256 esp-sha-hmac
ip access-list extended VPN-HN-HQ
 permit ip 10.20.0.0 0.0.255.255 10.10.0.0 0.0.255.255
crypto map CMAP 10 ipsec-isakmp
 description Site-to-site toi EDGE-HQ
 set peer 203.0.113.2
 set transform-set TS-AES256
 match address VPN-HN-HQ
interface g0/0
 crypto map CMAP
end
write memory
```

### Bước 2 – CORE-HN-01

| | |
|---|---|
| **Vị trí trên sơ đồ** | Vùng **hồng**, switch **trái** ở hàng thứ hai |
| **Loại thiết bị** | Switch L3 3650-24PS |
| **Cách mở** | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |
| **Dây đang nối** | G1/0/24 ← EDGE-HN G0/2 · G1/0/21–22 ⇄ CORE-HN-02 (Po1) · G1/0/1 → ASW-HN1 G0/1 · G1/0/2 → ASW-HN2 G0/1 · G1/0/3 → ASW-HN4 G0/1 · G1/0/4 → SRV-SW-HN G0/1 |
| **Việc cần làm** | VLAN, SVI + HSRP (Active), Po1, trunk, OSPF, ACL phòng thi EXAM-IN, DHCP relay. |
| **Kiểm tra sau khi dán** | `show etherchannel summary` → `Po1(SU)`. `show standby brief` → Active các VLAN. |

```
enable
configure terminal
hostname CORE-HN-01
! --- Khoi cau hinh chung 7.0 (HN) ---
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
logging host 10.20.100.11
ntp server 10.20.100.11
! --- het khoi chung ---
ip routing
spanning-tree mode rapid-pvst
vlan 10
 name MGMT-NET
vlan 20
 name STAFF
vlan 30
 name EXAM-F2
vlan 60
 name WIFI-STUDENT
vlan 100
 name SRV-LOCAL
vlan 110
 name EXAM-SRV
vlan 998
 name NATIVE
vlan 999
 name BLACKHOLE
spanning-tree vlan 10,20,30,60,100,110 root primary
!
interface range g1/0/21-22
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,20,30,60,100,110
 channel-group 1 mode active
 no shutdown
interface port-channel 1
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,20,30,60,100,110
interface g1/0/1
 description Trunk toi ASW-HN1
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,20
 no shutdown
interface g1/0/2
 description Trunk toi ASW-HN2 (phong thi)
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,30
 no shutdown
interface g1/0/3
 description Trunk toi ASW-HN4
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,60
 no shutdown
interface g1/0/4
 description Trunk toi SRV-SW-HN
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,100,110
 no shutdown
interface g1/0/24
 description L3 toi EDGE-HN
 no switchport
 ip address 10.255.2.2 255.255.255.252
 no shutdown
interface range g1/0/5-20, g1/0/23
 switchport mode access
 switchport access vlan 999
 shutdown
interface loopback 0
 ip address 10.255.255.11 255.255.255.255
track 1 interface g1/0/24 line-protocol
!
! ---- ACL phong thi: CHI duoc toi may chu thi + DHCP/DNS cuc bo ----
ip access-list extended EXAM-IN
 remark Cho phep DHCP
 permit udp any any eq bootps
 remark Cho phep DNS toi SRV-HN
 permit udp 10.20.30.0 0.0.0.255 host 10.20.100.11 eq domain
 remark Cho phep web thi
 permit tcp 10.20.30.0 0.0.0.255 host 10.20.110.11 eq www
 permit tcp 10.20.30.0 0.0.0.255 host 10.20.110.11 eq 443
 remark Cho phep ping may chu thi de kiem tra
 permit icmp 10.20.30.0 0.0.0.255 host 10.20.110.11
 deny ip any any
!
interface vlan 10
 ip address 10.20.10.2 255.255.255.0
 standby version 2
 standby 10 ip 10.20.10.1
 standby 10 priority 110
 standby 10 preempt
 standby 10 track 1 decrement 20
 no shutdown
interface vlan 20
 ip address 10.20.20.2 255.255.255.0
 ip helper-address 10.20.100.11
 standby version 2
 standby 20 ip 10.20.20.1
 standby 20 priority 110
 standby 20 preempt
 standby 20 track 1 decrement 20
 no shutdown
interface vlan 30
 ip address 10.20.30.2 255.255.255.0
 ip helper-address 10.20.100.11
 ip access-group EXAM-IN in
 standby version 2
 standby 30 ip 10.20.30.1
 standby 30 priority 110
 standby 30 preempt
 standby 30 track 1 decrement 20
 no shutdown
interface vlan 60
 ip address 10.20.52.2 255.255.252.0
 ip helper-address 10.20.100.11
 standby version 2
 standby 60 ip 10.20.52.1
 standby 60 priority 110
 standby 60 preempt
 standby 60 track 1 decrement 20
 no shutdown
interface vlan 100
 ip address 10.20.100.2 255.255.255.0
 standby version 2
 standby 100 ip 10.20.100.1
 standby 100 priority 110
 standby 100 preempt
 standby 100 track 1 decrement 20
 no shutdown
interface vlan 110
 ip address 10.20.110.2 255.255.255.0
 standby version 2
 standby 110 ip 10.20.110.1
 standby 110 priority 110
 standby 110 preempt
 standby 110 track 1 decrement 20
 no shutdown
!
router ospf 1
 router-id 10.255.255.11
 passive-interface default
 no passive-interface g1/0/24
 no passive-interface vlan 10
 network 10.20.0.0 0.0.255.255 area 0
 network 10.255.2.0 0.0.0.3 area 0
 network 10.255.255.11 0.0.0.0 area 0
end
write memory
```

### Bước 3 – CORE-HN-02

| | |
|---|---|
| **Vị trí trên sơ đồ** | Vùng **hồng**, switch **phải** ở hàng thứ hai |
| **Loại thiết bị** | Switch L3 3650-24PS |
| **Cách mở** | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |
| **Dây đang nối** | G1/0/21–22 ⇄ CORE-HN-01 (Po1) · G1/0/1 → ASW-HN1 G0/2 · G1/0/2 → ASW-HN2 G0/2 · G1/0/3 → ASW-HN4 G0/2 · G1/0/4 → SRV-SW-HN G0/2 |
| **Việc cần làm** | VLAN, SVI + HSRP (Standby), Po1, trunk, OSPF (nhận default route qua OSPF). |
| **Kiểm tra sau khi dán** | `show ip ospf neighbor` → neighbor `FULL` với CORE-HN-01. |

```
enable
configure terminal
hostname CORE-HN-02
! --- Khoi cau hinh chung 7.0 (HN) ---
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
logging host 10.20.100.11
ntp server 10.20.100.11
! --- het khoi chung ---
ip routing
spanning-tree mode rapid-pvst
vlan 10
 name MGMT-NET
vlan 20
 name STAFF
vlan 30
 name EXAM-F2
vlan 60
 name WIFI-STUDENT
vlan 100
 name SRV-LOCAL
vlan 110
 name EXAM-SRV
vlan 998
 name NATIVE
vlan 999
 name BLACKHOLE
spanning-tree vlan 10,20,30,60,100,110 root secondary
!
interface range g1/0/21-22
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,20,30,60,100,110
 channel-group 1 mode active
 no shutdown
interface port-channel 1
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,20,30,60,100,110
interface g1/0/1
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,20
 no shutdown
interface g1/0/2
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,30
 no shutdown
interface g1/0/3
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,60
 no shutdown
interface g1/0/4
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,100,110
 no shutdown
interface range g1/0/5-20, g1/0/23-24
 switchport mode access
 switchport access vlan 999
 shutdown
interface loopback 0
 ip address 10.255.255.12 255.255.255.255
!
ip access-list extended EXAM-IN
 permit udp any any eq bootps
 permit udp 10.20.30.0 0.0.0.255 host 10.20.100.11 eq domain
 permit tcp 10.20.30.0 0.0.0.255 host 10.20.110.11 eq www
 permit tcp 10.20.30.0 0.0.0.255 host 10.20.110.11 eq 443
 permit icmp 10.20.30.0 0.0.0.255 host 10.20.110.11
 deny ip any any
!
interface vlan 10
 ip address 10.20.10.3 255.255.255.0
 standby version 2
 standby 10 ip 10.20.10.1
 standby 10 preempt
 no shutdown
interface vlan 20
 ip address 10.20.20.3 255.255.255.0
 ip helper-address 10.20.100.11
 standby version 2
 standby 20 ip 10.20.20.1
 standby 20 preempt
 no shutdown
interface vlan 30
 ip address 10.20.30.3 255.255.255.0
 ip helper-address 10.20.100.11
 ip access-group EXAM-IN in
 standby version 2
 standby 30 ip 10.20.30.1
 standby 30 preempt
 no shutdown
interface vlan 60
 ip address 10.20.52.3 255.255.252.0
 ip helper-address 10.20.100.11
 standby version 2
 standby 60 ip 10.20.52.1
 standby 60 preempt
 no shutdown
interface vlan 100
 ip address 10.20.100.3 255.255.255.0
 standby version 2
 standby 100 ip 10.20.100.1
 standby 100 preempt
 no shutdown
interface vlan 110
 ip address 10.20.110.3 255.255.255.0
 standby version 2
 standby 110 ip 10.20.110.1
 standby 110 preempt
 no shutdown
!
router ospf 1
 router-id 10.255.255.12
 passive-interface default
 no passive-interface vlan 10
 network 10.20.0.0 0.0.255.255 area 0
 network 10.255.255.12 0.0.0.0 area 0
end
write memory
```

### 7.15 Switch truy cập chi nhánh

Mỗi switch dưới đây là **một khối lệnh đầy đủ**, dán nguyên, không cần sửa gì.

#### Bước 4 – ASW-HN1

| | |
|---|---|
| **Vị trí trên sơ đồ** | Vùng **hồng**, hàng dưới, switch **ngoài cùng bên trái** |
| **Loại thiết bị** | Switch 2960-24TT |
| **Cách mở** | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |
| **Dây đang nối** | G0/1 ← CORE-HN-01 G1/0/1 · G0/2 ← CORE-HN-02 G1/0/1 · Fa0/1 PC-HN-STAFF |
| **Việc cần làm** | VLAN 10 + 20, trunk, gán Fa0/1 vào VLAN 20. |
| **Kiểm tra sau khi dán** | `show vlan brief` → Fa0/1 ở VLAN 20. |

```
enable
configure terminal
hostname ASW-HN1
! --- Khoi cau hinh chung 7.0 (HN) ---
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
logging host 10.20.100.11
ntp server 10.20.100.11
! --- het khoi chung ---
vlan 10
 name MGMT-NET
vlan 20
 name STAFF
vlan 998
 name NATIVE
vlan 999
 name BLACKHOLE
spanning-tree mode rapid-pvst
interface range g0/1-2
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,20
 no shutdown
interface range fa0/1
 switchport mode access
 switchport access vlan 20
 switchport port-security
 switchport port-security violation restrict
 switchport port-security mac-address sticky
 spanning-tree portfast
 spanning-tree bpduguard enable
interface range fa0/2-24
 switchport mode access
 switchport access vlan 999
 shutdown
interface vlan 10
 ip address 10.20.10.21 255.255.255.0
 no shutdown
ip default-gateway 10.20.10.1
end
write memory
```

#### Bước 5 – ASW-HN2

| | |
|---|---|
| **Vị trí trên sơ đồ** | Vùng **hồng**, hàng dưới, switch **thứ hai từ trái** |
| **Loại thiết bị** | Switch 2960-24TT |
| **Cách mở** | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |
| **Dây đang nối** | G0/1 ← CORE-HN-01 G1/0/2 · G0/2 ← CORE-HN-02 G1/0/2 · Fa0/1 PC-EXAM-1 · Fa0/2 PC-EXAM-2 |
| **Việc cần làm** | VLAN 10 + 30, trunk, gán Fa0/1–2 vào VLAN 30. |
| **Kiểm tra sau khi dán** | `show vlan brief` → Fa0/1, Fa0/2 ở VLAN 30. |

```
enable
configure terminal
hostname ASW-HN2
! --- Khoi cau hinh chung 7.0 (HN) ---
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
logging host 10.20.100.11
ntp server 10.20.100.11
! --- het khoi chung ---
vlan 10
 name MGMT-NET
vlan 30
 name EXAM-F2
vlan 998
 name NATIVE
vlan 999
 name BLACKHOLE
spanning-tree mode rapid-pvst
interface range g0/1-2
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,30
 no shutdown
interface range fa0/1-2
 switchport mode access
 switchport access vlan 30
 switchport port-security
 switchport port-security violation restrict
 switchport port-security mac-address sticky
 spanning-tree portfast
 spanning-tree bpduguard enable
interface range fa0/3-24
 switchport mode access
 switchport access vlan 999
 shutdown
interface vlan 10
 ip address 10.20.10.22 255.255.255.0
 no shutdown
ip default-gateway 10.20.10.1
end
write memory
```

#### Bước 6 – ASW-HN4

| | |
|---|---|
| **Vị trí trên sơ đồ** | Vùng **hồng**, hàng dưới, switch **thứ ba từ trái** (trên AP-HN) |
| **Loại thiết bị** | Switch 2960-24TT |
| **Cách mở** | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |
| **Dây đang nối** | G0/1 ← CORE-HN-01 G1/0/3 · G0/2 ← CORE-HN-02 G1/0/3 · Fa0/1 AP-HN |
| **Việc cần làm** | VLAN 10 + 60, trunk, Fa0/1 (AP) vào VLAN 60, **không** bật port-security/bpduguard trên cổng AP. |
| **Kiểm tra sau khi dán** | `show vlan brief` → Fa0/1 ở VLAN 60. |

```
enable
configure terminal
hostname ASW-HN4
! --- Khoi cau hinh chung 7.0 (HN) ---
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
logging host 10.20.100.11
ntp server 10.20.100.11
! --- het khoi chung ---
vlan 10
 name MGMT-NET
vlan 60
 name WIFI-STUDENT
vlan 998
 name NATIVE
vlan 999
 name BLACKHOLE
spanning-tree mode rapid-pvst
interface range g0/1-2
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,60
 no shutdown
interface range fa0/1
 switchport mode access
 switchport access vlan 60
 spanning-tree portfast
interface range fa0/2-24
 switchport mode access
 switchport access vlan 999
 shutdown
interface vlan 10
 ip address 10.20.10.23 255.255.255.0
 no shutdown
ip default-gateway 10.20.10.1
end
write memory
```

#### Bước 7 – SRV-SW-HN

| | |
|---|---|
| **Vị trí trên sơ đồ** | Vùng **hồng**, hàng dưới, switch **ngoài cùng bên phải** |
| **Loại thiết bị** | Switch 2960-24TT |
| **Cách mở** | Double-click thiết bị → tab **CLI** → nhấn Enter → `enable` → `configure terminal` → dán khối lệnh |
| **Dây đang nối** | G0/1 ← CORE-HN-01 G1/0/4 · G0/2 ← CORE-HN-02 G1/0/4 · Fa0/1 SRV-HN · Fa0/2 EXAM-SRV |
| **Việc cần làm** | VLAN 100 (SRV-HN) và 110 (EXAM-SRV), trunk, gán cổng. |
| **Kiểm tra sau khi dán** | `show vlan brief` → Fa0/1 ở VLAN 100, Fa0/2 ở VLAN 110. |

```
enable
configure terminal
hostname SRV-SW-HN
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
logging host 10.20.100.11
ntp server 10.20.100.11
! --- het khoi chung ---
vlan 10
vlan 100
 name SRV-LOCAL
vlan 110
 name EXAM-SRV
vlan 998
vlan 999
interface range g0/1-2
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,100,110
interface fa0/1
 switchport mode access
 switchport access vlan 100
 spanning-tree portfast
interface fa0/2
 switchport mode access
 switchport access vlan 110
 spanning-tree portfast
interface range fa0/3-24
 switchport mode access
 switchport access vlan 999
 shutdown
interface vlan 10
 ip address 10.20.10.24 255.255.255.0
 no shutdown
ip default-gateway 10.20.10.1
end
write memory
```

---

### Bước 8 – Server, AP và PC chi nhánh

> ⚠️ **PHẢI LẮP CARD WI-FI CHO LAPTOP-HN TRƯỚC (hiện chưa có):** click LAPTOP-HN → tab **Physical** → tắt máy → kéo card có dây ra → kéo **PT-LAPTOP-NM-1W** (WPC300N) vào cùng khe → bật máy lại. Sau đó mới có **Desktop → PC Wireless** để kết nối SSID `YD-Student-HN`.

| | |
|---|---|
| **Vị trí trên sơ đồ** | Vùng **hồng**, hàng dưới cùng: SRV-HN và EXAM-SRV (phải), PC-HN-STAFF (trái), PC-EXAM-1/2 (giữa-trái), AP-HN và LAPTOP-HN (giữa) |
| **Cách mở** | Server/PC: click → **Desktop / Services**. AP-HN: click → tab **Config → Port 1** |
| **Việc cần làm** | Làm lần lượt: SRV-HN → EXAM-SRV → AP-HN → LAPTOP-HN → PC dùng DHCP. |
| **Kiểm tra sau khi làm** | PC-HN-STAFF nhận IP 10.20.20.x; PC-HN-STAFF `ping 10.10.110.31` thành công (có thể mất 1–2 gói đầu do IPsec). |

**SRV-HN** (10.20.100.11/24, GW 10.20.100.1, DNS 10.20.100.11):
- **DHCP pools:**

| Pool | Gateway | DNS | Start | Mask | Max |
|---|---|---|---|---|---|
| serverPool (sửa) | 10.20.100.1 | 10.20.100.11 | 10.20.100.100 | 255.255.255.0 | 50 |
| VLAN20-STAFF | 10.20.20.1 | 10.20.100.11 | 10.20.20.21 | 255.255.255.0 | 200 |
| VLAN30-EXAM | 10.20.30.1 | 10.20.100.11 | 10.20.30.21 | 255.255.255.0 | 200 |
| VLAN60-WIFI | 10.20.52.1 | 10.20.100.11 | 10.20.52.21 | 255.255.252.0 | 1000 |

- **DNS:** `exam.yd.edu.vn` → 10.20.110.11; `ql.yd.edu.vn` → 10.10.110.31; `lms.yd.edu.vn` → 10.10.110.11.
- **AAA:** bật; user `staff01`, `sv01` (đại diện RODC lưu cache tài khoản).
- **SYSLOG, NTP:** On.

**EXAM-SRV** (10.20.110.11/24, GW 10.20.110.1): HTTP `<h1>HE THONG THI - Chi nhanh Ha Noi</h1>`.

**AP-HN** (AccessPoint-PT) → Config → Port 1: SSID `YD-Student-HN`, WPA2-PSK `HnStudent@2026`.

**LAPTOP-HN:** kết nối `YD-Student-HN` → nhận IP 10.20.52.x.

**PC-HN-STAFF, PC-EXAM-1/2:** DHCP.

---

## Kiểm tra nhanh trước khi sang bước tiếp

- `show ip ospf neighbor` trên CORE-HN-01: neighbor `FULL` với CORE-HN-02 và EDGE-HN.
- `show standby brief` trên CORE-HN-01: Active cho các VLAN.
- PC-HN-STAFF `ipconfig` nhận IP 10.20.20.x.
- PC-HN-STAFF `ping 10.10.110.31` thành công (có thể mất 1–2 gói đầu khi IPsec thiết lập).
- `show crypto isakmp sa` trên EDGE-HQ: `QM_IDLE`.

**Bước tiếp theo:** `07_KiemThu.md`.
