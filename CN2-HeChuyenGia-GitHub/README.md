# CN2 – Hệ chuyên gia Bác sĩ Lúa

Gói bàn giao cho phần TV2 gồm tri thức có nguồn, 28 luật, suy diễn tiến và lùi,
demo Pygame/web, kiểm thử và trả lời Q4.

## Chạy demo Pygame trên Windows với Python 3.11

Mở PowerShell tại thư mục chứa README này.

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-pygame.txt
.\.venv\Scripts\python.exe -m src.app.cn2_demo
```

Chọn mẫu hình thoi để xem DO01 → DO12. Chọn Suy diễn lùi,
bấm Bắt đầu hỏi rồi trả lời Có/Không/Chưa biết. Cuộn để đọc vết luật và nguồn.

Demo đã được kiểm tra trên Python 3.14.3 với pygame-ce 2.5.8.
Cần chạy xác nhận trên máy Python 3.11 trước buổi trình bày.

## Kiểm tra

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt
.\.venv\Scripts\python.exe -m scripts.check_rules
.\.venv\Scripts\python.exe -m pytest
```

Để chạy demo web và kiểm thử HTTP, cài thêm requirements-web.txt.

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements-web.txt
.\.venv\Scripts\python.exe -m flask --app src.web run
```

Mở http://127.0.0.1:5000.

## Các tệp bàn giao

- src/rules/rules.json, sources.json, vocabulary.json chứa luật, nguồn và câu hỏi.
- src/rules/forward.py, backward.py, trace.py thực hiện suy diễn và truy vết.
- src/rules/diagnose.py điều phối hệ luật với CNN–Bayes.
- src/rules/bayes.py, ket_hop.py là phần phụ thuộc kết hợp do TV3 phụ trách.
- src/contracts.py chứa kiểu dữ liệu dùng chung.
- src/app/cn2_demo.py và giao_dien.py cung cấp demo Pygame.
- src/web/ cung cấp demo Flask.
- scripts/check_rules.py và tests/ dùng để kiểm tra.
- docs/nguon_tri_thuc.md, doi_chieu_luat.md và interfaces.md dùng ghép phần báo cáo.
- docs/cau_hoi/Q4.md là câu trả lời Q4.
- docs/cau_hoi/Q2_xac_suat.md và docs/decisions/ giải thích phần phối hợp Bayes.

## Phạm vi nguồn và báo cáo

Có hồ sơ đối chiếu nguồn nhưng còn giới hạn S3/S6 và DN10, được ghi trong tài liệu.
CPD Bayes là giả định minh họa, chưa hiệu chuẩn thực địa.
Gói chứa tài liệu để ghép báo cáo, chưa có bản báo cáo .docx hoàn chỉnh.

Khi ghép vào repo nhóm, chép theo đúng đường dẫn tương đối.
README và pyproject.toml trong gói phục vụ chạy riêng phần CN2.
Đối chiếu với tệp tương ứng của repo nhóm trước khi ghép.
