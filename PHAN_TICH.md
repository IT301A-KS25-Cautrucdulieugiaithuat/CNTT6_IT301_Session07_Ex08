# Phân tích lỗi: nút "Bài trước" và "Bài tiếp theo"

## 1. current ở đâu sau play_first() và next_song()? prev_song() hiện tại dời theo liên kết nào?

- Sau khi gọi *play_first()*, con trỏ *current* trỏ tới node đầu tiên là **ZM001**.
- Sau khi gọi *next_song()* tiếp theo, *current* di chuyển tới node thứ hai là **ZM002**.
- Lệnh *prev_song()* trong mã nguồn hiện tại đang dời *current* theo liên kết *next* (**self.current = self.current.next**), làm trình phát nhảy tiến tới node **ZM003** thay vì lùi về **ZM001**.

## 2. Dòng lệnh cần sửa trong prev_song

- Cần sửa dòng **self.current = self.current.next** thành **self.current = self.current.prev** (kèm theo việc bổ sung điều kiện kiểm tra chưa phát bài nào và kiểm tra biên ở đầu danh sách).

## 3. Lần bấm "Bài trước" thứ hai: current thành gì? Vì sao AttributeError?

- Ở lần bấm "Bài trước" đầu tiên (khi đang ở **ZM002**), do lỗi code nên *current* nhảy sang **ZM003**.
- Ở lần bấm "Bài trước" thứ hai (khi *current* đang ở node cuối **ZM003**), lệnh **self.current = self.current.next** gán *current* bằng **None** (vì *next* của node cuối luôn là **None**).
- Ngay sau đó, câu lệnh **return "Đang phát: " + self.current.value** cố gắng truy xuất thuộc tính *.value* trên đối tượng **None** nên chương trình dừng đột ngột và báo lỗi **AttributeError: 'NoneType' object has no attribute 'value'**.

## 4. Vì sao phải kiểm tra biên trước khi dời current?

- Khi lỗi xảy ra và *current* bị gán thành **None**, trình phát bị mất dấu hoàn toàn vị trí bài hát đang phát và không thể khôi phục lại từ **None**.
- Do đó, bắt buộc phải kiểm tra điều kiện biên trước khi dời *current*: nếu đã ở đầu hoặc cuối danh sách thì giữ nguyên vị trí *current* hiện tại và trả về thông báo tương ứng.

## 5. Điều kiện "đang ở bài cuối", "đang ở bài đầu" chỉ dùng current

- **Đang ở bài cuối:** **self.current.next is None** (với điều kiện **self.current is not None**).
- **Đang ở bài đầu:** **self.current.prev is None** (với điều kiện **self.current is not None**).

## 6. Trình phát mới mở: current là gì? next_song() báo lỗi gì?

- Khi trình phát mới mở (**new_player = Player()**), chưa phát bài nào nên *self.current* có giá trị là **None**.
- Khi gọi *next_song()* ở mã hiện tại, chương trình báo lỗi **AttributeError: 'NoneType' object has no attribute 'next'** ngay tại dòng lệnh **self.current = self.current.next**.

## 7. play_first() khi danh sách chưa có bài: hiện tại làm gì, sửa thế nào?

- **Hiện tại:** Khi danh sách trống, *self.head* là **None**. Lệnh **self.current = self.head** gán *self.current* bằng **None**, sau đó dòng **return "Đang phát: " + self.current.value** gây ra lỗi **AttributeError: 'NoneType' object has no attribute 'value'**.
- **Cách sửa:** Kiểm tra **if self.head is None:** ở đầu phương thức *play_first()*; nếu đúng thì trả về ngay chuỗi **"Danh sách phát đang trống."** mà không truy xuất *.value*.

## 8. Số bước mỗi lần bấm nút; nếu là danh sách liên kết đơn thì nút "Bài trước" tốn bao nhiêu?

- Với danh sách liên kết đôi, mỗi lần bấm nút "Bài tiếp theo" hoặc "Bài trước" chỉ tốn **1 bước** (*O(1)*) vì chỉ cần đi theo con trỏ *next* hoặc *prev* có sẵn, bất kể danh sách có 3 bài hay 3.000 bài.
- Nếu dùng danh sách liên kết đơn (không có con trỏ *prev*), nút "Bài trước" sẽ tốn tối đa **n - 1 bước** (*O(n)*, với *n* là số bài hát, tức lên tới **2.999 bước** với danh sách 3.000 bài) vì phải duyệt lại từ đầu danh sách (*head*) cho tới khi tìm được node có **node.next == current**.

## Bảng trạng thái (nên điền)

| Thao tác | current trước | current sau | Thông báo trả về |
|---|---|---|---|
| play_first() | None | ZM001 | Đang phát: ZM001 |
| next_song() | ZM001 | ZM002 | Đang phát: ZM002 |
| prev_song() | ZM002 | ZM001 | Đang phát: ZM001 |
| prev_song() | ZM001 | ZM001 | Đã ở bài đầu, không thể lùi. |
| next_song() ở ZM003 | ZM003 | ZM003 | Đã ở bài cuối, không thể chuyển tiếp. |