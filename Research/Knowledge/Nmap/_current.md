# 📌 Phần hiện tại: Firewall and IDS/IPS Evasion

Bài này nói về cách **vượt qua firewall và IDS/IPS** khi scan.

## Phân biệt Firewall vs IDS vs IPS

| Thứ | Chức năng |
|-----|-----------|
| **Firewall** | Chặn/cho phép kết nối theo rule (DROP hoặc REJECT) |
| **IDS** | Phát hiện tấn công, báo cáo cho admin (thụ động) |
| **IPS** | Như IDS nhưng **tự động chặn** (chủ động) |

## Nội dung chính

- `-sA` (ACK scan) khó bị firewall chặn hơn `-sS` vì firewall thường cho ACK đi qua (nghĩ là response của connection đã có)
- **Decoy** (`-D RND:5`): tạo 5 IP giả ngẫu nhiên, IP thật bị lẫn vào — target không biết ai đang scan
- **Source IP giả** (`-S <IP> -e <interface>`): test xem subnet khác có bị block không
- **DNS Port bypass** (`--source-port 53`): giả vờ packet từ DNS port → firewall thường cho qua
- Sau khi xác nhận port 53 đi được, dùng `ncat --source-port 53` để kết nối thực sự

## Lệnh cần nhớ

```bash
# ACK scan để test firewall rule
nmap 10.129.2.28 -p 21,22,25 -sA -Pn -n --disable-arp-ping

# Decoy — tạo 5 IP giả ngẫu nhiên
nmap 10.129.2.28 -p 80 -sS -D RND:5

# Giả source IP từ subnet khác
nmap 10.129.2.28 -p 445 -S 10.129.2.200 -e tun0

# Bypass firewall bằng DNS port
nmap 10.129.2.28 -p 50000 -sS --source-port 53

# Kết nối thực sự qua DNS port sau khi xác nhận
ncat -nv --source-port 53 10.129.2.28 50000
```
