
### 1. Hero Section: Hiệu ứng "Chào đón"

* **Fade-in & Slide-up:** Khi trang vừa tải, Tiêu đề chính (H1) và Nút CTA sẽ trượt nhẹ từ dưới lên kèm theo hiệu ứng mờ dần (Duration: 0.8s). Điều này tạo cảm giác trang web "đang lớn mạnh" đúng với tinh thần **Growth**.
* **Hero Image:** Ảnh học sinh có thể chuyển động nhẹ theo con trỏ chuột (Parallax effect) để tạo chiều sâu, làm cho trang web bớt khô khan.

### 2. Problem Section: Hiệu ứng "Lắng đọng"

* **Scroll Trigger:** Khi người dùng cuộn đến phần này, các icon biểu tượng cho "Nỗi đau" sẽ xuất hiện lần lượt từ trái sang phải.
* **Grayscale to Color:** Các icon có thể bắt đầu bằng màu xám nhạt và chuyển sang màu **Brand Green** khi người dùng cuộn chuột qua, tượng trưng cho việc VietElite mang lại giải pháp cho vấn đề.

### 3. Study Roadmap: Hiệu ứng "Tiến bước"

* **Timeline Animation:** Một đường kẻ màu xanh (`#6BB81A`) sẽ tự động "chạy" dọc theo lộ trình khi người dùng cuộn trang.
* **Pulse Point:** Tại mỗi cột mốc (Giai đoạn 1, 2, 3), các vòng tròn mốc thời gian sẽ có hiệu ứng "đập nhẹ" (Pulse) màu cam **Warning Orange** để thu hút sự chú ý.

### 4. Social Proof: Hiệu ứng "Bùng nổ"

* **Number Counter:** Các con số như "92% đỗ nguyện vọng 1" hay "500+ học sinh" sẽ chạy số từ 0 đến giá trị cuối cùng khi hiện lên màn hình. Đây là hiệu ứng cực kỳ hiệu quả để khẳng định uy tín.
* **Hover Card:** Khi di chuột vào ảnh các thầy cô hoặc cảm nhận học sinh, thẻ nội dung sẽ hơi nổi lên (Scale 1.05) và đổ bóng đổ màu **Deep Green** để tạo cảm giác tương tác thực tế.

### 5. Call to Action (CTA): Hiệu ứng "Thúc đẩy"

* **Sticky Button:** Nút "Đăng ký ngay" nhỏ ở góc phải màn hình sẽ luôn hiện diện.
* **Attention Seeker:** Nút CTA chính ở cuối trang có thể rung nhẹ hoặc thay đổi độ sáng định kỳ (mỗi 3-5 giây) để nhắc nhở phụ huynh hành động trước khi rời trang.

---

## 🛠️ Gợi ý kỹ thuật cho Team Tech (Alpine.js)

Vì bạn đang quan tâm đến **Alpine.js**, việc triển khai các hiệu ứng này rất đơn giản mà không làm nặng trang:

* Sử dụng `x-intersect` để kích hoạt animation khi phần tử hiện vào khung hình (viewport).
* Sử dụng `x-transition` cho các hiệu ứng đóng/mở (Accordion) ở phần FAQ.

> **Ví dụ mã giả (Pseudo-code) cho phần Roadmap:**
> ```html
> <div x-data="{ shown: false }" x-intersect="shown = true">
>    <div x-show="shown" x-transition.duration.1000ms>
>        >    </div>
> </div>
> 
> ```
> 
> 

---

## 📈 Bước tiếp theo cho dự án này

Để Landing Page này thực sự đi vào vận hành và mang lại học sinh cho VietElite, tôi có thể giúp bạn:

1. **Thiết kế chi tiết Form đăng ký (Lead Form):** Tối ưu số lượng trường thông tin để tỷ lệ chuyển đổi cao nhất.
2. **Soạn kịch bản Email tự động (Auto-responder):** Gửi ngay lộ trình học tập sau khi phụ huynh để lại thông tin.
3. **Xây dựng bộ câu hỏi FAQ:** Giải quyết triệt để các rào cản tâm lý cuối cùng trước khi họ nhấn nút đăng ký.

**Bạn muốn tôi tập trung vào phần nào tiếp theo?**