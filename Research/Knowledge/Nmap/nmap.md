# 🗺️ Nmap Cheat Sheet

> **Nmap (Network Mapper)** — Công cụ mã nguồn mở để phân tích mạng và kiểm tra bảo mật, viết bằng C, C++, Python và Lua.

**Cú pháp:** `nmap <scan types> <options> <target>`

**Workflow pentest cơ bản:** Host Discovery → Port Scan → Service Detection → NSE / Vuln Scan

---

## 1. 🖥️ Host Discovery

> 💡 Luôn lưu kết quả scan (`-oA`) để document và so sánh sau.

Khi dùng `-sn`, Nmap tự ưu tiên: **ARP ping** (cùng subnet) → **ICMP Echo Request** (khác subnet).

> ⚠️ Host không trả lời ≠ offline — có thể firewall đang chặn ICMP.

```bash
nmap -sn 192.168.1.0/24              # Ping scan toàn subnet (không scan port)
nmap -sn -iL hosts.lst               # Từ file danh sách
nmap -sn 10.129.2.18-20              # Dải IP liên tiếp
nmap 10.129.2.18 -sn -PE --reason    # Xem lý do kết luận host alive/dead
nmap 10.129.2.18 -sn -PE --packet-trace --disable-arp-ping  # Ép dùng ICMP, xem packet
nmap -Pn <target>                    # Bỏ qua ping, coi host là online
```

| Option | Mô tả |
|--------|-------|
| `-sn` | Chỉ kiểm tra host alive, không scan port |
| `-PE` | Dùng ICMP Echo Request |
| `-PS <port>` | TCP SYN ping |
| `-PU <port>` | UDP ping |
| `-PR` | ARP ping (nhanh nhất trong LAN) |
| `--packet-trace` | Hiện toàn bộ packet gửi/nhận |
| `--reason` | Hiện lý do kết luận trạng thái |
| `--disable-arp-ping` | Tắt ARP ping, ép dùng ICMP |

---

## 2. 🎯 Target Specification

```bash
nmap 192.168.1.1               # Single IP
nmap 192.168.1.1-254           # IP range
nmap 192.168.1.0/24            # Subnet
nmap -iL targets.txt           # Từ file
nmap --exclude 192.168.1.1     # Loại trừ IP
```

---

## 3. 🔌 Port Specification

```bash
nmap -p 80                     # Port đơn
nmap -p 80,443,8080            # Nhiều port
nmap -p 1-1000                 # Dải port
nmap -p-                       # Tất cả port (1-65535)
nmap -F                        # Fast — top 100 port
nmap --top-ports=10            # Top N port phổ biến nhất
```

> 💡 Mặc định Nmap scan **top 1000 TCP port** bằng `-sS` (root) hoặc `-sT` (không root).

#### 🚦 6 Trạng thái Port

| Trạng thái | Ý nghĩa |
|------------|---------|
| `open` | Có dịch vụ đang lắng nghe |
| `closed` | Không có dịch vụ, nhưng host alive (trả RST) |
| `filtered` | Firewall chặn — không nhận được phản hồi rõ ràng |
| `unfiltered` | Chỉ xuất hiện trong ACK scan — tiếp cận được nhưng không rõ open/closed |
| `open\|filtered` | Không phân biệt được — thường gặp với UDP / Idle scan |
| `closed\|filtered` | Chỉ xuất hiện trong IP ID Idle scan |

#### 🔥 DROP vs REJECT

| Kiểu firewall | Nmap nhận | Thời gian |
|--------------|-----------|-----------|
| **DROP** — im lặng | Không có gì → retry nhiều lần | ~2s (chậm) |
| **REJECT** — từ chối | ICMP type=3 code=3 | ~0.05s (nhanh) |

> Scan **chậm bất thường** → DROP. Scan **nhanh** nhưng vẫn filtered → REJECT.

---

## 4. 🔫 Scan Techniques

#### TCP Scans

| Flag | Tên | Mô tả |
|------|-----|-------|
| `-sS` | SYN (Half-open) | Gửi SYN, nhận SYN-ACK → mở, RST → đóng, im lặng → filtered. **Stealth**, cần root. **Mặc định.** |
| `-sT` | TCP Connect | Full 3-way handshake. Không cần root, nhưng **dễ bị log**. |
| `-sA` | TCP ACK | Không xác định open/closed, xác định **firewall rule** (unfiltered/filtered). |
| `-sW` | TCP Window | Như ACK nhưng phân tích TCP window size trong RST. |
| `-sM` | TCP Maimon | Gửi FIN/ACK. Ít dùng — nhiều OS hiện đại không tuân RFC 793. |

#### Stealth / Evasion Scans

| Flag | Tên | Mô tả |
|------|-----|-------|
| `-sN` | TCP Null | Không có flag nào. Mở → im lặng, đóng → RST. |
| `-sF` | TCP FIN | Gửi FIN. Bypass firewall chỉ chặn SYN. |
| `-sX` | TCP Xmas | Gửi FIN+PSH+URG. Mở → im lặng, đóng → RST. |

> ⚠️ `-sN/-sF/-sX` **không hoạt động với Windows** — Windows luôn trả RST. Chỉ hiệu quả với Linux/Unix.

#### UDP

| Phản hồi | Trạng thái |
|----------|-----------|
| UDP response | `open` |
| ICMP type=3 code=3 | `closed` |
| Không có gì / ICMP error khác | `open\|filtered` |

```bash
nmap -sU -F <target>     # UDP scan top 100 port (chậm)
```

> ⚠️ UDP scan gửi datagram rỗng — chỉ nhận response nếu ứng dụng được cấu hình trả lời. Kết quả `open|filtered` rất phổ biến.

#### Specialized

| Flag | Mô tả |
|------|-------|
| `-sI <zombie>` | Idle scan — ẩn danh hoàn toàn qua host trung gian |
| `-sY` | SCTP INIT scan (VoIP, SS7) |
| `-sO` | Scan IP protocol (TCP=6, UDP=17, ICMP=1…) |
| `--scanflags <flags>` | Tự chỉ định TCP flag, vd: `--scanflags SYNFIN` |

---

## 5. 🔎 Service & OS Detection

```bash
nmap -sV <target>                         # Version dịch vụ
nmap -O <target>                          # OS detection
nmap -O --osscan-guess <target>           # OS guess tích cực hơn
nmap -A <target>                          # All-in-one: -sV + -O + -sC + --traceroute
nmap -p- -sV -v --stats-every=5s <target> # Full scan với tiến độ real-time
```

> 💡 Nhấn `[Space Bar]` trong lúc scan để xem % tiến độ tức thì.

#### Cách `-sV` hoạt động (Banner Grabbing)

1. Kết nối → đọc **banner** server gửi về (TCP flag `PSH`)
2. Nếu banner không đủ → dùng **signature matching** (chậm hơn)

| Bước | TCP Flag | Ý nghĩa |
|------|----------|---------|
| 1 | `SYN` | Client kết nối |
| 2 | `SYN-ACK` | Server chấp nhận |
| 3 | `ACK` | Handshake hoàn tất |
| 4 | **`PSH-ACK`** | **Server gửi banner** |
| 5 | `ACK` | Client xác nhận |

```bash
nc -nv 10.129.2.28 25                               # Grab banner thủ công
sudo tcpdump -i eth0 host <attacker> and <target>   # Bắt traffic song song
```

> ⚠️ `-sV` có thể bỏ sót thông tin. Admin có thể **làm giả banner** — đừng tin hoàn toàn.

---

## 6. ⏱️ Speed / Timing

| Template | Tên | Dùng khi |
|----------|-----|----------|
| `-T0` | Paranoid | IDS evasion, cực chậm |
| `-T1` | Sneaky | IDS evasion |
| `-T2` | Polite | Giảm tải băng thông |
| `-T3` | Normal | **Mặc định** |
| `-T4` | Aggressive | Mạng nhanh, HTB lab |
| `-T5` | Insane | Nhanh nhất, dễ miss |

#### Tuning thủ công

| Option | Mặc định | Mô tả |
|--------|----------|-------|
| `--initial-rtt-timeout` | 100ms | RTT timeout ban đầu |
| `--max-rtt-timeout` | tự động | RTT timeout tối đa |
| `--max-retries` | 10 | Số lần retry nếu không có response |
| `--min-rate <số>` | tự động | Packet tối thiểu gửi mỗi giây |
| `--min-parallelism <số>` | tự động | Số probe song song tối thiểu |

```bash
nmap 10.129.2.0/24 -F --min-rate 300                              # Nhanh, ít miss (white-box)
nmap 10.129.2.0/24 -F --initial-rtt-timeout 50ms --max-rtt-timeout 100ms  # Dễ miss host
nmap 10.129.2.0/24 -F --max-retries 0                             # Không retry, nhanh nhưng miss port
```

> ⚠️ Tối ưu quá mạnh = bỏ sót kết quả. Ưu tiên `--min-rate` hoặc `-T4` thay vì giảm RTT timeout.

---

## 7. 📜 NSE (Scripting Engine)

```bash
nmap -sC <target>                              # Default scripts
nmap --script <category> <target>             # Theo category
nmap --script banner,smtp-commands <target>   # Script cụ thể
nmap --script <tên> --script-args <args> <target>
```

#### 14 Category

| Category | Mục đích |
|----------|---------|
| `default` | Script mặc định (`-sC`) |
| `auth` | Tìm credential xác thực |
| `brute` | Brute force login |
| `vuln` | Tìm CVE / lỗ hổng đã biết |
| `exploit` | Khai thác lỗ hổng |
| `discovery` | Thu thập thông tin dịch vụ |
| `safe` | Script an toàn, không gây hại |
| `intrusive` | Có thể ảnh hưởng target |
| `malware` | Kiểm tra malware |
| `dos` | Test DoS (ít dùng) |
| `fuzzer` | Fuzz input tìm lỗi |
| `broadcast` | Host discovery qua broadcast |
| `external` | Dùng dịch vụ bên ngoài |
| `version` | Mở rộng service detection |

#### Vuln scan thực tế

```bash
nmap -p 80 -sV --script vuln <target>
```

Script `vuln` tìm được: **CVE + CVSS score**, đường dẫn nhạy cảm (`/wp-login.php`), username leak, XSS/injection.

---

## 8. 🧱 Firewall & IDS/IPS Evasion

| Thứ | Chức năng |
|-----|-----------|
| **Firewall** | Chặn/cho phép kết nối theo rule |
| **IDS** | Phát hiện tấn công, báo cáo admin — **thụ động** |
| **IPS** | Tự động chặn khi phát hiện — **chủ động** |

#### ACK Scan — Phát hiện firewall rule

`-sA` khó bị chặn hơn `-sS` vì firewall thường cho ACK đi qua (nghĩ là traffic nội bộ).

| Scan | Port 22 | Port 25 |
|------|---------|---------|
| `-sS` | `open` | `filtered` |
| `-sA` | `unfiltered` | `filtered` |

→ `unfiltered` = port tiếp cận được, firewall không chặn ACK.

```bash
nmap -p 21,22,25 -sA -Pn -n --disable-arp-ping --packet-trace <target>
```

#### Decoy — Ẩn IP thật

```bash
nmap -sS -D RND:5 <target>                    # 5 IP giả ngẫu nhiên
nmap -sS -D 1.1.1.1,2.2.2.2,ME <target>       # IP giả cụ thể, ME = IP thật
```

> ⚠️ Decoy IP phải đang online — nếu không target có thể bị SYN-flood và block.

#### Source IP (`-S`) — Giả IP nguồn

Test xem firewall có block theo subnet không. **Chỉ hoạt động khi IP giả cùng subnet với interface đang dùng.**

```bash
nmap -p 445 -S 10.129.2.200 -e tun0 -Pn <target>
# -S: IP giả    -e: chỉ định interface
```

> ⚠️ Không dùng được qua VPN tunnel (HTB) nếu IP giả khác subnet với interface VPN.

#### DNS Port Bypass — `--source-port 53`

Firewall thường cho port 53 (DNS) đi qua → giả packet đến từ DNS để bypass:

```bash
# Port bị filtered bình thường
nmap -p 50000 -sS -Pn -n --disable-arp-ping <target>

# Bypass bằng source port 53
nmap -p 50000 -sS -Pn -n --disable-arp-ping --source-port 53 <target>

# Kết nối thực sự sau khi xác nhận
ncat -nv --source-port 53 <target> 50000
```

#### Kỹ thuật khác

```bash
nmap -f                      # Fragment packet
nmap --data-length 25        # Thêm data ngẫu nhiên
nmap --ttl 64                # Set TTL tùy chỉnh
nmap --dns-server <ns>       # Dùng DNS server cụ thể (hữu ích trong DMZ)
```

---

## 9. 💾 Output

| Flag | Extension | Mô tả |
|------|-----------|-------|
| `-oN` | `.nmap` | Normal — dễ đọc |
| `-oG` | `.gnmap` | Grepable — dễ lọc với `grep`/`cut` |
| `-oX` | `.xml` | XML — convert được thành HTML |
| `-oA` | cả 3 | Lưu đồng thời tất cả format |

```bash
nmap -p- -oA results <target>          # Lưu cả 3 format
nmap -v / -vv                          # Verbose
nmap --reason                          # Lý do kết luận trạng thái port
nmap --stats-every=5s                  # Hiện tiến độ mỗi 5 giây
xsltproc results.xml -o results.html  # Convert XML → HTML report
```

---

## 10. 💡 Lưu ý & Kiến thức bổ sung

#### 🔐 Cần sudo (root) cho các tính năng quan trọng

Các flag sau **bắt buộc cần root** vì cần quyền tạo raw packet:

| Flag | Lý do cần root |
|------|---------------|
| `-sS` | Tạo raw TCP packet (SYN scan) |
| `-sU` | Raw UDP packet |
| `-sA`, `-sN`, `-sF`, `-sX` | Raw TCP packet |
| `-O` | OS detection dùng raw packet |
| `--packet-trace` | Capture packet ở tầng thấp |
| `-sI` | Idle scan |

Không có root → Nmap tự dùng `-sT` (TCP Connect) thay cho `-sS`.

---

#### 🖥️ TTL Fingerprinting — Đoán OS không cần `-O`

Khi nhận response, giá trị **TTL trong packet** tiết lộ OS của target:

| TTL | OS khả năng cao |
|-----|----------------|
| **64** | Linux / Unix |
| **128** | Windows |
| **255** | Cisco / Network device |

> TTL giảm dần qua mỗi hop — nếu thấy TTL=63 thì target Linux cách 1 hop. Xem TTL trong output `--packet-trace` hoặc `ping`.

---

#### 🔍 Combo `-Pn -n --disable-arp-ping` — Tại sao dùng cả 3?

Combo này thường thấy khi muốn **scan thuần túy, không bị nhiễu**:

| Flag | Tắt cái gì | Tại sao |
|------|-----------|---------|
| `-Pn` | ICMP ping trước khi scan | Không để Nmap bỏ qua host vì nghĩ offline |
| `-n` | DNS resolution | Tránh leak DNS query, scan nhanh hơn |
| `--disable-arp-ping` | ARP ping (ưu tiên trong LAN) | Ép dùng phương thức scan đã chọn, không bị ARP override |

Dùng khi: test firewall rule, debug packet, scan qua VPN, hoặc cần kết quả nhất quán.

---

#### 📊 Grep trick với `.gnmap`

File `.gnmap` (grepable) cực tiện để lọc nhanh trong terminal:

```bash
# Lấy danh sách IP đang online
grep "Up" results.gnmap | cut -d " " -f2

# Lấy tất cả port mở
grep "open" results.gnmap

# Lấy IP có port 80 mở
grep "80/open" results.gnmap | cut -d " " -f2

# Đếm số host có SSH
grep "22/open" results.gnmap | wc -l
```

---

#### ⚙️ `--version-intensity` — Điều chỉnh mức độ `-sV`

```bash
nmap -sV --version-intensity 0 <target>   # Nhẹ nhất — chỉ dùng banner cơ bản
nmap -sV --version-intensity 5 <target>   # Mặc định
nmap -sV --version-intensity 9 <target>   # Tích cực nhất — thử mọi probe (chậm)
nmap -sV --version-light <target>         # = intensity 2 (nhanh, ít chính xác)
nmap -sV --version-all <target>           # = intensity 9 (chậm, chính xác nhất)
```

Dùng intensity thấp khi cần **stealth** hoặc scan nhanh. Intensity cao khi service trả về banner mơ hồ.

---

## 🚀 Quick Reference — HTB Style

```bash
# Bước 1: Tìm host online
sudo nmap 10.129.2.0/24 -sn -oA hosts

# Bước 2: Scan nhanh top port
sudo nmap -sS -F -oA fast <target>

# Bước 3: Full port scan + version (chạy ngầm)
sudo nmap -sS -sV -p- -oA full -T4 <target>

# Bypass firewall với source-port 53 (DNS)
sudo nmap -sS -sV -Pn -n --disable-arp-ping --source-port 53 -p <port> <target>

# Web server — lấy mọi thông tin
sudo nmap -p 80,443 -A --script vuln <target>

# Scan ẩn danh với decoy
sudo nmap -sS -D RND:5 -T2 <target>
```
