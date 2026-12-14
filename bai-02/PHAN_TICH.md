# Phân tích lỗi: danh sách phát Zing MP3

## 1. Danh sách sau từng lệnh add_last (mã hiện tại)

| Sau lệnh | Các node từ head | tail đang trỏ tới |
| :--- | :--- | :--- |
| add_last("ZM001") | ZM001 -> None | ZM001 |
| add_last("ZM002") | ZM001 -> ZM002 -> None | ZM001 |
| add_last("ZM003") | ZM001 -> ZM003 -> None | ZM001 |

Sơ đồ chi tiết sau từng lệnh:

    1) Sau add_last("ZM001"):
       head, tail -> ZM001 -> None

    2) Sau add_last("ZM002"):
       head, tail -> ZM001 -> ZM002 -> None

    3) Sau add_last("ZM003"):
       head, tail -> ZM001 -> ZM003 -> None     (ZM002 -> None bị tách rời)

Sau lệnh thứ hai (add_last("ZM002")), tail vẫn đang trỏ tới node ZM001.

## 2. Vì sao ZM002 biến mất?

- Vì ở lệnh add_last("ZM002"), mã chỉ nối self.tail.next = ZM002 mà không dời tail sang ZM002, nên tail vẫn đứng ở ZM001.
- Khi gọi add_last("ZM003"), lệnh self.tail.next = node ghi đè lại liên kết next của ZM001 để trỏ thẳng sang ZM003, làm đứt liên kết tới ZM002.
- Node ZM002 không còn được bất kỳ node hay biến nào trỏ tới nữa (sẽ bị bộ thu gom rác của Python giải phóng khỏi bộ nhớ).

## 3. Dòng lệnh cần thêm trong add_last, và thêm ở nhánh nào

- Cần thêm dòng lệnh: self.tail = node.
- Vị trí thêm: đặt trong nhánh else:, ngay sau dòng self.tail.next = node để tail luôn cập nhật sang node cuối cùng mới thêm.

## 4. head và tail của morning sau add_first("ZM010")

- head trỏ tới node ZM010 (với ZM010.next là None).
- tail vẫn là None (do add_first không cập nhật tail khi danh sách đang rỗng).

## 5. Vì sao self.tail.next = node báo AttributeError?

- Ở lệnh morning.add_last("ZM011"), vì morning.head đang là ZM010 (khác None) nên chương trình đi vào nhánh else: và chạy dòng self.tail.next = node.
- Tuy nhiên self.tail lúc này đang mang giá trị None; truy cập thuộc tính .next trên None nên Python báo lỗi AttributeError: 'NoneType' object has no attribute 'next'.

## 6. add_first cần làm thêm gì khi danh sách đang rỗng?

- Khi danh sách ban đầu rỗng (self.tail is None), node đầu tiên được thêm vào vừa là head vừa là tail, nên add_first cần thêm kiểm tra: if self.tail is None: self.tail = node.
- Đồng thời phải thêm self.size += 1 ở cuối add_first để cập nhật đúng số bài.

## 7. Vì sao số bài là 3? Phương thức nào quên tăng size?

- Chương trình gọi 3 lần add_last (tăng size lên 3) và 1 lần add_first("ZM000") (tổng cộng 4 bài).
- Phương thức add_first quên lệnh self.size += 1 nên size không tăng khi thêm ZM000, dẫn đến số bài in ra chỉ là 3 thay vì 4.

## 8. Sau khi sửa, hai thao tác còn là O(1) không? Vì sao?

- Có, cả add_first và add_last sau khi sửa đều vẫn có độ phức tạp thời gian là O(1).
- Lý do: Cả hai phương thức chỉ thực hiện một số bước cố định (tạo 1 node mới, 1 câu lệnh if, vài phép gán con trỏ head/tail/next và tăng size thêm 1), hoàn toàn không có vòng lặp duyệt qua các node nên thời gian chạy không phụ thuộc vào số bài n.
