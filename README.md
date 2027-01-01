🏸 Cầu Lông Pro — 10 Cấp Độ AI

Trò chơi cầu lông 2D chạy trực tiếp trên trình duyệt (HTML5 Canvas + Vanilla JS + CSS, không cần build tool hay cài đặt phụ thuộc). Mô phỏng vật lý lực cản không khí của quả cầu lông thực tế, lưới rung động, âm thanh tổng hợp bằng Web Audio API và 10 cấp độ AI từ dễ đến khó.

🎮 Tính năng nổi bật
Vật lý quả cầu lông chân thực: Tích hợp lực cản khí động học bậc hai (cầu lao nhanh khi vừa rời vợt, chậm dần trên không và rơi dốc đặc trưng), kèm bộ giải quỹ đạo cho từng kiểu đánh (Phông cầu, Bung cầu, Bỏ nhỏ, Lưới sát, Tạt cầu, Đập cầu, Nhảy đập, Giao cầu).
10 cấp độ AI khác biệt rõ rệt (mỗi cấp sở hữu tốc độ, độ trễ phản xạ, khả năng dự đoán quỹ đạo, tỷ lệ đánh hỏng, kỹ năng điều cầu vào khoảng trống, bỏ nhỏ, nhảy đập và cứu cầu riêng).
Chế độ đấu linh hoạt: Chọn điểm thắng (7 / 11 / 15 / 21, áp dụng luật cách biệt 2 điểm khi hòa) và thể thức (1 ván hoặc 3 ván thắng 2).
Lưu tiến trình: Tự động ghi nhớ các cấp độ AI bạn đã đánh bại (hiển thị dấu ★) trong localStorage.
Âm thanh sống động: Tự tổng hợp bằng Web Audio API (tiếng mặt vợt, đập cầu uy lực, chạm lưới, tiếng đế giày rít, tiếng vỗ tay khi ghi điểm), bật/tắt bằng nút loa hoặc phím M.
Hỗ trợ cả máy tính lẫn điện thoại: Có sẵn phím bấm cảm ứng khi mở trên màn hình nhỏ.
⌨️ Điều khiển
Phím	Chức năng
A / D hoặc ← / →	Di chuyển trái / phải trên sân (kết hợp khi đánh để điều chỉnh độ sâu)
W / ↑	Nhảy lên đón cầu / nhảy đập
J / Space	Giao cầu cao / Phông cầu / Bung cầu
K / Shift	Giao cầu gần / Bỏ nhỏ / Gài lưới sát
L / Enter	Giao cầu thấp / Tạt cầu / Đập cầu (Nhảy đập khi đang trên không)
P / Esc	Tạm dừng trận đấu
M	Tắt / bật âm thanh
🤖 Bảng 10 cấp độ AI
Cấp	Danh hiệu	Hạng	Đặc điểm chính
1	Tập Sự	Mới cầm vợt	Phản xạ chậm, đánh cầu bổng đơn giản, hay hụt khi đổi hướng.
2	Nhập Môn	Đang làm quen	Đỡ cầu đều hơn nhưng còn lúng túng trước các pha bỏ nhỏ.
3	Phong Trào	Sân công viên	Bắt đầu biết bỏ nhỏ và phông sâu, di chuyển ổn định hơn.
4	Nghiệp Dư	Tay vợt CLB	Biết lui về giữa sân sau mỗi cú đánh, thỉnh thoảng đập cầu.
5	Khá	Giải phong trào	Phán đoán tốt hơn, biết nhảy đập cầu bổng và ít tự đánh hỏng.
6	Giỏi	Á quân khu vực	Chủ động điều cầu vào khoảng trống và xử lý lưới sắc nét.
7	Cao Thủ	Vô địch tỉnh	Tấn công liên tục bằng nhảy đập, phòng thủ chắc trước cú smash.
8	Kiện Tướng	Tuyển thủ quốc gia	Đọc hướng đánh từ sớm, điều cầu sát vạch, gài lưới rất gắt.
9	Đại Kiện Tướng	Top 10 Thế Giới	Tốc độ thần tốc, phối hợp phông – bỏ nhỏ – đập cực hiểm.
10	Huyền Thoại	Bá Chủ Cầu Lông	Dự đoán vật lý gần như hoàn hảo, nhảy đập sấm sét, cứu cầu không tưởng.
🚀 Cách chơi
Chơi trực tuyến với GitHub Pages
Vào Settings → Pages của repository này trên GitHub.
Ở mục Source, chọn Deploy from a branch → nhánh main (thư mục / (root)) → Save.
Sau khoảng 1 phút, mở đường dẫn: https://lua3001.github.io/Cau-long/
Chơi tại máy (Local)

Mở trực tiếp file index.html bằng trình duyệt bất kỳ, hoặc chạy server tĩnh:

bash
python3 -m http.server 8000
# rồi mở http://localhost:8000
🗂️ Cấu trúc dự án
text
├── index.html       # Giao diện chính, bảng tỷ số & menu chọn 10 cấp AI
├── css/
│   └── style.css    # Thiết kế sân đấu, HUD và bố cục responsive
└── js/
    ├── physics.js   # Mô phỏng vật lý lực cản không khí & bộ giải quỹ đạo cú đánh
    ├── audio.js     # Tổng hợp âm thanh trận đấu bằng Web Audio API
    ├── ai.js        # Hệ thống AI 10 cấp độ từ Tập Sự đến Huyền Thoại
    ├── renderer.js  # Kết xuất Canvas 2D: khán đài, ánh sáng, lưới rung, VĐV & hiệu ứng
    └── game.js      # Vòng lặp trò chơi, luật tính điểm, điều khiển & lưu tiến trình
    
