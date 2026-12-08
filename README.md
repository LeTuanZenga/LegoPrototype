# Hexa Pixel Builder (Lego Prototype)

Playable HTML5 casual puzzle prototype — **đảo ngược *Colony Flow*** (xây tranh thay vì phá tranh) kết hợp **đảo ngược *Hexa Sort*** (rải ngược miếng lục giác từ chồng ra lấp các ô cùng màu trên tranh).

👉 **Play Now:** https://letuanzenga.github.io/LegoPrototype/

## Demo Gameplay

![Gameplay Demo](demo.gif)

## Cơ chế chơi
- **Tranh pixel lục giác (14×14):** Các ô chưa ghép thụt lõm xuống với nút 2×2; ghép xong nổi phẳng bóng và mở đường cho xe đi sâu vào bên trong.
- **4 xe đẩy trung tính đặt sẵn trên 4 slot:** Chạm pack ở hàng đầu (khay 3 cột × 2 hàng) để cả cụm nhảy có quán tính lắc vào xe trống.
- **Tìm đường thông minh:** Xe chạy thẳng vào đường đã mở, ưu tiên rải hết các ô cùng màu liền kề rồi tìm ô khả dụng gần nhất; hết miếng hoặc hết đường sẽ quay về slot chờ.
- **Thắng / Thua:** Thắng khi hoàn thiện 100% bức tranh (kèm hiệu ứng pháo hoa nhẹ), thua khi đầy cả 4 slot chờ mà không còn đường ghép tiếp.
