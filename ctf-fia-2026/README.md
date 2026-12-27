# Write-up CTF FIA Entrance 2026

Nguyễn Hữu Quyền Anh

## Challenge 1: PulseChecker

Đầu tiên sau khi tải file code về em mở file run.py và em thấy đầu tiên
là phần **BLOCKED_HOSTS** chỉ block những text cơ bản.

![pulsechecker-blocklist](images/pulsechecker-blocklist.png)

Tiếp theo đọc xuống thì em thấy những host nằm trong
**BLOCKED_HOSTS** sẽ bị cấm.

![pulsechecker-check](images/pulsechecker-check.png)

Cuối cùng em thấy flag nằm trong path **/internal/flag**

![pulsechecker-internal-flag](images/pulsechecker-internal-flag.png)

Về payload sử dụng khai thác bài này như sau:  
+ Vì nó chỉ cấm những text cơ bản nên em dùng hex để né **BLOCKED_HOSTS**
ví dụ:

localhost: %6Cocalhost (%6C: ‘l’) hoặc 127.0.0.1: 127%2E0%2E0%2E1 (%2E
=’.’)

![pulsechecker-result](images/pulsechecker-result.png)

Full payload: **http://127%2E0%2E0%2E1:5000/internal/flag**

## Challenge 2: VaultQuery

Đề bài đã cho là bài này có lỗ hổng **Database**.

Tiếp theo đọc source code, mở file **init_db.py** ta thấy phần đáng nghi
ngờ là table **archived_secrets**. Trong đó phần secret_token ta để ý
sẽ thấy nó chứa **FLAG** và **ROTATED_KEY**. Vì thế ta có phương án cụ
thể để khai thác.

Tiếp theo đó khi instance link challenge mình thấy là có một cái hint là
**?mode=ro**, từ đó suy ra parameter để dump là mode.  
Em sử dụng SQL MAP để dump table payload như sau:

```bash
sqlmap -u "http://localhost:port/?category=all&mode=ro" --batch --all
```

(em dùng **--all** để dump tất cả các col và row trong
challenge **-u** là đường dẫn challenge **--batch** không bao giờ hỏi yêu
input của user ). Sau khi dump xong ta có kết quả như sau:  

![vaultquery-sqlmap](images/vaultquery-sqlmap.png)

