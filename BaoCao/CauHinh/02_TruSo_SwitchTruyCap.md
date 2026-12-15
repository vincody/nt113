# 02 – Trụ sở: switch truy cập
> Bộ hướng dẫn gồm 8 file, làm **đúng thứ tự 00 → 07**. Thông tin chung (IP, VLAN, mật khẩu, khối cấu hình chung) nằm ở file `00`.

- **Thiết bị:** ASW-A2, ASW-B1, ASW-B7, ASW-B10, DC-SW, DMZ-SW (xem các tiêu đề con bên dưới).
- **Cần có trước:** file `00` (mục 5 và khối chung 7.0).
- **Mục tiêu:** tạo VLAN, gán cổng, trunk lên core/dist, port-security, DHCP snooping.
- Trunk chỉ lên được khi phía core/dist (file `03`) cấu hình xong; lúc này cổng uplink có thể còn đèn cam/đỏ.

---

### 7.3 Switch truy cập trụ sở

#### ASW-A2 (tòa A tầng 2)

```
enable
configure terminal
hostname ASW-A2
! + Khoi cau hinh chung 7.0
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

#### ASW-B1 (tòa B tầng 1 – phòng học)

```
enable
configure terminal
hostname ASW-B1
! + Khoi cau hinh chung 7.0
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

#### ASW-B7 (tòa B tầng 7 – phòng thực hành)

```
enable
configure terminal
hostname ASW-B7
! + Khoi cau hinh chung 7.0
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

#### ASW-B10 (tòa B tầng 10 – thư viện)

```
enable
configure terminal
hostname ASW-B10
! + Khoi cau hinh chung 7.0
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

#### DC-SW

```
enable
configure terminal
hostname DC-SW
! + Khoi cau hinh chung 7.0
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

**DMZ-SW:** chỉ cần `hostname DMZ-SW` và khối chung 7.0; mọi cổng để VLAN 1.

---

## Kiểm tra nhanh trước khi sang bước tiếp

- `show vlan brief` trên ASW-A2, ASW-B7: cổng đúng VLAN (Fa0/1 → 20, …), cổng thừa ở VLAN 999.
- `show running-config | include hostname` đúng tên từng switch.
- `show port-security` có cổng được bật.

**Bước tiếp theo:** `03_TruSo_Core_Dist.md`.
