# Table Widget

## 📑 Mục lục

1. [Khai báo `Table`](#1-khai-báo-table)
  
2. [Các thuộc tính chính của `Table`](#2-các-thuộc-tính-chính-của-table)
  
3. [TableRow và widget con](https://chatgpt.com/c/68303292-91c4-8010-876d-a031fc17be38#3-tablerow-v%C3%A0-widget-con)
  
4. [Tùy chỉnh chiều rộng cột](https://chatgpt.com/c/68303292-91c4-8010-876d-a031fc17be38#4-t%C3%B9y-ch%E1%BB%89nh-chi%E1%BB%81u-r%E1%BB%99ng-c%E1%BB%99t)
  
5. [Căn giữa, căn trên/dưới nội dung](https://chatgpt.com/c/68303292-91c4-8010-876d-a031fc17be38#5-c%C4%83n-gi%E1%BB%AFa-c%C4%83n-tr%C3%AAnd%C6%B0%E1%BB%9Bi-n%E1%BB%99i-dung)
  
6. [Cách đặt chiều rộng và chiều cao `Table`](https://chatgpt.com/c/68303292-91c4-8010-876d-a031fc17be38#6-c%C3%A1ch-%C4%91%E1%BA%B7t-chi%E1%BB%81u-r%E1%BB%99ng-v%C3%A0-chi%E1%BB%81u-cao-table)
  
  - [6.1 Dùng `SizedBox` hoặc dùng `Container()`](https://chatgpt.com/c/68303292-91c4-8010-876d-a031fc17be38#61-d%C3%B9ng-sizedbox-ho%E1%BA%B7c-d%C3%B9ng-container)
    
  - [6.2 Điều khiển từng cột](https://chatgpt.com/c/68303292-91c4-8010-876d-a031fc17be38#62-%C4%91i%E1%BB%81u-khi%E1%BB%83n-t%E1%BB%ABng-c%E1%BB%99t)
    
7. [✅ Tóm lại](https://chatgpt.com/c/68303292-91c4-8010-876d-a031fc17be38#-t%C3%B3m-l%E1%BA%A1i)
  
8. [⚠️ Lưu ý](https://chatgpt.com/c/68303292-91c4-8010-876d-a031fc17be38#%EF%B8%8F-l%C6%B0u-%C3%BD)
  

---

## 1. Khai báo `Table`

```dart
Table(
  border: TableBorder.all(), // đường viền cho bảng
  columnWidths: const <int, TableColumnWidth>{
    0: FixedColumnWidth(100.0),
    1: FlexColumnWidth(),
  },
  defaultVerticalAlignment: TableCellVerticalAlignment.middle,
  children: <TableRow>[
    TableRow(
      children: <Widget>[
        Text('Cột 1, Hàng 1'),
        Text('Cột 2, Hàng 1'),
      ],
    ),
    TableRow(
      children: <Widget>[
        Text('Cột 1, Hàng 2'),
        Text('Cột 2, Hàng 2'),
      ],
    ),
  ],
);
```

## 2. Các thuộc tính chính của `Table`

| **Thuộc tính** | **Ý nghĩa** |
| --- | --- |
| `children` | Danh sách các hàng (`TableRow`) |
| `border` | Thiết lập đường viền của bảng |
| `columnWidths` | Quy định chiều rộng của cột (theo index) |
| `defaultColumnWidth` | Chiều rộng mặc định cho tất cả các cột |
| `textDirection` | Hướng hiển thị văn bản (LTR/RTL) |

## 3. TableRow và widget con

- Mỗi hàng trong bảng được định nghĩa bằng `TableRow`.
  
- Mỗi `TableRow` chứa một danh sách các widget (ô).
  
- Tất cả các hàng phải có số lượng ô bằng nhau.
  

```dart
TableRow(
  children: [
    Text('Ô 1'),
    Text('Ô 2'),
    Text('Ô 3'),
  ],
)
```

## 4. Tùy chỉnh chiều rộng cột

- `FixedColumnWidth(double width)` : Chiều rộng cố định.
  
- `FlexColumnWidth([double width])`: Chia phần theo tỉ lệ.
  
- `IntrinsicColumnWidth()` : Chiều rộng tự động theo nội dung.
  

```dart
columnWidths: {
  0: FixedColumnWidth(100.0),
  1: FlexColumnWidth(2),
  2: FlexColumnWidth(1),
},
```

## 5. Căn giữa, căn trên/dưới nội dung

```dart
defaultVerticalAlignment: TableCellVerticalAlignment.middle, // hoặc top, bottom, baseline
```

## 6. Cách đặt chiều rộng và chiều cao `Table`

Trong Flutter, widget `Table` **không có thuộc tính `width` và `height` trực tiếp**. Có thể dùng các widget bao ngoài như `SizedBox`, `Container`, `Expanded` để kiểm soát kích thước.

### 6.1 Dùng `SizedBox` hoặc dùng `Container()`

Dùng để đặt kích thước cụ thể cho bảng.

### 6.2 Điều khiển từng cột

- Dùng `columnWidths` để đặt chiều rộng từng cột.
  
- Có thể dùng `FixedColumnWidth`, `FlexColumnWidth`, `IntrinsicColumnWidth`.
  

```dart
Table(
  columnWidths: {
    0: FixedColumnWidth(80),
    1: FlexColumnWidth(2),
  },
  children: [...],
)
```

## ✅ Tóm lại

- `Table` không có width/ height riêng → dùng widget bọc bên ngoài để điều khiển.
  
- Dùng `columnWidths` để kiểm soát chiều rộng từng cột.
  
- Nếu muốn co giãn hoặc scroll, dùng thêm `Flexible`, `Expanded`, `SingleChildScrollView`.
  

## ⚠️ Lưu ý

- `Table` không scroll được. Nếu dữ liệu nhiều, nên đặt `Table` trong `SingleChildScrollView`.
  
- Tránh sử dụng bảng quá lớn hoặc có chiều cao không xác định - có thể gây lỗi hoặc tràn bộ nhớ.
  

---
