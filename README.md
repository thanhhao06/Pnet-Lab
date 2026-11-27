# Triển khai Lab Tường lửa và Giám sát Xâm nhập trên PNETLab với pfSense, pfBlockerNG và Suricata

Tài liệu hướng dẫn xây dựng hoàn chỉnh môi trường Lab mạng ảo hóa trên **PNETLab 4.2.10** sử dụng tường lửa **pfSense 2.6.0-RELEASE**, phân tách hai vùng mạng nội bộ cho **Windows Server** (`LAN`) và **Kali Linux** (`OPT1`), đồng thời triển khai các lớp bảo vệ gồm lọc IP/tên miền bằng **pfBlockerNG** và phát hiện/ngăn chặn xâm nhập (NIDS/IPS) bằng **Suricata**.

---

## Mục lục

- [Tổng quan Kiến trúc & Quy hoạch Mạng](#tổng-quan-kiến-trúc--quy-hoạch-mạng)
- [Phần 1: Xây dựng Hạ tầng Lab trên PNETLab](#phần-1-xây-dựng-hạ-tầng-lab-trên-pnetlab)
  - [I. Cài đặt và Cấu hình Máy ảo PNETLab](#i-cài-đặt-và-cấu-hình-máy-ảo-pnetlab)
  - [II. Khởi tạo Giao diện Web PNETLab](#ii-khởi-tạo-giao-diện-web-pnetlab)
  - [III. Nạp Image Hệ điều hành và Thiết bị mạng qua WinSCP](#iii-nạp-image-hệ-điều-hành-và-thiết-bị-mạng-qua-winscp)
  - [IV. Thiết kế Topology và Khởi tạo pfSense](#iv-thiết-kế-topology-và-khởi-tạo-pfsense)
  - [V. Cấu hình Giao diện Mạng trên pfSense WebGUI](#v-cấu-hình-giao-diện-mạng-trên-pfsense-webgui)
  - [VI. Cấu hình Máy trạm Windows Server (Vùng LAN)](#vi-cấu-hình-máy-trạm-windows-server-vùng-lan)
  - [VII. Cấu hình Máy kiểm thử Kali Linux (Vùng OPT1)](#vii-cấu-hình-máy-kiểm-thử-kali-linux-vùng-opt1)
- [Phần 2: Triển khai Bảo mật với pfBlockerNG và Suricata](#phần-2-triển-khai-bảo-mật-với-pfblockerng-và-suricata)
  - [VIII. Lọc Lưu lượng và Chặn Tên miền với pfBlockerNG](#viii-lọc-lưu-lượng-và-chặn-tên-miền-với-pfblockerng)
  - [IX. Giám sát và Ngăn chặn Xâm nhập với Suricata (NIDS/IPS)](#ix-giám-sát-và-ngăn-chặn-xâm-nhập-với-suricata-nidsips)

---

## Tổng quan Kiến trúc & Quy hoạch Mạng

### Sơ đồ kết nối logic

```text
                       [ Net (Cloud0 / Cloud1) ]
                                  │
                              (e0 / vtnet0 - WAN)
                         ┌────────┴────────┐
                         │     pfSense     │
                         │  2.6.0-RELEASE  │
                         └─┬─────────────┬─┘
          (e2 / vtnet2 - OPT1)         (e1 / vtnet1 - LAN)
                   │                             │
                  (e0)                          (e0)
         ┌─────────┴─────────┐         ┌─────────┴─────────┐
         │    Kali Linux     │         │  Windows Server   │
         │  192.168.2.100/24 │         │  192.168.1.100/24 │
         └───────────────────┘         └───────────────────┘
```

### Bảng quy hoạch Interface và Địa chỉ IP

| Thiết bị / Vùng mạng | Cổng PNETLab | Interface pfSense | Địa chỉ IP / Subnet | Gateway | Vai trò |
| :--- | :---: | :---: | :--- | :--- | :--- |
| **Internet / Host** | `e0` | `WAN` (`vtnet0`) | `DHCP` (VD: `192.168.17.130/24`) | Host / VMware NAT | Kết nối ra Internet |
| **pfSense LAN** | `e1` | `LAN` (`vtnet1`) | `192.168.1.1/24` | — | Gateway vùng quản trị nội bộ |
| **Windows Server** | `e0` | Kết nối `LAN` | `192.168.1.100/24` | `192.168.1.1` | Máy trạm quản trị WebGUI pfSense |
| **pfSense OPT1** | `e2` | `OPT1` (`vtnet2`) | `192.168.2.1/24` | — | Gateway phân vùng kiểm thử |
| **Kali Linux** | `e0` | Kết nối `OPT1` | `192.168.2.100/24` | `192.168.2.1` | Máy trạm kiểm thử DNSBL & Suricata |

---

# Phần 1: Xây dựng Hạ tầng Lab trên PNETLab

## I. Cài đặt và Cấu hình Máy ảo PNETLab

### 1. Import máy ảo vào VMware

Mở tệp `PNET_4.2.10.ova` bằng **VMware Workstation** để import máy ảo PNETLab vào hệ thống.

### 2. Cấu hình phần cứng và card mạng máy ảo

Thiết lập tài nguyên phần cứng cho máy ảo PNETLab đảm bảo khả năng chạy đồng thời pfSense, Windows Server và Kali Linux:

- **Memory:** `4 GB`
- **Processors:** `8` vCPU (`4` processors × `2` cores per processor)
- **Hard Disk (SCSI):** `100 GB`
- **Virtualization engine:** Tích chọn `Virtualize Intel VT-x/EPT or AMD-V/RVI` để hỗ trợ ảo hóa lồng nhau (Nested Virtualization) cho QEMU/KVM bên trong PNETLab.

![Cấu hình CPU và Virtualization Engine cho máy ảo PNETLab](images/pnetlab1.png)

Cấu hình hai card mạng cho máy ảo PNETLab:
- **Network Adapter 1:** Chế độ `NAT` (chia sẻ kết nối Internet từ máy thật qua VMnet8).

![Cấu hình Network Adapter 1 ở chế độ NAT](images/pnetlab2.png)

- **Network Adapter 2:** Chế độ `Bridged (Automatic)` (kết nối trực tiếp tới mạng vật lý của máy thật).

![Cấu hình Network Adapter 2 ở chế độ Bridged](images/pnetlab3.png)

### 3. Khởi động và đổi mật khẩu PNETLab

Khởi động máy ảo PNETLab, đăng nhập vào console bằng tài khoản mặc định `root` / `pnet`, sau đó tiến hành đổi mật khẩu thành `root` (hoặc mật khẩu quản trị theo nhu cầu) ở lần đăng nhập đầu tiên.

---

## II. Khởi tạo Giao diện Web PNETLab

### 1. Truy cập giao diện quản trị Web

Sau khi PNETLab khởi động hoàn tất, màn hình console sẽ hiển thị địa chỉ IP quản trị. Mở trình duyệt trên máy thật và truy cập vào địa chỉ IP đó, sau đó chọn **Offline Mode** để sử dụng cục bộ không cần tài khoản online.

![Màn hình đăng nhập giao diện web PNETLab ở chế độ Offline](images/pnetlab4.png)

---

## III. Nạp Image Hệ điều hành và Thiết bị mạng qua WinSCP

### 1. Kết nối SFTP tới PNETLab

Mở **WinSCP**, thiết lập phiên kết nối SFTP tới địa chỉ IP của máy ảo PNETLab với tài khoản `root` để tải các file image thiết bị lên máy chủ ảo hóa.

![Kết nối WinSCP tới máy ảo PNETLab](images/pnetlab5.png)

### 2. Tải image máy ảo QEMU

Tải lần lượt các thư mục chứa image máy ảo vào đường dẫn `/opt/unetlab/addons/qemu`.

![Thư mục /opt/unetlab/addons/qemu trên WinSCP](images/pnetlab6.png)

> [!IMPORTANT]
> Tên thư mục chứa image QEMU bắt buộc tuân thủ tiền tố chuẩn của PNETLab để hệ thống nhận diện đúng template thiết bị, ví dụ: `winserver-<tên>`, `linux-kali-<tên>`, `pfsense-<tên>`. Bên trong chỉ chứa trực tiếp một cấp thư mục cha và file ổ đĩa ảo `.qcow2` / `.vmdk`:
> ```text
> /opt/unetlab/addons/qemu/
> └── winserver-26/
>     └── virtioa.qcow2
> ```

Cấu trúc image **Windows Server** sau khi tải lên:

![Image Windows Server trong thư mục addons/qemu](images/pnetlab7.png)

Cấu trúc image **Kali Linux** sau khi tải lên:

![Image Kali Linux trong thư mục addons/qemu](images/pnetlab8.png)

Cấu trúc image **pfSense** sau khi tải lên:

![Image pfSense trong thư mục addons/qemu](images/pnetlab9.png)

### 3. Tải image Router (Dynamips)

Nếu sử dụng Router Cisco ảo hóa trên Dynamips, tải các file image vào thư mục `/opt/unetlab/addons/dynamips`.

![Thư mục addons/dynamips chứa image Router](images/pnetlab10.png)

### 4. Tải image Switch (IOL) và cấp quyền hệ thống

Tải các file image Switch vào thư mục `/opt/unetlab/addons/iol/bin`.

![Thư mục addons/iol/bin chứa image Switch](images/pnetlab11.png)

Sau khi hoàn tất việc nạp toàn bộ image, chạy lệnh sau trên console máy ảo PNETLab để đồng bộ quyền thực thi cho các image vừa thêm:

```bash
/opt/unetlab/wrappers/unl_wrapper -a fixpermissions
```

![Thực thi lệnh fixpermissions trên console PNETLab](images/pnetlab12.png)

---

## IV. Thiết kế Topology và Khởi tạo pfSense

### 1. Tạo Project Lab và cấu hình Node

Quay lại giao diện web PNETLab, tạo một Project mới và thêm các node thiết bị vào không gian làm việc. Cấu hình thông số cho node **pfSense**:
- **CPU:** `1` | **RAM:** `2048 MB`
- **Ethernet:** `3` (tương ứng `e0`, `e1`, `e2`)
- **Qemu Arch:** `x86_64` | **Qemu NIC:** `virtio-net-pci` | **Qemu Version:** `2.12.0`

![Cấu hình thông số phần cứng cho node pfSense trên PNETLab](images/pnetlab13.png)

Đối với **Windows Server** và **Kali Linux**, giữ nguyên thông số mặc định của template. Tiếp theo, chọn công cụ **Network** trên thanh công cụ để thêm node kết nối ra Internet bên ngoài.

![Thêm đối tượng Network vào sơ đồ lab](images/pnetlab14.png)

Tại mục **Type**, chọn `Cloud0` hoặc `Cloud1` tùy theo giao diện mạng mong muốn:
- **`Cloud0`:** Cầu nối thông qua card mạng `NAT` (`VMnet8`) của máy ảo PNETLab.
- **`Cloud1`:** Cầu nối thông qua card mạng `Bridged` kết nối trực tiếp tới mạng vật lý (Wi-Fi/LAN) của máy thật, giúp máy thật nằm cùng lớp mạng với cổng `WAN` của pfSense để tiện truy cập cấu hình trực tiếp nếu cần.

![Lựa chọn loại Network Cloud0 hoặc Cloud1](images/pnetlab15.png)

### 2. Đấu nối sơ đồ mạng (Topology)

Thực hiện nối dây giữa các thiết bị theo quy hoạch cổng:
- `Net (Cloud)` ↔ `pfSense (e0)`
- `pfSense (e1)` ↔ `Winserver (e0)`
- `pfSense (e2)` ↔ `Linux / Kali (e0)`

![Sơ đồ kết nối mạng hoàn chỉnh trong PNETLab](images/pnetlab16.png)

### 3. Khởi chạy và gán Interface ban đầu cho pfSense

#### Khởi chạy node pfSense

Chuột phải vào biểu tượng **pfSense** và chọn **Start**, chờ biểu tượng chuyển sang màu xanh lá.

![Khởi động node pfSense trên PNETLab](images/pnetlab17.png)

#### Gán cổng WAN trên Console

Mở console của pfSense, nhấn `Enter` đến bước hỏi cấu hình VLAN (`Should VLANs be set up now [y|n]?`), nhập `n` hoặc `y` tùy theo yêu cầu (trong bài lab chọn `y` để tiến hành thiết lập cấu hình giao diện).

![Cấu hình VLAN ban đầu trên console pfSense](images/pnetlab18.png)

Khi hệ thống yêu cầu nhập tên giao diện cho `WAN`, nhập `vtnet0` và nhấn `Enter`, sau đó nhập `y` để xác nhận lưu cấu hình.

![Gán interface vtnet0 làm cổng WAN](images/pnetlab19.png)

Chờ pfSense khởi tạo xong các dịch vụ; màn hình console sẽ hiển thị địa chỉ IP nhận được qua DHCP trên cổng `WAN` (ví dụ `192.168.17.130/24`). Đây là địa chỉ dùng để truy cập WebGUI quản trị pfSense từ máy thật ở bước đầu.

![Địa chỉ IP cổng WAN hiển thị trên console pfSense](images/pnetlab20.png)

---

## V. Cấu hình Giao diện Mạng trên pfSense WebGUI

### 1. Gán đủ 3 Interface trên WebGUI

Mở trình duyệt truy cập vào địa chỉ IP của pfSense vừa nhận được. Vào mục **Interfaces → Interface Assignments**, nhấn nút **+ Add** để kích hoạt đủ 3 giao diện mạng tương ứng với 3 cổng ảo hóa:
- `WAN` → `vtnet0`
- `LAN` → `vtnet1`
- `OPT1` → `vtnet2`

![Gán đủ 3 interface WAN, LAN và OPT1 trên pfSense](images/pnetlab21.png)

### 2. Thiết lập IP tĩnh cho vùng LAN

Truy cập **Interfaces → LAN** và cấu hình thông số mạng:
- **IPv4 Configuration Type:** `Static IPv4`
- **IPv4 Address:** `192.168.1.1` / Subnet mask `/24`

![Cấu hình địa chỉ IP tĩnh cho giao diện LAN](images/pnetlab22.png)

### 3. Chạy Setup Wizard

Truy cập **System → Setup Wizard**, nhấn **Next** qua các bước thiết lập cơ bản (Hostname, DNS, Timezone, WAN/LAN).

![Giao diện Setup Wizard trên pfSense](images/pnetlab23.png)

Tại bước thiết lập tài khoản quản trị, đặt lại mật khẩu mới cho tài khoản `admin` (ví dụ `root`) để sử dụng cho các lần đăng nhập tiếp theo từ Windows Server.

![Đặt lại mật khẩu quản trị WebGUI trong Setup Wizard](images/pnetlab24.png)

> [!NOTE]
> Ngay sau khi hoàn tất Setup Wizard, rule mặc định chặn kết nối từ bên ngoài vào cổng `WAN` (`Block private networks` / chặn truy cập WebGUI từ WAN) sẽ được áp dụng. Do đó, kết nối từ máy thật vào IP WAN của pfSense sẽ bị ngắt. Ở bước tiếp theo, ta sẽ đăng nhập từ **Windows Server** (nằm trong vùng `LAN`) để quản trị tiếp hoặc mở rule trên `WAN` nếu cần.

---

## VI. Cấu hình Máy trạm Windows Server (Vùng LAN)

### 1. Khởi động máy ảo Windows Server

Khởi chạy node **Winserver** trên PNETLab và mở console QEMU.

![Khởi động máy ảo Windows Server trên PNETLab](images/pnetlab25.png)

Đăng nhập vào hệ điều hành Windows Server bằng mật khẩu `Test123`.

### 2. Cấu hình IP tĩnh và đăng nhập pfSense WebGUI

Mở hộp thoại **Run** (`Win + R`), nhập `ncpa.cpl` để mở danh sách card mạng, sau đó cấu hình IPv4 tĩnh cho card mạng kết nối với pfSense (`LAN`):
- **IP address:** `192.168.1.100`
- **Subnet mask:** `255.255.255.0`
- **Default gateway:** `192.168.1.1`
- **Preferred DNS server:** `8.8.8.8`

![Cấu hình IPv4 tĩnh trên Windows Server](images/pnetlab26.png)

Mở trình duyệt Chrome trên Windows Server, truy cập địa chỉ Gateway `192.168.1.1` và đăng nhập bằng tài khoản `admin` cùng mật khẩu đã đặt ở bước Setup Wizard.

![Đăng nhập giao diện WebGUI pfSense từ Windows Server](images/pnetlab27.png)

### 3. Thêm Firewall Rule trên WAN (Tùy chọn cho phép truy cập từ máy thật)

Nếu muốn tiếp tục truy cập WebGUI pfSense từ trình duyệt của máy thật qua cổng `WAN`, vào **Firewall → Rules → WAN** và nhấn **Add**.

![Mục Firewall Rules trên pfSense](images/pnetlab28.png)

Thiết lập thông số rule:
- **Action:** `Pass`
- **Interface:** `WAN`
- **Address Family:** `IPv4`
- **Protocol:** `Any`

![Tạo rule cho phép lưu lượng IPv4 trên giao diện WAN](images/pnetlab29.png)

Sau khi lưu và áp dụng (`Apply Changes`), máy thật có thể truy cập trở lại giao diện quản trị pfSense qua IP WAN.

### 4. Kiểm tra kết nối mạng

Mở Command Prompt trên Windows Server và kiểm tra thông mạng ra Internet cũng như phân giải DNS (`ping 8.8.8.8`).

![Kiểm tra kết nối Internet thành công trên Windows Server](images/pnetlab30.png)

---

## VII. Cấu hình Máy kiểm thử Kali Linux (Vùng OPT1)

### 1. Khởi động máy ảo Kali Linux

Khởi chạy node **Kali** trên PNETLab và mở cửa sổ console QEMU.

![Khởi động máy ảo Kali Linux trên PNETLab](images/pnetlab31.png)

Đăng nhập vào Kali Linux với tài khoản `root` / mật khẩu `toor`.

### 2. Kích hoạt và đặt IP tĩnh cho giao diện OPT1

Trên WebGUI pfSense, truy cập **Interfaces → OPT1**, tích chọn **Enable interface** và cấu hình:
- **IPv4 Configuration Type:** `Static IPv4`
- **IPv4 Address:** `192.168.2.1` / Subnet mask `/24`

![Cấu hình địa chỉ IP tĩnh cho giao diện OPT1](images/pnetlab32.png)

### 3. Mở Firewall Rule cho phân vùng OPT1

Mặc định pfSense chặn toàn bộ lưu lượng đi từ giao diện `OPT1`. Vào **Firewall → Rules → OPT1** và nhấn **Add** để cấp quyền ra mạng cho máy trạm Kali.

![Thêm rule mới trên giao diện OPT1](images/pnetlab33.png)

Thiết lập rule với cấu hình:
- **Action:** `Pass`
- **Interface:** `OPT1`
- **Address Family:** `IPv4`
- **Protocol:** `Any`

![Cấu hình chi tiết rule Pass All trên giao diện OPT1](images/pnetlab34.png)

### 4. Cấu hình IP trên Kali Linux

Mở terminal trên Kali Linux và thực thi các lệnh sau để gán IP tĩnh và định tuyến mặc định qua gateway `OPT1`:

```bash
ip addr add 192.168.2.100/24 dev eth0
ip link set eth0 up
ip route add default via 192.168.2.1
```

![Cấu hình địa chỉ IP và default gateway trên terminal Kali](images/pnetlab35.png)

### 5. Kiểm tra kết nối từ Kali Linux

Kiểm tra khả năng truy cập vào trang quản trị pfSense từ trình duyệt trên Kali Linux.

![Truy cập WebGUI pfSense thành công từ Kali Linux](images/pnetlab36.png)

Thực hiện `ping 8.8.8.8` để xác nhận phân vùng `OPT1` đã định tuyến ra Internet thành công.

![Kiểm tra ping ra Internet thành công từ Kali Linux](images/pnetlab37.png)

---

# Phần 2: Triển khai Bảo mật với pfBlockerNG và Suricata

## VIII. Lọc Lưu lượng và Chặn Tên miền với pfBlockerNG

### 1. Cấu hình nền tảng và chặn IP độc hại (IPv4 PRI1)

Đảm bảo luồng lưu lượng từ vùng `OPT1` được phép đi ra ngoài tại **Firewall → Rules → OPT1** trước khi áp dụng các bộ lọc của pfBlockerNG.

![Danh sách rule hiện có trên giao diện OPT1](images/pnetlab38.png)

Xác nhận rule cho phép toàn bộ giao thức (`Protocol: Any`, `Action: Pass`) trên `OPT1` đã được kích hoạt.

![Chi tiết rule Pass Any trên giao diện OPT1](images/pnetlab39.png)

Truy cập **Firewall → pfBlockerNG → IP → IPv4**, kích hoạt nhóm nguồn dữ liệu `PRI1` với thiết lập:
- **Action:** `Deny Outbound` (chặn các kết nối xuất phát từ mạng nội bộ ra những IP độc hại đã được phân loại).
- **Update Frequency:** `Every hour`.
- **Logging:** `Enabled`.

![Kích hoạt danh sách IP PRI1 trong pfBlockerNG](images/pnetlab40.png)

Trong phần cấu hình chi tiết của nhóm `PRI1`, bật **Enable auto-sort** để tự động tối ưu bảng IP và đẩy sự kiện vào hệ thống log tường lửa.

![Cấu hình chi tiết Action và Auto-sort cho nhóm PRI1](images/pnetlab41.png)

### 2. Chặn truy cập báo Dân Trí qua DNSBL

Truy cập **Firewall → pfBlockerNG → DNSBL → DNSBL Groups**, tạo nhóm lọc mới sử dụng dịch vụ phân giải **Unbound** và chuyển hướng các truy vấn vi phạm về Virtual IP của DNSBL WebServer.

![Tạo nhóm lọc DNSBL trên pfBlockerNG](images/pnetlab42.png)

Trong mục **DNSBL Custom_List**, thêm thủ công hai tên miền cần chặn để ngăn chặn việc phân giải DNS từ các máy trạm nội bộ:
- `dantri.com.vn`
- `www.dantri.com.vn`

![Thêm tên miền dantri.com.vn và www.dantri.com.vn vào DNSBL Custom_List](images/pnetlab43.png)

Chuyển sang tab **Update** và chạy tiến trình cập nhật để đồng bộ danh sách tên miền mới vào cơ sở dữ liệu của Unbound DNS Resolver.

![Thực thi Force Update trên pfBlockerNG](images/pnetlab44.png)

**Kiểm chứng:** Khi máy trạm Kali Linux truy cập `dantri.com.vn` trên trình duyệt, truy vấn DNS lập tức bị chuyển hướng về Virtual IP của pfBlockerNG và hiển thị trang thông báo chặn `Site blocked via DNSBL`.

![Trình duyệt trên Kali hiển thị cảnh báo Site blocked via DNSBL khi truy cập Dantri](images/pnetlab45.png)

### 3. Chặn truy cập YouTube qua DNSBL

Bổ sung thêm một nhóm lọc chuyên biệt trong **DNSBL Groups** với hành động **Unbound**, chu kỳ cập nhật `Every hour` và phản hồi qua DNSBL WebServer/VIP.

![Tạo nhóm DNSBL chặn YouTube trên pfBlockerNG](images/pnetlab46.png)

Nhập đầy đủ các tên miền chính và tên miền rút gọn/di động của YouTube vào **DNSBL Custom_List**:
- `youtube.com`
- `www.youtube.com`
- `m.youtube.com`
- `youtu.be`

![Khai báo các tên miền của YouTube trong DNSBL Custom_List](images/pnetlab47.png)

Chạy **Force Update** để nạp cấu hình chặn YouTube vào tường lửa.

![Chạy Force Update áp dụng danh sách chặn YouTube](images/pnetlab48.png)

**Kiểm chứng:** Máy trạm Kali Linux truy cập `www.youtube.com` bị hệ thống ngăn chặn hoàn toàn và trả về giao diện cảnh báo của pfBlockerNG.

![Trang cảnh báo chặn truy cập YouTube trên Kali Linux](images/pnetlab49.png)

---

## IX. Giám sát và Ngăn chặn Xâm nhập với Suricata (NIDS/IPS)

### 1. Cấu hình Suricata ở chế độ Legacy Mode

Truy cập **Services → Suricata → Interfaces**, khởi tạo và bật bộ máy giám sát Suricata đồng thời trên hai cổng `LAN (vtnet1)` và `WAN (vtnet0)` ở chế độ **LEGACY MODE**.

![Danh sách interface được bật Suricata ở chế độ Legacy Mode](images/pnetlab50.png)

Trong phần cấu hình chi tiết của giao diện `WAN (vtnet0)`, tích chọn **Enable** để giám sát lưu lượng trên cổng WAN và bật **Enable HTTP Log** nhằm ghi lại chi tiết các giao dịch HTTP đã giải mã phục vụ phân tích.

![Cấu hình General Settings và HTTP Log cho Suricata trên WAN](images/pnetlab51.png)

Tại mục **Alert and Block Settings**, cấu hình cơ chế tự động phản ứng khi phát hiện vi phạm:
- **Block Offenders:** Tự động thêm IP phát sinh cảnh báo vào danh sách chặn của tường lửa.
- **IPS Mode:** `Legacy Mode`.
- **Kill States:** Ngắt ngay các phiên kết nối (firewall states) đang tồn tại của IP vi phạm.
- **Which IP to Block:** `BOTH` (áp dụng chặn cả hai chiều nguồn và đích).
- **Block On DROP Only:** Bỏ tích (mặc định) để mọi rule kích hoạt (`ALERT` hoặc `DROP`) đều đẩy IP vi phạm vào bảng chặn.

![Cấu hình Alert and Block Settings trên Suricata](images/pnetlab52.png)

### 2. Tạo Custom Rules trên Suricata

#### Rule 1: Cảnh báo ICMP Echo Request và DNS query tới `evil-lab.local`

Thêm hai rule sau vào `custom.rules` trên giao diện `WAN` để phát hiện lưu lượng ICMP Echo Request (`itype:8; icode:0`) đi ra ngoài và các truy vấn DNS tìm kiếm tên miền `evil-lab.local`:

```suricata
alert icmp $HOME_NET any -> $EXTERNAL_NET any (msg:"Phat hien ICMP echo request ra ngoai"; itype:8; icode:0; threshold: type limit, track by_src, count 1, seconds 60; classtype:misc-activity; sid:1000001; rev:1;)
alert dns $HOME_NET any -> any 53 (msg:"Canh bao DNS query evil-lab.local"; dns.query; content:"evil-lab.local"; nocase; classtype:attempted-recon; sid:1000003; rev:1;)
```

![Khai báo custom rules phát hiện ICMP và DNS query trong Suricata](images/pnetlab53.png)

#### Rule 2: Nâng cấp thành luật DROP chặn truy vấn DNS tới `9.9.9.9`

Cập nhật rule `sid:1000003` lên `rev:2` với hành động `drop` nhằm chặn lưu lượng DNS UDP gửi tới máy chủ `9.9.9.9` cổng `53` có chứa tên miền `evil-lab.local`:

```suricata
drop udp $HOME_NET any -> 9.9.9.9 53 (msg:"BLOCK DNS to 9.9.9.9"; dns.query; content:"evil-lab.local"; nocase; threshold: type limit, track by_src, count 1, seconds 60; classtype:attempted-recon; sid:1000003; rev:2;)
```

![Cập nhật luật drop chặn truy vấn DNS tới 9.9.9.9 trong custom.rules](images/pnetlab54.png)

### 3. Kiểm thử kịch bản 1: Cảnh báo DNS query (`sid:1000003 rev:1`)

Trên máy trạm Kali Linux, thực hiện lệnh truy vấn tên miền giả lập tới DNS server `1.1.1.1`:

```bash
nslookup evil-lab.local 1.1.1.1
```

Kết quả trả về `NXDOMAIN` (không phân giải được tên miền).

![Thực hiện truy vấn nslookup evil-lab.local 1.1.1.1 trên Kali](images/pnetlab55.png)

Kiểm tra tại tab **Services → Suricata → Alerts** (giao diện `WAN`), hệ thống ghi nhận chính xác cảnh báo mức độ 2 (`Pri: 2`, `Class: Attempted Information Leak`, `GID:SID 1:1000003`, `Canh bao DNS query evil-lab.local`) từ IP WAN `192.168.17.130` gửi tới `1.1.1.1:53`.

![Tab Alerts trên Suricata ghi nhận cảnh báo truy vấn DNS tới 1.1.1.1](images/pnetlab56.png)

### 4. Kiểm thử kịch bản 2: Ngăn chặn kết nối tới `9.9.9.9` (`sid:1000003 rev:2`)

Xác nhận tập luật `custom.rules` trên giao diện `WAN` đã nạp thành công quy tắc `drop udp $HOME_NET any -> 9.9.9.9 53`.

![Xác nhận rule drop đã được nạp trong danh sách rule WAN](images/pnetlab57.png)

Thực hiện chuỗi lệnh kiểm thử liên tiếp trên Kali Linux:
1. Chạy `ping -c 4 9.9.9.9` lần đầu: Kết nối thông suốt với `0% packet loss`.
2. Chạy `nslookup evil-lab.local 9.9.9.9`: Gói tin khớp với chữ ký của rule `drop`, truy vấn bị ngắt (`connection timed out; no servers could be reached`) và Suricata tự động đưa IP `9.9.9.9` vào bảng chặn của tường lửa.
3. Chạy lại `ping -c 4 9.9.9.9` ngay sau đó: Toàn bộ gói tin bị chặn đứng với `100% packet loss` do địa chỉ `9.9.9.9` đã bị khóa bởi cơ chế **Block Offenders** + **Kill States**.

![Kết quả kiểm thử ping và nslookup trước và sau khi kích hoạt luật chặn](images/pnetlab58.png)

Kiểm tra tab **Blocks** trên Suricata xác nhận cả hai địa chỉ `1.1.1.1` và `9.9.9.9` đã nằm trong danh sách các host bị khóa bởi các rule `1:1000001` và `1:1000003`.

![Tab Blocks liệt kê các địa chỉ IP đã bị Suricata chặn](images/pnetlab59.png)

Đồng thời, tab **Alerts** ghi nhận đầy đủ sự kiện `ICMP Echo Request` (`GID:SID 1:1000001`, `Pri: 3`, `Misc activity`) phát sinh từ máy trạm ra địa chỉ `9.9.9.9`.

![Tab Alerts ghi nhận cảnh báo ICMP Echo Request tới 9.9.9.9](images/pnetlab60.png)
