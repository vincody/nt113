# 06 – Chi nhánh Hà Nội
> Bộ hướng dẫn gồm 8 file, làm **đúng thứ tự 00 → 07**. Thông tin chung (IP, VLAN, mật khẩu, khối cấu hình chung) nằm ở file `00`.

- **Thiết bị:** EDGE-HN, CORE-HN-01, CORE-HN-02, ASW-HN1, ASW-HN2, ASW-HN4, SRV-SW-HN, SRV-HN, EXAM-SRV, AP-HN, PC-HN-STAFF, PC-EXAM-1/2, LAPTOP-HN.
- **Cần có trước:** file `01` (ISP) và `04` (EDGE-HQ, đầu bên kia của IPsec).
- **Thứ tự:** EDGE-HN (7.12) → CORE-HN-01 (7.13) → CORE-HN-02 (7.14) → switch truy cập (7.15) → server/PC/AP (8.6).
- Phần license securityk9 (mục 7.4 ở file `04`) cũng phải làm cho EDGE-HN.

---

### 7.12 EDGE-HN (ISR 2911)

```
enable
configure terminal
hostname EDGE-HN
! + Khoi cau hinh chung 7.0 (logging/ntp tro 10.20.100.11)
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

### 7.13 CORE-HN-01

```
enable
configure terminal
hostname CORE-HN-01
! + Khoi cau hinh chung 7.0 (logging/ntp tro 10.20.100.11)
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

### 7.14 CORE-HN-02

```
enable
configure terminal
hostname CORE-HN-02
! + Khoi cau hinh chung 7.0 (logging/ntp tro 10.20.100.11)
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

Mẫu chung (thay các giá trị theo bảng bên dưới):

```
enable
configure terminal
hostname <TEN>
! + Khoi cau hinh chung 7.0 (logging/ntp tro 10.20.100.11)
vlan 10
 name MGMT-NET
vlan <VLAN-DATA>
 name <TEN-VLAN>
vlan 998
 name NATIVE
vlan 999
 name BLACKHOLE
spanning-tree mode rapid-pvst
interface range g0/1-2
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,<VLAN-DATA>
 no shutdown
interface range <CONG-NGUOI-DUNG>
 switchport mode access
 switchport access vlan <VLAN-DATA>
 switchport port-security
 switchport port-security violation restrict
 switchport port-security mac-address sticky
 spanning-tree portfast
 spanning-tree bpduguard enable
interface range <CONG-CON-LAI>
 switchport mode access
 switchport access vlan 999
 shutdown
interface vlan 10
 ip address <IP-SVI> 255.255.255.0
 no shutdown
ip default-gateway 10.20.10.1
end
write memory
```

| Switch | VLAN data | Cổng người dùng | Cổng còn lại | IP SVI |
|---|---|---|---|---|
| ASW-HN1 | 20 STAFF | fa0/1 | fa0/2-24 | 10.20.10.21 |
| ASW-HN2 | 30 EXAM-F2 | fa0/1-2 | fa0/3-24 | 10.20.10.22 |
| ASW-HN4 | 60 WIFI-STUDENT | fa0/1 (AP-HN: **bỏ** port-security, bpduguard) | fa0/2-24 | 10.20.10.23 |

**SRV-SW-HN:**

```
enable
configure terminal
hostname SRV-SW-HN
! + Khoi cau hinh chung 7.0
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

### 8.6 Chi nhánh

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
